Common issues, solutions, and debugging strategies for the UoW Transaction Orchestrator.

---

## Quick Diagnosis

### Check Transaction Status

```apex
UoWResult result = uow.commitWork();

System.debug('Status: ' + result.transactionStatus);
System.debug('Success: ' + result.isSuccess());
System.debug('Errors: ' + result.getErrors().size());
System.debug('Warnings: ' + result.getMessagesByLevel(System.LoggingLevel.WARN).size());
```

### Check Policy Decisions

```apex
UoWPolicyEvaluation.Summary summary = result.policyEvalSummary;

for (UoWPolicyEvaluation.Evaluation eval : summary.getEvaluations()) {
    System.debug(eval.policyName + ': ' + eval.action + ' - ' + eval.reason);
}
```

### Check Error Details

```apex
for (UoWExceptionService.ErrorInfo error : result.getErrors()) {
    System.debug('Error Type: ' + error.errorType);
    System.debug('Message: ' + error.errorMessage);
    System.debug('Context: ' + error.errorContext);
    System.debug('Stack Trace: ' + error.stackTrace);
}
```

---

## Common Issues

### Issue 1: Insufficient Access Rights

**Symptoms:**
- Transaction status: `ROLLED_BACK` or `FAILED`
- Error message: "Insufficient access rights on object" or "Field is not writeable"

**Cause:** A CRUD/FLS policy (if configured) blocked operation due to insufficient permissions, or standard Salesforce security enforcement rejected the DML.

**Solutions:**

**Option 1: Grant User Permissions** (Recommended)
```apex
// Check user permissions
Schema.DescribeSObjectResult describe = UoWCacheService.getDescribe(Account.SObjectType);
Boolean hasCreate = describe.isCreateable();
Boolean hasUpdate = describe.isUpdateable();

Schema.DescribeFieldResult fieldDescribe = UoWCacheService.getFieldDescribe(Account.Industry);
Boolean isAccessible = fieldDescribe.isAccessible();
```

Grant appropriate permissions via permission sets or profiles.

**Option 2: Use PERMISSIVE Mode** (Only if justified)
```apex
// Option A: Use named configuration (recommended)
UnitOfWork uow = new UnitOfWork('SystemContext');  // Pre-configured with PERMISSIVE

// Option B: Test context override (for tests only)
UnitOfWork uow = new UnitOfWork('Default');
uow.getContext().getFeatureSettings().setSecurityMode(UoWEnums.SecurityMode.PERMISSIVE);
```

**Option 3: Per-Object Override**
```apex
// Create UoWObjectSetting__mdt
Label: Account Permissive
SObject API Name: Account
DML Security Mode: PERMISSIVE
```

#### Field-Level Security (FLS) Stripping

When using `ENFORCED` mode, the framework uses `Security.stripInaccessible()` which may strip inaccessible fields from records before DML. This is expected behavior, not an error.

**Diagnosis - Check Result Messages:**
```apex
// Look for warning messages about stripped fields
for (UoWMessage msg : result.getMessages()) {
    if (msg.loggingLevel == System.LoggingLevel.WARN &&
        msg.message.contains('inaccessible fields')) {
        System.debug('FLS Stripping: ' + msg.message);
    }
}
```

**Expected Warning:**
```
Security enforcement removed 2 inaccessible fields from Account: Industry, Description
```

**Solutions:**
1. Grant field-level access via permission sets or profiles
2. Remove inaccessible fields from records before registration
3. Use `PERMISSIVE` mode if field stripping is causing issues (use with caution)

#### NoAccessException (Object-Level)

If a user has no object-level access at all, `Security.stripInaccessible()` throws `NoAccessException`.

**Error Message:**
```
"No access to entity: Account"
```

**Solutions:**
1. Grant object-level access (Create, Read, Edit, Delete as needed)
2. Use `PERMISSIVE` mode for trusted system operations
3. Check user's profile and permission set assignments

---

### Issue 2: Circular Dependency Detected

**Symptoms:**
- Transaction status: `FAILED`
- Error message: "Circular dependency detected: Contact → Contact"

**Cause:** Relationship cycle (e.g., Contact1.ReportsToId → Contact2, Contact2.ReportsToId → Contact1).

**Solution:**

**Option 1: Restructure Relationships**
```apex
// ❌ BAD: Circular dependency
uow.registerInsert(contact1);
uow.registerInsert(contact2);
uow.relate(contact2, Contact.ReportsToId, contact1);
uow.relate(contact1, Contact.ReportsToId, contact2); // Circular!

// ✅ GOOD: Break the cycle - only define one direction
uow.registerInsert(contact1);
uow.registerInsert(contact2);
uow.relate(contact2, Contact.ReportsToId, contact1); // One-way relationship
```

**Option 2: Use Multiple Transactions**
```apex
// First transaction: Create parent
UnitOfWork uow1 = new UnitOfWork('Default');
uow1.registerInsert(contact1);
uow1.commitWork();

// Second transaction: Link child
UnitOfWork uow2 = new UnitOfWork('Default');
contact2.ReportsToId = contact1.Id;
uow2.registerInsert(contact2);
uow2.commitWork();
```

---

### Issue 3: Maximum Savepoint Depth Exceeded

**Symptoms:**
- Error message: "Maximum trigger depth exceeded" or "Too many SOQL queries"

**Cause:** Nested UnitOfWork instances or recursive triggers.

**Solutions:**

**Option 1: Use Single UnitOfWork**
```apex
// ❌ BAD: Nested UnitOfWork
public void processOrder(Order order) {
    UnitOfWork uow1 = new UnitOfWork('Default');
    uow1.registerInsert(order.account);
    uow1.commitWork();

    UnitOfWork uow2 = new UnitOfWork('Default'); // Nested!
    uow2.registerInsert(order.opportunity);
    uow2.commitWork();
}

// ✅ GOOD: Single transaction
public void processOrder(Order order) {
    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(order.account);
    uow.registerInsert(order.opportunity);
    uow.relate(order.opportunity, Opportunity.AccountId, order.account);
    uow.commitWork();
}
```

**Option 2: Disable Savepoints** (Not recommended)
```apex
// UoWConfiguration__mdt
Enable Transaction Savepoints: ☐
```

---

### Issue 4: Transaction Rolled Back Unexpectedly

**Symptoms:**
- Transaction status: `ROLLED_BACK`
- No obvious errors in logs

**Diagnosis:**

**Check Policy Decisions:**
```apex
UoWPolicyEvaluation.Summary summary = result.policyEvalSummary;

for (UoWPolicyEvaluation.Evaluation eval : summary.getEvaluations()) {
    if (eval.action == UoWEnums.PolicyAction.DENY) {
        System.debug('Blocked by: ' + eval.policyName);
        System.debug('Reason: ' + eval.reason);
        System.debug('Evidence: ' + JSON.serializePretty(eval.evidence));
    }
}
```

**Check Risk Score:**
```apex
Decimal riskScore = result.getContext().getTotalRiskScore();
UoWFeatureSettings settings = result.getContext().getFeatureSettings();

System.debug('Risk Score: ' + riskScore);
System.debug('Block Threshold: ' + settings.riskBlockThreshold);

if (riskScore >= settings.riskBlockThreshold) {
    System.debug('Transaction blocked due to high risk');
}
```

**Solutions:**
1. Lower risk thresholds in `UoWConfiguration__mdt`
2. Disable problematic policies
3. Add justification metadata: `result.setMetadata('justification', 'Approved by manager')`

---

### Issue 5: Configuration Not Found

**Symptoms:**
- Warning message: "Configuration 'MyConfig' not found. Falling back to Default configuration."

**Cause:** Named configuration doesn't exist.

**Solution:**

**Verify Configuration Exists:**
```apex
// Query custom metadata
List<UoWConfiguration__mdt> configs = [
    SELECT DeveloperName, MasterLabel
    FROM UoWConfiguration__mdt
];

for (UoWConfiguration__mdt config : configs) {
    System.debug(config.DeveloperName + ': ' + config.MasterLabel);
}
```

**Create Missing Configuration:**
1. Setup → Custom Metadata Types → UoWConfiguration → Manage Records
2. Click "New"
3. Enter Configuration Name: `MyConfig`
4. Configure settings
5. Save

---

### Issue 6: Masking Not Applied

**Symptoms:**
- PII data not masked despite `Enable Masking: true`

**Diagnosis:**

**Check Feature Flag:**
```apex
UoWFeatureSettings settings = ctx.getFeatureSettings();
System.debug('Masking Enabled: ' + settings.enableMasking);
```

**Check Masking Rules:**
```apex
List<UoWDataMaskRule__mdt> rules = [
    SELECT DeveloperName, MatchType__c, MatchPattern__c, MaskingStrategy__c
    FROM UoWDataMaskRule__mdt
    WHERE IsActive__c = true
];

System.debug('Active Masking Rules: ' + rules.size());
```

**Check Policy Action:**
```apex
// Framework converts REQUIRE_MASKING → REQUIRE_APPROVAL if masking disabled
UoWPolicyEvaluation.Summary summary = result.policyEvalSummary;

for (UoWPolicyEvaluation.Evaluation eval : summary.getEvaluations()) {
    if (eval.reason.contains('MASKING_DISABLED')) {
        System.debug('Masking action converted: ' + eval.policyName);
    }
}
```

**Solutions:**
1. Enable masking: `UoWConfiguration__mdt.EnableMasking__c = true`
2. Create masking rules: `UoWDataMaskRule__mdt`
3. Ensure masking rules are active: `IsActive__c = true`

---

### Issue 7: Custom Policy/Plugin Not Executing

**Symptoms:**
- Custom policy or plugin not called during execution

**Diagnosis:**

**Check Registration:**
```apex
// Policies
List<UoWPolicySetting__mdt> policies = [
    SELECT PolicyClassName__c, IsEnabled__c, EvaluationOrder__c
    FROM UoWPolicySetting__mdt
    WHERE IsEnabled__c = true
];

// Plugins
List<UoWPluginSetting__mdt> plugins = [
    SELECT PluginClassName__c, IsEnabled__c, ExecutionOrder__c
    FROM UoWPluginSetting__mdt
    WHERE IsEnabled__c = true
];

System.debug('Active Policies: ' + policies);
System.debug('Active Plugins: ' + plugins);
```

**Check Class Name:**
```apex
// Verify class exists
Type policyType = Type.forName('MyCustomPolicy');
System.debug('Policy Type: ' + policyType);

if (policyType == null) {
    System.debug('ERROR: Class not found or not accessible');
}
```

**Solutions:**
1. Verify `IsEnabled__c = true`
2. Verify class name matches exactly (case-sensitive)
3. Verify class is deployed to org
4. Verify class implements correct interface
5. Assign permission set for class access

---

### Issue 8: Async Job Not Executing

**Symptoms:**
- `commitWork(UoWEnums.CommitMode.ASYNC)` returns result, but no records created

**Diagnosis:**

**Check Async Result:**
```apex
UoWResult result = uow.commitWork(UoWEnums.CommitMode.ASYNC);

System.debug('Correlation ID: ' + result.correlationId);
System.debug('Transaction Status: ' + result.transactionStatus);
```

**Check Queueable Job:**
```apex
List<AsyncApexJob> jobs = [
    SELECT Id, Status, JobType, ExtendedStatus
    FROM AsyncApexJob
    WHERE JobType = 'Queueable'
    AND CreatedDate = TODAY
    ORDER BY CreatedDate DESC
    LIMIT 10
];

for (AsyncApexJob job : jobs) {
    System.debug('Job: ' + job.Id + ' - ' + job.Status);
    if (job.Status == 'Failed') {
        System.debug('Error: ' + job.ExtendedStatus);
    }
}
```

**Solutions:**
1. Check Apex Jobs in Setup for failures
2. Verify serialization succeeds (check for non-serializable fields)
3. Check governor limits in async context

---

### Issue 9: Email Work Items Not Sending

**Symptoms:**
- Emails registered but not sent

**Diagnosis:**

**Check Email Work Item Phase:**
```apex
// Emails execute in ON_SUCCESS phase by default
uow.registerEmail(email); // Default phase: ON_SUCCESS

// If transaction fails, ON_SUCCESS phase doesn't execute
// Use ON_FAILURE phase for failure notification emails
uow.registerEmail(email, UoWEnums.ExecutionPhase.ON_FAILURE);
```

**Check Email Metadata:**
```apex
// Verify email metadata captured for serialization
UoWResult result = uow.commitWork();

// Check messages for email errors
for (UoWMessage msg : result.getMessagesByLevel(System.LoggingLevel.ERROR)) {
    if (msg.category == 'EMAIL') {
        System.debug('Email Error: ' + msg.message);
    }
}
```

**Solutions:**
1. Ensure DML succeeds (emails execute POST_DML)
2. Use PRE_DML phase if emails must send regardless: `.withPhase(UoWEnums.ExecutionPhase.PRE_DML)`
3. Check email sendability limits

---

### Issue 10: Governor Limit Exceptions

**Symptoms:**
- `System.LimitException`: Too many DML statements, SOQL queries, CPU time, or heap size

**Diagnosis:**

**Check Profiling Data:**
```apex
// Enable profiling
// UoWConfiguration__mdt.EnableProfiling__c = true

UoWResult result = uow.commitWork();
System.debug('Execution Time: ' + result.executionTimeMs + 'ms');

UoWStatistics stats = result.getStatistics();
System.debug('DML Statements: ' + stats.dmlStatementsUsed);
System.debug('SOQL Queries: ' + stats.soqlQueriesUsed);
```

**Check Batch Sizes:**
```apex
// UoWConfiguration__mdt
DML Batch Size: 200      ← Current
DML Batch Size: 100      ← Reduce for complex objects
```

**Solutions:**

**Option 1: Use Async Mode**
```apex
// Execute in background with fresh governor limits
UoWResult result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
```

**Option 2: Reduce Batch Sizes**
```apex
// UoWConfiguration__mdt
DML Batch Size: 100  ← Reduce from 200
```

**Option 3: Split Transaction**
```apex
// Split large operations across multiple transactions
List<Account> batch1 = accounts.subList(0, 5000);
List<Account> batch2 = accounts.subList(5000, accounts.size());

UnitOfWork uow1 = new UnitOfWork('Default');
uow1.registerInsert(batch1);
uow1.commitWork(UoWEnums.CommitMode.ASYNC);

UnitOfWork uow2 = new UnitOfWork('Default');
uow2.registerInsert(batch2);
uow2.commitWork(UoWEnums.CommitMode.ASYNC);
```

---

## Debugging Strategies

### Enable Debug Logging

```apex
// Set context to debug mode
UnitOfWork uow = new UnitOfWork('Default');
uow.getContext().debug('Debugging enabled', 'Troubleshooting');

// Context adds debug messages throughout execution
```

### Analyze Audit Trail

```apex
// Query audit records
List<UoWAuditTransaction__c> audits = [
    SELECT Id, CorrelationId__c, TransactionStatus__c, ErrorSummary__c, ExecutionTimeMs__c
    FROM UoWAuditTransaction__c
    WHERE CorrelationId__c = :result.correlationId
];

for (UoWAuditTransaction__c audit : audits) {
    System.debug('Audit: ' + JSON.serializePretty(audit));
}

// Query work items
List<UoWAuditWorkItem__c> workItems = [
    SELECT Id, WorkItemType__c, SObjectType__c, RecordCount__c, ErrorMessage__c
    FROM UoWAuditWorkItem__c
    WHERE AuditTransaction__c = :audits[0].Id
];
```

### Use Dry Run Mode

```apex
// Preview transaction without committing
UoWResult result = uow.commitWork(UoWEnums.CommitMode.DRY_RUN);

Map<String, Object> preview = result.getPreview();
System.debug('Preview: ' + JSON.serializePretty(preview));
```

### Check Stack Traces

```apex
for (UoWExceptionService.ErrorInfo error : result.getErrors()) {
    System.debug('Stack Trace:');
    System.debug(error.stackTrace);
}
```

---

## Performance Troubleshooting

### Identify Slow Operations

```apex
// Enable profiling
// UoWConfiguration__mdt.EnableProfiling__c = true

UoWResult result = uow.commitWork();

// Check phase execution times
// (Requires audit plugin with profiling enabled)
```

### Optimize SOQL Queries

```apex
// Use UoWCacheService to avoid describe governor limits
Schema.DescribeSObjectResult describe = UoWCacheService.getDescribe(Account.SObjectType);
```

### Reduce DML Batches

```apex
// Fewer, larger batches = faster execution
// UoWConfiguration__mdt
DML Batch Size: 500  ← Increase from 200 (if governor limits allow)
```

---

## Getting Help

### Collect Diagnostic Information

When reporting issues, include:

1. **Transaction Details:**
   ```apex
   System.debug('Correlation ID: ' + result.correlationId);
   System.debug('Transaction Status: ' + result.transactionStatus);
   System.debug('Execution Time: ' + result.executionTimeMs + 'ms');
   ```

2. **Error Details:**
   ```apex
   System.debug('Error Summary: ' + result.getErrors());
   System.debug('Error Count: ' + result.getErrors().size());
   ```

3. **Policy Decisions:**
   ```apex
   System.debug('Policy Summary: ' + JSON.serializePretty(result.policyEvalSummary));
   ```

4. **Configuration:**
   ```apex
   System.debug('Feature Settings: ' + JSON.serializePretty(ctx.getFeatureSettings()));
   ```

5. **Statistics:**
   ```apex
   System.debug('Statistics: ' + JSON.serializePretty(result.getStatistics()));
   ```

---

## Next Steps

- [FAQ](FAQ) - Frequently asked questions
- [Best Practices](Best-Practices) - Recommended patterns
- [API Reference](API-Reference) - Complete API documentation
- [Configuration Guide](Configuration-Guide) - Setup and tuning

---

**Still stuck?** Check [Known Limitations](Known-Limitations) or reach out to the community.

Common questions about the UoW Transaction Orchestrator framework.

---

## General Questions

### What is the Unit of Work pattern?

The **Unit of Work pattern** maintains a list of operations to be performed within a transaction, ensuring all operations succeed or fail together (transactional integrity). It was first documented by Martin Fowler in "Patterns of Enterprise Application Architecture."

The UoW Transaction Orchestrator extends this pattern with:
- Automatic relationship resolution
- Policy-based governance
- Risk assessment and approval workflows
- Comprehensive audit trails
- Data masking for PII

### Is this framework production-ready?

**No, not yet.** The framework is in **active development** and has **not been deployed anywhere yet**. It's currently in package fine-tuning phase.

- ❌ **NO** production deployments
- ❌ **NO** existing orgs using this framework
- ✅ **Active development** - APIs can change freely

### How does this compare to fflib-apex-common's UnitOfWork?

| Feature | fflib-apex-common | UoW Transaction Orchestrator |
|---------|-------------------|------------------------------|
| **DML Operations** | ✅ INSERT, UPDATE, DELETE | ✅ INSERT, UPDATE, DELETE, UPSERT, UNDELETE |
| **Relationships** | ✅ Basic parent-child | ✅ Multi-level, circular detection |
| **Governance** | ❌ None | ✅ Policy system with risk assessment |
| **Approval Workflows** | ❌ None | ✅ Multi-channel approval |
| **Data Masking** | ❌ None | ✅ Configuration-driven PII masking |
| **Audit Trail** | ❌ None | ✅ Comprehensive transaction history |
| **Async Execution** | ❌ Manual | ✅ Built-in Queueable support |
| **Security** | Basic | ✅ ENFORCED/PERMISSIVE modes with stripInaccessible() |
| **Work Types** | DML only | ✅ DML, Events, Emails, Flows, Callouts |

UoW Transaction Orchestrator is **enterprise-grade** with governance, observability, and extensibility as first-class features.

### Can I use this with fflib-apex-common?

Yes! The frameworks are complementary:
- Use fflib for **domain layer** (Application, Domain, Selector patterns)
- Use UoW Transaction Orchestrator for **transaction orchestration** with governance

---

## Installation & Setup

### What packages do I need to install?

Install in order:
1. **uow-core** (required) - Foundation framework
2. **uow-audit** (recommended) - Observability
3. **uow-agentforce** (future) - AI/Agent integration

Minimum viable: **uow-core** only.

### What permission sets are required?

- `UoW_Core_User` - Basic framework access (required)
- `UoW_Audit_User` - Audit trail read access (optional)

### Do I need to create custom metadata?

**No, not initially.** The framework uses sensible defaults:
- Default configuration: `UoWConfiguration__mdt` (DeveloperName = "Default")
- ENFORCED security mode
- Standard policies enabled

Create custom metadata only to:
- Override security mode per object
- Register custom policies/plugins
- Configure data masking rules

---

## Usage Questions

### How do I create a simple transaction?

```apex
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(new Account(Name = 'Test'));
UoWResult result = uow.commitWork();

if (result.isSuccess()) {
    System.debug('Success!');
}
```

See [Getting Started](Getting-Started) for complete examples.

### How do I define parent-child relationships?

Use `uow.relate()` with **child-to-parent** direction:

```apex
UnitOfWork uow = new UnitOfWork('Default');

Account acc = new Account(Name = 'Parent');
Contact con = new Contact(FirstName = 'Jane', LastName = 'Doe');

uow.registerInsert(acc);
uow.registerInsert(con);
uow.relate(con, Contact.AccountId, acc);

uow.commitWork();
// Contact.AccountId automatically populated
```

See [Relationships](Relationships) for comprehensive guide.

### How do I handle errors?

Check the result status:

```apex
UoWResult result = uow.commitWork();

if (!result.isSuccess()) {
    // Get error details
    for (UoWExceptionService.ErrorInfo error : result.getErrors()) {
        System.debug('Error: ' + error.errorMessage);
    }
}
```

See [API Reference](API-Reference) for error handling patterns.

### Should I use allOrNone mode?

**It depends:**

| Scenario | Mode | Reason |
|----------|------|--------|
| **Order + Line Items** | Fail-fast (default) | Atomicity required |
| **Bulk Import** | `.continueOnError()` | Some failures acceptable |
| **Account Hierarchy** | Fail-fast (default) | Consistency required |
| **Data Migration** | `.continueOnError()` | Continue on failures |

```apex
uow.registerInsert(records);              // Default: fail-fast (all succeed or all rollback)
uow.registerInsert(records).continueOnError(); // Continue on individual failures
```

### When should I use async mode?

Use `CommitMode.ASYNC` when:
- **Large volumes** (> 5000 records)
- **Long-running operations** (risk hitting CPU/heap limits)
- **Mixed DML** (setup + non-setup objects)
- **Background processing** (user doesn't need to wait)

```apex
UoWResult result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
System.debug('Job queued: ' + result.correlationId);
```

### How do I test UoW transactions?

Use `Test.startTest()` and `Test.stopTest()` for async support:

```apex
@isTest
static void test_transaction_succeeds() {
    // Arrange
    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(new Account(Name = 'Test'));

    // Act
    Test.startTest();
    UoWResult result = uow.commitWork();
    Test.stopTest();

    // Assert
    Assert.isTrue(result.isSuccess());
    Assert.areEqual(1, [SELECT COUNT() FROM Account WHERE Name = 'Test']);
}
```

See [Best Practices](Best-Practices) for testing guidelines.

---

## Security Questions

### What is ENFORCED vs PERMISSIVE mode?

| Mode | Behavior | Use When |
|------|----------|----------|
| **ENFORCED** | Uses `Security.stripInaccessible()` to enforce CRUD/FLS | User context (default) |
| **PERMISSIVE** | Direct DML without security checks | System context (justified exceptions) |

```apex
// Default: ENFORCED mode
UnitOfWork uow = new UnitOfWork('Default');

// Override to PERMISSIVE (only if justified)
uow.getContext().getFeatureSettings().setSecurityMode(UoWEnums.SecurityMode.PERMISSIVE);
```

See [Security](Security) for comprehensive guide.

### Does the framework respect sharing rules?

**Yes.** The framework uses standard Apex DML, which respects sharing rules unless:
- Class is marked `without sharing`
- User has "View All Data" or "Modify All Data" permissions

The framework does NOT bypass sharing rules.

### Can I bypass CRUD/FLS checks?

**Yes, but only when justified:**

**Option 1: Per-transaction override**
```apex
uow.getContext().getFeatureSettings().setSecurityMode(UoWEnums.SecurityMode.PERMISSIVE);
```

**Option 2: Per-object override (via metadata)**
```
// UoWObjectSetting__mdt
SObject API Name: User
DML Security Mode: PERMISSIVE
```

**Use PERMISSIVE only for:**
- System administrator operations
- Scheduled jobs updating system objects
- Trigger handlers with justified bypasses

### How does data masking work?

Data masking is **configuration-driven** via `UoWDataMaskRule__mdt`:

1. **Enable masking** in `UoWConfiguration__mdt` (`EnableMasking__c = true`)
2. **Create masking rules** for sensitive fields in `UoWDataMaskRule__mdt`
3. **Framework** detects matching fields and applies masking before DML

```apex
// UoWConfiguration__mdt
Enable Masking: ☑

// UoWDataMaskRule__mdt
Match Type: REGEX_PATTERN
Match Pattern: *Email*
Masking Strategy: EMAIL

// Result: john.doe@example.com → j***@***.com
```

See [Data Masking](Data-Masking) for comprehensive guide.

---

## Policy & Governance Questions

### What are policies?

**Policies** are pluggable governance rules that evaluate transactions and suggest actions:
- **ALLOW** - Proceed
- **ALLOW_WITH_JUSTIFICATION** - Require justification metadata
- **REQUIRE_TRACING** - Force tracing for this transaction
- **REQUIRE_MASKING** - Apply data masking
- **REQUIRE_APPROVAL** - Pause for approval
- **DENY** - Block execution

See [Policy System](Policy-System) for comprehensive guide.

### Does the framework ship with built-in policies?

No. The framework ships the **policy infrastructure** (`IPolicy`, `UoWBasePolicy`, `UoWPolicyRegistry`, `UoWPolicyEvaluation`) but **no concrete policy implementations**. You implement policies for your specific needs. Common examples include:

| Example Policy | Purpose |
|----------------|---------|
| CRUD/FLS Policy | Validates object and field security |
| Governor Limit Policy | Enforces threshold limits |
| Mixed DML Policy | Detects setup + non-setup DML |
| PII Data Policy | Identifies sensitive data |

### How do I create a custom policy?

Implement `IPolicy` interface:

```apex
public class MyPolicy extends UoWBasePolicy implements UoWInterfaces.IPolicy {
    public MyPolicy() {
        super('MyPolicy', new Map<String, Object>());
    }

    public override List<UoWPolicyEvaluation.Evaluation> evaluatePlan(
        UoWContext ctx,
        UoWPlan plan
    ) {
        // Evaluate and return evaluations
    }
}
```

Register via `UoWPolicySetting__mdt`.

See [Extending Framework](Extending-Framework) for implementation guide.

### What is risk assessment?

**Risk assessment** calculates a risk score based on factors added by policies:

```apex
// Policies add risk factors
ctx.addRiskFactor('pii_detected', 25.0);
ctx.addRiskFactor('large_volume', 15.0);

// Total risk score = 40.0
Decimal score = ctx.getTotalRiskScore();
```

Risk score determines action:
- **< 50** (default): Auto-execute
- **>= 50** (default): Require approval
- **>= 75** (default): Block execution

See [Policy System](Policy-System) for risk scoring logic.

---

## Approval Workflow Questions

### How do approval workflows work?

1. **High-risk transaction** triggers policy evaluation
2. **Policy returns REQUIRE_APPROVAL action** (or risk assessment threshold exceeded)
3. **Approval request** sent to configured channel (Salesforce, Slack, custom)
4. **Approver** reviews and approves/rejects
5. **Transaction resumes** automatically after approval

```apex
// Policies automatically trigger approval workflow
UoWResult result = uow.commitWork();

if (result.transactionStatus == UoWEnums.TransactionStatus.PENDING_APPROVAL) {
    System.debug('Approval requested by policy: ' + result.correlationId);
}
```

**Note:** Approval is policy-driven, not controlled by commit mode.

See [Policy System](Policy-System) for approval workflow details.

### What approval channels are supported?

| Channel | Class | Description |
|---------|-------|-------------|
| **Salesforce** | `UoWSalesforceApprovalChannel` | Native approval processes |
| **Slack** | `UoWSlackApprovalChannel` | Slack notifications |
| **Custom** | Implement `IApprovalChannel` | Custom systems |

### Can I customize approval logic?

**Yes!** Implement `IApprovalChannel` interface:

```apex
public class MyApprovalChannel implements UoWInterfaces.IApprovalChannel {
    public void sendApprovalRequest(UoWApprovalRequest request, UoWContext ctx) {
        // Send approval request
    }

    public ApprovalStatus checkApprovalStatus(String correlationId) {
        // Check approval status
    }
}
```

---

## Performance Questions

### What are the governor limit impacts?

| Resource | Impact | Mitigation |
|----------|--------|------------|
| **DML Statements** | 1 per batch (batch size: 200 default) | Use larger batches for simple objects |
| **SOQL Queries** | Minimal (cached describes) | None needed |
| **CPU Time** | Low overhead | Use async mode for large volumes |
| **Heap Size** | Scales with record count | Use async mode for > 10,000 records |

### How do I optimize performance?

1. **Tune batch sizes** based on object complexity
2. **Use async mode** for large volumes (> 5000 records)
3. **Enable profiling** to identify bottlenecks
4. **Register collections** instead of individual records

See [Best Practices](Best-Practices) for performance optimization tips.

### Can I process millions of records?

**Yes, with batch architecture:**

```apex
// Batch Apex that uses UoW per batch
public class MyBatch implements Database.Batchable<SObject> {
    public void execute(Database.BatchableContext bc, List<Account> accounts) {
        UnitOfWork uow = new UnitOfWork('Default');
        uow.registerInsert(accounts);
        uow.commitWork();
    }
}
```

Each batch gets fresh governor limits.

---

## Troubleshooting Questions

### Why is my transaction rolled back?

Check policy decisions:

```apex
UoWPolicyEvaluation.Summary summary = result.policyEvalSummary;

for (UoWPolicyEvaluation.Evaluation eval : summary.getEvaluations()) {
    if (eval.action == UoWEnums.PolicyAction.DENY) {
        System.debug('Blocked by: ' + eval.policyName);
        System.debug('Reason: ' + eval.reason);
    }
}
```

See [Troubleshooting](Troubleshooting) for common issues.

### Why isn't my custom policy executing?

**Checklist:**
1. ☑ Is `IsEnabled__c = true`?
2. ☑ Class name correct in `UoWPolicySetting__mdt`?
3. ☑ Class deployed to org?
4. ☑ Class implements `IPolicy`?
5. ☑ Permission set assigned?

### How do I debug policy decisions?

Enable debug logging:

```apex
UnitOfWork uow = new UnitOfWork('Default');
uow.getContext().debug('Debugging enabled', 'Troubleshooting');
```

Analyze policy summary:

```apex
for (UoWPolicyEvaluation.Evaluation eval : result.policyEvalSummary.getEvaluations()) {
    System.debug(eval.policyName + ': ' + eval.action + ' - ' + eval.reason);
    System.debug('Evidence: ' + JSON.serializePretty(eval.evidence));
}
```

---

## Integration Questions

### Can I use UoW in triggers?

**Yes**, but follow best practices:

```apex
trigger AccountTrigger on Account (after insert, after update) {
    if (Trigger.isAfter && Trigger.isInsert) {
        AccountTriggerHandler.handleAfterInsert(Trigger.new);
    }
}

public class AccountTriggerHandler {
    public static void handleAfterInsert(List<Account> accounts) {
        UnitOfWork uow = new UnitOfWork('Default');

        for (Account acc : accounts) {
            Contact con = new Contact(
                FirstName = 'Default',
                LastName = 'Contact',
                AccountId = acc.Id
            );
            uow.registerInsert(con);
        }

        uow.commitWork();
    }
}
```

**Avoid:**
- Nested UoW transactions
- Recursive trigger scenarios

### Can I call UoW from flows?

**Yes!** Use Flow actions in the `uow-core` package:

- `UoWExecuteTransactionAction` - Execute UoW from Flow
- `UoWExecuteBulkJsonAction` - Bulk import from JSON
- `UoWExecuteBulkCsvAction` - Bulk import from CSV

See [Flow Integration](Flow-Integration) for examples.

### Can I use UoW in Lightning Web Components?

**Yes!** Call Apex controller that uses UoW:

```javascript
// LWC
import executeTransaction from '@salesforce/apex/TransactionController.executeTransaction';

async handleSave() {
    const result = await executeTransaction({ data: this.records });
    if (result.isSuccess) {
        // Handle success
    }
}
```

```apex
// Apex Controller
@AuraEnabled
public static Map<String, Object> executeTransaction(List<SObject> data) {
    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(data);
    UoWResult result = uow.commitWork();

    return new Map<String, Object>{
        'isSuccess' => result.isSuccess(),
        'correlationId' => result.correlationId
    };
}
```

---

## Known Limitations

### What are the current limitations?

1. **Savepoint Limit** - 1 savepoint per transaction (Salesforce limit: 5)
2. **Large Plan Serialization** - Platform event limit: 131KB
3. **Execution Context Detection** - Always returns RUNTEST_SYNC in tests

See [Known Limitations](Known-Limitations) for details.

### Will these limitations be addressed?

Some are **platform limitations** (savepoints, test context detection) and cannot be addressed. Others are **roadmap items** (compression).

---

## Contributing Questions

### How do I report bugs?

Create an issue on GitHub with:
- Steps to reproduce
- Expected vs actual behavior
- Framework version
- Org type (scratch org, sandbox, production)

### Can I contribute code?

**Yes!** Contributions welcome. See the project repository for:
- Code standards
- Pull request process
- Testing requirements

### Where can I get help?

- **Documentation:** [Wiki](Home)
- **Issues:** GitHub Issues
- **Discussions:** GitHub Discussions
- **Troubleshooting:** [Troubleshooting Guide](Troubleshooting)

---

## Next Steps

- [Getting Started](Getting-Started) - Quick start guide
- [Architecture](Architecture) - Framework design
- [Best Practices](Best-Practices) - Recommended patterns
- [Troubleshooting](Troubleshooting) - Common issues

---

**Have a question not answered here?** Open a discussion on GitHub!

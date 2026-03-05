Design patterns, recommendations, and anti-patterns for the UoW Transaction Orchestrator.

---

## Design Patterns

### 1. Builder Pattern for Relationships

**DO:** Use relate() for clean relationship definition

```apex
// ✅ GOOD: Clear, readable relationship definition
uow.registerInsert(acc);
uow.registerInsert(con);
uow.relate(con, Contact.AccountId, acc);
```

**DON'T:** Manual ID population

```apex
// ❌ BAD: Manual ID management
uow.registerInsert(acc);
uow.commitWork();
con.AccountId = acc.Id;  // Manual population after commit
uow.registerInsert(con);
uow.commitWork();  // Multiple commits!
```

### 2. Single Transaction Per Business Operation

**DO:** Group related operations in one transaction

```apex
// ✅ GOOD: Single transaction for order creation
UnitOfWork uow = new UnitOfWork('Default');

Account acc = new Account(Name = 'Customer');
Opportunity opp = new Opportunity(Name = 'Deal', StageName = 'Prospecting', CloseDate = Date.today());
OpportunityLineItem lineItem = new OpportunityLineItem(...);

uow.registerInsert(acc);
uow.registerInsert(opp);
uow.registerInsert(lineItem);
uow.relate(opp, Opportunity.AccountId, acc);
uow.relate(lineItem, OpportunityLineItem.OpportunityId, opp);

uow.commitWork(); // Single commit
```

**DON'T:** Multiple transactions for related operations

```apex
// ❌ BAD: Multiple commits for related records
UnitOfWork uow1 = new UnitOfWork('Default');
uow1.registerInsert(acc);
uow1.commitWork();

UnitOfWork uow2 = new UnitOfWork('Default');
opp.AccountId = acc.Id;
uow2.registerInsert(opp);
uow2.commitWork();

// Inconsistent state if second commit fails!
```

### 3. Metadata-Driven Configuration

**DO:** Use custom metadata for configuration

```apex
// ✅ GOOD: Configuration via metadata
UnitOfWork uow = new UnitOfWork('Production_Config');
// Policies, thresholds, security mode from metadata
```

**DON'T:** Hardcode configuration

```apex
// ❌ BAD: Hardcoded thresholds
if (recordCount > 100) { // Magic number!
    // require approval
}
```

### 4. Leverage Dry Run for Validation

**DO:** Preview transactions before commit

```apex
// ✅ GOOD: Dry run for validation UI
public Map<String, Object> previewImport(List<SObject> records) {
    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(records);

    UoWResult result = uow.commitWork(UoWEnums.CommitMode.DRY_RUN);

    return new Map<String, Object>{
        'recordCount' => result.getStatistics().totalRecordsProcessed,
        'riskScore' => result.getContext().getTotalRiskScore(),
        'warnings' => result.getMessagesByLevel(System.LoggingLevel.WARN),
        'preview' => result.getPreview()
    };
}
```

### 5. Async for Long-Running Operations

**DO:** Use ASYNC mode for bulk operations

```apex
// ✅ GOOD: Async for bulk import
if (records.size() > 1000) {
    UoWResult result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
    System.debug('Queued job: ' + result.correlationId);
} else {
    UoWResult result = uow.commitWork();
}
```

**DON'T:** Synchronous for large volumes

```apex
// ❌ BAD: Risk hitting governor limits
uow.registerInsert(50000_records); // Yikes!
uow.commitWork(); // Likely to fail
```

---

## Error Handling

### 1. Always Check Result Status

**DO:** Check transaction status and errors

```apex
// ✅ GOOD: Comprehensive error handling
UoWResult result = uow.commitWork();

switch on result.transactionStatus {
    when SUCCESS {
        showSuccessMessage('Transaction completed successfully');
    }
    when PARTIAL_SUCCESS {
        showWarningMessage('Some records failed: ' + result.getErrors().size());
        logErrors(result.getErrors());
    }
    when FAILED, ROLLED_BACK {
        showErrorMessage('Transaction failed: ' + result.getErrors());
        logErrors(result.getErrors());
    }
    when PENDING_APPROVAL {
        showInfoMessage('Approval required: ' + result.correlationId);
    }
    when DENIED_BY_POLICY {
        showErrorMessage('Blocked by policy');
        logPolicyDecisions(result.policyEvalSummary);
    }
}
```

**DON'T:** Ignore result status

```apex
// ❌ BAD: Assuming success
uow.commitWork();
System.debug('Success!'); // Might have failed!
```

### 2. Use Error Handling Modes Appropriately

**DO:** Choose based on business requirements

```apex
// ✅ GOOD: Fail-fast for atomic operations (default)
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(account);
uow.registerInsert(relatedContacts);
uow.commitWork(); // All succeed or all rollback

// ✅ GOOD: Partial success for bulk imports
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(importedRecords)
    .continueOnError(); // Allow partial success
UoWResult result = uow.commitWork();
// Some records may succeed, others fail
```

### 3. Leverage Policy Evaluation Summary

**DO:** Analyze policy decisions

```apex
// ✅ GOOD: Check why transaction blocked
if (result.transactionStatus == UoWEnums.TransactionStatus.DENIED_BY_POLICY) {
    UoWPolicyEvaluation.Summary summary = result.policyEvalSummary;

    for (UoWPolicyEvaluation.Evaluation eval : summary.getEvaluations()) {
        if (eval.action == UoWEnums.PolicyAction.DENY) {
            System.debug('Blocked by: ' + eval.policyName);
            System.debug('Reason: ' + eval.reason);
            System.debug('Evidence: ' + eval.evidence);
        }
    }
}
```

---

## Performance Optimization

### 1. Bulk Operations

**DO:** Register collections

```apex
// ✅ GOOD: Bulk registration
List<Account> accounts = new List<Account>();
for (Integer i = 0; i < 1000; i++) {
    accounts.add(new Account(Name = 'Account ' + i));
}
uow.registerInsert(accounts); // Single registration
```

**DON'T:** Loop registrations unnecessarily

```apex
// ❌ BAD: Individual registrations (still works, but verbose)
for (Account acc : accounts) {
    uow.registerInsert(acc);
}
```

### 2. Minimize SOQL in Plugins/Policies

**DO:** Use cached describes

```apex
// ✅ GOOD: Use UoWCacheService
Schema.DescribeSObjectResult describe = UoWCacheService.getDescribe(Account.SObjectType);
```

**DON'T:** Direct describe calls

```apex
// ❌ BAD: Direct describe (governor limit risk)
Schema.DescribeSObjectResult describe = Account.SObjectType.getDescribe();
```

### 3. Batch Size Tuning

**DO:** Configure batch sizes based on record complexity

```apex
// UoWConfiguration__mdt
DML Batch Size: 200      ← Default
DML Batch Size: 100      ← Complex objects with many fields
DML Batch Size: 500      ← Simple objects, high volume
```

### 4. Enable Tracing for Analysis

**DO:** Enable tracing in dev/test environments

```apex
// UoWConfiguration__mdt (Development_Config)
Enable Tracing: ☑

// Analyze results
UoWResult result = uow.commitWork();
System.debug('Execution time: ' + result.executionTimeMs + 'ms');
System.debug('Statistics: ' + result.getStatistics());
```

---

## Security Best Practices

### 1. Use ENFORCED Mode by Default

**DO:** Default to ENFORCED security mode

```apex
// UoWConfiguration__mdt (Default)
DML Security Mode: ENFORCED  ← Default

// Framework automatically validates CRUD/FLS
```

**DON'T:** Bypass security without justification

```apex
// ❌ BAD: Permissive mode without reason
UnitOfWork uow = new UnitOfWork('Default');
uow.getContext().getFeatureSettings().setSecurityMode(UoWEnums.SecurityMode.PERMISSIVE);
```

### 2. Per-Object Overrides for System Context

**DO:** Use object-specific overrides when needed

```apex
// UoWObjectSetting__mdt (System_Object_Settings)
SObject API Name: User
DML Security Mode: PERMISSIVE  ← Override for system context
```

### 3. Enable Data Masking for PII

**DO:** Enable masking in production

```apex
// UoWConfiguration__mdt (Production_Config)
Enable Masking: ☑

// Configure masking rules
// UoWDataMaskRule__mdt
Label: Email Address
Match Type: EXACT_FIELD
Match Pattern: *Email*
Masking Strategy: EMAIL
```

---

## Relationship Management

### 1. Child-to-Parent Semantics

**DO:** Use correct relationship direction

```apex
// ✅ GOOD: Child relates to parent
uow.registerInsert(contact);
uow.relate(contact, Contact.AccountId, account);
```

**DON'T:** Reverse relationship direction

```apex
// ❌ BAD: Parent as first parameter (backwards!)
uow.relate(account, Contact.AccountId, contact); // Nonsensical!
```

### 2. Multi-Level Hierarchies

**DO:** Define relationships clearly

```apex
// ✅ GOOD: Clear hierarchy
uow.registerInsert(grandparent);
uow.registerInsert(parent);
uow.registerInsert(child);
uow.relate(parent, Account.ParentId, grandparent);
uow.relate(child, Contact.AccountId, parent);
```

### 3. Multiple Relationships on Same Object

**DO:** Call `uow.relate()` multiple times

```apex
// ✅ GOOD: Multiple relationships
uow.registerInsert(contact);
uow.relate(contact, Contact.AccountId, account);
uow.relate(contact, Contact.ReportsToId, manager);
```

---

## Testing Strategies

### 1. Test Business Behavior, Not Implementation

**DO:** Test outcomes and business rules

```apex
// ✅ GOOD: Test business behavior
@isTest
static void test_orderCreation_createsAccountOpportunityAndLineItems() {
    // Arrange
    OrderData data = TestDataFactory.createOrderData();

    // Act
    Test.startTest();
    OrderService.createOrder(data);
    Test.stopTest();

    // Assert - Verify business outcomes
    Account acc = [SELECT Id, Name FROM Account WHERE Name = :data.accountName];
    Assert.isNotNull(acc.Id, 'Account should be created');

    Opportunity opp = [SELECT Id, AccountId FROM Opportunity WHERE AccountId = :acc.Id];
    Assert.areEqual(acc.Id, opp.AccountId, 'Opportunity linked to Account');

    List<OpportunityLineItem> lineItems = [SELECT Id FROM OpportunityLineItem WHERE OpportunityId = :opp.Id];
    Assert.areEqual(data.lineItems.size(), lineItems.size(), 'Line items created');
}
```

**DON'T:** Test internal implementation details

```apex
// ❌ BAD: Testing framework internals
@isTest
static void test_uow_createsDmlWorkItem() {
    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(new Account(Name = 'Test'));

    Assert.areEqual(1, uow.getPlan().getPlannedDmlWork().size()); // Internal detail!
}
```

### 2. Use Scenario-Based Tests

**DO:** Test real-world user journeys

```apex
// ✅ GOOD: Scenario-based test
@isTest
static void test_bulkImport_withValidationErrors_continuesProcessing() {
    // Scenario: Bulk import with mix of valid and invalid records
    List<Contact> contacts = new List<Contact>{
        new Contact(FirstName = 'Valid', LastName = 'Contact', Email = 'valid@example.com'),
        new Contact(FirstName = 'Invalid'), // Missing LastName
        new Contact(FirstName = 'Another', LastName = 'Valid', Email = 'valid2@example.com')
    };

    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(contacts)
        .continueOnError(); // Partial success mode

    Test.startTest();
    UoWResult result = uow.commitWork();
    Test.stopTest();

    // Assert
    Assert.areEqual(UoWEnums.TransactionStatus.PARTIAL_SUCCESS, result.transactionStatus);
    Assert.areEqual(2, result.getStatistics().successfulRecords);
    Assert.areEqual(1, result.getStatistics().failedRecords);
}
```

### 3. Never Assert on Message/Error Collection Size

**DO:** Check for specific message in collection

```apex
// ✅ GOOD: Check for specific message
Boolean hasWarning = false;
for (UoWMessage msg : result.getMessages()) {
    if (msg.severity == System.LoggingLevel.WARN && msg.message.contains('Configuration not found')) {
        hasWarning = true;
        break;
    }
}
Assert.isTrue(hasWarning, 'Should have configuration warning');
```

**DON'T:** Assert exact collection size

```apex
// ❌ BAD: Framework may add internal messages
Assert.areEqual(1, result.getMessages().size()); // Fragile!
```

### 4. Use Chaos Engine for Controlled Failure Testing

**DO:** Use `UoWChaosEngine` for deterministic exception injection

```apex
// ✅ GOOD: Controlled failure testing
@isTest
static void test_dmlFailure_handledGracefully() {
    // Arrange
    UoWChaosEngine.reset();
    UoWChaosEngine.enable();
    UoWChaosEngine.addFailure(
        UoWChaosEngine.Point.DML_INSERT,
        new UoWChaosEngine.ChaosDmlException('Simulated validation error')
    );

    UnitOfWork uow = new UnitOfWork('Default');
    Account acc = new Account(Name = 'Test Account');
    uow.registerInsert(acc);

    // Act
    Test.startTest();
    UoWResult result = uow.commitWork();
    Test.stopTest();

    // Assert - Framework handles chaos gracefully
    Assert.isTrue(result.hasErrors(), 'Should capture chaos exception');
    Assert.areEqual(UoWEnums.TransactionStatus.FAILED, result.transactionStatus);
}
```

**DO:** Test sequential failure scenarios (complete batch failures)

```apex
// ✅ GOOD: Multi-step failure sequence - Exception-based (complete batch failure)
@isTest
static void test_batchFailure_continuesProcessing() {
    UoWChaosEngine.reset();
    UoWChaosEngine.enable();

    // First insert succeeds, second fails (exception), third succeeds
    UoWChaosEngine.addFailure(
        UoWChaosEngine.Point.DML_INSERT,
        new UoWChaosEngine.ChaosDmlException('Second batch fails')
    );

    UnitOfWork uow = new UnitOfWork('Default');

    // Register 3 batches of records with partial success enabled
    uow.registerInsert(TestDataFactory.createAccounts(100))
        .continueOnError(); // Batch 1 - succeeds
    uow.registerInsert(TestDataFactory.createAccounts(100))
        .continueOnError(); // Batch 2 - fails (chaos)
    uow.registerInsert(TestDataFactory.createAccounts(100))
        .continueOnError(); // Batch 3 - succeeds

    UoWResult result = uow.commitWork();

    Assert.areEqual(UoWEnums.TransactionStatus.PARTIAL_SUCCESS, result.transactionStatus);
    Assert.areEqual(200, result.getStatistics().successfulRecords);
    Assert.areEqual(100, result.getStatistics().failedRecords);
}
```

**DO:** Test partial success scenarios (mixed success/failure within batch)

```apex
// ✅ GOOD: Partial failure - Result-based (some records succeed, some fail)
@isTest
static void test_partialSuccess_withAllOrNoneFalse() {
    UoWChaosEngine.reset();
    UoWChaosEngine.enable();

    // Configure partial failure - records at indexes 2, 5, 7 fail
    UoWChaosEngine.configurePartialFailure(
        UoWChaosEngine.Point.DML_INSERT,
        new UoWChaosEngine.PartialFailureConfig(
            new List<Integer>{2, 5, 7},  // Indexes that fail
            'Required field missing',
            'REQUIRED_FIELD_MISSING'
        )
    );

    MockDmlStrategy mockStrategy = new MockDmlStrategy();
    UnitOfWork uow = new UnitOfWork('Default')
        .withDmlStrategy(Account.SObjectType, mockStrategy);

    // Register 10 accounts with partial success enabled
    List<Account> accounts = TestDataFactory.createAccounts(10);
    uow.registerInsert(accounts)
        .continueOnError();  // ← Critical for partial success

    UoWResult result = uow.commitWork();

    // Assert - 7 succeed, 3 fail
    Assert.areEqual(UoWEnums.TransactionStatus.PARTIAL_SUCCESS, result.transactionStatus);
    Assert.areEqual(7, result.getStatistics().successfulRecords);
    Assert.areEqual(3, result.getStatistics().failedRecords);
    Assert.areEqual(3, result.getErrors().size());
}
```

**DO:** Test different failure points

```apex
// ✅ GOOD: Test multiple injection points - Complete email failure
@isTest
static void test_emailFailure_doesNotAffectDml() {
    UoWChaosEngine.reset();
    UoWChaosEngine.enable();
    UoWChaosEngine.alwaysFail(
        UoWChaosEngine.Point.EMAIL_SEND,
        new UoWChaosEngine.ChaosChannelException('Email service unavailable')
    );

    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(new Account(Name = 'Test'));
    uow.registerEmail(TestDataFactory.createEmail());

    UoWResult result = uow.commitWork();

    // DML succeeds, email fails
    Assert.areEqual(1, result.statistics.dmlStats.inserts.records.successes);
    Assert.isTrue(result.hasErrors(), 'Email failure captured');
}
```

**DO:** Test partial email success

```apex
// ✅ GOOD: Partial email success - Some emails send, some fail
@isTest
static void test_partialEmailSuccess() {
    UoWChaosEngine.reset();
    UoWChaosEngine.enable();

    // Configure partial failure - emails at indexes 1, 3 fail
    UoWChaosEngine.configurePartialFailure(
        UoWChaosEngine.Point.EMAIL_SEND,
        new UoWChaosEngine.PartialFailureConfig(
            new List<Integer>{1, 3},  // Indexes that fail
            'Invalid recipient address',
            null  // statusCode not used for emails
        )
    );

    MockEmailChannel mockChannel = new MockEmailChannel();
    UnitOfWork uow = new UnitOfWork('Default')
        .withEmailChannel(mockChannel);

    // Register 5 emails
    List<Messaging.SingleEmailMessage> emails = TestDataFactory.createEmails(5);
    uow.registerEmail(emails);

    UoWResult result = uow.commitWork();

    // Assert - 3 succeed, 2 fail
    Assert.areEqual(3, result.getStatistics().emailsSent);
    Assert.areEqual(2, result.getErrors().size());
}
```

**Available Injection Points**:
- `DML_INSERT`, `DML_UPDATE`, `DML_UPSERT`, `DML_DELETE`, `DML_UNDELETE`
- `PLATFORM_EVENT_PUBLISH`
- `CUSTOM_NOTIFICATION_SEND`
- `EMAIL_SEND`
- `CALLOUT`
- `FLOW_INVOKE`

**Chaos Exception Types**:
- `ChaosDmlException` - DML operation failures
- `ChaosChannelException` - Channel failures (events, emails, notifications)
- `ChaosCalloutException` - HTTP callout failures
- `ChaosFlowException` - Flow execution failures
- `ChaosGenericException` - Generic failures

**DO:** Test mixed partial failures across multiple work types

```apex
// ✅ GOOD: Test DML and Email partial failures in same transaction
@isTest
static void test_mixedPartialFailures_dmlAndEmail() {
    UoWChaosEngine.reset();
    UoWChaosEngine.enable();

    // Configure DML partial failure
    UoWChaosEngine.configurePartialFailure(
        UoWChaosEngine.Point.DML_INSERT,
        new UoWChaosEngine.PartialFailureConfig(
            new List<Integer>{1},  // Second DML fails
            'DML validation failed',
            'FIELD_CUSTOM_VALIDATION_EXCEPTION'
        )
    );

    // Configure email partial failure
    UoWChaosEngine.configurePartialFailure(
        UoWChaosEngine.Point.EMAIL_SEND,
        new UoWChaosEngine.PartialFailureConfig(
            new List<Integer>{0},  // First email fails
            'Email address invalid',
            null
        )
    );

    MockDmlStrategy mockDmlStrategy = new MockDmlStrategy();
    MockEmailChannel mockEmailChannel = new MockEmailChannel();

    UnitOfWork uow = new UnitOfWork('Default')
        .withDmlStrategy(Account.SObjectType, mockDmlStrategy)
        .withEmailChannel(mockEmailChannel);

    List<Account> accounts = TestDataFactory.createAccounts(3);
    List<Messaging.SingleEmailMessage> emails = TestDataFactory.createEmails(2);

    for (Account acc : accounts) {
        uow.registerInsert(acc);
    }
    for (Messaging.SingleEmailMessage email : emails) {
        uow.registerEmail(email);
    }

    UoWResult result = uow.commitWork();

    // Assert - Mixed partial success
    Assert.areEqual(UoWEnums.TransactionStatus.PARTIAL_SUCCESS, result.transactionStatus);
    Assert.areEqual(2, result.statistics.dmlStats.inserts.records.successes, '2 DML succeed');
    Assert.areEqual(1, result.statistics.emailStats.emails.sent, '1 email succeeds');
    Assert.isTrue(result.hasErrors(), 'Should have both DML and email errors');
}
```

**DO:** Test sequential failure patterns

```apex
// ✅ GOOD: Test sequential failures across multiple commits
@isTest
static void test_sequentialFailures_firstFailsSecondSucceeds() {
    UoWChaosEngine.reset();
    UoWChaosEngine.enable();

    // First insert will fail
    UoWChaosEngine.addFailure(
        UoWChaosEngine.Point.DML_INSERT,
        new UoWChaosEngine.ChaosDmlException('First insert failed')
    );

    // Second insert will succeed (no more failures)

    MockDmlStrategy mockStrategy = new MockDmlStrategy();

    // First transaction
    UnitOfWork uow1 = new UnitOfWork('Default')
        .withDmlStrategy(Account.SObjectType, mockStrategy);
    uow1.registerInsert(new Account(Name = 'Account 1'));
    UoWResult result1 = uow1.commitWork();

    // Second transaction
    UnitOfWork uow2 = new UnitOfWork('Default')
        .withDmlStrategy(Account.SObjectType, mockStrategy);
    uow2.registerInsert(new Account(Name = 'Account 2'));
    UoWResult result2 = uow2.commitWork();

    // Assert - First failed, second succeeded
    Assert.areEqual(UoWEnums.TransactionStatus.FAILED, result1.transactionStatus);
    Assert.areEqual(UoWEnums.TransactionStatus.SUCCESS, result2.transactionStatus);
}
```

**DON'T:** Use try-catch to simulate failures in production code

```apex
// ❌ BAD: Polluting code with test-only behavior
if (Test.isRunningTest() && testFailureFlag) {
    throw new DmlException('Test failure');
}
```

**Chaos Engine Failure Modes**:

1. **Exception-Based** (`hit()`, `alwaysFail()`, `addFailure()`):
   - Complete operation failure (throws exception)
   - Tests error handling and rollback
   - Works with `allOrNone=true` (default)
   - Use for: Complete batch failures, exception propagation
   - **Applies to**: All injection points

2. **Result-Based** (`configurePartialFailure()`):
   - Partial success (some records succeed, some fail)
   - Tests `allOrNone=false` behavior
   - Tests record-level error handling
   - Use for: Mixed success/failure scenarios, validation errors on specific records
   - **Applies to**:
     - DML operations (INSERT, UPDATE, UPSERT, DELETE, UNDELETE)
     - Platform Events (uses `Database.SaveResult`)
     - Email sends (uses `Messaging.SendEmailResult`)

**Rationale**: Chaos Engine provides:
- ✅ Deterministic failure sequences (test 1st succeeds, 2nd fails, 3rd succeeds)
- ✅ Both complete failures (exceptions) and partial failures (mixed results)
- ✅ Clean separation of test concerns from production code
- ✅ Reusable failure scenarios across test classes
- ✅ Type-safe exception classification
- ✅ Single unified system for all failure testing

---

## Common Anti-Patterns

### ❌ Anti-Pattern 1: Nested UnitOfWork

```apex
// ❌ BAD: Nested transactions
public void createOrder(OrderData data) {
    UnitOfWork uow1 = new UnitOfWork('Default');
    uow1.registerInsert(data.account);
    uow1.commitWork();

    UnitOfWork uow2 = new UnitOfWork('Default'); // Nested!
    data.opportunity.AccountId = data.account.Id;
    uow2.registerInsert(data.opportunity);
    uow2.commitWork();
}

// ✅ GOOD: Single transaction
public void createOrder(OrderData data) {
    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(data.account);
    uow.registerInsert(data.opportunity);
    uow.relate(data.opportunity, Opportunity.AccountId, data.account);
    uow.commitWork();
}
```

### ❌ Anti-Pattern 2: Ignoring Result Status

```apex
// ❌ BAD: Fire and forget
public void importRecords(List<Contact> contacts) {
    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(contacts);
    uow.commitWork();
    // No error checking!
}

// ✅ GOOD: Check result
public ImportResult importRecords(List<Contact> contacts) {
    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(contacts)
        .continueOnError(); // Allow partial success
    UoWResult result = uow.commitWork();

    return new ImportResult(
        result.isSuccess(),
        result.getStatistics().successfulRecords,
        result.getStatistics().failedRecords,
        result.getErrors()
    );
}
```

### ❌ Anti-Pattern 3: Manual ID Management

```apex
// ❌ BAD: Manual relationship management
Account acc = new Account(Name = 'Test');
insert acc;

Contact con = new Contact(LastName = 'Doe');
con.AccountId = acc.Id;
insert con;

// ✅ GOOD: Framework manages relationships
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(acc);
uow.registerInsert(con);
uow.relate(con, Contact.AccountId, acc);
uow.commitWork();
```

### ❌ Anti-Pattern 4: Bypassing Security Everywhere

```apex
// ❌ BAD: Global PERMISSIVE mode
// UoWConfiguration__mdt
DML Security Mode: PERMISSIVE  ← Dangerous!

// ✅ GOOD: ENFORCED with object-specific overrides
// UoWConfiguration__mdt
DML Security Mode: ENFORCED  ← Default

// UoWObjectSetting__mdt (only where needed)
SObject API Name: User
DML Security Mode: PERMISSIVE  ← Justified override
```

---

## Architecture Recommendations

### 1. Service Layer Pattern

**DO:** Encapsulate UoW in service classes

```apex
// ✅ GOOD: Service encapsulation
public class OrderService {
    public static OrderResult createOrder(OrderData data) {
        UnitOfWork uow = new UnitOfWork('Default');

        // Build transaction
        uow.registerInsert(data.account);
        uow.registerInsert(data.opportunity);
        uow.relate(data.opportunity, Opportunity.AccountId, data.account);

        for (OpportunityLineItem lineItem : data.lineItems) {
            uow.registerInsert(lineItem);
            uow.relate(lineItem, OpportunityLineItem.OpportunityId, data.opportunity);
        }

        // Commit
        UoWResult result = uow.commitWork();

        return new OrderResult(result);
    }
}
```

### 2. Domain Model Separation

**DO:** Keep domain logic separate from UoW

```apex
// ✅ GOOD: Domain model
public class Order {
    public Account account { get; set; }
    public Opportunity opportunity { get; set; }
    public List<OpportunityLineItem> lineItems { get; set; }

    public void validate() {
        // Domain validation logic
    }
}

// Service uses domain model + UoW
public class OrderService {
    public static OrderResult create(Order order) {
        order.validate();

        UnitOfWork uow = new UnitOfWork('Default');
        // ... register operations ...
        UoWResult result = uow.commitWork();

        return new OrderResult(result);
    }
}
```

---

## Next Steps

- [API Reference](API-Reference) - Complete API documentation
- [Configuration Guide](Configuration-Guide) - Metadata setup
- [Troubleshooting](Troubleshooting) - Common issues
- [Extending Framework](Extending-Framework) - Custom implementations

---

**Questions?** See [FAQ](FAQ) for frequently asked questions.

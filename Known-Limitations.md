Current limitations of the UoW Transaction Orchestrator framework.

---

## Platform Limitations

These are **Salesforce platform limitations** that cannot be addressed by the framework.

### 1. Savepoint Limit

**Limitation:** Framework uses 1 savepoint per transaction.

**Platform Limit:** 5 savepoints per transaction

**Impact:**
- Nested UnitOfWork instances hit savepoint limit quickly
- Trigger recursion with UoW can exhaust savepoints

**Workaround:**
```apex
// ❌ BAD: Nested UnitOfWork
public void processOrder(Order order) {
    UnitOfWork uow1 = new UnitOfWork('Default'); // Savepoint 1
    uow1.registerInsert(order.account);
    uow1.commitWork();

    UnitOfWork uow2 = new UnitOfWork('Default'); // Savepoint 2
    uow2.registerInsert(order.opportunity);
    uow2.commitWork();
}

// ✅ GOOD: Single UnitOfWork
public void processOrder(Order order) {
    UnitOfWork uow = new UnitOfWork('Default'); // Savepoint 1
    uow.registerInsert(order.account);
    uow.registerInsert(order.opportunity);
    uow.relate(order.opportunity, Opportunity.AccountId, order.account);
    uow.commitWork();
}
```

**Disable Savepoints** (not recommended):
```
// UoWConfiguration__mdt
Enable Transaction Savepoints: ☐
```

---

### 2. Execution Context Detection in Tests

**Limitation:** `System.Request` is not available during test execution.

**Impact:**
- Execution context always returns `RUNTEST_SYNC` in tests
- Cannot verify context detection (QUEUEABLE, BATCH, FUTURE) in unit tests

**Workaround:** Verify context detection manually in scratch org or sandbox.

**Test Behavior:**
```apex
@isTest
static void test_asyncExecution() {
    UnitOfWork uow = new UnitOfWork('Default');
    uow.registerInsert(new Account(Name = 'Test'));

    Test.startTest();
    UoWResult result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
    Test.stopTest();

    // Execution context: RUNTEST_SYNC (not QUEUEABLE)
    // This is a platform limitation
}
```

---

### 3. Mixed DML Restriction

**Limitation:** Cannot perform setup and non-setup object DML in same transaction (synchronous context).

**Platform Limit:** Salesforce restriction on mixed DML

**Impact:**
- Cannot insert User + Account in same synchronous transaction
- Can be detected via a custom mixed DML policy

**Workaround 1: Use ASYNC mode**
```apex
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(new User(...));     // Setup object
uow.registerInsert(new Account(...));  // Non-setup object

// ASYNC mode allows mixed DML
UoWResult result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
```

**Workaround 2: Separate transactions**
```apex
// Transaction 1: Setup objects
UnitOfWork uow1 = new UnitOfWork('Default');
uow1.registerInsert(new User(...));
uow1.commitWork();

// Transaction 2: Non-setup objects
UnitOfWork uow2 = new UnitOfWork('Default');
uow2.registerInsert(new Account(...));
uow2.commitWork();
```

---

## Framework Limitations

These are **current framework limitations** that may be addressed in future releases.

### 4. Large Plan Serialization

**Limitation:** Platform event LongTextArea field limit: 131KB (131,072 characters).

**Impact:**
- Large execution plans cannot be serialized for audit events
- Complex transactions with many work items may hit limit

**Workaround 1: Reduce sample sizes**
```apex
// In audit plugin configuration
{
  "sampleSize": 10,  // Reduce from default 100
  "captureStackTraces": false
}
```

**Workaround 2: Use async mode**
```apex
// Async mode serializes plan once (for Queueable)
// Audit event serialization happens after execution (smaller payload)
UoWResult result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
```

**Future Enhancement:** Compression (if Salesforce adds native compression APIs).

---

### 5. Circular Dependency Detection

**Limitation:** Framework detects circular dependencies but cannot auto-resolve them.

**Impact:**
- Circular relationships (Contact1 → Contact2 → Contact1) fail

**Current Behavior:**
```apex
Contact con1 = new Contact(FirstName = 'Contact', LastName = '1');
Contact con2 = new Contact(FirstName = 'Contact', LastName = '2');

uow.registerInsert(con1);
uow.registerInsert(con2);

uow.relate(con1, Contact.ReportsToId, con2);
uow.relate(con2, Contact.ReportsToId, con1); // Circular!

UoWResult result = uow.commitWork();
// Error: "Circular dependency detected: Contact → Contact"
```

**Workaround:** Break the cycle using two transactions:
```apex
// Transaction 1: Create parent
UnitOfWork uow1 = new UnitOfWork('Default');
uow1.registerInsert(con1);
uow1.commitWork();

// Transaction 2: Create child with relationship
UnitOfWork uow2 = new UnitOfWork('Default');
con2.ReportsToId = con1.Id;
uow2.registerInsert(con2);
uow2.commitWork();
```

---

### 6. Relationship Depth Performance

**Limitation:** Deep hierarchies (6+ levels) may impact performance.

**Impact:**
- Topological sorting overhead for deep hierarchies
- More DML batches for multi-level dependencies

**Recommendation:**
- **1-3 levels:** Optimal
- **4-5 levels:** Good
- **6+ levels:** Use async mode for large volumes

**Workaround:**
```apex
if (hierarchyDepth > 5 || totalRecords > 5000) {
    result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
}
```

---

### 7. No Native Compression

**Limitation:** Salesforce does not provide native compression APIs.

**Impact:**
- Large serialized payloads cannot be compressed
- Base64 encoding increases size by ~33%

**Current Behavior:** No compression applied to serialized plans.

**Future Enhancement:** Implement compression if Salesforce adds `Crypto.compress()` API.

---

### 8. Policy Evaluation Order

**Limitation:** Policies evaluate sequentially (not in parallel).

**Impact:**
- Policy evaluation adds latency (typically < 50ms total)
- More policies = longer evaluation time

**Recommendation:**
- Limit to 5-7 policies per configuration
- Order policies by criticality (CRUD/FLS first)

---

### 9. Empty Plan Tracing Behavior

**Limitation:** Policy-enforced tracing (`REQUIRE_TRACING`) does not apply to empty plans.

**Rationale:** Empty plans skip policy evaluation entirely (no work to evaluate), so policy actions never execute.

**Impact:**
- Empty plans use **configuration fallback** for tracing decision
- If `EnableTracing__c = true` → trace is committed (including TRANSACT span)
- If `EnableTracing__c = false` → trace is discarded (no trace data)

**Example:**
```apex
// Custom policy configured to REQUIRE_TRACING for PII
UnitOfWork uow = new UnitOfWork('Default');
// No work items registered (empty plan)

UoWResult result = uow.commitWork();

// Policy never evaluated (no work to check)
// Tracing decision falls back to config:
//   EnableTracing__c = true  → getTraceSummary() returns data
//   EnableTracing__c = false → getTraceSummary() returns null
```

**Workaround:** Ensure at least one work item is registered before commit if policy enforcement is required:
```apex
UnitOfWork uow = new UnitOfWork('Default');

if (uow.hasWork()) {
    uow.commitWork();  // Policy evaluation happens
} else {
    // Empty plan - skip commit or register placeholder work
    System.debug('No work to commit');
}
```

**Design Decision:** This is intentional behavior, not a bug. Empty plans have no security/compliance implications since no data operations occur.

---

## Feature Limitations

### 10. Batch Size Constraints

**Limitation:** DML batch size limited by Salesforce DML limits.

**Platform Limits:**
- Maximum 10,000 records per DML statement
- Maximum 150 DML statements per transaction

**Impact:**
- Large batches (> 10,000) must be split
- Batch size tuning required for optimal performance

**Configuration:**
```
// UoWConfiguration__mdt
DML Batch Size: 200         // Default
Max DML Batch Size: 10000   // Maximum
```

---

### 11. No Built-in Retry Logic

**Limitation:** Framework does not automatically retry failed operations.

**Impact:**
- Transient errors (lock exceptions, deadlocks) fail transaction
- Manual retry or custom DML strategy required

**Workaround:** Use `UoWRetryDmlStrategy`:
```
// UoWObjectSetting__mdt
SObject API Name: Account
DML Strategy Class Name: UoWRetryDmlStrategy
```

**Future Enhancement:** Built-in retry configuration.

---

### 12. Single Approval Channel per Transaction

**Limitation:** Only one approval channel used per transaction.

**Impact:**
- Cannot send approval requests to multiple channels simultaneously
- Must choose Salesforce OR Slack OR custom

**Current Behavior:**
```
// UoWConfiguration__mdt
Approval Channel Class Name: UoWSalesforceApprovalChannel
// Only Salesforce approval used
```

**Future Enhancement:** Multi-channel approval support.

---

## Roadmap

### Planned Enhancements

These limitations are on the roadmap for future releases:

1. **Compression** - Implement if Salesforce adds API
2. **Multi-Channel Approval** - Simultaneous approval channels
3. **Built-in Retry** - Configuration-driven retry logic
4. **Parallel Policy Evaluation** - Concurrent policy execution
5. **Approval Reminders** - Configurable reminder notifications
6. **Transaction Security Policy Integration** - Bridge with Salesforce Shield Transaction Security Policies, allowing UoW to respect and enforce org-level TSPs alongside framework policies
7. **External Observability Integration** - Export audit data to external monitoring platforms (Splunk, Datadog, etc.) via configurable event sinks
8. **Enhanced Batch Execution** - Native `Database.Batchable` integration for large-volume operations, automatically chunking work across batch iterations
9. **Flow Orchestration Participation** - Enable UoW transactions as steps within Salesforce Flow Orchestration stages for long-running, multi-step processes

### Not Planned

These limitations are **platform restrictions** and will not be addressed:

1. **Savepoint Limit** - Salesforce platform limit (5 max)
2. **Mixed DML Restriction** - Salesforce platform restriction
3. **Test Context Detection** - Salesforce platform limitation

---

## Workaround Summary

| Limitation | Workaround |
|------------|------------|
| **Savepoint Limit** | Use single UnitOfWork instance |
| **Test Context Detection** | Manual verification in scratch org |
| **Mixed DML** | Use ASYNC mode or separate transactions |
| **Large Plan Serialization** | Reduce sample sizes, use async mode |
| **Circular Dependencies** | Break cycle with two transactions |
| **Deep Hierarchies** | Use async mode for 6+ levels |
| **No Compression** | Reduce payload size |
| **Profiling Overhead** | Disable profiling in production |
| **Policy Evaluation** | Limit to 5-7 policies |
| **Empty Plan Tracing** | Enable tracing via config or register work items |
| **Batch Size** | Tune based on record complexity |
| **No Retry** | Use RetryDmlStrategy |
| **Single Approval Channel** | Choose primary channel |

---

## Reporting Limitations

Found a limitation not listed here? Open an issue on GitHub with:
- Clear description of the limitation
- Expected behavior
- Actual behavior
- Impact on your use case

---

## Next Steps

- [Architecture](Architecture) - Framework design
- [Best Practices](Best-Practices) - Recommended patterns
- [Troubleshooting](Troubleshooting) - Common issues
- [FAQ](FAQ) - Frequently asked questions

---

**Questions?** See [FAQ](FAQ) for limitation FAQs.

This guide will help you get started with the UoW Transaction Orchestrator framework in under 10 minutes.

---

## Prerequisites

- Salesforce org (Scratch org, Sandbox, or Developer Edition)
- Salesforce CLI installed
- Basic understanding of Apex and DML operations
- Familiarity with Salesforce security (CRUD/FLS)

---

## Installation

### Option 1: Install via Package URL (Recommended)

Install the packages in order:

1. **uow-core** (foundation):
   ```bash
   sf package install --package 04tJ5000000HHajIAG --wait 10
   ```

2. **uow-audit** (observability):
   ```bash
   sf package install --package 04tJ5000000HHaoIAG --wait 10
   ```

3. **Assign Permission Sets**:
   ```bash
   sf org assign permset --name UoW_Core_User
   sf org assign permset --name UoW_Audit_User
   ```

See [Installation](Installation) for detailed deployment instructions.

### Option 2: Deploy from Source

```bash
git clone https://github.com/vipultaylor/uow-transaction-orchestrator.git
cd uow-transaction-orchestrator
sf project deploy start --source-dir packages/uow-core
sf project deploy start --source-dir packages/uow-audit
```

---

## Your First Transaction

### Step 1: Simple Insert

```apex
// Create a Unit of Work
UnitOfWork uow = new UnitOfWork('Default');

// Create an Account
Account acc = new Account(Name = 'Acme Corporation');

// Register for insertion
uow.registerInsert(acc);

// Commit the transaction
UoWResult result = uow.commitWork();

// Check the result
if (result.isSuccess()) {
    System.debug('Account created: ' + acc.Id);
    System.debug('Transaction ID: ' + result.correlationId);
} else {
    System.debug('Transaction failed: ' + result.getErrors());
}
```

### Step 2: Parent-Child Relationships

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Create parent and child records
Account acc = new Account(Name = 'Acme Corporation');
Contact con = new Contact(
    FirstName = 'Jane',
    LastName = 'Doe',
    Email = 'jane.doe@acme.com'
);

// Register parent and child, then define relationship
uow.registerInsert(acc);
uow.registerInsert(con);
uow.relate(con, Contact.AccountId, acc);

// Commit - framework resolves Account.Id automatically
UoWResult result = uow.commitWork();

if (result.isSuccess()) {
    System.debug('Account: ' + acc.Id);
    System.debug('Contact: ' + con.Id);
    System.debug('Contact.AccountId: ' + con.AccountId); // Populated!
}
```

**Key Concept**: Use `uow.relate(child, childField, parent)` to define relationships. The framework automatically populates the lookup field after parent insertion.

### Step 3: Multiple Children

```apex
UnitOfWork uow = new UnitOfWork('Default');

Account acc = new Account(Name = 'Acme Corporation');
uow.registerInsert(acc);

// Create multiple contacts for the same account
List<Contact> contacts = new List<Contact>{
    new Contact(FirstName = 'Jane', LastName = 'Doe'),
    new Contact(FirstName = 'John', LastName = 'Smith'),
    new Contact(FirstName = 'Alice', LastName = 'Johnson')
};

uow.registerInsert(contacts);
uow.relate(contacts, Contact.AccountId, acc);

UoWResult result = uow.commitWork();
System.debug('Created ' + result.getStatistics().totalRecordsProcessed + ' records');
```

### Step 4: Update and Delete

```apex
// Query existing records
Account acc = [SELECT Id, Name FROM Account WHERE Name = 'Acme Corporation' LIMIT 1];
Contact con = [SELECT Id, LastName FROM Contact WHERE AccountId = :acc.Id LIMIT 1];

UnitOfWork uow = new UnitOfWork('Default');

// Update account
acc.Name = 'Acme Corp (Updated)';
uow.registerUpdate(acc);

// Delete contact
uow.registerDelete(con);

UoWResult result = uow.commitWork();

if (result.isSuccess()) {
    System.debug('Updated Account: ' + acc.Id);
    System.debug('Deleted Contact: ' + con.Id);
}
```

### Step 5: Error Handling

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Create contact without required LastName
Contact invalidCon = new Contact(FirstName = 'Jane'); // Missing LastName!

uow.registerInsert(invalidCon);

UoWResult result = uow.commitWork();

if (!result.isSuccess()) {
    System.debug('Transaction Status: ' + result.transactionStatus);

    // Get error details
    for (UoWExceptionService.ErrorInfo error : result.getErrors()) {
        System.debug('Error: ' + error.errorMessage);
        System.debug('Error Type: ' + error.errorType);
    }

    // Get user-friendly messages
    for (UoWMessage msg : result.getMessagesByLevel(System.LoggingLevel.ERROR)) {
        System.debug('Message: ' + msg.message);
    }
}
```

---

## Key Concepts

### Transaction Status

After commit, check the transaction status:

| Status | Meaning |
|--------|---------|
| `SUCCESS` | All operations succeeded |
| `PARTIAL_SUCCESS` | Some records failed (allOrNone=false mode) |
| `FAILED` | Exception thrown, no savepoint available |
| `ROLLED_BACK` | Exception thrown, transaction rolled back |
| `PENDING_APPROVAL` | Waiting for approval |
| `DENIED_BY_POLICY` | Policy blocked execution |

```apex
UoWResult result = uow.commitWork();

switch on result.transactionStatus {
    when SUCCESS {
        System.debug('All operations succeeded');
    }
    when PARTIAL_SUCCESS {
        System.debug('Some records failed');
    }
    when FAILED, ROLLED_BACK {
        System.debug('Transaction failed');
    }
    when PENDING_APPROVAL {
        System.debug('Awaiting approval');
    }
    when DENIED_BY_POLICY {
        System.debug('Blocked by policy');
    }
}
```

### Commit Modes

```apex
// SYNC (default) - Execute immediately
UoWResult result = uow.commitWork();

// ASYNC - Execute in background (Queueable)
UoWResult result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
System.debug('Job queued: ' + result.correlationId);
```

**Note:** Approval workflows are triggered automatically by policies (using `PolicyAction.REQUIRE_APPROVAL`) or risk assessment thresholds, not by commit mode.

```apex
// Example: Policy-driven approval
UoWResult result = uow.commitWork();
if (result.transactionStatus == UoWEnums.TransactionStatus.PENDING_APPROVAL) {
    System.debug('Approval requested by policy: ' + result.correlationId);
}
```

### Fail-Fast vs Partial Success

```apex
// Fail-fast (default) - rollback on any failure
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(accounts); // Default: failFast()
// If any record fails, entire transaction rolls back

// Partial success - continue on individual failures
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(accounts)
    .continueOnError(); // Allow partial success
// Individual record failures don't rollback successful records
```

---

## Next Steps

Now that you understand the basics, explore:

1. **[Architecture Overview](Architecture)** - Understand framework design
2. **[DML Operations](DML-Operations)** - Advanced DML patterns
3. **[Relationships](Relationships)** - Multi-level hierarchies
4. **[Policy System](Policy-System)** - Governance and risk assessment
5. **[Configuration Guide](Configuration-Guide)** - Customize behavior

---

## Common Patterns

### Pattern 1: Bulk Operations

```apex
UnitOfWork uow = new UnitOfWork('Default');

List<Account> accounts = new List<Account>();
for (Integer i = 0; i < 200; i++) {
    accounts.add(new Account(Name = 'Account ' + i));
}

uow.registerInsert(accounts);
UoWResult result = uow.commitWork();

System.debug('Created ' + result.getStatistics().totalRecordsProcessed + ' accounts');
```

### Pattern 2: Multi-Level Hierarchy

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Level 1: Grandparent
Account grandparent = new Account(Name = 'Acme Corp');
uow.registerInsert(grandparent);

// Level 2: Parent
Account parent = new Account(Name = 'Acme Division');
uow.registerInsert(parent);
uow.relate(parent, Account.ParentId, grandparent);

// Level 3: Child
Contact con = new Contact(FirstName = 'Jane', LastName = 'Doe');
uow.registerInsert(con);
uow.relate(con, Contact.AccountId, parent);

UoWResult result = uow.commitWork();
// Framework executes in correct order: grandparent -> parent -> contact
```

### Pattern 3: Mixed Operations

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Insert new records
Account newAcc = new Account(Name = 'New Account');
uow.registerInsert(newAcc);

// Update existing records
Account existingAcc = [SELECT Id, Name FROM Account WHERE Name = 'Old Account' LIMIT 1];
existingAcc.Name = 'Updated Account';
uow.registerUpdate(existingAcc);

// Delete records
Contact oldCon = [SELECT Id FROM Contact WHERE LastName = 'Obsolete' LIMIT 1];
uow.registerDelete(oldCon);

// All operations execute in a single transaction
UoWResult result = uow.commitWork();
```
---

## Troubleshooting

### Issue: "Insufficient access rights"

**Cause**: A CRUD/FLS policy (if configured) blocked operation, or standard Salesforce security enforcement rejected the DML.

**Solution**:
1. Check user permissions on the object/fields
2. If intentional, use PERMISSIVE mode:
   ```apex
   UnitOfWork uow = new UnitOfWork('Default');
   uow.getContext().getFeatureSettings().setSecurityMode(UoWEnums.SecurityMode.PERMISSIVE);
   ```
3. Or configure per-object override in `UoWObjectSetting__mdt`

### Issue: "Circular dependency detected"

**Cause**: Relationship cycle (e.g., Contact1 -> Contact2 -> Contact1).

**Solution**: The framework detects this automatically. Check the error message for the cycle details and restructure your relationships.

### Issue: "Maximum savepoint depth exceeded"

**Cause**: Framework uses 1 savepoint per transaction. Hitting this limit typically means nested UoW transactions.

**Solution**: Avoid nesting UnitOfWork instances. Use a single UoW for the entire transaction.

### Issue: Transaction rolled back unexpectedly

**Cause**: Policy blocked execution or exception thrown.

**Solution**: Check `result.policyEvalSummary` for policy decisions:
```apex
UoWResult result = uow.commitWork();
UoWPolicyEvaluation.Summary summary = result.policyEvalSummary;
for (UoWPolicyEvaluation.Evaluation eval : summary.getEvaluations()) {
    if (eval.action == UoWEnums.PolicyAction.DENY) {
        System.debug('Blocked by: ' + eval.policyName + ' - ' + eval.reason);
    }
}
```

---

## Additional Resources

- [FAQ](FAQ) - Frequently asked questions
- [API Reference](API-Reference) - Complete API documentation
- [Best Practices](Best-Practices) - Design patterns
- [Troubleshooting](Troubleshooting) - Common issues

---

**Ready to dive deeper?** Explore the [DML Operations](DML-Operations) and [Relationships](Relationships) guides for advanced patterns.

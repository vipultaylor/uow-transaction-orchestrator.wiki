Complete guide to database operations in the UoW Transaction Orchestrator.

---

## Overview

The framework supports all Salesforce DML operations with transactional integrity, relationship management, and security enforcement.

### Supported Operations

| Operation | Method | Returns | Description |
|-----------|--------|---------|-------------|
| **INSERT** | `registerInsert()` | `UoWDmlWorkItem` | Create new records |
| **UPDATE** | `registerUpdate()` | `UoWDmlWorkItem` | Modify existing records |
| **DELETE** | `registerDelete()` | `UoWDmlWorkItem` | Delete records |
| **UPSERT** | `registerUpsert()` | `UoWDmlWorkItem` | Insert or update based on external ID |
| **UNDELETE** | `registerUndelete()` | `UoWDmlWorkItem` | Restore deleted records |

---

## Basic Operations

### INSERT Operation

Create new records.

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Single record
Account acc = new Account(Name = 'Acme Corp');
uow.registerInsert(acc);

// Multiple records
List<Contact> contacts = new List<Contact>{
    new Contact(FirstName = 'John', LastName = 'Doe'),
    new Contact(FirstName = 'Jane', LastName = 'Smith')
};
uow.registerInsert(contacts);

UoWResult result = uow.commitWork();

// IDs automatically populated
System.debug('Account ID: ' + acc.Id);
System.debug('Contact 1 ID: ' + contacts[0].Id);
```

**Key Points:**
- Records must NOT have Id set
- SObjectType automatically detected from record

### UPDATE Operation

Modify existing records.

```apex
// Query existing records
List<Account> accounts = [SELECT Id, Name FROM Account WHERE Industry = 'Technology'];

UnitOfWork uow = new UnitOfWork('Default');

// Update fields
for (Account acc : accounts) {
    acc.Name = acc.Name + ' (Updated)';
    acc.Phone = '555-1234';
}

uow.registerUpdate(accounts);
UoWResult result = uow.commitWork();
```

**Key Points:**
- Records MUST have Id set
- Framework validates Id is present
- Only modified fields sent in DML (Salesforce behavior)

### DELETE Operation

Delete records.

```apex
// Query records to delete
List<Contact> contactsToDelete = [
    SELECT Id FROM Contact WHERE LastName = 'Obsolete'
];

UnitOfWork uow = new UnitOfWork('Default');
uow.registerDelete(contactsToDelete);
UoWResult result = uow.commitWork();
```

**Key Points:**
- Records MUST have Id set
- Deleted records moved to recycle bin
- Respects cascade delete rules

### UPSERT Operation

Insert or update based on external ID field.

```apex
UnitOfWork uow = new UnitOfWork('Default');

List<Account> accounts = new List<Account>{
    new Account(ExternalId__c = 'EXT-001', Name = 'Account 1'),
    new Account(ExternalId__c = 'EXT-002', Name = 'Account 2')
};

// Upsert with external ID field
uow.registerUpsert(accounts, Account.ExternalId__c);
UoWResult result = uow.commitWork();
```

**Key Points:**
- External ID field must be specified
- Records without external ID value will INSERT
- Records with matching external ID will UPDATE
- External ID field must be marked as External ID in schema

### UNDELETE Operation

Restore records from recycle bin.

```apex
// Query deleted records (requires ALL ROWS)
List<Contact> deletedContacts = [
    SELECT Id FROM Contact WHERE IsDeleted = true ALL ROWS
];

UnitOfWork uow = new UnitOfWork('Default');
uow.registerUndelete(deletedContacts);
UoWResult result = uow.commitWork();
```

**Key Points:**
- Requires `ALL ROWS` in SOQL
- Records must be in recycle bin
- Respects undeletion permissions

---

## Work Item Configuration

All `register*()` methods return a `UoWDmlWorkItem` for fluent configuration.

### Error Handling Modes

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Fail-fast mode (default) - rollback on any failure
uow.registerInsert(accounts)
    .failFast();

// Partial success mode - continue on individual failures
uow.registerInsert(contacts)
    .continueOnError();
```

**Fail-Fast (default):**
- All records succeed or all rollback
- Passes `allOrNone=true` to Database methods
- Best for related records requiring atomicity

**Continue On Error:**
- Transaction continues even if some records fail
- Passes `allOrNone=false` to Database methods
- Best for bulk imports where some failures are acceptable

### Partial Success Example

```apex
UnitOfWork uow = new UnitOfWork('Default');

List<Contact> contacts = new List<Contact>{
    new Contact(FirstName = 'John', LastName = 'Doe'),      // Valid
    new Contact(FirstName = 'Jane'),                        // Invalid - missing LastName
    new Contact(FirstName = 'Bob', LastName = 'Smith')      // Valid
};

uow.registerInsert(contacts)
    .continueOnError();  // Allow partial success

UoWResult result = uow.commitWork();

// Transaction status: PARTIAL_SUCCESS
// 2 records created, 1 failed
System.debug('Status: ' + result.transactionStatus);
System.debug('Successful: ' + result.statistics.dmlStats.inserts.records.successes);
System.debug('Failed: ' + result.statistics.dmlStats.inserts.records.failures);

// Check errors for failed records
for (UoWExceptionService.ErrorInfo error : result.getErrors()) {
    System.debug('Record Index: ' + error.errorContext.get('recordIndex'));
    System.debug('Error: ' + error.errorMessage);
}
```

---

## Mixed Operations

Combine multiple DML types in one transaction.

```apex
UnitOfWork uow = new UnitOfWork('Default');

// INSERT new accounts
List<Account> newAccounts = new List<Account>{
    new Account(Name = 'New Account 1'),
    new Account(Name = 'New Account 2')
};
uow.registerInsert(newAccounts);

// UPDATE existing accounts
List<Account> existingAccounts = [SELECT Id, Name FROM Account WHERE Industry = 'Finance'];
for (Account acc : existingAccounts) {
    acc.Phone = '555-9999';
}
uow.registerUpdate(existingAccounts);

// DELETE obsolete contacts
List<Contact> obsoleteContacts = [SELECT Id FROM Contact WHERE LastModifiedDate < :Date.today().addYears(-5)];
uow.registerDelete(obsoleteContacts);

// All operations in single transaction
UoWResult result = uow.commitWork();

// Check statistics
System.debug('Inserts: ' + result.statistics.dmlStats.inserts.records.successes);
System.debug('Updates: ' + result.statistics.dmlStats.updates.records.successes);
System.debug('Deletes: ' + result.statistics.dmlStats.deletes.records.successes);
```

---

## Relationships

Define parent-child relationships using `uow.relate()`.

```apex
UnitOfWork uow = new UnitOfWork('Default');

Account acc = new Account(Name = 'Acme Corp');
Contact con = new Contact(FirstName = 'Jane', LastName = 'Doe');

// Register parent and child
uow.registerInsert(acc);
uow.registerInsert(con);

// Define relationship: child.field = parent
uow.relate(con, Contact.AccountId, acc);

uow.commitWork();

// Framework populates Contact.AccountId automatically
System.debug('Contact.AccountId: ' + con.AccountId); // Populated!
```

**Relationship Semantics:** `uow.relate(child, childField, parent)`
- The child record is related TO the parent
- The field specified is ON the child object
- Parent must be registered before calling relate()

See [Relationships](Relationships) for comprehensive relationship management.

---

## Error Handling

### Capture DML Errors

```apex
UnitOfWork uow = new UnitOfWork('Default');

List<Contact> contacts = new List<Contact>{
    new Contact(FirstName = 'Valid', LastName = 'Contact'),
    new Contact(FirstName = 'Invalid') // Missing LastName
};

uow.registerInsert(contacts)
    .continueOnError();

UoWResult result = uow.commitWork();

// Check for errors
if (result.hasErrors()) {
    for (UoWExceptionService.ErrorInfo error : result.getErrors()) {
        System.debug('Error Type: ' + error.errorType);
        System.debug('Error Message: ' + error.errorMessage);
        System.debug('Record Index: ' + error.errorContext.get('recordIndex'));
        System.debug('SObject Type: ' + error.errorContext.get('sObjectType'));
        System.debug('Operation: ' + error.errorContext.get('operation'));
    }
}
```

**ErrorInfo Properties:**
- `errorId` - Unique identifier
- `errorType` - Status code (e.g., "REQUIRED_FIELD_MISSING")
- `errorMessage` - Human-readable message
- `errorContext` - Map with recordIndex, operation, sObjectType, fields
- `isRetryable` - Whether error is transient

---

## Advanced Patterns

### Pattern 1: Conditional DML

```apex
UnitOfWork uow = new UnitOfWork('Default');

for (Account acc : accounts) {
    if (acc.Id == null) {
        uow.registerInsert(acc);
    } else if (acc.Name.contains('Updated')) {
        uow.registerUpdate(acc);
    } else if (acc.Status__c == 'Obsolete') {
        uow.registerDelete(acc);
    }
}

uow.commitWork();
```

### Pattern 2: Bulk Operations with Relationships

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Create 100 accounts
List<Account> accounts = new List<Account>();
for (Integer i = 0; i < 100; i++) {
    accounts.add(new Account(Name = 'Account ' + i));
}
uow.registerInsert(accounts);

// Create 3 contacts per account (300 contacts)
for (Account acc : accounts) {
    for (Integer j = 0; j < 3; j++) {
        Contact con = new Contact(
            FirstName = 'Contact',
            LastName = acc.Name + '-' + j
        );
        uow.registerInsert(con);
        uow.relate(con, Contact.AccountId, acc);
    }
}

uow.commitWork();
// Creates 100 accounts + 300 contacts in correct order
```

### Pattern 3: Upsert with Mixed Records

```apex
UnitOfWork uow = new UnitOfWork('Default');

List<Account> accounts = new List<Account>{
    new Account(ExternalId__c = 'EXT-001', Name = 'Existing Account'),  // UPDATE
    new Account(Name = 'New Account')                                    // INSERT (no external ID)
};

uow.registerUpsert(accounts, Account.ExternalId__c);
UoWResult result = uow.commitWork();

// Check upsert breakdown
System.debug('Inserted: ' + result.statistics.dmlStats.upserts.inserts);
System.debug('Updated: ' + result.statistics.dmlStats.upserts.updates);
```

---

## Best Practices

### DO

- **Register collections** instead of individual records
  ```apex
  uow.registerInsert(accountList); // Good
  ```

- **Use relate() for relationships**
  ```apex
  uow.registerInsert(con);
  uow.relate(con, Contact.AccountId, acc);
  ```

- **Check result status**
  ```apex
  if (result.isSuccess()) { /* handle success */ }
  ```

- **Use appropriate error handling mode**
  ```apex
  .failFast();        // Atomicity required
  .continueOnError(); // Bulk imports
  ```

### DON'T

- **Create multiple UoW instances for related records**
  ```apex
  // Wrong - use relationships instead!
  uow1.registerInsert(acc);
  uow1.commitWork();
  uow2.registerInsert(con);
  uow2.commitWork();
  ```

---

## Next Steps

- [Relationships](Relationships) - Parent-child relationship management
- [API Reference](API-Reference) - Complete API documentation
- [Extending Framework](Extending-Framework) - Custom DML strategies

---

**Questions?** See [Troubleshooting](Troubleshooting) or [FAQ](FAQ).

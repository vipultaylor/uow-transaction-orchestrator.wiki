Complete guide to parent-child relationship management in the UoW Transaction Orchestrator.

---

## Overview

The framework automatically resolves parent-child relationships using **dependency analysis** and **topological sorting** to execute DML operations in the correct order.

### Key Concept: Child-to-Parent Semantics

**CRITICAL:** The `uow.relate()` method uses **child-to-parent** direction.

```apex
// ✅ CORRECT: Contact (child) related TO Account (parent) via Contact.AccountId
uow.registerInsert(contact);
uow.relate(contact, Contact.AccountId, account);

// ❌ WRONG: Parent as first parameter (backwards!)
uow.relate(account, Contact.AccountId, contact); // Nonsensical!
```

**Mnemonic:** "relate this child to that parent through this field on the child"

---

## Basic Relationship

### Parent-Child Example

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Create parent
Account acc = new Account(Name = 'Acme Corp');

// Create child
Contact con = new Contact(
    FirstName = 'Jane',
    LastName = 'Doe',
    Email = 'jane.doe@acme.com'
);

// Register parent and child
uow.registerInsert(acc);
uow.registerInsert(con);

// Define relationship
uow.relate(con, Contact.AccountId, acc);

// Commit
UoWResult result = uow.commitWork();

// Framework automatically populates Contact.AccountId
System.debug('Account.Id: ' + acc.Id);           // Populated
System.debug('Contact.AccountId: ' + con.AccountId); // Populated!
Assert.areEqual(acc.Id, con.AccountId);
```

### How It Works

1. **Register parent:** Framework creates work item for Account
2. **Register child with relationship:** Framework records dependency (Contact depends on Account)
3. **Commit:** Framework executes in order:
   - INSERT Account (captures Id)
   - Populate Contact.AccountId with Account.Id
   - INSERT Contact

---

## Multi-Level Hierarchies

### 3-Level Hierarchy

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Level 1: Grandparent Account
Account grandparent = new Account(Name = 'Acme Corporation');
uow.registerInsert(grandparent);

// Level 2: Parent Account
Account parent = new Account(Name = 'Acme Division');
uow.registerInsert(parent);
uow.relate(parent, Account.ParentId, grandparent);

// Level 3: Contact
Contact con = new Contact(FirstName = 'Jane', LastName = 'Doe');
uow.registerInsert(con);
uow.relate(con, Contact.AccountId, parent);

// Framework executes: grandparent → parent → contact
UoWResult result = uow.commitWork();

System.debug('Grandparent.Id: ' + grandparent.Id);
System.debug('Parent.ParentId: ' + parent.ParentId);        // = grandparent.Id
System.debug('Contact.AccountId: ' + con.AccountId);        // = parent.Id
```

### Execution Order

Framework performs **topological sort** to determine execution order:

```
Level 1: Account (Grandparent) - No dependencies
  ↓
Level 2: Account (Parent) - Depends on Level 1
  ↓
Level 3: Contact - Depends on Level 2
```

---

## Multiple Children

### One Parent, Multiple Children

```apex
UnitOfWork uow = new UnitOfWork('Default');

Account acc = new Account(Name = 'Acme Corp');
uow.registerInsert(acc);

// Multiple contacts for same account
List<Contact> contacts = new List<Contact>{
    new Contact(FirstName = 'Alice', LastName = 'Smith'),
    new Contact(FirstName = 'Bob', LastName = 'Jones'),
    new Contact(FirstName = 'Charlie', LastName = 'Brown')
};

uow.registerInsert(contacts);
uow.relate(contacts, Contact.AccountId, acc);

UoWResult result = uow.commitWork();
// All contacts have AccountId = acc.Id
```

### Multiple Parents, Multiple Children

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Create 3 accounts
List<Account> accounts = new List<Account>{
    new Account(Name = 'Account 1'),
    new Account(Name = 'Account 2'),
    new Account(Name = 'Account 3')
};

uow.registerInsert(accounts);

// Create 2 contacts per account (6 total)
for (Integer i = 0; i < accounts.size(); i++) {
    for (Integer j = 0; j < 2; j++) {
        Contact con = new Contact(
            FirstName = 'Contact',
            LastName = String.valueOf(i) + '-' + String.valueOf(j)
        );
        uow.registerInsert(con);
        uow.relate(con, Contact.AccountId, accounts[i]);
    }
}

uow.commitWork();
// Creates 3 accounts + 6 contacts
```

---

## Multiple Relationships on Same Object

A child object can have relationships to multiple parents.

### Example: Contact with Account and Manager

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Account
Account acc = new Account(Name = 'Acme Corp');
uow.registerInsert(acc);

// Manager Contact
Contact manager = new Contact(FirstName = 'Manager', LastName = 'Smith');
uow.registerInsert(manager);
uow.relate(manager, Contact.AccountId, acc);

// Employee Contact with both AccountId and ReportsToId
Contact employee = new Contact(FirstName = 'Employee', LastName = 'Jones');
uow.registerInsert(employee);
uow.relate(employee, Contact.AccountId, acc);
uow.relate(employee, Contact.ReportsToId, manager);

uow.commitWork();

// Verify relationships
Assert.areEqual(acc.Id, manager.AccountId);
Assert.areEqual(acc.Id, employee.AccountId);
Assert.areEqual(manager.Id, employee.ReportsToId);
```

### Multiple `uow.relate()` Calls for Same Child

```apex
// ✅ CORRECT: Define multiple relationships for same child
uow.registerInsert(employee);
uow.relate(employee, Contact.AccountId, acc);
uow.relate(employee, Contact.ReportsToId, manager);
uow.relate(employee, Contact.DepartmentId__c, department);
```

---

## Relationships to Existing Records

Link new records to existing (already inserted) records.

### Example: New Contacts for Existing Account

```apex
// Query existing account
Account existingAcc = [SELECT Id FROM Account WHERE Name = 'Acme Corp' LIMIT 1];

UnitOfWork uow = new UnitOfWork('Default');

// Register existing record for update (or just use as parent)
uow.registerUpdate(existingAcc);

// Create new contacts linked to existing account
List<Contact> newContacts = new List<Contact>{
    new Contact(FirstName = 'New', LastName = 'Contact1'),
    new Contact(FirstName = 'New', LastName = 'Contact2')
};

uow.registerInsert(newContacts);
uow.relate(newContacts, Contact.AccountId, existingAcc);

uow.commitWork();
// New contacts created with AccountId = existingAcc.Id
```

**Note:** Existing records with IDs already set can be used directly as parents - no need to register them if you're not modifying them.

---

## Dependency Graph Analysis

The framework builds a **dependency graph** and performs **topological sorting** to determine execution order.

### Dependency Graph Example

```
Account (Grandparent)
  ↓ (ParentId)
Account (Parent)
  ↓ (AccountId)
Contact
  ↓ (OpportunityId)
Opportunity
  ↓ (OpportunityId)
OpportunityLineItem
```

### Execution Order

```
1. Account (Grandparent) - Level 0 (no dependencies)
2. Account (Parent) - Level 1 (depends on Level 0)
3. Contact - Level 2 (depends on Level 1)
4. Opportunity - Level 2 (depends on Level 1, parallel with Contact)
5. OpportunityLineItem - Level 3 (depends on Level 2)
```

---

## Circular Dependency Detection

The framework automatically detects circular dependencies.

### Example: Circular Relationship

```apex
UnitOfWork uow = new UnitOfWork('Default');

Contact con1 = new Contact(FirstName = 'Contact', LastName = '1');
Contact con2 = new Contact(FirstName = 'Contact', LastName = '2');

uow.registerInsert(con1);
uow.registerInsert(con2);

// Create circular dependency
uow.relate(con1, Contact.ReportsToId, con2);
uow.relate(con2, Contact.ReportsToId, con1); // Circular!

UoWResult result = uow.commitWork();

// Result: FAILED
// Error: "Circular dependency detected: Contact → Contact"
```

### Workaround: Break the Cycle

```apex
// Option 1: Use two transactions
UnitOfWork uow1 = new UnitOfWork('Default');
uow1.registerInsert(con1);
uow1.commitWork();

UnitOfWork uow2 = new UnitOfWork('Default');
con2.ReportsToId = con1.Id;
uow2.registerInsert(con2);
uow2.commitWork();

// Option 2: Only define one relationship
uow.registerInsert(con1);
uow.registerInsert(con2);
uow.relate(con2, Contact.ReportsToId, con1); // One-way only
uow.commitWork();
```

---

## Complex Hierarchies

### Fan-Out Pattern

Multiple children at each level.

```apex
UnitOfWork uow = new UnitOfWork('Default');

// 1 Account
Account acc = new Account(Name = 'Acme Corp');
uow.registerInsert(acc);

// 3 Opportunities
List<Opportunity> opportunities = new List<Opportunity>();
for (Integer i = 0; i < 3; i++) {
    Opportunity opp = new Opportunity(
        Name = 'Opp ' + i,
        StageName = 'Prospecting',
        CloseDate = Date.today().addDays(30)
    );
    opportunities.add(opp);
    uow.registerInsert(opp);
    uow.relate(opp, Opportunity.AccountId, acc);
}

// 2 Line Items per Opportunity (6 total)
for (Opportunity opp : opportunities) {
    for (Integer j = 0; j < 2; j++) {
        OpportunityLineItem lineItem = new OpportunityLineItem(
            Quantity = 1,
            UnitPrice = 100
        );
        uow.registerInsert(lineItem);
        uow.relate(lineItem, OpportunityLineItem.OpportunityId, opp);
    }
}

uow.commitWork();
// Creates 1 Account + 3 Opportunities + 6 Line Items
```

### Cross-Object Relationships

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Account
Account acc = new Account(Name = 'Acme Corp');
uow.registerInsert(acc);

// Contact
Contact con = new Contact(FirstName = 'Jane', LastName = 'Doe');
uow.registerInsert(con);
uow.relate(con, Contact.AccountId, acc);

// Opportunity with both AccountId and ContactId
Opportunity opp = new Opportunity(
    Name = 'Deal',
    StageName = 'Prospecting',
    CloseDate = Date.today()
);
uow.registerInsert(opp);
uow.relate(opp, Opportunity.AccountId, acc);
uow.relate(opp, Opportunity.ContactId__c, con);

uow.commitWork();
```

---

## Performance Considerations

### Depth Limits

The framework supports **unlimited hierarchy depth**, but consider:

- **1-3 levels:** Optimal performance
- **4-5 levels:** Good performance
- **6+ levels:** Consider async mode for large volumes

### Breadth Limits

The framework handles **unlimited breadth** (children per parent):

- **Batching:** Large child collections automatically batched
- **Governor Limits:** DML statements = (Total Records / Batch Size)

### Optimization Tips

**1. Register collections instead of loops:**
```apex
// ✅ GOOD: Register collection
uow.registerInsert(contactList);

// ❌ AVOID: Loop registrations (still works, but verbose)
for (Contact con : contactList) {
    uow.registerInsert(con);
}
```

**2. Use async mode for deep hierarchies:**
```apex
if (hierarchyDepth > 5 || totalRecords > 5000) {
    result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
}
```

---

## Relationship Patterns

### Pattern 1: Order with Line Items

```apex
UnitOfWork uow = new UnitOfWork('Default');

Order__c order = new Order__c(Name = 'Order-001');
uow.registerInsert(order);

List<OrderLineItem__c> lineItems = new List<OrderLineItem__c>();
for (Integer i = 0; i < 5; i++) {
    OrderLineItem__c item = new OrderLineItem__c(
        Quantity__c = 1,
        Price__c = 100
    );
    lineItems.add(item);
    uow.registerInsert(item);
    uow.relate(item, OrderLineItem__c.OrderId__c, order);
}

uow.commitWork();
```

### Pattern 2: Hierarchical Account Structure

```apex
UnitOfWork uow = new UnitOfWork('Default');

Account parent = new Account(Name = 'Parent Corp');
uow.registerInsert(parent);

List<Account> children = new List<Account>();
for (Integer i = 0; i < 3; i++) {
    Account child = new Account(Name = 'Subsidiary ' + i);
    children.add(child);
    uow.registerInsert(child);
    uow.relate(child, Account.ParentId, parent);
}

uow.commitWork();
```

### Pattern 3: Contact Reporting Structure

```apex
UnitOfWork uow = new UnitOfWork('Default');

Account acc = new Account(Name = 'Acme Corp');
uow.registerInsert(acc);

// CEO (no manager)
Contact ceo = new Contact(FirstName = 'CEO', LastName = 'Boss');
uow.registerInsert(ceo);
uow.relate(ceo, Contact.AccountId, acc);

// VPs (report to CEO)
List<Contact> vps = new List<Contact>();
for (Integer i = 0; i < 3; i++) {
    Contact vp = new Contact(FirstName = 'VP', LastName = String.valueOf(i));
    vps.add(vp);
    uow.registerInsert(vp);
    uow.relate(vp, Contact.AccountId, acc);
    uow.relate(vp, Contact.ReportsToId, ceo);
}

// Managers (report to VPs)
for (Contact vp : vps) {
    for (Integer j = 0; j < 2; j++) {
        Contact manager = new Contact(FirstName = 'Manager', LastName = j + '-' + j);
        uow.registerInsert(manager);
        uow.relate(manager, Contact.AccountId, acc);
        uow.relate(manager, Contact.ReportsToId, vp);
    }
}

uow.commitWork();
// Creates: 1 CEO + 3 VPs + 6 Managers = 10 contacts
```

---

## Troubleshooting

### Issue: "Circular dependency detected"

**Solution:** Break the cycle or use two transactions.

### Issue: "Field is not writeable"

**Solution:** Ensure lookup field is writeable by user (FLS check).

### Issue: Relationship not populated

**Solution:** Verify `uow.relate()` uses correct child field.

```apex
// ✅ CORRECT: Child field on Contact
uow.registerInsert(contact);
uow.relate(contact, Contact.AccountId, acc);

// ❌ WRONG: Using Account field
uow.relate(contact, Account.Id, acc); // Wrong!
```

---

## Best Practices

### ✅ DO

- Use **uow.relate(child, childField, parent)** semantics
- Register **parent and child first**, then **define relationships**
- Call multiple `uow.relate()` for multiple relationships on same child
- Use descriptive variable names (`acc`, not `obj1`)

### ❌ DON'T

- Reverse relationship direction (parent to child)
- Create circular dependencies without breaking cycle
- Manually populate lookup fields (let framework handle it)

---

## Next Steps

- [DML Operations](DML-Operations) - Database operations
- [API Reference](API-Reference) - Complete API documentation
- [Best Practices](Best-Practices) - Relationship patterns
- [Troubleshooting](Troubleshooting) - Common issues

---

**Questions?** See [FAQ](FAQ) for frequently asked questions.

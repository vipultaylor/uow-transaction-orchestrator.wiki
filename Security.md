Complete guide to security enforcement in the UoW Transaction Orchestrator.

---

## Overview

The framework provides **two security modes** for CRUD (Create, Read, Update, Delete) and FLS (Field-Level Security) enforcement:

| Mode | Behavior | Use Case |
|------|----------|----------|
| **ENFORCED** | Uses `Security.stripInaccessible()` to enforce CRUD/FLS | User context (default) |
| **PERMISSIVE** | Direct DML without security checks | System context (justified exceptions) |

**Default Mode:** `ENFORCED` (recommended for production)

**Implementation Location:** Security enforcement is implemented in `UoWBaseDmlStrategy.enforceSecurityIfNeeded()` which is called before every DML operation.

---

## Security Modes

### ENFORCED Mode (Default)

Validates object-level and field-level security before DML operations.

```apex
// Default behavior
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(new Account(Name = 'Test', Industry = 'Technology'));
UoWResult result = uow.commitWork();

// Framework internally does:
// 1. Check if user has CREATE permission on Account
// 2. Check if user has WRITE permission on Name and Industry fields
// 3. Call Security.stripInaccessible(AccessType.CREATABLE, accounts)
// 4. Execute DML with accessible records/fields only
```

**How It Works:**

The security enforcement happens in `UoWBaseDmlStrategy.enforceSecurityIfNeeded()`:

```apex
// From UoWBaseDmlStrategy.cls (simplified)
protected List<SObject> enforceSecurityIfNeeded(
    List<SObject> records,
    System.AccessType accessType,
    UoWContext ctx
) {
    // Check security mode from feature settings
    UoWEnums.SecurityMode securityMode = ctx.getFeatureSettings()?.dmlSecurityMode;

    // PERMISSIVE mode - no enforcement
    if (securityMode == null || securityMode == UoWEnums.SecurityMode.PERMISSIVE) {
        return records;
    }

    // ENFORCED mode - apply Security.stripInaccessible()
    SObjectAccessDecision decision = Security.stripInaccessible(accessType, records);

    // Log warning if fields were removed due to FLS
    if (!decision.getRemovedFields().isEmpty()) {
        for (String sObjectName : decision.getRemovedFields().keySet()) {
            Set<String> fields = decision.getRemovedFields().get(sObjectName);
            ctx.warn('Security enforcement removed ' + fields.size() +
                ' inaccessible fields from ' + sObjectName + ': ' + fields,
                'UoWBaseDmlStrategy');
        }
    }

    return decision.getRecords();
}
```

Each DML operation calls this method with the appropriate `AccessType`:

```apex
public virtual void executeInsert(UoWDmlWorkItem workItem, UoWContext ctx) {
    List<SObject> records = workItem.getOriginalRecords();

    // Apply CRUD/FLS enforcement if configured
    List<SObject> recordsForDml = enforceSecurityIfNeeded(records, AccessType.CREATABLE, ctx);

    workItem.saveResults = Database.insert(recordsForDml, !workItem.continueOnError);
}
```

### PERMISSIVE Mode

Bypasses CRUD/FLS checks and executes DML directly.

**Recommended: Configure via Custom Metadata**

Set `DmlSecurityMode__c = 'PERMISSIVE'` in `UoWConfiguration__mdt`:

```
UoWConfiguration__mdt.SystemContext
├── DeveloperName: SystemContext
├── Label: System Context Configuration
└── DmlSecurityMode__c: PERMISSIVE
```

Then reference the configuration:

```apex
// Uses PERMISSIVE mode from metadata configuration
UnitOfWork uow = new UnitOfWork('SystemContext');
uow.registerInsert(new Account(Name = 'Test'));
UoWResult result = uow.commitWork();
```

**Alternative: Test Context Override**

For test scenarios requiring PERMISSIVE mode, use the `@TestVisible` setter:

```apex
// In test classes only
UnitOfWork uow = new UnitOfWork('Default');
uow.getContext().getFeatureSettings().setSecurityMode(UoWEnums.SecurityMode.PERMISSIVE);

uow.registerInsert(new Account(Name = 'Test'));
UoWResult result = uow.commitWork();
```

**Note:** For production code, always use named configurations instead of runtime overrides.

**⚠️ WARNING:** Use PERMISSIVE mode ONLY when:
- Operating in system context (scheduled jobs, triggers)
- Updating system objects (User, Profile, PermissionSet)
- Explicitly justified and documented

---

## Security Configuration

### Configuration via Custom Metadata (Recommended)

Security mode is configured via `UoWConfiguration__mdt.DmlSecurityMode__c` field:

| Field | Type | Values | Default |
|-------|------|--------|---------|
| `DmlSecurityMode__c` | Picklist | `ENFORCED`, `PERMISSIVE` | `ENFORCED` |

**Example Configurations:**

```
UoWConfiguration__mdt.Default
├── DeveloperName: Default
├── Label: Default Configuration
└── DmlSecurityMode__c: ENFORCED    ← Production default

UoWConfiguration__mdt.SystemContext
├── DeveloperName: SystemContext
├── Label: System Context
└── DmlSecurityMode__c: PERMISSIVE  ← For scheduled jobs, triggers
```

**Usage:**

```apex
// Uses Default configuration (ENFORCED mode)
UnitOfWork uow = new UnitOfWork('Default');

// Uses named configuration
UnitOfWork uow = new UnitOfWork('SystemContext');  // PERMISSIVE mode
```

### Test Override (For Testing Only)

For test scenarios, use the `@TestVisible` setter method:

```apex
// In test classes only
UnitOfWork uow = new UnitOfWork('Default');
uow.getContext().getFeatureSettings().setSecurityMode(UoWEnums.SecurityMode.PERMISSIVE);

uow.registerInsert(account);
uow.commitWork();
```

**Note:** For production code, create a named configuration instead of using runtime overrides.

### Reading Current Security Mode

```apex
UnitOfWork uow = new UnitOfWork('Default');

// Access via getter method
UoWEnums.SecurityMode mode = uow.getContext().getFeatureSettings().getDmlSecurityMode();
System.debug('Security Mode: ' + mode);  // ENFORCED or PERMISSIVE
```

### Precedence

1. **Test override** via `setSecurityMode()` (test context only, highest priority)
2. **Named configuration** via `UnitOfWork('ConfigName')`
3. **Default configuration** (`UoWConfiguration__mdt.Default`)

---

## CRUD/FLS Policy (Example)

The framework provides the infrastructure to implement a CRUD/FLS policy. Below is an example configuration for a custom CRUD/FLS policy you would build.

> **Note**: The framework **does not ship concrete policies** — only the policy infrastructure. See [Policy System](Policy-System) for how to implement custom policies.

### Example Policy Configuration

```
Label: CRUD/FLS Policy
Policy Setting Name: CRUD_FLS_Policy
Policy Class Name: MyCrudFlsPolicy
Is Enabled: ☑
Evaluation Order: 10
Settings:
{
  "strictMode": true,
  "denyOnViolation": false
}
```

### Policy Behavior

**ENFORCED Mode:**
- Policy checks permissions
- Adds LOW risk (5.0) if violations found
- Suggests `ALLOW` (framework strips inaccessible fields)

**PERMISSIVE Mode:**
- Policy checks permissions (informational only)
- Adds LOW risk (5.0) if violations found
- Suggests `ALLOW` (no fields stripped)

**Strict Mode:**
```json
{
  "strictMode": true,
  "denyOnViolation": true
}
```
- Policy suggests `DENY` on any violation
- Transaction blocked regardless of security mode

### Example Evaluation

```apex
UnitOfWork uow = new UnitOfWork('Default');

// User lacks UPDATE permission on Account.Industry
Account acc = [SELECT Id, Name FROM Account LIMIT 1];
acc.Industry = 'Technology';
uow.registerUpdate(acc);

UoWResult result = uow.commitWork();

// ENFORCED Mode Result:
// - Industry field stripped (not updated)
// - Policy: ALLOW with LOW risk
// - Transaction succeeds (without Industry update)

// Check what was stripped
for (UoWMessage msg : result.getMessagesByLevel(System.LoggingLevel.WARN)) {
    System.debug(msg.message);
    // "Some fields were removed due to FLS: {Account={Industry}}"
}
```

---

## Security Enforcement by Operation

### INSERT Operation

**ENFORCED Mode:**
```apex
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(new Account(
    Name = 'Test',           // User has CREATE + FLS
    Industry = 'Technology'  // User lacks FLS - WILL BE STRIPPED
));

UoWResult result = uow.commitWork();

// Account created with Name only (Industry stripped)
```

**Framework uses:**
```apex
Security.stripInaccessible(AccessType.CREATABLE, accounts)
```

### UPDATE Operation

**ENFORCED Mode:**
```apex
Account acc = [SELECT Id, Name, Industry FROM Account LIMIT 1];
acc.Name = 'Updated Name';
acc.Industry = 'Updated Industry'; // User lacks FLS

UnitOfWork uow = new UnitOfWork('Default');
uow.registerUpdate(acc);
UoWResult result = uow.commitWork();

// Account updated with Name only (Industry stripped)
```

**Framework uses:**
```apex
Security.stripInaccessible(AccessType.UPDATABLE, accounts)
```

### UPSERT Operation

**ENFORCED Mode:**
```apex
Security.stripInaccessible(AccessType.UPSERTABLE, accounts)
```

### DELETE Operation

**ENFORCED Mode:**
- Checks `isDeletable()` permission
- No field-level checks (deleting entire record)

```apex
// Framework checks:
if (!sObjectType.getDescribe().isDeletable()) {
    throw new SecurityException('User lacks DELETE permission');
}
```

---

## Sharing Rules

### Does Framework Respect Sharing?

**YES.** The framework uses standard Apex DML, which respects sharing rules based on class context:

```apex
// With sharing - respects sharing rules
public with sharing class MyService {
    public void processAccounts(List<Account> accounts) {
        UnitOfWork uow = new UnitOfWork('Default');
        uow.registerUpdate(accounts);
        uow.commitWork();
        // Only updates records user has access to via sharing
    }
}

// Without sharing - bypasses sharing rules
public without sharing class MySystemService {
    public void processAccounts(List<Account> accounts) {
        UnitOfWork uow = new UnitOfWork('Default');
        uow.registerUpdate(accounts);
        uow.commitWork();
        // Updates ALL records regardless of sharing
    }
}
```

**Key Points:**
- Framework DOES NOT change sharing behavior
- Sharing enforcement depends on calling class context
- Users with "View All Data" / "Modify All Data" bypass sharing

---

## Security Best Practices

### 1. Use ENFORCED Mode by Default

```apex
// ✅ GOOD: Default ENFORCED mode (from UoWConfiguration__mdt.Default)
UnitOfWork uow = new UnitOfWork('Default');
// Automatically enforces CRUD/FLS

// ❌ BAD: No configuration specified, using default but unclear intent
// Always use named configurations for clarity
```

### 2. Use Named Configurations for PERMISSIVE Mode

```apex
// ✅ GOOD: PERMISSIVE mode configured in metadata with documentation
// UoWConfiguration__mdt.SystemContext has DmlSecurityMode__c = 'PERMISSIVE'

/**
 * @description Updates User records in system context
 * SECURITY: Uses 'SystemContext' configuration (PERMISSIVE mode)
 * JUSTIFICATION: Scheduled job running as system administrator
 */
public void updateUserRecords(List<User> users) {
    UnitOfWork uow = new UnitOfWork('SystemContext');
    uow.registerUpdate(users);
    uow.commitWork();
}
```

### 3. Create Dedicated Configurations for System Operations

```apex
// ✅ GOOD: Dedicated configuration for system operations
// UoWConfiguration__mdt.UserManagement
// DmlSecurityMode__c: PERMISSIVE
// Description: For scheduled jobs managing User records

// Code is explicit about which configuration is used
public class UserMaintenanceScheduler implements Schedulable {
    public void execute(SchedulableContext sc) {
        UnitOfWork uow = new UnitOfWork('UserManagement');
        uow.registerUpdate(usersToUpdate);
        uow.commitWork();
    }
}
```

### 4. Test with Minimal Permissions

```apex
// ✅ GOOD: Test security enforcement
@isTest
static void test_update_withoutFieldPermission_stripsField() {
    // Create user with limited permissions
    User limitedUser = TestDataFactory.createUserWithProfile('Limited Profile');

    System.runAs(limitedUser) {
        Account acc = [SELECT Id FROM Account LIMIT 1];
        acc.Industry = 'Technology'; // User lacks FLS on Industry

        UnitOfWork uow = new UnitOfWork('Default');
        uow.registerUpdate(acc);
        UoWResult result = uow.commitWork();

        // Assert: Industry not updated
        Account updated = [SELECT Industry FROM Account WHERE Id = :acc.Id];
        Assert.areNotEqual('Technology', updated.Industry, 'Industry should be stripped');
    }
}
```

### 5. Handle Stripped Fields Gracefully

```apex
// ✅ GOOD: Check for stripped fields
UoWResult result = uow.commitWork();

for (UoWMessage msg : result.getMessagesByLevel(System.LoggingLevel.WARN)) {
    if (msg.message.contains('fields were removed due to FLS')) {
        // Notify user of stripped fields
        notifyUserOfRestrictedFields(msg.message);
    }
}
```

---

## Security Patterns

### Pattern 1: User Context Operations

```apex
// Default ENFORCED mode for user-initiated operations
public with sharing class AccountService {
    public static void createAccount(Account acc) {
        UnitOfWork uow = new UnitOfWork('Default');
        uow.registerInsert(acc);
        UoWResult result = uow.commitWork();

        if (!result.isSuccess()) {
            throw new AuraHandledException('Failed to create account');
        }
    }
}
```

### Pattern 2: System Context Operations

```apex
// PERMISSIVE mode via named configuration
public without sharing class SystemAccountService {
    /**
     * SECURITY: Uses 'SystemContext' configuration (PERMISSIVE mode)
     * Required for bulk updates in scheduled jobs
     */
    public static void bulkUpdateAccounts(List<Account> accounts) {
        UnitOfWork uow = new UnitOfWork('SystemContext');
        uow.registerUpdate(accounts);
        uow.commitWork();
    }
}
```

### Pattern 3: Conditional Security Mode

```apex
// Security mode based on runtime context
public class DynamicSecurityService {
    public static void processRecords(List<Account> accounts, Boolean isSystemContext) {
        // Use different configurations based on context
        String configName = isSystemContext ? 'SystemContext' : 'Default';
        UnitOfWork uow = new UnitOfWork(configName);

        uow.registerUpdate(accounts);
        uow.commitWork();
    }
}
```

### Pattern 4: Use Named Configurations (Recommended)

```apex
// Always prefer named configurations over runtime overrides
public class ExceptionalCaseService {
    public static void processWithSystemContext(List<Account> accounts) {
        // Use a named configuration for PERMISSIVE mode
        // UoWConfiguration__mdt.SystemContext has DmlSecurityMode__c = 'PERMISSIVE'
        UnitOfWork uow = new UnitOfWork('SystemContext');

        uow.registerUpdate(accounts);
        uow.commitWork();
    }
}
```

---

## Debugging Security Issues

### Check Current Security Mode

```apex
UnitOfWork uow = new UnitOfWork('Default');
UoWEnums.SecurityMode mode = uow.getContext().getFeatureSettings().getDmlSecurityMode();
System.debug('Security Mode: ' + mode);  // ENFORCED or PERMISSIVE
```

### Check Policy Decisions

```apex
UoWResult result = uow.commitWork();

for (UoWPolicyEvaluation.Evaluation eval : result.policyEvalSummary.getEvaluations()) {
    if (eval.policyName == 'MyCrudFlsPolicy') {
        System.debug('CRUD/FLS Action: ' + eval.action);
        System.debug('Reason: ' + eval.reason);
        System.debug('Evidence: ' + JSON.serializePretty(eval.evidence));
    }
}
```

### Check Stripped Fields

```apex
UoWResult result = uow.commitWork();

for (UoWMessage msg : result.getMessagesByLevel(System.LoggingLevel.WARN)) {
    if (msg.category == 'SECURITY') {
        System.debug('Security Warning: ' + msg.message);
    }
}
```

### Verify User Permissions

```apex
// Check CRUD permissions
Schema.DescribeSObjectResult describe = UoWCacheService.getDescribe(Account.SObjectType);
System.debug('Is Createable: ' + describe.isCreateable());
System.debug('Is Updateable: ' + describe.isUpdateable());
System.debug('Is Deletable: ' + describe.isDeletable());

// Check FLS permissions
Schema.DescribeFieldResult fieldDescribe = UoWCacheService.getFieldDescribe(Account.Industry);
System.debug('Is Accessible: ' + fieldDescribe.isAccessible());
System.debug('Is Createable: ' + fieldDescribe.isCreateable());
System.debug('Is Updateable: ' + fieldDescribe.isUpdateable());
```

---

## Common Security Scenarios

### Scenario 1: User Lacks Object Permission

```apex
// User lacks CREATE permission on Account
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(new Account(Name = 'Test'));
UoWResult result = uow.commitWork();

// ENFORCED Mode:
// - Transaction status: FAILED
// - Error: "Insufficient access rights on object: Account"

// PERMISSIVE Mode:
// - Transaction succeeds (bypasses check)
```

### Scenario 2: User Lacks Field Permission

```apex
// User lacks UPDATE permission on Account.Industry
Account acc = [SELECT Id FROM Account LIMIT 1];
acc.Industry = 'Technology';

UnitOfWork uow = new UnitOfWork('Default');
uow.registerUpdate(acc);
UoWResult result = uow.commitWork();

// ENFORCED Mode:
// - Transaction status: SUCCESS
// - Industry field stripped (not updated)
// - Warning message: "Fields removed due to FLS"

// PERMISSIVE Mode:
// - Transaction succeeds
// - Industry field updated (bypasses FLS)
```

### Scenario 3: Mixed Permissions

```apex
// User has UPDATE on Name, lacks UPDATE on Industry
Account acc = [SELECT Id FROM Account LIMIT 1];
acc.Name = 'Updated Name';
acc.Industry = 'Updated Industry';

UnitOfWork uow = new UnitOfWork('Default');
uow.registerUpdate(acc);
UoWResult result = uow.commitWork();

// ENFORCED Mode:
// - Transaction status: SUCCESS
// - Name updated
// - Industry stripped (not updated)
// - Warning message logged
```

---

## Security Configuration Matrix

| Configuration | Object CRUD | Field FLS | Use Case |
|---------------|-------------|-----------|----------|
| **Global ENFORCED** | ✅ Validated | ✅ Validated | User context (default) |
| **Global PERMISSIVE** | ❌ Bypassed | ❌ Bypassed | System context (not recommended) |
| **Per-Object PERMISSIVE** | ❌ Bypassed for object | ❌ Bypassed for object | System objects (User, Profile) |
| **Per-Transaction PERMISSIVE** | ❌ Bypassed | ❌ Bypassed | Specific system operations |

---

## Testing Security

The framework provides comprehensive security testing utilities in `UoWCoreSecurityTests.cls` using an **org-independent** approach.

### Org-Independent Security Testing Strategy

The framework uses **intentionally invalid data** to test security enforcement while guaranteeing DML failure. This approach ensures tests pass in ANY org regardless of custom fields, validation rules, or triggers.

**Key Principles:**
- Tests exercise security code paths (`Security.stripInaccessible()`)
- DML always fails due to intentional validation errors (not security errors)
- No records are ever successfully inserted (org independence maintained)
- Tests verify security warnings are logged correctly

### Test Users and Permission Sets

The framework includes these test utilities:

| User Type | Profile | Permission Set | Purpose |
|-----------|---------|----------------|---------|
| **Admin User** | System Administrator | None needed | Full access - verifies no fields stripped |
| **Minimum Access User** | Minimum Access - Salesforce | None | No entity access - verifies `NoAccessException` |
| **Partial Access User** | Minimum Access - Salesforce | `UoWCoreSecurityTest` | Object access, limited FLS - verifies field stripping |

**Why Minimum Access Profile for Partial Access Testing?**
- Standard User profile has full FLS access to standard Account fields
- Permission sets can only **add** permissions, not remove them
- Minimum Access profile has NO object/field access by default
- Adding `UoWCoreSecurityTest` PS grants only Account object + Name field
- This ensures Industry and other fields are stripped by `Security.stripInaccessible()`

### UoWCoreSecurityTest Permission Set

The framework includes a test-only permission set for security testing:

```
Permission Set: UoWCoreSecurityTest
Label: UoW: Security Test (DO NOT USE)
Description: FOR TESTING ONLY - DO NOT ASSIGN TO REAL USERS

Object Permissions:
- Account: Create, Read, Edit (NO Delete, NO ViewAll, NO ModifyAll)

Field Permissions:
- Account.Name: Auto-included (required field)
- NO other fields (Industry, Description, etc. intentionally excluded)
```

**⚠️ WARNING:** This permission set is for automated testing only. Never assign to real users.

### Test Data Factory Methods

Create test users using `UoWCoreTestDataFactory`:

```apex
// Create admin user (full access)
User adminUser = UoWCoreTestDataFactory.createAdminUser();

// Create user with no object access (NoAccessException scenarios)
User minAccessUser = UoWCoreTestDataFactory.createUserWithMinimumAccess();

// Create user with partial field access (FLS stripping scenarios)
User partialAccessUser = UoWCoreTestDataFactory.createUserWithPartialFieldAccess();
```

### Intentionally Invalid Test Data

Create invalid data that guarantees DML failure:

```apex
// Blank Name - fails with REQUIRED_FIELD_MISSING
Account blankName = UoWCoreTestDataFactory.createAccountWithBlankName();

// Oversized Name (256 chars) - fails with STRING_TOO_LONG
Account oversizedName = UoWCoreTestDataFactory.createAccountWithOversizedName(true);
// The 'true' parameter includes Industry field which will be stripped
```

### TestableDmlStrategy Pattern

The framework uses a testable subclass pattern to expose security enforcement for unit testing:

```apex
// Inner class in UoWCoreSecurityTests that exposes protected method
public class TestableDmlStrategy extends UoWBaseDmlStrategy {
    public TestableDmlStrategy() {
        super('Testable DML Strategy');
    }

    public List<SObject> testEnforceSecurity(
        List<SObject> records,
        System.AccessType accessType,
        UoWContext ctx
    ) {
        return this.enforceSecurityIfNeeded(records, accessType, ctx);
    }
}
```

### Example: Test FLS Field Stripping

```apex
@isTest
static void test_enforced_partialAccess_stripsInaccessibleField() {
    User partialAccessUser = getTestUser(PARTIAL_ACCESS_USER);

    // Arrange - ENFORCED mode, oversized Name + inaccessible Industry field
    TestableDmlStrategy strategy = new TestableDmlStrategy();
    UoWContext ctx = new UoWContext();
    ctx.getFeatureSettings().setSecurityMode(UoWEnums.SecurityMode.ENFORCED);

    List<Account> accounts = new List<Account>{
        UoWCoreTestDataFactory.createAccountWithOversizedName(true)  // Includes Industry
    };

    // Verify Industry is set before security enforcement
    Assert.areEqual('Technology', accounts[0].Industry, 'Industry should be set before security check');

    // Act - Test security enforcement directly
    List<SObject> securedRecords;
    Test.startTest();
    System.runAs(partialAccessUser) {
        securedRecords = strategy.testEnforceSecurity(accounts, AccessType.CREATABLE, ctx);
    }
    Test.stopTest();

    // Assert - Industry field was stripped
    Account securedAcc = (Account) securedRecords[0];
    Assert.isNull(securedAcc.Industry, 'Industry field should be stripped due to lack of FLS access');

    // Verify warning was logged about stripped field
    Assert.isTrue(contextHasStrippedFieldWarning(ctx, 'Industry'),
        'Should have warning about stripped Industry field');
}
```

### Example: Test NoAccessException

```apex
@isTest
static void test_enforced_noEntityAccess_throwsNoAccessException() {
    User minAccessUser = getTestUser(MIN_ACCESS_USER);

    TestableDmlStrategy strategy = new TestableDmlStrategy();
    UoWContext ctx = new UoWContext();
    ctx.getFeatureSettings().setSecurityMode(UoWEnums.SecurityMode.ENFORCED);

    List<Account> accounts = new List<Account>{
        new Account(Name = 'Test Account')  // Valid data, but user has no access
    };

    // Act & Assert - Should throw NoAccessException
    Boolean exceptionThrown = false;
    Test.startTest();
    System.runAs(minAccessUser) {
        try {
            strategy.testEnforceSecurity(accounts, AccessType.CREATABLE, ctx);
        } catch (System.NoAccessException ex) {
            exceptionThrown = true;
        }
    }
    Test.stopTest();

    Assert.isTrue(exceptionThrown, 'Should throw NoAccessException for user without entity access');
}
```

### Legacy Test Pattern (Deprecated)

The previous pattern using Standard User profile does NOT work for FLS stripping tests because Standard User has full FLS access to standard Account fields:

```apex
// ❌ WRONG: Standard User has Industry field access - no stripping occurs
Profile limitedProfile = [SELECT Id FROM Profile WHERE Name = 'Standard User' LIMIT 1];
User limitedUser = new User(ProfileId = limitedProfile.Id, ...);

// ✅ CORRECT: Use Minimum Access profile + UoWCoreSecurityTest permission set
User partialAccessUser = UoWCoreTestDataFactory.createUserWithPartialFieldAccess();
```

---

## Security Anti-Patterns

### ❌ Anti-Pattern 1: Default Configuration with PERMISSIVE

```apex
// ❌ BAD: Default configuration set to PERMISSIVE
// UoWConfiguration__mdt.Default
// DmlSecurityMode__c: PERMISSIVE  // DANGEROUS!

// All transactions bypass security checks unless explicitly using a different config
```

### ❌ Anti-Pattern 2: Using Default Configuration Without Clarity

```apex
// ❌ BAD: No clarity on which configuration is being used
public void updateAccounts(List<Account> accounts) {
    UnitOfWork uow = new UnitOfWork('Default');
    // Using default configuration - but what security mode is it?
    // Always use named configurations for clarity

    uow.registerUpdate(accounts);
    uow.commitWork();
}

// ✅ GOOD: Explicit named configuration
public void updateAccounts(List<Account> accounts) {
    // Clearly uses SystemContext with documented PERMISSIVE mode
    UnitOfWork uow = new UnitOfWork('SystemContext');

    uow.registerUpdate(accounts);
    uow.commitWork();
}
```

### ❌ Anti-Pattern 3: Ignoring Security Warnings

```apex
// ❌ BAD: Ignoring stripped fields
UoWResult result = uow.commitWork();
// No check for security warnings!
```

---

## Next Steps

- [Policy System](Policy-System) - Custom policy infrastructure
- [Configuration Guide](Configuration-Guide) - Security settings
- [Best Practices](Best-Practices) - Security patterns
- [Troubleshooting](Troubleshooting) - Security issues

---

**Questions?** See [FAQ](FAQ) for security FAQs.

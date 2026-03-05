Complete guide to configuration-driven data masking in the UoW Transaction Orchestrator.

---

## Overview

The framework provides **configuration-driven data masking** for sensitive fields (PII, credit cards, SSN, etc.) using:
- **UoWDataMaskRule__mdt** - Custom metadata defining masking rules
- **UoWMaskingService** - Service that directly applies masking based on rules (no strategy pattern)
- **UoWConfiguration__mdt.EnableMasking__c** - Feature flag to enable/disable masking

---

## How It Works

<!-- TODO: Create data-masking-flow.svg diagram -->

**Flow:**
1. **Masking is triggered** by either:
   - `EnableMasking__c = true` in `UoWConfiguration__mdt` (automatic), or
   - A custom policy returning `PolicyAction.REQUIRE_MASKING` (programmatic)
2. **Framework** detects sensitive fields using `UoWMaskingService.detectFieldsToMask()`
3. **Framework** applies masking via `UoWMaskingService.applyMaskingToWorkItems()`
4. **Masking Rules** (`UoWDataMaskRule__mdt`) match fields by pattern/regex/classification
5. **Dual Storage**: Framework maintains 2 copies:
   - **Original**: Unmasked original data (for relationships, ID resolution)
   - **Fully Masked**: All detected sensitive fields masked (for audit/result/DML)
6. **DML** executes with masked data for detected sensitive fields
7. **Audit/Result** always shows masked data for detected sensitive fields

---

## Feature Flag

Masking behavior is controlled by `UoWConfiguration__mdt.EnableMasking__c`.

### Enable Masking

```
Label: Production Config
Configuration Name: Production_Config
Enable Masking: ☑
```

**Default:** `false` (disabled)

**Purpose**: Controls default/automatic masking behavior. Policies can override this setting.

| Priority | Control Method | Description |
|----------|---------------|-------------|
| **1. Highest** | Policy (`REQUIRE_MASKING`) | Policies enforce masking regardless of config |
| **2. Lowest** | Configuration (`EnableMasking__c`) | Default automatic masking behavior |

**Note**: When a policy returns `REQUIRE_MASKING`, masking is **always applied** regardless of the `EnableMasking__c` flag. This ensures governance requirements are enforced.

---

## Masking Modes

The framework supports 5 built-in masking modes (configured via `UoWDataMaskRule__mdt.MaskingStrategy__c`).

### FULL Masking

Replace entire value with asterisks.

```apex
Original: john.doe@example.com
Masked:   ***
```

**Configuration:**
Set `MaskingStrategy__c = 'FULL'` in `UoWDataMaskRule__mdt`.

### PARTIAL Masking

Show last N characters, mask the rest.

```apex
Original: 4111-1111-1111-1111
Masked:   ****-****-****-1111
```

**Configuration:**
Set `MaskingStrategy__c = 'PARTIAL'` and `MaskingOptions__c = '{"visibleCharacters": 4}'` in `UoWDataMaskRule__mdt`.

**Options** (in `MaskingOptions__c` JSON):
- `visibleCharacters` (Integer): Number of characters to show (default: 4)

### EMAIL Masking

Intelligently mask email addresses.

```apex
Original: john.doe@example.com
Masked:   j***@***.com
```

**Configuration:**
Set `MaskingStrategy__c = 'EMAIL'` in `UoWDataMaskRule__mdt`.

### HASH Masking

SHA-256 hash of value (truncated to 16 characters).

```apex
Original: 1990-05-15
Masked:   5d41402abc4b2195
```

**Configuration:**
Set `MaskingStrategy__c = 'HASH'` in `UoWDataMaskRule__mdt`.

### REDACT Masking

Set value to null (complete removal).

```apex
Original: sensitive-data
Masked:   null
```

**Configuration:**
Set `MaskingStrategy__c = 'REDACT'` in `UoWDataMaskRule__mdt`.

---

## Masking Rules

Configure masking rules via `UoWDataMaskRule__mdt`.

### Match Types

| Match Type | Description | Example |
|------------|-------------|---------|
| **EXACT_FIELD** | Exact field API name match (requires SObjectType + FieldApiName) | `Email`, `SSN__c` |
| **REGEX_PATTERN** | Regex value pattern (SObjectType optional) | `\b\d{3}-\d{2}-\d{4}\b` (SSN) |

### Built-in Masking Rules

#### Email Address

```
Label: Email Address
Match Type: EXACT_FIELD
Match Pattern: *Email*
Masking Strategy: EMAIL
Masking Options: {"preserveDomain": false}
SObject Type: [blank]
Sort Order: 10
```

**Effect:** Any field containing "Email" → `j***@***.com`

#### Phone Number

```
Label: Phone Number
Match Type: EXACT_FIELD
Match Pattern: *Phone*
Masking Strategy: PARTIAL
Masking Options: {"visibleCharacters": 4, "position": "end"}
SObject Type: [blank]
Sort Order: 20
```

**Effect:** `555-123-4567` → `***-4567`

#### US SSN (Regex)

```
Label: US SSN
Match Type: REGEX_PATTERN
Match Pattern: \b\d{3}-\d{2}-\d{4}\b
Masking Strategy: PARTIAL
Masking Options: {"visibleCharacters": 4, "position": "end"}
SObject Type: [blank]
Sort Order: 30
```

**Effect:** `123-45-6789` → `***-**-6789`

#### Credit Card (Regex)

```
Label: Credit Card Regex
Match Type: REGEX_PATTERN
Match Pattern: \b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b
Masking Strategy: PARTIAL
Masking Options: {"visibleCharacters": 4, "position": "end"}
SObject Type: [blank]
Sort Order: 40
```

**Effect:** `4111-1111-1111-1111` → `****-****-****-1111`

#### Date of Birth

```
Label: Date Of Birth
Match Type: EXACT_FIELD
Match Pattern: *Birth*Date*
Masking Strategy: HASH
Masking Options: {"hashLength": 12}
SObject Type: Contact
Sort Order: 50
```

**Effect:** `1990-05-15` → `5d41402abc4b`

---

## Field-Level Enforcement

The framework supports **field-level masking enforcement** via the `EnforceMaskedData__c` field on masking rules. This allows granular control over which fields store masked vs actual data in Salesforce.

### Enforcement Behavior

| EnforceMaskedData | DML Data | Platform Event Payload | Audit/Result | Plugin Access |
|-------------------|----------|------------------------|--------------|---------------|
| `false` (default) | **Actual** | **Actual** | **Masked** | **Masked** |
| `true` | **Masked** | **Masked** | **Masked** | **Masked** |

### Use Cases

#### Use Case 1: Email (Audit-Only Masking)

```
Label: Email Address
Match Type: EXACT_FIELD
Match Pattern: *Email*
Masking Strategy: EMAIL
Enforce Masked Data: ☐  (false - actual data in Salesforce)
```

**Result:**
- **Salesforce Database**: `john.doe@example.com` (actual)
- **Audit Logs**: `j***@***.com` (masked)
- **UoWResult**: `j***@***.com` (masked)
- **Plugins**: `j***@***.com` (masked)

**Why:** Email needed for communication, but audit trails shouldn't expose PII.

#### Use Case 2: Credit Card (Database Masking)

```
Label: Credit Card
Match Type: EXACT_FIELD
Match Pattern: *CreditCard*
Masking Strategy: PARTIAL
Masking Options: {"visibleCharacters": 4, "position": "end"}
Enforce Masked Data: ☑  (true - masked data in Salesforce)
```

**Result:**
- **Salesforce Database**: `****-****-****-1234` (masked)
- **Audit Logs**: `****-****-****-1234` (masked)
- **UoWResult**: `****-****-****-1234` (masked)
- **Plugins**: `****-****-****-1234` (masked)

**Why:** PCI compliance - actual credit card numbers must NEVER be stored unencrypted.

#### Use Case 3: Mixed Enforcement (Payment Object)

```apex
// Payment__c has two sensitive fields with different enforcement:

// Rule 1: Credit Card - Enforce in DB
Label: Credit Card Number
Match Pattern: CreditCardNumber__c
Masking Strategy: PARTIAL
Enforce Masked Data: ☑

// Rule 2: Billing Email - Audit only
Label: Billing Email
Match Pattern: BillingEmail__c
Masking Strategy: EMAIL
Enforce Masked Data: ☐
```

**Result:**
```apex
Payment__c payment = new Payment__c(
    CreditCardNumber__c = '4111-1111-1111-1111',
    BillingEmail__c = 'customer@example.com'
);
uow.registerInsert(payment);
uow.commitWork();

// Salesforce Database:
//   CreditCardNumber__c = '****-****-****-1111'  (MASKED)
//   BillingEmail__c = 'customer@example.com'      (ACTUAL)

// Audit Logs:
//   CreditCardNumber__c = '****-****-****-1111'  (MASKED)
//   BillingEmail__c = 'c***@***.com'             (MASKED)
```

### Dual Storage Architecture

The framework maintains **two copies** of record data:

1. **Original Records** (`records`)
   - Unmasked original data
   - Used for relationship resolution and ID population

2. **Fully Masked Records** (`fullyMaskedRecords`)
   - ALL detected sensitive fields masked
   - Used for audit logs, results, DML execution when masking enabled

### Configuration Example

```xml
<!-- UoWDataMaskRule__mdt -->
<CustomMetadata>
    <label>SSN Enforcement</label>
    <values>
        <field>MatchType__c</field>
        <value>EXACT_FIELD</value>
    </values>
    <values>
        <field>FieldApiName__c</field>
        <value>SSN__c</value>
    </values>
    <values>
        <field>MaskingStrategy__c</field>
        <value>PARTIAL</value>
    </values>
    <values>
        <field>MaskingOptions__c</field>
        <value>{"visibleCharacters": 4, "position": "end"}</value>
    </values>
    <values>
        <field>EnforceMaskedData__c</field>
        <value>true</value>
    </values>
    <values>
        <field>SObjectType__c</field>
        <value>Contact</value>
    </values>
</CustomMetadata>
```

### Platform Events

Platform Events respect field-level enforcement:

```apex
// Order_Event__e with enforcement rules
Order_Event__e event = new Order_Event__e(
    OrderNumber__c = 'ORD-12345',
    CustomerEmail__c = 'customer@example.com',  // Enforcement: false
    CreditCard__c = '4111-1111-1111-1111'      // Enforcement: true
);

uow.registerEvent(event);
uow.commitWork();

// EventBus.publish() receives:
//   OrderNumber__c = 'ORD-12345'              (no rule)
//   CustomerEmail__c = 'customer@example.com'  (actual - enforcement=false)
//   CreditCard__c = '****-****-****-1111'     (masked - enforcement=true)
```

### Best Practices

✅ **DO**:
- Set `EnforceMaskedData=true` for PCI/HIPAA regulated fields (credit cards, SSN)
- Set `EnforceMaskedData=false` for fields needed for business operations (email, phone)
- Document enforcement decisions in rule descriptions
- Test enforcement behavior before production deployment

❌ **DON'T**:
- Enforce masking on fields required for record matching/deduplication
- Use enforcement without understanding data recovery implications
- Change enforcement on existing data without migration plan

---

## Custom Policy Integration

The framework **does not ship any concrete policies** — only the policy infrastructure (`IPolicy`, `UoWBasePolicy`, `UoWPolicyRegistry`). You can build custom policies that trigger masking programmatically by returning `PolicyAction.REQUIRE_MASKING`.

### Example: PII Data Policy

Below is an example of a custom policy you could implement to detect PII and enforce masking:

```apex
public class PiiDataPolicy extends UoWBasePolicy {

    public override String getName() {
        return 'PiiDataPolicy';
    }

    public override UoWPolicyEvaluation.Evaluation evaluate(UoWContext ctx, UoWPlan plan, UoWResult result) {
        // Use the built-in masking service to detect sensitive fields
        Set<String> sensitiveFields = new Set<String>();
        for (UoWDmlWorkItem item : plan.getDmlWorkItems()) {
            if (!item.records.isEmpty()) {
                sensitiveFields.addAll(
                    UoWMaskingService.detectFieldsToMask(item.records, result)
                );
            }
        }

        if (!sensitiveFields.isEmpty()) {
            return createEvaluation(
                UoWEnums.PolicyAction.REQUIRE_MASKING,
                'PII detected in fields: ' + String.join(new List<String>(sensitiveFields), ', ')
            );
        }
        return createEvaluation(UoWEnums.PolicyAction.ALLOW, 'No PII detected');
    }
}
```

### Usage

```apex
UnitOfWork uow = new UnitOfWork('Default')
    .withPolicy(new PiiDataPolicy());

uow.registerInsert(new Contact(
    FirstName = 'John',
    LastName = 'Doe',
    Email = 'john.doe@example.com',  // PII - will be masked
    Phone = '555-1234'                // PII - will be masked
));

UoWResult result = uow.commitWork();
// Email: j***@***.com
// Phone: ***-1234
```

> **Note**: For most use cases, enabling `EnableMasking__c = true` in `UoWConfiguration__mdt` is sufficient. Custom policies are only needed when you require programmatic control over when masking is applied.

---

## Masking Service API

Use `UoWMaskingService` for programmatic masking.

### Apply Masking to Work Items

```apex
// Apply masking to all work items in plan
UoWMaskingService.MaskingResult maskResult = UoWMaskingService.applyMaskingToWorkItems(plan, result);
```

### Detect Fields to Mask

```apex
// Detect sensitive fields in a list of records
Set<String> fieldsToMask = UoWMaskingService.detectFieldsToMask(records, result);

// Detect sensitive fields in a single record
Set<String> sensitiveFields = UoWMaskingService.detectSensitiveFields(record);
```

### Mask Single Field

```apex
String masked = UoWMaskingService.maskField(
    Account.SObjectType,
    'Industry',
    'Technology'
);
```

### Mask Multiple Fields

```apex
Contact con = new Contact(
    Email = 'john.doe@example.com',
    Phone = '555-1234'
);

Set<String> fieldsToMask = new Set<String>{'Email', 'Phone'};

Contact masked = (Contact) UoWMaskingService.maskRecord(con, fieldsToMask);

System.debug(masked.Email); // j***@***.com
System.debug(masked.Phone); // ***-1234
```

---

## Masking Patterns

### Pattern 1: Email Masking

```apex
// Configuration
Match Type: EXACT_FIELD
Match Pattern: *Email*
Masking Strategy: EMAIL

// Example
Contact con = new Contact(Email = 'john.doe@example.com');
// Masked: j***@***.com
```

### Pattern 2: Phone Masking

```apex
// Configuration
Match Type: EXACT_FIELD
Match Pattern: *Phone*
Masking Strategy: PARTIAL
Masking Options: {"visibleCharacters": 4, "position": "end"}

// Example
Contact con = new Contact(Phone = '555-123-4567');
// Masked: ***-4567
```

### Pattern 3: SSN Masking (Regex)

```apex
// Configuration
Match Type: REGEX_PATTERN
Match Pattern: \b\d{3}-\d{2}-\d{4}\b
Masking Strategy: PARTIAL
Masking Options: {"visibleCharacters": 4, "position": "end"}

// Example
Contact con = new Contact(SSN__c = '123-45-6789');
// Masked: ***-**-6789
```

### Pattern 4: Credit Card Masking

```apex
// Configuration
Match Type: REGEX_PATTERN
Match Pattern: \b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b
Masking Strategy: PARTIAL
Masking Options: {"visibleCharacters": 4, "position": "end"}

// Example
Payment__c payment = new Payment__c(CreditCard__c = '4111-1111-1111-1111');
// Masked: ****-****-****-1111
```

---

## Best Practices

### ✅ DO

- **Enable masking in production** for PII protection
- **Create specific rules** for your organization's sensitive fields
- **Test masking rules** before enabling in production
- **Use regex patterns** for value-based detection (SSN, credit card)
- **Document masking rules** in custom metadata descriptions

### ❌ DON'T

- **Mask all fields** - Be selective about what requires masking
- **Use FULL masking for searchable fields** - Use PARTIAL or HASH instead
- **Bypass masking** without justification
- **Hardcode masking logic** - Use configuration-driven rules

---

## Testing Masking

### Test Audit-Only Masking (EnforceMaskedData = false)

```apex
@isTest
static void test_auditOnlyMasking_storesActualMasksAudit() {
    // Masking Rule: Email with EnforceMaskedData = false
    // UoWConfiguration__mdt: EnableMasking = true

    UnitOfWork uow = new UnitOfWork('Default');
    Contact con = new Contact(
        FirstName = 'John',
        LastName = 'Doe',
        Email = 'john.doe@example.com'
    );
    uow.registerInsert(con);

    Test.startTest();
    UoWResult result = uow.commitWork();
    Test.stopTest();

    // Assert: Salesforce stores ACTUAL email
    Contact inserted = [SELECT Email FROM Contact WHERE Id = :con.Id];
    Assert.areEqual('john.doe@example.com', inserted.Email, 'Salesforce should store actual email');

    // Assert: Result shows MASKED email
    UoWDmlWorkItem workItem = result.getWorkItems()[0];
    SObject maskedRecord = workItem.records[0];
    Assert.isTrue(((String)maskedRecord.get('Email')).contains('***'), 'Result should show masked email');
}
```

### Test Database Enforcement (EnforceMaskedData = true)

```apex
@isTest
static void test_databaseEnforcement_storesMaskedData() {
    // Masking Rule: SSN__c with EnforceMaskedData = true
    // UoWConfiguration__mdt: EnableMasking = true

    UnitOfWork uow = new UnitOfWork('Default');
    Contact con = new Contact(
        FirstName = 'John',
        LastName = 'Doe',
        SSN__c = '123-45-6789'
    );
    uow.registerInsert(con);

    Test.startTest();
    UoWResult result = uow.commitWork();
    Test.stopTest();

    // Assert: Salesforce stores MASKED SSN
    Contact inserted = [SELECT SSN__c FROM Contact WHERE Id = :con.Id];
    Assert.isTrue(inserted.SSN__c.contains('***'), 'Salesforce should store masked SSN');
    Assert.areEqual('***-**-6789', inserted.SSN__c, 'Should match PARTIAL masking with last 4');

    // Assert: Result also shows MASKED SSN
    UoWDmlWorkItem workItem = result.getWorkItems()[0];
    SObject maskedRecord = workItem.records[0];
    Assert.areEqual('***-**-6789', maskedRecord.get('SSN__c'), 'Result should show masked SSN');
}
```

### Test Mixed Enforcement

```apex
@isTest
static void test_mixedEnforcement_handlesMultipleFields() {
    // Masking Rules:
    //   - Email: EnforceMaskedData = false
    //   - SSN__c: EnforceMaskedData = true

    UnitOfWork uow = new UnitOfWork('Default');
    Contact con = new Contact(
        FirstName = 'John',
        LastName = 'Doe',
        Email = 'john.doe@example.com',
        SSN__c = '123-45-6789'
    );
    uow.registerInsert(con);

    Test.startTest();
    UoWResult result = uow.commitWork();
    Test.stopTest();

    // Assert: Salesforce has ACTUAL email, MASKED SSN
    Contact inserted = [SELECT Email, SSN__c FROM Contact WHERE Id = :con.Id];
    Assert.areEqual('john.doe@example.com', inserted.Email, 'Email should be actual');
    Assert.areEqual('***-**-6789', inserted.SSN__c, 'SSN should be masked');

    // Assert: Result shows BOTH masked
    UoWDmlWorkItem workItem = result.getWorkItems()[0];
    SObject maskedRecord = workItem.records[0];
    Assert.isTrue(((String)maskedRecord.get('Email')).contains('***'), 'Result email should be masked');
    Assert.areEqual('***-**-6789', maskedRecord.get('SSN__c'), 'Result SSN should be masked');
}
```

### Test Platform Event Enforcement

```apex
@isTest
static void test_platformEventEnforcement_publishesMaskedData() {
    // Masking Rule: CreditCard__c with EnforceMaskedData = true

    UnitOfWork uow = new UnitOfWork('Default');
    Order_Event__e event = new Order_Event__e(
        OrderNumber__c = 'ORD-12345',
        CreditCard__c = '4111-1111-1111-1111'
    );
    uow.registerEvent(event);

    Test.startTest();
    UoWResult result = uow.commitWork();
    Test.stopTest();

    // Platform Event published with masked credit card
    // (In test context, verify through result)
    UoWEventWorkItem workItem = result.getEventWorkItems()[0];
    SObject publishedEvent = workItem.getPublishEvents()[0];
    Assert.areEqual('****-****-****-1111', publishedEvent.get('CreditCard__c'), 'Event should publish masked card');
}
```

---

## Troubleshooting

### Issue: Masking Not Applied

**Diagnosis:**
1. Check feature flag: `Enable Masking = true`?
2. Check masking rules exist: Query `UoWDataMaskRule__mdt`
3. Check masking rules are active: `IsActive__c = true`?
4. Check field matches rule: Pattern correct?

**Solution:**
```apex
// Check if masking enabled
Boolean enabled = ctx.getFeatureSettings().enableMasking;
System.debug('Masking Enabled: ' + enabled);

// Check masking rules
List<UoWDataMaskRule__mdt> rules = [
    SELECT DeveloperName, MatchPattern__c, MaskingStrategy__c
    FROM UoWDataMaskRule__mdt
];
System.debug('Masking Rules: ' + rules);
```

### Issue: Wrong Masking Strategy Applied

**Diagnosis:** Check rule sort order - lower values execute first.

**Solution:** Adjust `Sort Order` in `UoWDataMaskRule__mdt`.

---

## Next Steps

- [Policy System](Policy-System) - Custom policy infrastructure
- [Configuration Guide](Configuration-Guide) - Masking rules setup
- [Security](Security) - Security enforcement

---

**Questions?** See [FAQ](FAQ) for masking FAQs.

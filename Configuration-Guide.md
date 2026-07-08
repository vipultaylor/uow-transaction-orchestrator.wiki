Complete guide to configuring the UoW Transaction Orchestrator framework using custom metadata.

---

## Overview

The framework uses **5 custom metadata types** for configuration:

| Metadata Type | Purpose | Scope |
|---------------|---------|-------|
| `UoWConfiguration__mdt` | Global feature flags and thresholds | Framework-wide |
| `UoWObjectSetting__mdt` | Per-object overrides (security mode, DML strategy) | Per SObject |
| `UoWPluginSetting__mdt` | Plugin registration and execution order | Framework-wide |
| `UoWPolicySetting__mdt` | Policy registration and evaluation order | Framework-wide |
| `UoWDataMaskRule__mdt` | Data masking rules for sensitive fields | Framework-wide |

---

## UoWConfiguration__mdt

Master configuration for feature flags, security modes, and thresholds.

### Creating a Configuration

1. **Navigate to Setup** > Custom Metadata Types > UoWConfiguration > Manage Records
2. **Click "New"**
3. **Enter Configuration Details:**

| Field | Type | Description | Default | Example |
|-------|------|-------------|---------|---------|
| **Label** | Text | Display name | - | `Production Config` |
| **Configuration Name** | Text | Developer name | - | `Production_Config` |

---

### Security & DML Settings

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **DML Security Mode** | Picklist | CRUD/FLS enforcement mode | `ENFORCED` |
| **Enable Masking** | Checkbox | Enable PII data masking | `false` |
| **Enable Transaction Savepoints** | Checkbox | Enable rollback capability via savepoints | `true` |

**DML Security Mode Values:**

| Value | Behavior | Use Case |
|-------|----------|----------|
| `ENFORCED` | Uses `Security.stripInaccessible()` before DML | User context (default, recommended) |
| `PERMISSIVE` | Direct DML without security checks | System context (scheduled jobs, triggers) |

**Example - Security Configuration:**
```
# Production (secure by default)
DML Security Mode: ENFORCED
Enable Masking: ☑

# System Context (for scheduled jobs)
DML Security Mode: PERMISSIVE
Enable Masking: ☐
```

**See Also:** [Security](Security) for complete CRUD/FLS enforcement guide.

---

### Feature Flags

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **Enable Tracing** | Checkbox | Enable OpenTelemetry distributed tracing | `false` |
| **Rethrow Transaction Exceptions** | Checkbox | Re-throw exceptions at end of commitWork() on failure | `false` |

**Enable Tracing Details:**
When enabled, the framework captures distributed trace data following [OpenTelemetry](https://opentelemetry.io) standards:
- **Spans**: Units of work with timing information (e.g., "Policy Evaluation", "DML Execution")
- **Span Events**: Instant event markers within spans (e.g., "Policy Evaluated", "Record Inserted")
- **Attributes**: OTel semantic conventions (e.g., `db.operation`, `db.sobject`, `record.count`)
- **Export**: JSON export compatible with APM tools (Datadog, New Relic, Honeycomb)

**Performance Impact:** Minimal (<5% overhead). Tracing adds lightweight instrumentation for production observability.

**Runtime Override:** You can override this setting per-transaction using `.enableTracing()` or `.disableTracing()`:

```apex
// Force tracing on regardless of configuration
UnitOfWork uow = new UnitOfWork('Default')
    .enableTracing();  // Overrides EnableTracing__c

// Force tracing off regardless of configuration
UnitOfWork uow = new UnitOfWork('Default')
    .disableTracing();  // Overrides EnableTracing__c
```

**Recommended Configuration:**
```
Label: Production Config
Enable Tracing: ☐  ← Disabled by default (enable selectively via .enableTracing())

Label: Development Config
Enable Tracing: ☑  ← Enabled for debugging
```

**Example:**
```
Label: Production Config
DML Security Mode: ENFORCED
Enable Masking: ☑
Enable Tracing: ☐  ← Disabled (use runtime control for troubleshooting)
Enable Transaction Savepoints: ☑
```

**See Also:** [OpenTelemetry Integration](OpenTelemetry-Integration) for runtime control and APM tool setup.

**Rethrow Transaction Exceptions Details:**
Controls whether exceptions caught during transaction execution are re-thrown at the transaction boundary.

**When Enabled (`true`)**:
- Exceptions are re-thrown at the end of `commitWork()` after finalization
- Allows caller to catch exceptions for retry logic or integration scenarios
- Transaction Finalizer receives exception via `FinalizerContext.getException()`
- Suitable for testing scenarios where exception propagation is needed

**When Disabled (`false` - default)**:
- Exceptions are captured in result without re-throwing
- Transaction completes gracefully with `result.transactionStatus` = FAILED or ROLLED_BACK
- Errors available in `result.errors` collection
- Transaction Finalizer receives result with errors (via `UoWQueueable.getFinalizerResult()`)
- Suitable for async scenarios where graceful completion is preferred
- Suitable for user-facing transactions with result-based error handling

**Use Cases:**

| Scenario | Recommended Setting | Rationale |
|----------|-------------------|-----------|
| Async jobs (default) | `false` | Graceful completion allows Transaction Finalizer to log errors |
| User-facing transactions | `false` | Result-based error handling provides better UX |
| Integration/retry logic | `true` | Caller can catch exception and retry with backoff |
| Testing with Finalizer | `true` | Exception propagation allows test verification |

**Example:**
```
Label: Production Async Config
Rethrow Transaction Exceptions: ☐  ← Disabled for graceful async error handling

Label: Integration Config
Rethrow Transaction Exceptions: ☑  ← Enabled for retry logic

Label: Test Config
Rethrow Transaction Exceptions: ☑  ← Enabled for exception-based testing
```

### Risk Thresholds

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **Risk Low Threshold** | Number | Low risk ceiling | `25` |
| **Risk Medium Threshold** | Number | Medium risk ceiling | `50` |
| **Risk High Threshold** | Number | High risk ceiling | `75` |
| **Risk Critical Threshold** | Number | Critical risk ceiling | `100` |
| **Risk Approval Threshold** | Number | Score requiring approval | `50` |
| **Risk Block Threshold** | Number | Score blocking execution | `75` |

**How Risk Thresholds Work:**
- Score 0-24 = LOW (auto-execute)
- Score 25-49 = MEDIUM (auto-execute)
- Score 50-74 = HIGH (requires approval if >= Risk Approval Threshold)
- Score 75+ = CRITICAL (blocked if >= Risk Block Threshold)

**Example:**
```
Risk Low Threshold: 25
Risk Medium Threshold: 50
Risk High Threshold: 75
Risk Critical Threshold: 100
Risk Approval Threshold: 50    ← HIGH risk requires approval
Risk Block Threshold: 75        ← CRITICAL risk blocked
```

### Governor Limit Thresholds (%)

Percentage of governor limit that triggers warnings.

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **DML Threshold** | Number | DML statements threshold % | `80` |
| **CPU Threshold** | Number | CPU time threshold % | `80` |
| **Heap Threshold** | Number | Heap size threshold % | `80` |
| **SOQL Threshold** | Number | SOQL queries threshold % | `80` |

**Example:**
```
DML Threshold: 80     ← Warn at 120/150 DML (80%)
CPU Threshold: 80     ← Warn at 8000ms/10000ms (80%)
Heap Threshold: 80    ← Warn at 4.8MB/6MB (80%)
SOQL Threshold: 80    ← Warn at 80/100 SOQL (80%)
```

### Batch Settings

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **DML Batch Size** | Number | Records per DML batch | `200` |
| **Event Batch Size** | Number | Events per publish batch | `100` |
| **Max DML Batch Size** | Number | Maximum batch size | `10000` |

### Approval Settings

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **Approval Channel Class Name** | Text | IApprovalChannel implementation | - |
| **Approval Timeout Minutes** | Number | Minutes before timeout | `1440` (24h) |
| **Confidence Threshold** | Number | Agent confidence threshold | `70` |

### Channel Settings

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **Event Channel Class Name** | Text | IEventChannel implementation | `UoWDefaultPlatformEventChannel` |
| **Notification Channel Class Name** | Text | INotificationChannel implementation | `UoWDefaultNotificationChannel` |
| **Flow Channel Class Name** | Text | IFlowChannel implementation | `UoWDefaultFlowChannel` |
| **Event Publish Failure Handler Class Name** | Text | IEventPublishFailureHandler implementation | - |
| **Transaction Finalizer Class Name** | Text | ITransactionFinalizer implementation | - |

**Event Publish Failure Handler Details:**
Handles asynchronous platform event delivery failures. When `EventBus.publish()` succeeds synchronously but events fail to deliver after commit, the configured handler is invoked in a **separate transaction** via `EventBus.EventPublishFailureCallback`.

**Key Characteristics:**
- **Optional** - No default implementation in core. If not configured, failures are still logged via `System.debug`
- **Separate transaction** - Handler has fresh governor limits and no access to the original transaction state
- **Primitives only** - Only correlationId, transactionId, workId, and event counts are available (stored as primitives for safe platform serialization)

**Use Cases:**
- Persist failure records for admin visibility (`UoWEventPublishFailure__c` via audit package)
- Send alerts when critical events fail delivery
- Track failure rates for monitoring dashboards

**Audit Package Implementation:**
The `uow-audit` package provides `UoWEventPublishFailureHandler` which creates `UoWEventPublishFailure__c` records:

```
Event Publish Failure Handler Class Name: UoWEventPublishFailureHandler
```

**Runtime Override:**
```apex
UnitOfWork uow = new UnitOfWork('Default')
    .withEventPublishFailureHandler(new MyEventPublishFailureHandler());
```

**See Also:** [Extending Framework](Extending-Framework#custom-event-publish-failure-handlers) for implementation guide.

**Transaction Finalizer Details:**
The Transaction Finalizer leverages Salesforce's native Transaction Finalizers platform capability (introduced in Winter '22). Finalizers are **guaranteed to execute** even on unhandled exceptions, providing reliable async error handling.

**Key Benefits:**
- Platform-native guarantee of execution (unlike custom patterns)
- Handles both success and failure scenarios
- Access to `FinalizerContext` with exception details and parent job result
- Access to UoW state via `UoWQueueable.getFinalizerContext()` and `UoWQueueable.getFinalizerResult()`

**Use Cases:**
- Log async errors to Platform Events for APM integration
- Store async results in Custom Objects for audit trail
- Integration with external logging systems (Splunk, Datadog, etc.)
- Guaranteed cleanup or notification on async completion

**Runtime Override:**
```apex
// Override via fluent API
UnitOfWork uow = new UnitOfWork('Default')
    .withTransactionFinalizer(new MyTransactionFinalizer());
```

**Example Implementation:**
```apex
public class MyTransactionFinalizer implements UoWInterfaces.ITransactionFinalizer {
    public String getName() { return 'MyTransactionFinalizer'; }

    public void execute(FinalizerContext fc) {
        UoWContext ctx = UoWQueueable.getFinalizerContext();
        UoWResult result = UoWQueueable.getFinalizerResult();

        if (fc.getResult() == ParentJobResult.SUCCESS) {
            // Handle success
        } else {
            // Handle failure - check fc.getException()
        }
    }
}
```

**See Also:** [Extending Framework](Extending-Framework) for ITransactionFinalizer implementation guide.

### Callout Settings

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **Callout Timeout Ms** | Number | HTTP timeout in milliseconds | `120000` (2 min) |

### Audit Settings

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **Audit Storage Mode** | Picklist | Storage target for audit records | `CUSTOM_OBJECT` |
| **Audit Retention Days** | Number | Days to retain audit records | `90` |

**Audit Storage Mode Values:**

| Value | Description |
|-------|-------------|
| **CUSTOM_OBJECT** | Standard custom objects (UoWAuditTransaction__c, UoWAuditWorkItem__c) - Default |
| **BIG_OBJECT** | Denormalized Big Object (UoWAuditHistory__b) for high-volume storage |
| **PLATFORM_EVENT** | Events only, no persistence (for external subscribers) |
| **EXTERNAL** | Future: External system callout |
| **NONE** | Disable audit completely |

**Storage Mode Details:**

**CUSTOM_OBJECT (Default)**:
- Creates parent `UoWAuditTransaction__c` and child `UoWAuditWorkItem__c` records
- Full SOQL query flexibility
- Supports triggers, formulas, record pages
- Best for: Standard compliance with < 1M records

**BIG_OBJECT**:
- Creates denormalized `UoWAuditHistory__b` records
- Each work item contains embedded transaction context
- Uses `Database.insertAsync()` for performance
- Compound index: `CorrelationId__c` + `Sequence__c` + `CreatedTimestamp__c`
- **Note**: DateTime fields cannot be filtered in Big Object SOQL (cleanup uses Apex filtering)
- Best for: High-volume audit (millions/billions of records), long-term retention

**PLATFORM_EVENT**:
- Publishes `UoWAuditEvent__e` events only
- No persistence in Salesforce
- External systems subscribe to events
- Best for: External APM tools (Datadog, Splunk, New Relic)

**Example Configurations:**

```
# Production - Standard audit
Label: Production Config
Audit Storage Mode: CUSTOM_OBJECT
Audit Retention Days: 90

# High-Volume - Big Object storage
Label: High Volume Config
Audit Storage Mode: BIG_OBJECT
Audit Retention Days: 365

# External Integration - Events only
Label: External APM Config
Audit Storage Mode: PLATFORM_EVENT
Audit Retention Days: [ignored - no persistence]

# Performance-Critical - Disable audit
Label: Batch Processing Config
Audit Storage Mode: NONE
```

**Retention Management:**

For CUSTOM_OBJECT mode, schedule the archival job:
```apex
// Schedule daily PURGE at 2 AM (default)
UoWAuditArchivalJob.scheduleDaily();

// Schedule daily ARCHIVE (move to Big Object) at 2 AM
UoWAuditArchivalJob.scheduleDaily('0 0 2 * * ?', UoWAuditArchivalJob.ArchivalMode.ARCHIVE);

// Execute PURGE immediately
UoWAuditArchivalJob.executePurgeNow();

// Execute ARCHIVE immediately (move to Big Object)
UoWAuditArchivalJob.executeArchiveNow();
```

**Note**: Big Object cleanup is **NOT provided by the framework**. Users should implement their own Big Object retention strategy if needed.

**See Also:** [Audit System](Audit-System) for complete audit architecture and data model.

---

## UoWObjectSetting__mdt

Per-object configuration overrides.

### Use Cases

1. **Override Security Mode** - Use PERMISSIVE mode for specific objects
2. **Custom DML Strategy** - Use custom strategy for specific SObject type
3. **Special Handling** - Object-specific batch sizes or behavior

### Creating an Object Setting

1. **Navigate to Setup** > Custom Metadata Types > UoWObjectSetting > Manage Records
2. **Click "New"**
3. **Enter Object Configuration:**

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| **Label** | Text | Display name | `Account Settings` |
| **Object Setting Name** | Text | Developer name | `Account_Settings` |
| **SObject API Name** | Text | SObject type | `Account` |
| **DML Security Mode** | Picklist | ENFORCED/PERMISSIVE | `PERMISSIVE` |
| **DML Strategy Class Name** | Text | Custom strategy class | `CustomAccountStrategy` |
| **DML Batch Size** | Number | Custom batch size | `500` |

### Example: Permissive Mode for Account

```
Label: Account Settings
SObject API Name: Account
DML Security Mode: PERMISSIVE
DML Strategy Class Name: [blank]
DML Batch Size: [blank]
```

**Effect:** Account DML bypasses CRUD/FLS checks, uses framework default strategy.

### Example: Custom Strategy for Contact

```
Label: Contact Custom Strategy
SObject API Name: Contact
DML Security Mode: [blank - inherits global]
DML Strategy Class Name: CustomContactDmlStrategy
DML Batch Size: 100
```

**Effect:** Contact DML uses custom strategy with 100-record batches.

### Audit Sampling (per object)

Control how many records are captured in work item snapshots — and therefore how many appear in the
[Record Audit Activity](Audit-System#record-audit-activity) reverse lookup — per SObject type.

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **Audit Sample Size** | Number | Max records captured per work item snapshot | `5` |
| **Audit Sample Strategy** | Picklist | Which records to capture | `FIRST_N` |

**Audit Sample Strategy Values:**

| Value | Description |
|-------|-------------|
| **FIRST_N** | First N records (default) |
| **LAST_N** | Last N records |
| **RANDOM** | Random sample of N records |
| **NONE** | **No record capture** — disables snapshots *and* the record-index reverse lookup for this object |

> **Note:** Failed records are always prioritised in the sample (error-priority), **except** when the
> strategy is `NONE`, which captures nothing at all. `NONE` is the per-object off-switch for record
> capture; it also empties the Work Item snapshot viewers for that object.

### Example: Disable record capture for a high-volume object

```
Label: Ledger Entry - No Capture
SObject API Name: LedgerEntry__c
Audit Sample Strategy: NONE
```

**Effect:** `LedgerEntry__c` DML is still audited at the transaction/work-item level, but no per-record
snapshots or reverse-lookup index rows are created — keeping storage flat for very high-volume objects.

---

## UoWPluginSetting__mdt

Register plugins for lifecycle hooks.

### Creating a Plugin Setting

1. **Navigate to Setup** > Custom Metadata Types > UoWPluginSetting > Manage Records
2. **Click "New"**
3. **Enter Plugin Configuration:**

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| **Label** | Text | Display name | `Audit Plugin` |
| **Plugin Setting Name** | Text | Developer name | `Audit_Plugin` |
| **Plugin Class Name** | Text | IPlugin implementation | `UoWAuditPlugin` |
| **Is Enabled** | Checkbox | Enable plugin | `☑` |
| **Execution Order** | Number | Execution priority (lower first) | `10` |
| **Is Critical** | Checkbox | Abort on plugin failure | `☑` |
| **Settings** | Long Text Area | JSON configuration | `{"auditLevel": "FULL"}` |

### Built-in Plugins

#### Audit Plugin

```
Label: Audit Plugin
Plugin Class Name: UoWAuditPlugin
Is Enabled: ☑
Execution Order: 10
Is Critical: ☑
Settings:
{
  "auditLevel": "FULL",
  "captureGovernorLimits": true,
  "captureStackTraces": true
}
```

#### Idempotency Plugin

```
Label: Idempotency Plugin
Plugin Class Name: UoWIdempotencyPlugin
Is Enabled: ☑
Execution Order: 5
Is Critical: ☐
Settings:
{
  "ttlHours": 24,
  "enableDeduplication": true
}
```

### Custom Plugin Example

```
Label: Slack Notification Plugin
Plugin Class Name: SlackNotificationPlugin
Is Enabled: ☑
Execution Order: 50
Is Critical: ☐
Settings:
{
  "webhookUrl": "{{$Credential.Slack_Webhook}}",
  "channel": "#uow-alerts",
  "notifyOn": ["ERROR", "HIGH_RISK"]
}
```

---

## UoWPolicySetting__mdt

Register policies for governance evaluation.

### Creating a Policy Setting

1. **Navigate to Setup** > Custom Metadata Types > UoWPolicySetting > Manage Records
2. **Click "New"**
3. **Enter Policy Configuration:**

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| **Label** | Text | Display name | `CRUD/FLS Policy` |
| **Policy Setting Name** | Text | Developer name | `CRUD_FLS_Policy` |
| **Policy Class Name** | Text | IPolicy implementation | `MyCrudFlsPolicy` |
| **Is Enabled** | Checkbox | Enable policy | `☑` |
| **Evaluation Order** | Number | Evaluation priority (lower first) | `10` |
| **Settings** | Long Text Area | JSON configuration | `{"strictMode": true}` |

### Example Policies

> **Note**: The framework **does not ship any concrete policies** — only the infrastructure (`IPolicy`, `UoWBasePolicy`, `UoWPolicyRegistry`). Below are examples of custom policies you could implement and register.

#### CRUD/FLS Policy (Example)

```
Label: CRUD/FLS Policy
Policy Class Name: MyCrudFlsPolicy
Is Enabled: ☑
Evaluation Order: 10
Settings:
{
  "strictMode": true,
  "denyOnViolation": false
}
```

#### PII Data Policy (Example)

```
Label: PII Data Policy
Policy Class Name: MyPiiDataPolicy
Is Enabled: ☑
Evaluation Order: 30
Settings:
{
  "autoMask": true,
  "bulkPiiThreshold": 10
}
```
- `denyUnmaskedPii`: Block unmasked PII operations

---

## UoWDataMaskRule__mdt

Define data masking rules for sensitive fields.

### Creating a Masking Rule

1. **Navigate to Setup** > Custom Metadata Types > UoWDataMaskRule > Manage Records
2. **Click "New"**
3. **Enter Masking Rule:**

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| **Label** | Text | Display name | `Email Address` |
| **Mask Rule Name** | Text | Developer name | `Email_Address` |
| **Match Type** | Picklist | How to match fields | `EXACT_FIELD` |
| **Match Pattern** | Text | Pattern to match | `*Email*` |
| **Masking Strategy** | Picklist | Masking method | `EMAIL` |
| **Masking Options** | Long Text Area | JSON options | `{"preserveDomain": false}` |
| **SObject Type** | Text | Target object (optional) | `Contact` |
| **Sort Order** | Number | Execution priority | `10` |

### Match Types

| Match Type | Description | Example Pattern |
|------------|-------------|-----------------|
| **EXACT_FIELD** | Exact field API name match (requires SObjectType + FieldApiName) | `Email`, `Phone`, `SSN__c` |
| **REGEX_PATTERN** | Regex value match (SObjectType optional) | `\b\d{3}-\d{2}-\d{4}\b` (SSN) |

### Masking Strategies

| Strategy | Description | Example |
|----------|-------------|---------|
| **FULL** | Replace with asterisks | `john.doe@example.com` → `***` |
| **PARTIAL** | Show last N characters | `john.doe@example.com` → `***m.com` |
| **EMAIL** | Mask email intelligently | `john.doe@example.com` → `j***@***.com` |
| **HASH** | SHA-256 hash (truncated) | `john.doe@example.com` → `5d41402abc4b` |
| **REDACT** | Set to null | `john.doe@example.com` → `null` |
| **CUSTOM** | Custom masking strategy | Defined by custom class |

### Built-in Masking Rules

#### Email Address

```
Label: Email Address
Match Type: EXACT_FIELD
Match Pattern: *Email*
Masking Strategy: EMAIL
Masking Options:
{
  "preserveDomain": false
}
SObject Type: [blank - all objects]
Sort Order: 10
```

**Effect:** Any field containing "Email" masked as `j***@***.com`

#### Phone Number

```
Label: Phone Number
Match Type: EXACT_FIELD
Match Pattern: *Phone*
Masking Strategy: PARTIAL
Masking Options:
{
  "visibleCharacters": 4,
  "position": "end"
}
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
Masking Options:
{
  "visibleCharacters": 4,
  "position": "end"
}
SObject Type: [blank]
Sort Order: 30
```

**Effect:** `123-45-6789` → `***-**-6789`

#### Credit Card

```
Label: Credit Card Regex
Match Type: REGEX_PATTERN
Match Pattern: \b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b
Masking Strategy: PARTIAL
Masking Options:
{
  "visibleCharacters": 4,
  "position": "end"
}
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
Masking Options:
{
  "hashLength": 12
}
SObject Type: Contact
Sort Order: 50
```

**Effect:** `1990-05-15` → `5d41402abc4b` (SHA-256 truncated)

---

## Configuration Best Practices

### 1. Use Named Configurations

Create named configurations for different environments:

```
Development_Config   - Permissive mode, tracing enabled
Test_Config          - Enforced mode, tracing enabled
Production_Config    - Enforced mode, masking enabled, tracing disabled
```

### 2. Start with Default Configuration

```apex
// Framework uses "Default" if no name specified
UnitOfWork uow = new UnitOfWork('Default'); // Uses "Default" configuration

// Explicit configuration
UnitOfWork uow = new UnitOfWork('Production_Config');
```

### 3. Object-Specific Overrides

Use `UoWObjectSetting__mdt` sparingly for justified exceptions:

**Good Use Cases:**
- System administrator context requiring PERMISSIVE mode
- High-volume objects needing custom batch sizes
- Objects with specialized DML logic (custom strategies)

**Avoid:**
- Bypassing security for convenience
- Overriding settings without documentation

### 4. Policy Evaluation Order

Order policies by dependency:

```
10 - Security policies      (e.g., CRUD/FLS validation)
15 - DML safety policies    (e.g., mixed DML detection)
20 - Limit policies         (e.g., governor limit checks)
30 - Data policies          (e.g., PII detection, masking)
40 - Business rule policies (custom domain rules)
```

**Lower numbers evaluate first.**

### 5. Plugin Execution Order

Order plugins by criticality:

```
5  - Idempotency Plugin   (deduplication)
10 - Audit Plugin         (observability)
20 - Validation Plugin    (custom validation)
50 - Notification Plugin  (non-critical alerts)
```

**Critical plugins (`Is Critical: true`) abort on failure.**

### 6. Masking Rule Priority

Order masking rules from specific to general:

```
10 - Exact field matches (EXACT_FIELD)
20 - SObject-specific rules
30 - Regex patterns (REGEX_PATTERN)
40 - Field name wildcards (EXACT_FIELD)
50 - Data classification
```

**Lower sort orders execute first.**

### 7. Risk Threshold Tuning

Start conservative, adjust based on monitoring:

```
# Conservative (default)
Risk Approval Threshold: 50    ← Most HIGH risk requires approval
Risk Block Threshold: 75       ← CRITICAL blocked

# Moderate
Risk Approval Threshold: 60
Risk Block Threshold: 85

# Aggressive
Risk Approval Threshold: 70
Risk Block Threshold: 95
```

### 8. Governor Limit Thresholds

Set based on transaction complexity:

```
# Conservative (default)
DML Threshold: 80%
CPU Threshold: 80%
Heap Threshold: 80%
SOQL Threshold: 80%

# High-volume transactions
DML Threshold: 60%
CPU Threshold: 70%
Heap Threshold: 70%
SOQL Threshold: 60%
```

---

## Configuration Examples

### Example 1: Production Configuration

```
Label: Production Config
Configuration Name: Production_Config

# Security
DML Security Mode: ENFORCED
Enable Masking: ☑
Enable Tracing: ☐
Enable Transaction Savepoints: ☑

# Risk Thresholds
Risk Approval Threshold: 50
Risk Block Threshold: 75

# Governor Limits
DML Threshold: 80
CPU Threshold: 80
Heap Threshold: 80
SOQL Threshold: 80

# Batch Sizes
DML Batch Size: 200
Event Batch Size: 100
Max DML Batch Size: 10000

# Approval
Approval Channel Class Name: UoWSalesforceApprovalChannel
Approval Timeout Minutes: 1440
Confidence Threshold: 70
```

### Example 2: Development Configuration

```
Label: Development Config
Configuration Name: Development_Config

# Security - More permissive for development
DML Security Mode: PERMISSIVE
Enable Masking: ☐
Enable Tracing: ☑
Enable Transaction Savepoints: ☑

# Risk Thresholds - Higher for dev
Risk Approval Threshold: 75
Risk Block Threshold: 95

# Governor Limits - Tighter for dev testing
DML Threshold: 60
CPU Threshold: 70
Heap Threshold: 70
SOQL Threshold: 60

# Batch Sizes - Smaller for dev
DML Batch Size: 100
Event Batch Size: 50
```

### Example 3: High-Security Environment

```
Label: High Security Config
Configuration Name: High_Security_Config

# Security - Strictest settings
DML Security Mode: ENFORCED
Enable Masking: ☑
Enable Tracing: ☑
Enable Transaction Savepoints: ☑

# Risk Thresholds - Very conservative
Risk Approval Threshold: 40
Risk Block Threshold: 60

# Approval - Strict approval settings
Approval Timeout Minutes: 60
Confidence Threshold: 85
```

---

## Troubleshooting Configuration

For comprehensive troubleshooting, see the main [Troubleshooting](Troubleshooting) page.

### Quick Configuration Checklist

| Issue | Quick Check |
|-------|-------------|
| **Configuration not found** | Verify Developer Name matches exactly (case-sensitive) in UoWConfiguration__mdt |
| **Policy/Plugin not executing** | Check `IsEnabled__c = true` and class name is correct |
| **Masking not applied** | Verify `EnableMasking__c = true` and masking rules exist |
| **Custom strategy not used** | Check UoWObjectSetting__mdt has correct SObject API Name |

**Common Issues:**
- [Insufficient Access Rights](Troubleshooting#issue-1-insufficient-access-rights) - CRUD/FLS permissions
- [Configuration Not Found](Troubleshooting#issue-5-configuration-not-found) - Missing metadata
- [Custom Policy/Plugin Not Executing](Troubleshooting#issue-7-custom-policyplugin-not-executing) - Registration issues

---

## Next Steps

- [API Reference](API-Reference) - Understand the APIs
- [Extending Framework](Extending-Framework) - Build custom components
- [Best Practices](Best-Practices) - Configuration recommendations
- [Troubleshooting](Troubleshooting) - Common issues

---

**Ready to extend?** See [Extending Framework](Extending-Framework) for custom policies, plugins, strategies, and channels.

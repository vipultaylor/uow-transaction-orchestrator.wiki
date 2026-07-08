The UoW Audit Package provides comprehensive audit trail capabilities for transaction orchestration. This document covers the architecture, storage modes, and configuration options.

---

## Table of Contents

- [Overview](#overview)
- [Audit Features](#audit-features)
  - [Timeline Visualization](#timeline-visualization)
  - [Governor Limits Tracking](#governor-limits-tracking)
  - [Configuration Snapshot](#configuration-snapshot)
  - [Work Item Snapshots](#work-item-snapshots)
  - [Record Audit Activity](#record-audit-activity)
  - [Origin Source Metadata](#origin-source-metadata)
  - [Error Tracking](#error-tracking)
  - [Messages Console](#messages-console)
  - [User and Org Context](#user-and-org-context)
  - [Event Publish Failure Tracking](#event-publish-failure-tracking)
- [Architecture](#architecture)
- [Storage Modes](#storage-modes)
- [Components](#components)
- [Platform Event Flow](#platform-event-flow)
- [Data Model](#data-model)
- [Configuration](#configuration)
  - [Scenario Tracking](#scenario-tracking)
- [Retention Management](#retention-management)
- [Best Practices](#best-practices)

---

## Overview

The Audit System captures detailed transaction and work item information for compliance, debugging, and observability. It uses a **platform event-driven architecture** that decouples audit capture from transaction execution.

> ![Audit Transactions List View](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/audit-transactions-list-view.png)
> *The Audit Transactions list view showing transactions with status, scenario, execution context, and timing.*

### Key Features

- **Complete Work Item Capture**: ALL registered work items are audited, including those that were skipped or not executed due to early termination
- **Multiple Storage Modes**: Custom Object, Big Object, Platform Event only
- **Hot/Cold Storage Architecture**: Active data in Custom Objects, archived data in Big Objects
- **Flexible Retention Actions**: PURGE (delete) or ARCHIVE (move to Big Object)
- **Denormalized Big Object Storage**: Optimized for high-volume, long-term cold storage
- **Full Transaction Context**: Governor limits, risk assessment, policy evaluation
- **Work Item Detail**: DML operations, errors, timing, record snapshots
- **Runtime Execution Order**: Work items are sequenced by actual execution order, not registration order
- **Scenario Tracking**: Tag transactions with business scenarios for categorization and analytics

### Execution Order

Work items are captured in **runtime execution order**, reflecting when they were actually executed:

1. **Callouts** (before savepoint - Salesforce platform requirement)
2. **PRE_DML phase** (Events, Emails, Notifications, Flows)
3. **DML operations** (dependency graph order, not registration order)
4. **POST_DML phase** (Events, Emails, Notifications, Flows)
5. **ON_SUCCESS/ON_FAILURE phase** (conditional execution)
6. **ON_FINALIZATION phase** (always executes)

The `Sequence__c` field on `UoWAuditWorkItem__c` reflects this actual execution order, enabling accurate timeline reconstruction for debugging and compliance.

---

## Audit Features

The audit package includes rich visualization components that provide deep insight into transaction execution. Each feature is designed to help with debugging, compliance, and performance optimization.

### Timeline Visualization

The **Trace Timeline** component provides a hierarchical view of transaction execution based on OpenTelemetry (OTel) standards.

> ![Timeline - Successful Transaction](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/timeline-success.png)
> *Timeline panel showing a successful multi-step transaction with Policy Evaluation, Risk Assessment, Savepoint, DML Execution, and Post-DML phases.*

> ![Timeline - Failed Transaction](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/timeline-failure.png)
> *Timeline showing exception handling flow when a DML operation fails, including the Exception Handling phase.*

**Key Capabilities:**
- **Span Tree Visualization**: Hierarchical parent-child span relationships showing execution flow
- **Phase Classification**: Color-coded phases (PRE_DML, POST_DML, ON_SUCCESS, ON_FAILURE, ON_FINALIZATION)
- **Timing Metrics**: Start time, end time, and duration for each span in milliseconds
- **Work Item Attachment**: See which work items executed within each phase
- **Span Events**: Point-in-time occurrences within spans (STATE, DECISION, RISK, ERROR, WARNING, INFO)
- **Filterable Hierarchy**: Expand/collapse spans for focused analysis

**Storage Optimization:**
- Compact timeline format reduces storage by ~80% compared to full detail
- Work items stored as ID references and hydrated on-demand during display
- Microsecond precision for accurate timing analysis

---

### Governor Limits Tracking

The audit system captures comprehensive governor limit consumption at both transaction and work item levels.

> ![Governor Limits - Transaction Level](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/governor-limits-transaction.png)
> *Transaction-level governor limits showing percentage usage across all limit categories (DML Statements, SOQL Queries, CPU Time, Heap Size, etc.).*

> ![Governor Limits - Work Item Level](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/governor-limits-work-item.png)
> *Work item-level limits showing each operation's consumption as a percentage of the transaction total.*

**Captured Limits:**

| Category | Metrics |
|----------|---------|
| **DML** | Statements, Rows |
| **SOQL** | Queries, Rows, Aggregate Queries |
| **Search** | SOSL Searches |
| **CPU** | CPU Time (ms) |
| **Memory** | Heap Size (bytes) |
| **Callouts** | HTTP Callouts |
| **Async** | Future Calls, Queueable Jobs |
| **Email** | Email Invocations |
| **Events** | Publish Immediate DML |
| **Cursors** | Apex Cursor Fetch Calls, Rows |
| **Mobile** | Mobile Push Apex Calls |

**Capture Strategy:**
- **Before/After Snapshots**: Limits captured at start and end of each work item
- **Delta Calculation**: Automatic calculation of consumed resources per operation
- **Transaction Aggregation**: Rolled-up totals at transaction level

**Use Cases:**
- Identify governor limit bottlenecks
- Capacity planning for batch operations
- Performance optimization targeting
- Compliance with org limits

---

### Configuration Snapshot

Each transaction captures a complete snapshot of the `UoWConfiguration__mdt` settings that were in effect at execution time.

**What's Captured:**
- All configuration field values as JSON
- Configuration name for identification
- Historical preservation (shows what was, not what is now)

**Benefits:**
- **Audit Compliance**: Know exactly what settings governed a transaction
- **Debugging**: Compare configuration between successful and failed transactions
- **Change Tracking**: Identify configuration drift over time

**Viewer Features:**
- Syntax-highlighted JSON display with Prism.js
- Copy to clipboard functionality
- Download as JSON file (`<TransactionId>-config-snapshot.json`)

---

### Work Item Snapshots

Work item snapshots capture detailed record-level data for each operation, enabling complete audit trails and debugging.

> ![Work Items - Success](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/work-items-success.png)
> *Work Items list for a successful transaction showing all operations with SUCCESS status.*

> ![Work Items - Mixed Status](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/work-items-mixed-status.png)
> *Work Items showing Failed and Not Executed statuses after a DML error causes dependent items to be skipped.*

> ![Sample Records - Expanded](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/sample-records-expanded.png)
> *Sample Records tab showing individual record details with field values for failed DML operations.*

**Complete Work Item Capture:**

The framework tracks **ALL registered work items**, regardless of execution status. This is a core feature available in `UoWResult` and persisted to audit storage:

| Status | Description | When It Occurs |
|--------|-------------|----------------|
| `SUCCESS` | Work item executed successfully | Normal completion |
| `FAILED` | Work item executed but encountered errors | Validation failures, DML errors |
| `SKIPPED` | Work item was intentionally not executed | Conditional logic, phase skipping |
| `NOT_EXECUTED` | Work item could not execute | Early termination due to prior failure |

**Accessing Work Item Status in Code:**
```apex
UoWResult result = uow.commitWork();

// Get all work items with their status
for (UoWWorkItemResult workItemResult : result.getWorkItemResults()) {
    System.debug('Work Item: ' + workItemResult.workId);
    System.debug('Status: ' + workItemResult.status);  // SUCCESS, FAILED, SKIPPED, NOT_EXECUTED
    System.debug('Executed: ' + workItemResult.isExecuted);
}

// Get statistics
System.debug('Planned: ' + result.statistics.plannedCount);
System.debug('Processed: ' + result.statistics.processedCount);
System.debug('Succeeded: ' + result.statistics.successCount);
System.debug('Failed: ' + result.statistics.failureCount);
```

This complete tracking ensures:
- **Full Audit Trail**: Know exactly what was planned vs. what executed
- **Programmatic Access**: Query work item results directly from `UoWResult`
- **Debugging**: Identify which work items didn't run and why
- **Compliance**: Complete record of all intended operations
- **Root Cause Analysis**: See the full picture when transactions fail early

**DML Record Snapshots:**
```json
{
  "rid": "001xx000003DGb0AAG",
  "idx": 0,
  "ok": true,
  "fields": {
    "Name": "Acme Corp",
    "Industry": "Technology",
    "AnnualRevenue": 1000000
  }
}
```

| Field | Description |
|-------|-------------|
| `rid` | Record ID (populated after insert) |
| `idx` | Original array index for pagination |
| `ok` | Success/failure flag |
| `fields` | All field values at execution time |
| `errs` | Error details per field (if failed) |

**Email Snapshots:**
- Recipients (To, CC, BCC)
- Subject and body content
- Template ID and merge field target
- Sender and org-wide email address
- Save as activity flag

**Platform Event Snapshots:**
- Event object structure
- All event field values

**Snapshot Viewer Features:**
- **Record JSON Tab**: Raw JSON with syntax highlighting
- **Log File Tab**: Human-readable formatted output
- **Copy to Clipboard**: One-click copying
- **Download**: Save as `.json` or `.log` file
- **Expandable Items**: Drill into individual records
- **Error Display**: Inline error context for failures

**Sampling for High Volume:**
- Configurable sampling for large operations (`AuditSampleSize__c` / `AuditSampleStrategy__c` on `UoWObjectSetting__mdt`)
- Shows "X sampled of Y total" indicator
- Preserves representative data without storage bloat
- Set `AuditSampleStrategy__c = NONE` to disable record capture entirely for an object

---

### Record Audit Activity

Navigate **directly from a business record** (Account, Contact, any custom object) to the UoW audit
transactions and work items that touched it — no manual searching of the audit objects.

> Add the **UoW: Record Audit Activity** Lightning component to any object's record page in the
> Lightning App Builder. It renders inline and always-visible (no quick action / modal).

**How it works — the reverse-lookup index:**

Record Ids live only inside the `UoWAuditWorkItem__c.Snapshot__c` long text area, which **cannot be
filtered in SOQL**. To make a record → work item lookup queryable, the framework materialises a
lightweight index object, **`UoWAuditRecordIndex__c`** — one row per sampled record Id — written
alongside the work items:

```
UoWAuditTransaction__c → UoWAuditWorkItem__c → UoWAuditRecordIndex__c
                                                (indexed RecordId__c)
```

- The component (`uowRecordAuditActivity`, backed by `UoWAuditRecordAuditTrailController`) queries the
  index by the host `recordId` and displays the results **grouped by transaction, most-recent-first**,
  with the work items that touched the record nested underneath.
- Direct links open the full **Transaction** (complete timeline) and each **Work Item** (snapshot).
- Reverse indexing is **intrinsic to sampling**: every sampled record always gets an index row, so
  behaviour is consistent. `UoWAuditWorkItem__c.RecordIdSingle__c` is also populated for single-record
  operations.

**Enable / disable (per object):** indexing follows the audit sampling config on
`UoWObjectSetting__mdt`. Reduce `AuditSampleSize__c` to cap storage, or set
`AuditSampleStrategy__c = NONE` to turn record capture (and thus the reverse lookup) off for an object.
See [Configuration Guide → Audit Sampling](Configuration-Guide#audit-sampling-per-object).

**Limitations:**
- Only **CUSTOM_OBJECT** storage mode is queryable; under BIG_OBJECT / NONE the component shows an empty state.
- Only **sampled** records are indexed — for large bulk operations the component shows a subset (the
  component footer notes this: *"Reflects records captured in the audit sample"*).
- Snapshots may be masked, but the indexed `RecordId__c` is always the real Id, so navigation links are accurate.
- Storage: index rows per transaction ≈ sample size × number of DML work items (bounded). Rows
  cascade-delete with their parent transaction, so retention is unchanged.

---

### Origin Source Metadata

Track exactly where in your codebase each work item was registered.

> ![Work Item Detail - Origin Source Metadata](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/work-item-origin-source.png)
> *Work item detail page showing the Origin Source Metadata Snippet with syntax-highlighted code, DML operation, SObject type, and full origin metadata including class name, method, and line number.*

**Captured Metadata:**
| Field | Description |
|-------|-------------|
| `OriginClassName__c` | Apex class or trigger name |
| `OriginMethodName__c` | Method where registration occurred |
| `OriginLineNumber__c` | Exact line number |
| `OriginSourceMetadata__c` | Source code snippet |
| `OriginApiVersion__c` | Apex API version at capture time |
| `OriginLastModifiedDate__c` | Last modified date of source |

**Metadata Viewer Features:**
- **Syntax-highlighted code display** with line numbers
- **Modification detection**: Visual indicator if source changed since capture
- **Navigation context**: Full origin path (e.g., `OuterClass.InnerClass.method:42`)
- **Permission-controlled**: Requires `CanViewOriginSourceMetadata` custom permission

**Use Cases:**
- Trace audit records back to source code
- Identify which code paths generate specific operations
- Debug complex multi-class transactions

---

### Error Tracking

Comprehensive error capture with full context for debugging and resolution.

> ![Transaction Error Banner](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/transaction-error-banner.png)
> *Transaction detail page showing the error banner with SYSTEM.DMLEXCEPTION classification and inline error summary.*

**Error Data Captured:**
| Field | Description |
|-------|-------------|
| Error ID | Unique identifier |
| Error Type | Classification (DML, Validation, etc.) |
| Message | Human-readable error message |
| Stack Trace | Full Apex stack trace |
| Error Context | JSON metadata about the error |
| Suggestion | Resolution hints (when available) |
| Documentation URL | Link to relevant docs |
| Retryable | Whether the operation can be retried |
| Attempt Number | Retry attempt tracking |
| Occurred At | Timestamp of error |

**Error Details Component:**
- Expandable error panels
- Collapsible stack trace sections
- Error context JSON viewer
- Work item navigation links
- Error count summaries per transaction

---

### Messages Console

Developer console-style log viewer for transaction messages.

> ![Messages Console / Logs Tab](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/logs-tab.png)
> *The Logs tab showing structured transaction messages with timestamps, severity badges (FINE/INFO/WARN/ERROR), source class names, and searchable log messages.*

**Message Fields:**
| Field | Description |
|-------|-------------|
| Timestamp | When message was logged |
| Level | ERROR, WARN, INFO, DEBUG, FINE, FINER, FINEST |
| Message | Log message text |
| Source | Originating class/method |
| Category | Message categorization |
| Metadata | Additional context as JSON |

**Console Features:**
- **Severity Filtering**: Toggle visibility by log level
- **Search/Filter**: Find specific messages
- **Relative Timestamps**: MM:SS.mmm format from transaction start
- **Color-coded Badges**: Visual severity indicators
- **Badge Counts**: Summary of messages per level
- **Full-width Display**: Optimized for log analysis

---

### User and Org Context

Every transaction captures the execution context for compliance and debugging.

> ![Governance Tab](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/governance-tab.png)
> *The Governance tab showing Management (Priority, Status, Retention, Archive), Risk Assessment (Score, Level, Requires Approval), and Policy Evaluation sections.*

**User Context:**
| Field | Description |
|-------|-------------|
| `User__c` | Executing user reference |
| `RequestedAt__c` | When each work item was registered |
| `RequestOrigin__c` | Origin stack trace |

**Execution Context:**
| Value | Description |
|-------|-------------|
| `SYNC` | Synchronous execution |
| `ASYNC` | Queueable/Future execution |
| `BATCH` | Batch Apex context |
| `SCHEDULED` | Scheduled Apex context |
| `TRIGGER` | Trigger context |
| `REST` | REST API context |
| `FLOW` | Flow context |

**Scenario Tracking:**
- `TransactionScenarioName__c`: Business scenario tag
- `TransactionScenario__c`: Optional lookup to `UoWScenario__c`
- Enables scenario-based reporting and analytics

**Related Transactions:**

> ![Related Transactions / Transaction Hierarchy](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/related-transactions-hierarchy.png)
> *The Related Transactions tab showing the transaction hierarchy with parent-child relationships, including async transactions and triggered sub-transactions.*

**Request Timing:**
- Transaction start/end times
- Work item execution times
- Total execution duration in milliseconds

### Event Publish Failure Tracking

Platform events published with `PublishAfterCommit` behavior can silently fail after the transaction commits. The audit package provides comprehensive failure tracking for **both** business events and audit events.

> ![Event Publish Failures Tab](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/event-publish-failures-tab.png)
> *The Event Publish Failures tab showing audit event delivery failures with failure name, error message, timestamps, failure source, and published/failed event counts.*

#### The Problem

`EventBus.publish()` returns synchronous `Database.SaveResult[]` indicating success, but the platform may fail to deliver events asynchronously after commit. This is the **only** work type with this async gap - DML, email, flow, and callout errors are all captured synchronously in `workItem.publishResults`.

#### Two Failure Scenarios

| Scenario | Published By | Callback | Failure Record |
|----------|-------------|----------|----------------|
| **Business Events** | `UoWDefaultPlatformEventChannel` | `DefaultPublishFailureCallback` | `UoWEventPublishFailure__c` (via `UoWEventPublishFailureHandler`) |
| **Audit Events** | `UoWAuditEventPublisher` | `AuditPublishFailureCallback` | Tombstone `UoWAuditTransaction__c` + `UoWEventPublishFailure__c` |

#### Business Event Failures

When business platform events (registered via `uow.registerPlatformEvent()`) fail async delivery:

1. **`DefaultPublishFailureCallback`** (core) fires in a separate transaction
2. It delegates to the configured `IEventPublishFailureHandler` (if present)
3. **`UoWEventPublishFailureHandler`** (audit) creates a `UoWEventPublishFailure__c` record
4. The failure record is linked to the corresponding `UoWAuditTransaction__c` if found

**Configuration:**
```
UoWConfiguration__mdt:
  EventPublishFailureHandlerClassName__c = 'UoWEventPublishFailureHandler'
```

#### Audit Event Failures

When audit platform events (`UoWAuditEvent__e`) fail async delivery, the audit publisher's own `AuditPublishFailureCallback` handles it:

1. **Creates a tombstone** `UoWAuditTransaction__c` with `TransactionType__c = 'TOMBSTONE'` and `TransactionStatus__c = 'FAILED'`
2. **Creates a failure record** `UoWEventPublishFailure__c` linked to the tombstone
3. The tombstone provides admin visibility even though the original audit events were lost

#### Tombstone Pattern

When audit events fail to deliver, the original `UoWAuditTransaction__c` record is never created (since the event handler never processes). The tombstone provides:

- **Admin visibility**: Admins can query `WHERE TransactionType__c = 'TOMBSTONE'`
- **Failure correlation**: The `CorrelationId__c` and `TransactionId__c` link the tombstone to the original transaction
- **Error tracking**: `HasErrors__c = true` and `ErrorCount__c` reflect the failure
- **Type separation**: `TransactionType__c = 'TOMBSTONE'` distinguishes these from normal `AUDIT` records, enabling clean reporting and UI behavior

#### UoWEventPublishFailure__c Data Model

| Field | Type | Description |
|-------|------|-------------|
| **Name** | AutoNumber | `EPF-{000000}` |
| **AuditTransaction__c** | Lookup(UoWAuditTransaction__c) | Parent transaction or tombstone (SetNull) |
| **CorrelationId__c** | Text(36) | Correlation ID for matching |
| **TransactionId__c** | Text(50) | Transaction ID for matching |
| **WorkId__c** | Text(36) | Work item ID for granular correlation |
| **FailureSource__c** | Text(30) | `BUSINESS_EVENT` or `AUDIT_EVENT` |
| **EventSObjectType__c** | Text(255) | Platform event SObject type API name |
| **StorageMode__c** | Text(30) | Audit storage mode (for audit failures) |
| **FailedEventCount__c** | Number(5,0) | Number of events that failed delivery |
| **PublishedEventCount__c** | Number(5,0) | Total events originally published |
| **FailedAt__c** | DateTime | When the failure callback executed |
| **ErrorMessage__c** | LongTextArea(5000) | Failure details |
| **HasRelatedTransaction__c** | Checkbox | Whether `AuditTransaction__c` lookup is populated |

#### TransactionType__c Picklist Values

The `TransactionType__c` field distinguishes normal audit records from tombstone placeholders:

| Value | Default | Description |
|-------|---------|-------------|
| `AUDIT` | Yes | Standard audit transaction created from event processing |
| `TOMBSTONE` | No | Placeholder record created when audit events failed async delivery |

Tombstone records use `TransactionStatus__c = 'FAILED'` (the standard failure status) combined with `TransactionType__c = 'TOMBSTONE'` for clean separation of type vs status.

#### Querying Failure Records

```apex
// Find all business event failures for a correlation ID
List<UoWEventPublishFailure__c> failures = [
    SELECT CorrelationId__c, FailureSource__c, FailedEventCount__c,
           PublishedEventCount__c, FailedAt__c, ErrorMessage__c,
           AuditTransaction__r.TransactionStatus__c
    FROM UoWEventPublishFailure__c
    WHERE CorrelationId__c = :correlationId
    ORDER BY FailedAt__c DESC
];

// Find all audit delivery tombstones
List<UoWAuditTransaction__c> tombstones = [
    SELECT CorrelationId__c, TransactionId__c, TransactionType__c,
           TransactionStatus__c, ErrorCount__c, EndTime__c
    FROM UoWAuditTransaction__c
    WHERE TransactionType__c = 'TOMBSTONE'
    ORDER BY EndTime__c DESC
    LIMIT 100
];

// Find all failures by source type
List<UoWEventPublishFailure__c> auditFailures = [
    SELECT CorrelationId__c, FailedEventCount__c, StorageMode__c
    FROM UoWEventPublishFailure__c
    WHERE FailureSource__c = 'AUDIT_EVENT'
];
```

#### Permission Sets

The `UoWAuditAdmin` permission set includes full access to `UoWEventPublishFailure__c` (Read, Create, Edit, Delete) and all its fields.

---

## Architecture

### High-Level Architecture

![Audit Event Pipeline](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/audit-event-pipeline.svg)

### Event-Driven Design

The audit system uses platform events to:
1. **Decouple** audit persistence from transaction execution
2. **Survive Rollbacks** - Events publish even if transaction rolls back
3. **Enable External Subscribers** - Third-party systems can subscribe
4. **Asynchronous Processing** - No impact on transaction performance

---

## Storage Modes

![Hot/Cold Storage Architecture](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/storage-architecture.svg)

The framework supports multiple storage modes configured via `UoWConfiguration__mdt.AuditStorageMode__c`:

| Mode | Description | Use Case |
|------|-------------|----------|
| **CUSTOM_OBJECT** | Parent/child records in standard custom objects | Default, full querying, hot storage |
| **BIG_OBJECT** | Denormalized records in Big Object | High-volume direct write, long retention |
| **PLATFORM_EVENT** | Events only, no persistence | External subscribers only |
| **EXTERNAL** | Future: External system callout | Integration scenarios |
| **NONE** | Audit disabled | Performance-critical paths |

### Hot/Cold Storage Architecture

The framework supports a **Hot/Cold storage pattern** where:
- **Hot Storage (CUSTOM_OBJECT)**: Active, queryable audit data with full SOQL support
- **Cold Storage (BIG_OBJECT)**: Archived, long-term retention with index-only queries

**Two Approaches:**

1. **Direct to Big Object**: For high-volume, non-critical audit data that doesn't need querying
   - Configure `AuditStorageMode__c = BIG_OBJECT`
   - Data writes directly to `UoWAuditHistory__b`
   - Best for: High-volume systems, compliance archives, limited query needs

2. **Custom Object with Archival**: For critical data requiring active querying before archival
   - Configure `AuditStorageMode__c = CUSTOM_OBJECT`
   - Data writes to `UoWAuditTransaction__c` and `UoWAuditWorkItem__c`
   - On retention expiry, choose PURGE (delete) or ARCHIVE (move to Big Object)
   - Best for: Active monitoring, dashboards, then long-term compliance archival

**Note**: Big Object retention/cleanup is **NOT managed by the framework**. Users should implement their own Big Object cleanup strategy if needed. Big Objects are designed to hold billions of records indefinitely.

### Storage Mode Comparison

| Feature | CUSTOM_OBJECT | BIG_OBJECT | PLATFORM_EVENT |
|---------|---------------|------------|----------------|
| **Query Capability** | Full SOQL | Index-only SOQL | None |
| **Storage Limit** | Data storage | Big Object storage | N/A |
| **Retention** | PURGE or ARCHIVE | User-managed | N/A |
| **Record Limit** | Standard limits | Billions | N/A |
| **Relationships** | Parent-child | Denormalized | N/A |
| **Triggers/Formulas** | Supported | Not supported | N/A |

### CUSTOM_OBJECT Mode (Default)

Creates normalized parent-child records:

```
UoWAuditTransaction__c (Parent)
├── CorrelationId__c (External ID)
├── TransactionStatus__c
├── User__c
├── RiskLevel__c
├── Payload__c (Full JSON)
└── [Governor limits, timing, policy evaluation]

UoWAuditWorkItem__c (Child)
├── AuditTransaction__r (Lookup via External ID)
├── OperationId__c
├── WorkType__c
├── SObjectType__c
├── OperationStatus__c
├── Payload__c (Full JSON)
└── [Timing, error details, record counts]
```

**Best For:**
- Standard reporting requirements
- Record page layouts and related lists
- Full SOQL query flexibility
- Moderate data volumes

### BIG_OBJECT Mode

Big Object (`UoWAuditHistory__b`) serves **two purposes**:

1. **Direct Storage Mode**: When `AuditStorageMode__c = BIG_OBJECT`, audit data writes directly here
2. **Archive Destination**: When Custom Object records are archived (ARCHIVE retention action)

Creates denormalized records with embedded transaction context:

```
UoWAuditHistory__b
├── Index: CorrelationId__c + Sequence__c + CreatedTimestamp__c
├── Transaction Context (denormalized)
│   ├── TransactionStatus__c
│   ├── UserId__c
│   ├── ConfigurationName__c
│   ├── RiskLevel__c, RiskScore__c
│   └── TransactionPayload__c
│   ├── WorkType__c
│   ├── SObjectType__c
│   ├── DmlOperation__c
│   ├── RecordsProcessed__c, RecordsSucceeded__c, RecordsFailed__c
│   └── WorkItemPayload__c
└── Retention
    ├── RetentionDays__c
    └── ArchiveDate__c (for user-managed cleanup)
```

**Compound Index**: `CorrelationId__c (ASC)` → `Sequence__c (ASC)` → `CreatedTimestamp__c (DESC)`

- **CorrelationId__c first**: Enables transaction-based lookups
- **Sequence__c**: Work item ordering within transaction
- **CreatedTimestamp__c**: Time-ordered within sequence

**Important Limitation**: DateTime fields (like `ArchiveDate__c`) **cannot be filtered in Big Object SOQL**. Any cleanup implementation must query records and filter by `ArchiveDate__c` in Apex.

**Query Patterns** (Big Objects require index-based queries):
```apex
// Transaction lookup - uses CorrelationId__c (first in index)
SELECT CorrelationId__c, Sequence__c, CreatedTimestamp__c, WorkType__c
FROM UoWAuditHistory__b
WHERE CorrelationId__c = :correlationId
ORDER BY CorrelationId__c ASC, Sequence__c ASC, CreatedTimestamp__c DESC
LIMIT 200
```

**Best For:**
- High-volume audit requirements (millions/billions of records)
- Long-term retention (years)
- Compliance archives
- Cold storage destination for Custom Object archival
- Limited query patterns (index-based only)

**Big Object Cleanup**: The framework does **NOT** provide Big Object cleanup. Users who need cleanup should implement their own batch job that:
1. Queries records using indexed fields
2. Filters by `ArchiveDate__c` in Apex (not SOQL)
3. Deletes using `Database.deleteImmediate()`

### PLATFORM_EVENT Mode

No persistence - events published for external consumption only.

**Best For:**
- External APM tools (Datadog, Splunk, New Relic)
- Real-time monitoring dashboards
- External compliance systems
- When Salesforce storage is not desired

---

## Components

### UoWAuditPlugin

The audit plugin hooks into the transaction lifecycle:

```apex
public class UoWAuditPlugin extends UoWBasePlugin {
    public override void onFinally(UoWContext ctx, UoWResult result) {
        // Publish audit events after transaction completes
        UoWAuditEventPublisher.publishAuditEvents(ctx, result, plan, retentionDays);
    }
}
```

**Lifecycle Hook**: `onFinally` ensures audit runs even if transaction fails.

### UoWAuditEventPublisher

Builds and publishes platform events:

```apex
public class UoWAuditEventPublisher {
    public static PublishResult publishAuditEvents(
        UoWContext ctx,
        UoWResult result,
        UoWPlan plan,
        Integer retentionDays
    ) {
        // 1. Get storage mode from configuration
        String storageMode = getStorageMode(ctx);

        // 2. Build TRANSACTION event with full payload
        UoWAuditEvent__e txnEvent = buildTransactionEvent(ctx, result, ...);

        // 3. Build WORK_ITEM events for each work item
        for (UoWWorkItem workItem : plan.getAllWorkItems()) {
            UoWAuditEvent__e wiEvent = buildWorkItemEvent(ctx, workItem, ...);
        }

        // 4. Publish all events in single call
        List<Database.SaveResult> results = EventBus.publish(events);
    }
}
```

**Size Management**: Payloads exceeding 131KB are progressively truncated.

### UoWAuditEventHandler

Invocable handler for Platform Event-Triggered Flow:

```apex
public class UoWAuditEventHandler {
    @InvocableMethod(label='Process Audit Events')
    public static void processEventsFromFlow(List<UoWAuditEvent__e> events) {
        // Group by storage mode
        Map<UoWAuditEnums.AuditStorageMode, List<UoWAuditEvent__e>> txnEventsByMode = ...;
        Map<UoWAuditEnums.AuditStorageMode, List<UoWAuditEvent__e>> wiEventsByMode = ...;

        // Route to appropriate writer
        for (UoWAuditEnums.AuditStorageMode mode : allModes) {
            routeToStorage(mode, txnEvents, wiEvents);
        }
    }

    private static void routeToStorage(UoWAuditEnums.AuditStorageMode storageMode, ...) {
        switch on storageMode {
            when BIG_OBJECT {
                UoWAuditBigObjectWriter.writeAuditData(txnEvents, wiEvents);
            }
            when CUSTOM_OBJECT {
                UoWAuditCustomObjectWriter.writeAuditData(txnEvents, wiEvents);
            }
            when PLATFORM_EVENT {
                // No persistence
            }
        }
    }
}
```

### UoWAuditCustomObjectWriter

Writes to standard custom objects using direct field mapping:

```apex
public class UoWAuditCustomObjectWriter {
    public static void writeAuditData(
        List<UoWAuditEvent__e> transactionEvents,
        List<UoWAuditEvent__e> workItemEvents
    ) {
        // 1. Process TRANSACTION events → UoWAuditTransaction__c
        //    Direct field mapping from event to custom object
        //    Upserts with CorrelationId__c as external ID

        // 2. Process WORK_ITEM events → UoWAuditWorkItem__c
        //    Direct field mapping from event to custom object
        //    Links to parent via external ID reference
    }

    private static UoWAuditTransaction__c createTransactionFromEvent(UoWAuditEvent__e event) {
        UoWAuditTransaction__c txn = new UoWAuditTransaction__c();

        // Direct field mapping
        txn.CorrelationId__c = event.CorrelationId__c;
        txn.TransactionStatus__c = event.TransactionStatus__c;
        // ... additional field mappings

        return txn;
    }
}
```

### UoWAuditBigObjectWriter

Writes denormalized records to Big Object using direct field mapping:

```apex
public class UoWAuditBigObjectWriter {
    public static void writeAuditData(
        List<UoWAuditEvent__e> transactionEvents,
        List<UoWAuditEvent__e> workItemEvents
    ) {
        // 1. Build transaction context map for denormalization
        Map<String, UoWAuditEvent__e> txnEventByCorrelationId = ...;

        // 2. Create UoWAuditHistory__b records with direct field mapping
        for (UoWAuditEvent__e event : workItemEvents) {
            UoWAuditHistory__b record = createHistoryRecord(
                event,
                txnEventByCorrelationId.get(event.CorrelationId__c)
            );
        }

        // 3. Insert asynchronously for performance
        Database.insertAsync(records);
    }

    private static UoWAuditHistory__b createHistoryRecord(
        UoWAuditEvent__e workItemEvent,
        UoWAuditEvent__e txnEvent
    ) {
        UoWAuditHistory__b record = new UoWAuditHistory__b();

        // Compound index fields
        record.CorrelationId__c = workItemEvent.CorrelationId__c;
        record.Sequence__c = workItemEvent.Sequence__c;
        record.CreatedTimestamp__c = DateTime.now();

        // Work item fields from event
        record.WorkId__c = workItemEvent.WorkId__c;
        record.WorkType__c = workItemEvent.WorkType__c;
        // ... additional field mappings

        // Denormalize transaction context
        if (txnEvent != null) {
            record.TransactionStatus__c = txnEvent.TransactionStatus__c;
            record.UserId__c = txnEvent.UserId__c;
            // ... additional transaction fields
        }

        return record;
    }
}
```

**Denormalization**: Each work item record contains full transaction context for self-contained queries.

---

## Platform Event Flow

### Event Structure

```
UoWAuditEvent__e
├── EventType__c: 'TRANSACTION' | 'WORK_ITEM'
├── CorrelationId__c: Transaction correlation ID
├── StorageMode__c: Target storage mode
├── Timestamp__c: Event timestamp
│
├── Transaction Fields (when EventType = TRANSACTION)
│   ├── TransactionStatus__c
│   ├── UserId__c
│   └── RiskLevel__c
│
├── Work Item Fields (when EventType = WORK_ITEM)
│   ├── OperationId__c
│   ├── WorkType__c
│   ├── SObjectType__c
│   └── OperationStatus__c
│
└── Payload__c: Full JSON payload (up to 131KB)
```

### Processing Flow

---

## Data Model

![Audit System Data Model](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/audit-data-model.svg)

### UoWAuditTransaction__c Fields

| Field | Type | Description |
|-------|------|-------------|
| **CorrelationId__c** | Text (External ID) | Unique transaction identifier |
| **TransactionStatus__c** | Picklist | SUCCESS, FAILED, ROLLED_BACK, etc. |
| **User__c** | Text | Executing User |
| **ConfigurationName__c** | Text | UoW configuration used |
| **ExecutionContext__c** | Text | SYNC, ASYNC, BATCH, etc. |
| **StartTime__c** | DateTime | Transaction start |
| **EndTime__c** | DateTime | Transaction end |
| **IsDryRun__c** | Checkbox | Dry run mode flag |
| **RiskLevel__c** | Text | LOW, MEDIUM, HIGH, CRITICAL |
| **RiskScore__c** | Number | Numeric risk score |
| **RequiresApproval__c** | Checkbox | Approval required flag |
| **ErrorCount__c** | Number | Total errors |
| **PolicyCount__c** | Number | Policies evaluated |
| **StrictestAction__c** | Text | ALLOW, DENY, etc. |
| **WorkItemCount__c** | Number | Total work items |
| **TotalProcessed__c** | Number | Total records processed |
| **TotalSucceeded__c** | Number | Total records succeeded |
| **TotalFailed__c** | Number | Total records failed |
| **Payload__c** | Long Text | Full JSON payload |
| **Timeline__c** | Long Text | OTel trace data |
| **TraceId__c** | Text | Distributed trace ID |
| **LimitsCpuTimeAtStart__c** | Number | CPU at start |
| **LimitsCpuTimeAtEnd__c** | Number | CPU at end |
| *(additional governor limit fields)* | | |

### UoWAuditWorkItem__c Fields

| Field | Type | Description |
|-------|------|-------------|
| **Name** | Text | Unique work item identifier |
| **AuditTransaction__c** | Lookup | Parent transaction |
| **Sequence__c** | Number | Runtime execution order (1-based) |
| **WorkType__c** | Text | DML, EVENT, EMAIL, etc. |
| **SObjectType__c** | Text | Target SObject |
| **DmlOperation__c** | Text | INSERT, UPDATE, DELETE, etc. |
| **WorkItemStatus__c** | Text | SUCCESS, FAILED, NOT_EXECUTED |
| **ExecutionPhase__c** | Text | PRE_DML, POST_DML, etc. |
| **ProcessedCount__c** | Number | Total records |
| **SuccessCount__c** | Number | Successful records |
| **FailureCount__c** | Number | Failed records |
| **ContinueOnError__c** | Checkbox | Error handling mode |
| **IsExecuted__c** | Checkbox | Was work item executed |
| **RequestedAt__c** | DateTime | Work item registered |
| **StartTime__c** | DateTime | Execution started |
| **EndTime__c** | DateTime | Execution completed |
| **ExecutionTimeMs__c** | Number | Execution time in ms |
| **DurationMs__c** | Number | Total duration in ms |
| **ErrorMessage__c** | Long Text | Error message |
| **ErrorDetails__c** | Long Text | Detailed error JSON |
| **ErrorCount__c** | Number | Error count |
| **HasErrors__c** | Checkbox | Has errors flag |
| **RequestOrigin__c** | Text | Stack trace origin |
| **RequestStackTrace__c** | Long Text | Full stack trace |
| **Snapshot__c** | Long Text | Record snapshot |
| **RecordIdSingle__c** | Text(18) | Record Id when exactly one record was processed (convenience field) |

### UoWAuditRecordIndex__c Fields

Reverse-lookup index linking a business record to the work item that touched it — one row per sampled
record. Master-detail child of `UoWAuditWorkItem__c` (cascade-deletes with its transaction). See
[Record Audit Activity](#record-audit-activity).

| Field | Type | Description |
|-------|------|-------------|
| **Name** | AutoNumber | `RI-{0000000000}` |
| **RecordId__c** | Text(18), External Id | The business record Id (indexed for reverse lookup) |
| **AuditWorkItem__c** | Master-Detail | Work item that touched the record |
| **SObjectType__c** | Text(80) | SObject API name (denormalized) |
| **Operation__c** | Text(20) | DML operation, `_OP` suffix stripped (denormalized) |
| **Timestamp__c** | DateTime | Work item completion time (denormalized, for ordering) |

### UoWEventPublishFailure__c Fields

| Field | Type | Description |
|-------|------|-------------|
| **Name** | AutoNumber | `EPF-{000000}` |
| **AuditTransaction__c** | Lookup | Parent transaction or tombstone |
| **CorrelationId__c** | Text(36) | Correlation ID for matching |
| **TransactionId__c** | Text(50) | Transaction ID for matching |
| **WorkId__c** | Text(36) | Work item ID for granular correlation |
| **FailureSource__c** | Text(30) | `BUSINESS_EVENT` or `AUDIT_EVENT` |
| **EventSObjectType__c** | Text(255) | Platform event SObject type |
| **StorageMode__c** | Text(30) | Audit storage mode |
| **FailedEventCount__c** | Number | Events that failed delivery |
| **PublishedEventCount__c** | Number | Total events originally published |
| **FailedAt__c** | DateTime | When failure callback executed |
| **ErrorMessage__c** | Long Text | Failure details |
| **HasRelatedTransaction__c** | Checkbox | Whether parent lookup is populated |

### UoWAuditHistory__b Fields (Big Object)

**Index Fields** (Compound Index):
- `CorrelationId__c` (ASC) - Transaction grouping (first field)
- `Sequence__c` (ASC) - Work item ordering
- `CreatedTimestamp__c` (DESC) - Time-ordered within sequence

**Transaction Context** (Denormalized):
- TransactionStatus__c, User__c, ConfigurationName__c
- ExecutionContext__c, RiskLevel__c, RiskScore__c, IsDryRun__c
- TransactionStartTime__c, TransactionEndTime__c, TransactionDurationMs__c
- TotalWorkItems__c, TotalErrors__c
- TransactionPayload__c (131KB)

**Work Item Fields**:
- Name, WorkType__c, OperationStatus__c, SObjectType__c
- DmlOperation__c, ExecutionPhase__c
- RecordsProcessed__c, RecordsSucceeded__c, RecordsFailed__c
- ContinueOnError__c, StartTime__c, EndTime__c
- ErrorMessage__c, RequestOrigin__c
- WorkItemPayload__c (131KB)

**Retention**:
- RetentionDays__c, ArchiveDate__c

---

## Configuration

### Enable Audit Storage Mode

In `UoWConfiguration__mdt`:

| Field | Value | Description |
|-------|-------|-------------|
| **AuditStorageMode__c** | `CUSTOM_OBJECT` | Default: Standard objects |
| **AuditStorageMode__c** | `BIG_OBJECT` | High-volume Big Object |
| **AuditStorageMode__c** | `PLATFORM_EVENT` | Events only |
| **AuditStorageMode__c** | `NONE` | Disable audit |

### Configure Retention

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **AuditRetentionDays__c** | Number | Days to retain records | `90` |

### Example Configurations

**Production - Custom Object (Default)**:
```
Label: Production Config
AuditStorageMode__c: CUSTOM_OBJECT
AuditRetentionDays__c: 90
```

**High-Volume - Big Object**:
```
Label: High Volume Config
AuditStorageMode__c: BIG_OBJECT
AuditRetentionDays__c: 365
```

**External Integration - Platform Event Only**:
```
Label: External APM Config
AuditStorageMode__c: PLATFORM_EVENT
AuditRetentionDays__c: [ignored]
```

### Scenario Tracking

Scenario tracking allows you to tag transactions with business context for categorization, filtering, and analytics.

#### Configuration

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| **EnableScenarioRecordTracking__c** | Checkbox | Create `UoWScenario__c` records and link via lookup | `false` |

When **disabled** (default):
- Only `TransactionScenarioName__c` (text) is populated on audit transactions
- Lightweight, no additional DML

When **enabled**:
- `UoWScenario__c` records are automatically created/updated (upsert by name)
- `TransactionScenario__c` lookup is populated on audit transactions
- Enables scenario-based reports, list views, and related lists

#### Usage

```apex
// Set scenario on transaction
UnitOfWork uow = new UnitOfWork('Default')
    .setScenario('Standard Mortgage');

uow.registerInsert(account);
uow.registerInsert(contacts);
uow.commitWork();
```

#### Data Model

**UoWScenario__c** (when EnableScenarioRecordTracking = true):
| Field | Type | Description |
|-------|------|-------------|
| Name | Text | Scenario name |
| UniqueId__c | Text (External ID) | Unique identifier (= Name) |

**UoWAuditTransaction__c**:
| Field | Type | Description |
|-------|------|-------------|
| TransactionScenarioName__c | Text | Scenario name (always populated if set) |
| TransactionScenario__c | Lookup | Link to UoWScenario__c (when tracking enabled) |
| HasTransactionScenario__c | Formula | True if scenario is set |
| TransactionScenarioDisplay__c | Formula | Hyperlink or text display |

---

## Retention Management

> ![Manage Dialog](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/manage-dialog.png)
> *The Manage dialog for setting transaction Priority, Status, Retention Days, Archive Date, Archival Mode (PURGE/ARCHIVE), and Comments.*

### Custom Object Retention (UoWAuditArchivalJob)

The `UoWAuditArchivalJob` batch job manages Custom Object retention with two modes:

| Mode | Description | Action |
|------|-------------|--------|
| **PURGE** | Permanently delete records | Delete from Custom Objects |
| **ARCHIVE** | Move to Big Object | Copy to `UoWAuditHistory__b`, then delete from Custom Objects |

**Schedule Retention Jobs:**

```apex
// Schedule daily PURGE at 2 AM (default)
UoWAuditArchivalJob.scheduleDaily();

// Schedule daily ARCHIVE at 2 AM
UoWAuditArchivalJob.scheduleDaily('0 0 2 * * ?', UoWAuditArchivalJob.ArchivalMode.ARCHIVE);

// Execute PURGE immediately
UoWAuditArchivalJob.executePurgeNow();

// Execute ARCHIVE immediately (move to Big Object)
UoWAuditArchivalJob.executeArchiveNow();

// Custom date and mode
UoWAuditArchivalJob.executeNow(Date.today().addDays(-30), UoWAuditArchivalJob.ArchivalMode.ARCHIVE);
```

**PURGE Mode:**
- Queries `UoWAuditTransaction__c` where `ArchiveDate__c <= today`
- Deletes child `UoWAuditWorkItem__c` records first
- Deletes parent `UoWAuditTransaction__c` records
- Logs completion status

**ARCHIVE Mode:**
- Queries Custom Object records with all fields
- Uses direct field mapping to create denormalized `UoWAuditHistory__b` records (one per work item)
- Transaction context is embedded in each Big Object record
- Uses `Database.insertAsync()` for Big Object performance
- Deletes Custom Object records after successful archival
- Archives with 7-year default retention in Big Object

### Big Object Retention

**Important**: Big Object cleanup is **NOT provided by the framework**. Big Objects are designed for long-term, high-volume storage (billions of records).

If you need Big Object cleanup, implement your own batch job:

```apex
// Example user-implemented Big Object cleanup
public class MyBigObjectCleanupJob implements Database.Batchable<SObject> {
    public Iterable<SObject> start(Database.BatchableContext bc) {
        // Query using indexed fields - DateTime cannot be in WHERE
        return [
            SELECT CorrelationId__c, Sequence__c, CreatedTimestamp__c, ArchiveDate__c
            FROM UoWAuditHistory__b
            ORDER BY CorrelationId__c ASC, Sequence__c ASC, CreatedTimestamp__c DESC
            LIMIT 10000
        ];
    }

    public void execute(Database.BatchableContext bc, List<SObject> scope) {
        DateTime now = DateTime.now();
        List<UoWAuditHistory__b> toDelete = new List<UoWAuditHistory__b>();

        for (SObject record : scope) {
            UoWAuditHistory__b historyRecord = (UoWAuditHistory__b) record;
            // Filter by ArchiveDate in Apex (not SOQL)
            if (historyRecord.ArchiveDate__c != null && historyRecord.ArchiveDate__c <= now) {
                // Must use only indexed fields for delete
                toDelete.add(new UoWAuditHistory__b(
                    CorrelationId__c = historyRecord.CorrelationId__c,
                    Sequence__c = historyRecord.Sequence__c,
                    CreatedTimestamp__c = historyRecord.CreatedTimestamp__c
                ));
            }
        }

        if (!toDelete.isEmpty()) {
            Database.deleteImmediate(toDelete);  // Required for Big Objects
        }
    }

    public void finish(Database.BatchableContext bc) { }
}
```

### Recommended Retention Strategy

| Data Type | Storage Mode | Retention Action | Rationale |
|-----------|--------------|------------------|-----------|
| **Critical audit data** | CUSTOM_OBJECT | ARCHIVE | Full querying during active period, long-term compliance archive |
| **High-volume non-critical** | BIG_OBJECT | User-managed | Direct to cold storage, no intermediate step |
| **Debugging/temporary** | CUSTOM_OBJECT | PURGE | Delete after retention period |
| **External integration** | PLATFORM_EVENT | N/A | No Salesforce storage needed |

---

## Best Practices

### 1. Choose the Right Storage Mode

| Scenario | Recommended Mode |
|----------|-----------------|
| Standard compliance (< 1M records) | CUSTOM_OBJECT |
| High-volume compliance (> 1M records) | BIG_OBJECT |
| External APM integration | PLATFORM_EVENT |
| Performance-critical paths | NONE |

### 2. Configure Retention Appropriately

```
# Compliance requirements
Finance/Healthcare: 365-2555 days (1-7 years)
General audit: 90-365 days
Debugging only: 14-30 days
```

### 3. Monitor Storage Usage

- **Custom Objects**: Monitor Data Storage in Setup
- **Big Objects**: Monitor Big Object Storage allocation
- **Platform Events**: Monitor daily event limits

### 4. Index-Based Queries for Big Objects

```apex
// ✅ CORRECT - Transaction lookup (uses CorrelationId__c - first in index)
SELECT CorrelationId__c, Sequence__c, CreatedTimestamp__c, WorkType__c
FROM UoWAuditHistory__b
WHERE CorrelationId__c = :corrId
ORDER BY CorrelationId__c ASC, Sequence__c ASC, CreatedTimestamp__c DESC
LIMIT 200

// ❌ WRONG - Cannot filter on non-index field
SELECT Id FROM UoWAuditHistory__b
WHERE TransactionStatus__c = 'FAILED'

// ❌ WRONG - Cannot filter DateTime fields in Big Object SOQL
SELECT Id FROM UoWAuditHistory__b
WHERE ArchiveDate__c <= :now
// Use: Query records, then filter ArchiveDate__c in Apex code
```

### 5. Payload Size Management

Platform events have 131KB limit per LongTextArea field. The publisher automatically truncates:

1. Remove timeline spans/events
2. Remove policy evaluation details
3. Remove risk factors
4. Remove statistics
5. Remove governor limits (last resort)

For work items:
1. Remove snapshot
2. Remove stack trace
3. Remove limits consumed

---

## Next Steps

- [Configuration Guide](Configuration-Guide) - Full configuration options
- [OpenTelemetry Integration](OpenTelemetry-Integration) - Distributed tracing
- [Troubleshooting](Troubleshooting) - Common issues
- [Architecture](Architecture) - Package structure and component details

---

**Questions?** See [FAQ](FAQ) or [Troubleshooting](Troubleshooting).

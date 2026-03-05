End-to-end distributed tracing across transaction boundaries, enabling full visibility into cascading operations that execute outside UoW's direct awareness.

## Overview

When a UoW transaction executes DML, it can trigger cascading operations:
- Apex triggers
- Record-triggered flows
- Platform event subscribers
- @future methods
- Queueable jobs

The correlation propagation feature enables these cascading operations to inherit the same `correlationId`, creating a complete audit trail across the entire transaction chain.

## Key Concepts

### Correlation ID vs Transaction ID

| Property | Purpose | Scope |
|----------|---------|-------|
| `correlationId` | Links related transactions (UUID) | Spans entire chain |
| `transactionId` | Unique per execution boundary | Single transaction |
| `parentTransactionId` | Links child to immediate parent | Tree traversal |

### Sync vs Async Boundaries

**Sync Boundary** (same Salesforce transaction):
- Triggers, record-triggered flows running in the same transaction
- Auto-detection works automatically
- Uses static ambient context via `UoWTransactionState`

**Async Boundary** (new Salesforce transaction):
- Platform Events, @future, Queueable, Scheduled Flow paths
- User must explicitly pass correlation
- Uses `UoWTransactionState` serialization

## Auto-Detection in Apex

When you create a `new UnitOfWork('Default')` inside a UoW transaction, it automatically inherits the correlation context:

```apex
// Parent UoW
UnitOfWork parentUow = new UnitOfWork('Default');
parentUow.registerInsert(accounts);
parentUow.commitWork();  // Sets ambient context during execution

// AccountTrigger (runs during commitWork)
trigger AccountTrigger on Account (after insert) {
    // Auto-inherits correlation from parent
    UnitOfWork childUow = new UnitOfWork('Default');
    childUow.registerInsert(contacts);
    childUow.commitWork();  // Same correlationId as parent
}
```

### Auto-Detection Behavior

| Context | State Param | Result |
|---------|-------------|--------|
| Inside UoW | Not provided | Auto-inherit correlation |
| Inside UoW | Provided | Use explicit state (override) |
| Outside UoW | Not provided | Fresh UoW (new correlationId) |
| Outside UoW | Provided | Use explicit state |

## Async Boundary Patterns

### @future Methods

```apex
// Trigger - inside UoW transaction
trigger AccountTrigger on Account (after insert) {
    // Capture state JSON for async
    String stateJson = UoWTransactionState.getCurrentJson();
    MyAsyncService.processAsync(stateJson, Trigger.newMap.keySet());
}

// @future method - new transaction
public class MyAsyncService {
    @future
    public static void processAsync(String stateJson, Set<Id> accountIds) {
        // Reconstruct state from JSON
        UoWTransactionState state = UoWTransactionState.fromJson(stateJson);

        // Pass state to constructor - inherits correlation
        UnitOfWork uow = new UnitOfWork(state);

        // Register work...
        uow.commitWork();  // Same correlationId, new transactionId
    }
}
```

### Platform Events

**Publishing side** - populate event fields:
```apex
My_Event__e event = new My_Event__e();

// Get ambient correlation context
UoWTransactionState current = UoWTransactionState.getCurrent();
if (current != null) {
    event.CorrelationId__c = current.correlationId;
    event.ParentTransactionId__c = current.transactionId;
}

uow.registerPlatformEvent(event, UoWEnums.WorkPhase.POST_DML);
uow.commitWork();
```

**Consuming side** - reconstruct state:
```apex
trigger MyEventTrigger on My_Event__e (after insert) {
    for (My_Event__e evt : Trigger.new) {
        // Create state from event fields
        UoWTransactionState state = UoWTransactionState.fromValues(
            evt.CorrelationId__c,
            evt.ParentTransactionId__c
        );

        // Pass state to constructor
        UnitOfWork uow = new UnitOfWork(state);

        // Register work...
        uow.commitWork();
    }
}
```

### Queueable Jobs

```apex
public class MyQueueable implements Queueable {
    private UoWTransactionState state;
    private List<Id> recordIds;

    public MyQueueable(UoWTransactionState state, List<Id> recordIds) {
        this.state = state;
        this.recordIds = recordIds;
    }

    public void execute(QueueableContext ctx) {
        // Pass state to constructor
        UnitOfWork uow = new UnitOfWork(this.state);

        // Register work...
        uow.commitWork();
    }
}

// Enqueue with state
UoWTransactionState state = UoWTransactionState.getCurrent();
System.enqueueJob(new MyQueueable(state, recordIds));
```

## Flow Integration

### Auto-Detection in Record-Triggered Flows

When a record-triggered flow runs during a UoW transaction, the `UoW: Initialize Transaction` action auto-detects the ambient context:

```
[UoW APEX CODE]
uow.registerInsert(accounts);
uow.commitWork();
  └── INSERT Account
      └── TRIGGERS Record-Triggered Flow

[RECORD-TRIGGERED FLOW]
┌─────────────────────────────────────────┐
│ [UoW: Initialize Transaction]           │ ← Auto-detects ambient
│   (no contextCarrier needed)            │
│   outputs: transactionId, correlationId │ ← INHERITED
│                                         │
│ [UoW: Register Insert]                  │
│   records: {!ContactCollection}         │
│                                         │
│ [UoW: Commit Transaction]               │
│   ↓ Audit: same correlationId           │
└─────────────────────────────────────────┘
```

### Scheduled Flow Paths (Async)

For scheduled/async flow paths, store the carrier and pass it explicitly:

**Immediate path:**
```
[UoW: Initialize Transaction]
  outputs: contextCarrier

[Assign: Store carrier in record field]
  {!recordVar.UoW_ContextCarrier__c} = {!contextCarrier}
```

**Scheduled path (new transaction):**
```
[Get contextCarrier from record field]

[UoW: Initialize Transaction]
  contextCarrier: {!storedContextCarrier}  ← EXPLICIT
  outputs: transactionId, correlationId     ← FROM CARRIER
```

## Opting Out

To explicitly start a new correlation chain (ignoring ambient context):

```apex
// Even if inside a UoW transaction, start fresh
UnitOfWork uow = new UnitOfWork('Default').asRoot();
// Has new correlationId, no parentTransactionId
```

## Accessing Ambient Context

### Check if Inside UoW Transaction

```apex
if (UoWTransactionState.hasCurrent()) {
    // Currently executing inside a UoW commitWork()
}
```

### Get Ambient Transaction State

```apex
UoWTransactionState current = UoWTransactionState.getCurrent();
if (current != null) {
    String correlationId = current.correlationId;
    String transactionId = current.transactionId;
    Integer asyncDepth = current.asyncDepth;
}
```

### Get State for Async

```apex
// As object (for Queueable state)
UoWTransactionState state = UoWTransactionState.getCurrent();

// As JSON (for @future parameters)
String stateJson = UoWTransactionState.getCurrentJson();
```

## API Reference

### UoWTransactionState Static Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `hasCurrent()` | `Boolean` | True if inside UoW transaction |
| `getCurrent()` | `UoWTransactionState` | Current transaction state or null |
| `getCurrentJson()` | `String` | JSON state for @future or null |
| `fromJson(String)` | `UoWTransactionState` | Deserialize from JSON |
| `fromValues(String, String)` | `UoWTransactionState` | Create from correlation/parent IDs |

### UoWTransactionState Properties

| Property | Type | Description |
|----------|------|-------------|
| `correlationId` | `String` | UUID linking related transactions |
| `transactionId` | `String` | Unique ID for this transaction |
| `asyncDepth` | `Integer` | Depth in async chain (0 = root) |
| `capturedAt` | `DateTime` | When this state was captured |

### UoWTransactionState Instance Methods

| Method | Description |
|--------|-------------|
| `toJson()` | Serialize to JSON |
| `applyTo(UnitOfWork)` | Apply context to UoW instance |

### UnitOfWork Constructors

| Constructor | Description |
|------------|-------------|
| `UnitOfWork()` | Auto-detect ambient context |
| `UnitOfWork(String config)` | With config, auto-detect ambient |
| `UnitOfWork(UoWTransactionState state)` | Explicit state, no auto-detect |
| `UnitOfWork(String config, UoWTransactionState state)` | Both config and state |

### UnitOfWork.asRoot()

```apex
// Opt-out: start new correlation chain
UnitOfWork uow = new UnitOfWork('Default').asRoot();
```

## Best Practices

1. **Let auto-detection work for sync operations** - Don't pass state unnecessarily
2. **Always pass state across async boundaries** - @future, Queueable, Platform Events
3. **Use `asRoot()` sparingly** - Only when you explicitly want a new chain
4. **Store carrier in record fields for scheduled flows** - Retrieve in async path
5. **Add correlation fields to Platform Events** - Enable tracing across event boundaries

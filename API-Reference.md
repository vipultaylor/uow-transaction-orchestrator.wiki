Complete API documentation for the UoW Transaction Orchestrator framework.

---

## Quick Navigation

### Core Classes
- [UnitOfWork](#unitofwork) - Main API for transaction orchestration
- [UoWContext](#uowcontext) - Execution context and state
- [UoWResult](#uowresult) - Transaction results and outcomes

### Work Item Classes
- [UoWDmlWorkItem](#uowdmlworkitem) - DML operation work item
- [UoWEmailWorkItem](#uowemailworkitem) - Email work item
- [UoWEventWorkItem](#uoweventworkitem) - Platform event work item
- [UoWNotificationWorkItem](#uownotificationworkitem) - Notification work item
- [UoWFlowWorkItem](#uowflowworkitem) - Flow invocation work item
- [UoWCalloutWorkItem](#uowcalloutworkitem) - HTTP callout work item

### Extension Interfaces
- [IEventPublishFailureHandler](#ieventpublishfailurehandler) - Async event failure handling
- [UoWEventPublishFailureContext](#uoweventpublishfailurecontext) - Failure context data

### Enumerations
- [UoWEnums](#uowenums) - Framework enumerations

---

## UnitOfWork

Main API class for transaction orchestration using the Unit of Work pattern.

### Constructors

```apex
// Default constructor (uses Default configuration)
UnitOfWork uow = new UnitOfWork('Default');

// With named configuration
UnitOfWork uow = new UnitOfWork('ConfigName');
```

### DML Registration Methods

All DML registration methods return a `UoWDmlWorkItem` for fluent configuration.

#### registerInsert

```apex
// Single record
UoWDmlWorkItem workItem = uow.registerInsert(account);

// Multiple records
UoWDmlWorkItem workItem = uow.registerInsert(accountList);
```

**Returns:** `UoWDmlWorkItem`

#### registerUpdate

```apex
UoWDmlWorkItem workItem = uow.registerUpdate(account);
UoWDmlWorkItem workItem = uow.registerUpdate(accountList);
```

**Returns:** `UoWDmlWorkItem`

#### registerUpsert

```apex
// With external ID field
UoWDmlWorkItem workItem = uow.registerUpsert(account, Account.ExternalId__c);
UoWDmlWorkItem workItem = uow.registerUpsert(accountList, Account.ExternalId__c);
```

**Returns:** `UoWDmlWorkItem`

#### registerDelete

```apex
UoWDmlWorkItem workItem = uow.registerDelete(account);
UoWDmlWorkItem workItem = uow.registerDelete(accountList);
```

**Returns:** `UoWDmlWorkItem`

#### registerUndelete

```apex
UoWDmlWorkItem workItem = uow.registerUndelete(account);
UoWDmlWorkItem workItem = uow.registerUndelete(accountList);
```

**Returns:** `UoWDmlWorkItem`

### Relationship Registration

```apex
// Single child to parent
uow.relate(contact, Contact.AccountId, account);

// Multiple children to single parent
uow.relate(contactList, Contact.AccountId, account);
```

**Parameters:**
- `child/children` - SObject or List<SObject> (child records)
- `relationshipField` - Schema.SObjectField (lookup field on child)
- `parent` - SObject (parent record)

**Returns:** `UnitOfWork` (for chaining)

**Example:**
```apex
Account acc = new Account(Name = 'Test');
Contact con = new Contact(LastName = 'Smith');
uow.registerInsert(acc);
uow.registerInsert(con);
uow.relate(con, Contact.AccountId, acc);
uow.commitWork();
```

### Platform Event Registration

```apex
// Default phase (POST_DML)
UoWEventWorkItem workItem = uow.registerPlatformEvent(myEvent);
UoWEventWorkItem workItem = uow.registerPlatformEvent(eventList);

// With explicit phase
UoWEventWorkItem workItem = uow.registerPlatformEvent(myEvent, UoWEnums.WorkPhase.ON_SUCCESS);
```

**Returns:** `UoWEventWorkItem`

### Email Registration

```apex
// Default phase (ON_SUCCESS)
UoWEmailWorkItem workItem = uow.registerEmail(emailMessage);
UoWEmailWorkItem workItem = uow.registerEmail(emailList);

// With explicit phase
UoWEmailWorkItem workItem = uow.registerEmail(emailMessage, UoWEnums.WorkPhase.ON_FAILURE);
```

**Returns:** `UoWEmailWorkItem`

### Notification Registration

```apex
// Default phase (ON_SUCCESS)
UoWNotificationWorkItem workItem = uow.registerNotification();

// With explicit phase
UoWNotificationWorkItem workItem = uow.registerNotification(UoWEnums.WorkPhase.POST_DML);

// Fluent configuration
uow.registerNotification()
    .withNotificationType(notifTypeId, 'NotificationTypeName')
    .withRecipients(userIds)
    .withTitle('Record Created')
    .withBody('Your record has been created')
    .withTargetId(recordId);
```

**Returns:** `UoWNotificationWorkItem`

### Flow Registration

```apex
// Default phase (POST_DML)
UoWFlowWorkItem workItem = uow.registerFlowExecution('FlowApiName');

// With explicit phase
UoWFlowWorkItem workItem = uow.registerFlowExecution('FlowApiName', UoWEnums.WorkPhase.PRE_DML);

// With inputs
uow.registerFlowExecution('FlowApiName')
    .withInput('recordId', accountId)
    .withInput('status', 'Active');
```

**Returns:** `UoWFlowWorkItem`

### Callout Registration

```apex
// Basic callout
UoWCalloutWorkItem workItem = uow.registerCallout('callout:MyAPI/endpoint');

// With method
UoWCalloutWorkItem workItem = uow.registerCallout('callout:MyAPI/endpoint', 'POST');

// Fluent configuration
uow.registerCallout('callout:MyAPI/endpoint', 'POST')
    .withBody(JSON.serialize(data))
    .withHeader('Content-Type', 'application/json')
    .withTimeout(30000);
```

**Returns:** `UoWCalloutWorkItem`

### Commit Methods

```apex
// Synchronous (default)
UoWResult result = uow.commitWork();

// With commit mode
UoWResult result = uow.commitWork(UoWEnums.CommitMode.SYNC);
UoWResult result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
```

**Returns:** `UoWResult`

### Configuration Methods

```apex
// Get context
UoWContext ctx = uow.getContext();

// Get plan
UoWPlan plan = uow.getPlan();

// Enable dry run mode
uow.asDryRun();

// Set business scenario for audit categorization
uow.setScenario('Standard Mortgage');

// Enable/disable tracing
uow.enableTracing();
uow.disableTracing();
```

### Extensibility Configuration

```apex
// Add plugin
uow.withPlugin(myPlugin);

// Disable plugin
uow.withoutPlugin('PluginClassName');

// Add policy
uow.withPolicy(myPolicy);

// Override DML strategy for object
uow.withDmlStrategy(Account.SObjectType, myStrategy);

// Override channels
uow.withEventChannel(myEventChannel);
uow.withEmailChannel(myEmailChannel);
uow.withNotificationChannel(myNotificationChannel);
uow.withFlowChannel(myFlowChannel);
uow.withCalloutStrategy(myCalloutStrategy);

// Override risk assessor
uow.withRiskAssessor(myRiskAssessor);

// Override approval channel
uow.withApprovalChannel(myApprovalChannel);

// Override transaction finalizer
uow.withTransactionFinalizer(myFinalizer);

// Override event publish failure handler
uow.withEventPublishFailureHandler(myHandler);
```

---

## UoWContext

Execution context containing configuration, state, and runtime information.

### Properties

```apex
public String transactionId { get; private set; }    // Internal transaction ID
public String correlationId { get; private set; }    // Distributed correlation ID (UUID)
public String configurationName { get; private set; } // Configuration name
public DateTime startedAt { get; private set; }      // Start timestamp
public Boolean isDryRun;                              // Dry run mode flag
```

### Methods

```apex
// Get feature settings
UoWFeatureSettings settings = ctx.getFeatureSettings();

// Get session context
UoWSessionContext session = ctx.getSessionContext();

// Check if agent transaction
Boolean isAgent = ctx.isAgentTransaction();

// Message methods
ctx.debug('Debug message', 'SourceClass');
ctx.info('Information message', 'SourceClass');
ctx.warn('Warning message', 'SourceClass');
ctx.error('Error message', 'SourceClass');

// Get messages
List<UoWMessage> messages = ctx.getMessages();
List<UoWMessage> errors = ctx.getMessagesByLevel(LoggingLevel.ERROR);
```

---

## UoWResult

Transaction result containing outcome, statistics, errors, and messages.

### Properties

```apex
public String transactionId { get; private set; }      // Internal transaction ID
public String correlationId { get; private set; }      // Distributed correlation ID
public UoWEnums.TransactionStatus transactionStatus;   // Final status
public UoWEnums.CommitMode commitMode;                 // Commit mode used
public Boolean isDryRun { get; private set; }          // Was dry run
public DateTime startedAt { get; private set; }        // Start time
public DateTime completedAt { get; private set; }      // Completion time
public Long executionTimeMs { get; private set; }      // Execution duration
```

### Status Methods

```apex
// Check success
Boolean success = result.isSuccess();
Boolean hasErrors = result.hasErrors();
Boolean hasWarnings = result.hasWarnings();

// Transaction status
UoWEnums.TransactionStatus status = result.transactionStatus;
```

### Error Methods

```apex
// Get all errors
List<UoWExceptionService.ErrorInfo> errors = result.getErrors();

// Iterate errors
for (UoWExceptionService.ErrorInfo error : errors) {
    System.debug('Error: ' + error.errorMessage);
    System.debug('Type: ' + error.errorType);
}
```

### Message Methods

```apex
// Get all messages
List<UoWMessage> messages = result.getMessages();

// Get by level
List<UoWMessage> errors = result.getMessagesByLevel(LoggingLevel.ERROR);
List<UoWMessage> warnings = result.getMessagesByLevel(LoggingLevel.WARN);

// Add messages
result.info('Information', 'Source');
result.warn('Warning', 'Source');
result.error('Error', 'Source');
```

### Work Item Access

```apex
// Get all work items sorted by execution sequence
List<UoWWorkItem> workItems = result.getAllWorkItems();

// Get by type
List<UoWDmlWorkItem> dmlWork = result.getAllDmlWork();
List<UoWEventWorkItem> eventWork = result.getAllEventWork();
List<UoWEmailWorkItem> emailWork = result.getAllEmailWork();
List<UoWNotificationWorkItem> notificationWork = result.getAllNotificationWork();
List<UoWFlowWorkItem> flowWork = result.getAllFlowWork();
List<UoWCalloutWorkItem> calloutWork = result.getAllCalloutWork();
```

### Statistics

```apex
UoWStatisticsTracker.TransactionStats stats = result.statistics;

// DML statistics
stats.dmlStats.inserts.records.successes;
stats.dmlStats.updates.records.successes;
stats.dmlStats.deletes.records.successes;

// Other work type statistics
stats.eventStats.events.published;
stats.emailStats.emails.sent;
stats.notificationStats.notifications.sent;
stats.flowStats.flows.executed;
stats.calloutStats.callouts.executed;

// Execution time
Long executionTimeMs = stats.executionTimeMs;
```

### Distributed Tracing

```apex
// Get trace summary (null if tracing disabled)
UoWTracer.TraceSummary trace = result.getTraceSummary();

if (trace != null) {
    System.debug('Trace ID: ' + trace.traceId);
    System.debug('Total Spans: ' + trace.totalSpans);
}

// Export trace data
String spansJson = result.getSpansJson();
String eventsJson = result.getEventsJson();
```

---

## UoWDmlWorkItem

Work item for DML operations (INSERT, UPDATE, UPSERT, DELETE, UNDELETE).

### Fluent Methods

```apex
// Allow partial success
workItem.continueOnError();

// Fail-fast mode (default)
workItem.failFast();
```

### Properties

```apex
public UoWEnums.DmlOperation operation;     // DML operation type
public String sobjectTypeName;               // SObject API name
public List<SObject> getOriginalRecords();   // Get original records
public List<RecordSnapshot> getSnapshots();  // Get record snapshots
```

**Example:**
```apex
uow.registerInsert(accounts)
    .continueOnError();  // Allow partial success
```

---

## UoWEventWorkItem

Work item for platform event publishing.

### Fluent Methods

```apex
workItem.continueOnError();
workItem.failFast();
```

### Properties

```apex
public UoWEnums.WorkPhase executionPhase;   // Execution phase
public String sobjectTypeName;               // Event type name
public List<SObject> events;                 // Events to publish
```

---

## UoWEmailWorkItem

Work item for email sending.

### Fluent Methods

```apex
workItem.continueOnError();  // Default for emails
workItem.failFast();
```

### Properties

```apex
public UoWEnums.WorkPhase executionPhase;   // Execution phase
public List<Messaging.Email> emails;         // Emails to send
```

---

## UoWNotificationWorkItem

Work item for custom notifications.

### Fluent Methods

```apex
// Configure notification
workItem.withNotificationType(notifTypeId, 'NotificationTypeName');
workItem.withRecipient(userId);
workItem.withRecipients(userIds);
workItem.withTitle('Notification Title');
workItem.withBody('Notification body text');
workItem.withTargetId(recordId);

// Error handling
workItem.continueOnError();  // Default for notifications
workItem.failFast();
```

### Properties

```apex
public UoWEnums.WorkPhase executionPhase;
public String customNotifTypeId;
public String customNotifTypeName;
public Set<String> recipientIds;
public String title;
public String body;
public String targetId;
```

**Example:**
```apex
uow.registerNotification()
    .withNotificationType(notifTypeId, 'MyNotification')
    .withRecipients(new Set<String>{ UserInfo.getUserId() })
    .withTitle('Record Created')
    .withBody('Your record has been created')
    .withTargetId(recordId);
```

---

## UoWFlowWorkItem

Work item for flow execution.

### Fluent Methods

```apex
// Add inputs
workItem.withInput('inputName', inputValue);
workItem.withInputs(inputMap);

// Error handling
workItem.continueOnError();
workItem.failFast();
```

### Properties

```apex
public UoWEnums.WorkPhase executionPhase;
public String flowApiName;
public Map<String, Object> flowInputs;
public Map<String, Object> flowOutputs;
```

**Example:**
```apex
uow.registerFlowExecution('ProcessRecordFlow')
    .withInput('recordId', accountId)
    .withInput('status', 'Active');
```

---

## UoWCalloutWorkItem

Work item for HTTP callouts.

### Fluent Methods

```apex
// Configure request
workItem.withMethod('POST');
workItem.withHeader('Content-Type', 'application/json');
workItem.withQueryParam('key', 'value');
workItem.withBody(jsonBody);
workItem.withTimeout(30000);
workItem.withRetryConfig(UoWRetryConfigs.standard());

// Error handling
workItem.continueOnError();
workItem.failFast();
```

### Properties

```apex
public String endpoint;
public String httpMethod;
public Map<String, String> headers;
public Map<String, String> queryParams;
public String requestBody;
public Integer timeoutMs;
public UoWRetryConfig retryConfig;
public HttpResponse response;  // After execution
```

**Example:**
```apex
uow.registerCallout('callout:MyAPI/endpoint', 'POST')
    .withBody(JSON.serialize(data))
    .withHeader('Content-Type', 'application/json')
    .withTimeout(30000)
    .withRetryConfig(UoWRetryConfigs.standard());
```

---

## IEventPublishFailureHandler

Interface for handling asynchronous platform event delivery failures. Called when `EventBus` fails to deliver events after transaction commit.

**Package:** `uow-core` (interface only, no default implementation)

### Methods

```apex
public interface IEventPublishFailureHandler {
    String getName();
    void handleFailure(UoWEventPublishFailureContext failureContext);
}
```

| Method | Return | Description |
|--------|--------|-------------|
| `getName()` | `String` | Handler name for logging and debugging |
| `handleFailure(failureContext)` | `void` | Handle an async delivery failure. Runs in a **separate transaction** |

### Registration

```apex
// Runtime override
uow.withEventPublishFailureHandler(new MyHandler());

// Via UoWConfiguration__mdt
EventPublishFailureHandlerClassName__c = 'MyHandler'
```

**Resolution Priority:** Runtime override → Configuration → None (optional, no default)

**See Also:** [Extending Framework - Custom Event Publish Failure Handlers](Extending-Framework#custom-event-publish-failure-handlers)

---

## UoWEventPublishFailureContext

Standalone context class passed to `IEventPublishFailureHandler.handleFailure()`. Contains transaction identity, failure counts, and optional domain metadata captured at publish time.

### Fields

```apex
public class UoWEventPublishFailureContext {
    public String correlationId;        // Correlation ID from the publishing transaction
    public String transactionId;        // Transaction ID from the publishing transaction
    public String workId;               // Work item ID that published the events
    public Integer failedEventCount;    // Number of events that failed to deliver
    public Integer publishedEventCount; // Total events originally published
    public DateTime failedAt;           // When the failure callback executed
    public Map<String, String> metadata; // Optional domain-specific metadata
}
```

| Field | Type | Description |
|-------|------|-------------|
| `correlationId` | `String` | Distributed correlation ID (UUID) |
| `transactionId` | `String` | Internal transaction ID |
| `workId` | `String` | Work item ID that published the events |
| `failedEventCount` | `Integer` | Number of events that failed delivery |
| `publishedEventCount` | `Integer` | Total events originally published in the batch |
| `failedAt` | `DateTime` | Timestamp when the failure callback executed |
| `metadata` | `Map<String, String>` | Domain-specific metadata (e.g., `storageMode` for audit failures) |

---

## UoWEnums

Framework enumerations.

### TransactionStatus

```apex
public enum TransactionStatus {
    IN_PROGRESS,              // Transaction is currently executing
    ENQUEUED,                 // Successfully enqueued for async execution
    PENDING_APPROVAL,         // Waiting for approval
    SUCCESS,                  // All operations succeeded
    PARTIAL_SUCCESS,          // Some records failed (continueOnError=true)
    FAILED,                   // Exception thrown, no rollback
    ROLLED_BACK,              // Exception thrown, rolled back
    DENIED_BY_POLICY,         // Policy blocked execution
    SKIPPED                   // No work items registered (empty plan)
}
```

### CommitMode

```apex
public enum CommitMode {
    SYNC,   // Execute immediately (default)
    ASYNC   // Execute asynchronously (Queueable)
}
```

### WorkPhase

```apex
public enum WorkPhase {
    PRE_DML,            // Before any DML
    POST_DML,           // After successful DML
    ON_SUCCESS,         // Only on success
    ON_FAILURE,         // Only on failure
    ON_FINALIZATION     // Always executes
}
```

### DmlOperation

```apex
public enum DmlOperation {
    INSERT_OP,
    UPSERT_OP,
    UPDATE_OP,
    DELETE_OP,
    UNDELETE_OP
}
```

### WorkType

```apex
public enum WorkType {
    DML,
    EVENT,
    FLOW,
    EMAIL,
    NOTIFICATION,
    CALLOUT
}
```

---

## Next Steps

- [Getting Started](Getting-Started) - Quick start guide
- [DML Operations](DML-Operations) - Detailed DML documentation
- [Relationships](Relationships) - Parent-child relationship handling
- [Configuration Guide](Configuration-Guide) - Metadata setup
- [Extending Framework](Extending-Framework) - Custom implementations

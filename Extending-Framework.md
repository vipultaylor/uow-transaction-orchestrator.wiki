Learn how to extend the UoW Transaction Orchestrator with custom policies, plugins, strategies, and channels.

---

## Extension Points

The framework provides 11 extension interfaces:

| Interface | Purpose | Use When |
|-----------|---------|----------|
| [IPolicy](#custom-policies) | Governance evaluation | Validate business rules, assess risk |
| [IPlugin](#custom-plugins) | Lifecycle hooks | Audit, logging, notifications |
| [IDmlStrategy](#custom-dml-strategies) | DML execution | Custom DML logic, retry patterns |
| [IRiskAssessor](#custom-risk-assessors) | Risk scoring | Custom risk calculation |
| [IApprovalChannel](#custom-approval-channels) | Approval delivery | Custom approval systems |
| [IEventChannel](#custom-event-channels) | Event publishing | Custom event delivery |
| [IEmailChannel](#custom-email-channels) | Email delivery | Custom email systems |
| [INotificationChannel](#custom-notification-channels) | Notification delivery | Custom notification systems |
| [IFlowChannel](#custom-flow-channels) | Flow execution | Custom flow invocation |
| [IEventPublishFailureHandler](#custom-event-publish-failure-handlers) | Async event failure handling | Persist or alert on async delivery failures |
| [ITransactionFinalizer](#custom-transaction-finalizers) | Async completion handling | Error logging, cleanup, notifications |

---

## Custom Policies

Policies evaluate execution plans and suggest actions based on governance rules.

### IPolicy Interface

```apex
public interface IPolicy {
    String getName();
    Boolean isCritical();
    UoWPolicyEvaluation.Evaluation evaluate(UoWContext ctx, UoWWorkItem workItem);
    List<UoWPolicyEvaluation.Evaluation> evaluatePlan(UoWContext ctx, UoWPlan plan);
}
```

### Implementation Pattern

```apex
public class MyCustomPolicy extends UoWBasePolicy implements UoWInterfaces.IPolicy {

    // Constructor with settings
    public MyCustomPolicy(Map<String, Object> settings) {
        super('MyCustomPolicy', settings);
    }

    // No-arg constructor for registry
    public MyCustomPolicy() {
        this(new Map<String, Object>());
    }

    /**
     * @description Evaluate entire execution plan
     */
    public override List<UoWPolicyEvaluation.Evaluation> evaluatePlan(
        UoWContext ctx,
        UoWPlan plan
    ) {
        List<UoWPolicyEvaluation.Evaluation> evaluations = new List<UoWPolicyEvaluation.Evaluation>();

        // Get policy settings
        Boolean strictMode = (Boolean) getSetting('strictMode', false);
        Integer threshold = (Integer) getSetting('threshold', 100);

        // Evaluate plan
        Integer recordCount = plan.getPlannedDmlWork().size();

        if (recordCount > threshold) {
            // Create evaluation with HIGH risk
            UoWPolicyEvaluation.Evaluation eval = createHighRiskEvaluation(
                String.format('Transaction exceeds threshold: {0} > {1}',
                    new String[]{ String.valueOf(recordCount), String.valueOf(threshold) })
            );

            // Add evidence
            eval.evidence.put('recordCount', recordCount);
            eval.evidence.put('threshold', threshold);

            // Suggest action
            if (strictMode) {
                eval.action = UoWEnums.PolicyAction.DENY;
            } else {
                eval.action = UoWEnums.PolicyAction.REQUIRE_APPROVAL;
            }

            evaluations.add(eval);
        } else {
            // Low risk - allow
            evaluations.add(createLowRiskEvaluation('Within threshold'));
        }

        return evaluations;
    }
}
```

### Base Class Helpers

`UoWBasePolicy` provides common patterns:

```apex
// Create evaluations by risk level
createLowRiskEvaluation(String reason)
createMediumRiskEvaluation(String reason)
createHighRiskEvaluation(String reason)
createCriticalRiskEvaluation(String reason)

// Create evaluations by action
createApprovalRequiredEvaluation(String reason)
createDeniedEvaluation(String reason)
createMaskEvaluation(String reason, Set<String> fieldsToMask)

// Get settings with defaults
Object getSetting(String key, Object defaultValue)
```

### Registration

Create `UoWPolicySetting__mdt` record:

```
Label: My Custom Policy
Policy Setting Name: My_Custom_Policy
Policy Class Name: MyCustomPolicy
Is Enabled: ☑
Evaluation Order: 40
Settings:
{
  "strictMode": false,
  "threshold": 100
}
```

### Real-World Example: Financial Transaction Policy

```apex
public class FinancialTransactionPolicy extends UoWBasePolicy implements UoWInterfaces.IPolicy {

    public FinancialTransactionPolicy() {
        super('FinancialTransactionPolicy', new Map<String, Object>());
    }

    public override List<UoWPolicyEvaluation.Evaluation> evaluatePlan(
        UoWContext ctx,
        UoWPlan plan
    ) {
        List<UoWPolicyEvaluation.Evaluation> evaluations = new List<UoWPolicyEvaluation.Evaluation>();

        Decimal totalAmount = 0;
        Integer recordCount = 0;

        // Analyze financial records
        for (UoWDmlWorkItem workItem : plan.getPlannedDmlWork()) {
            if (workItem.sObjectType == Schema.Payment__c.SObjectType) {
                for (SObject record : workItem.records) {
                    Payment__c payment = (Payment__c) record;
                    totalAmount += payment.Amount__c;
                    recordCount++;
                }
            }
        }

        // Evaluate risk
        if (totalAmount > 10000) {
            // High-value transaction
            UoWPolicyEvaluation.Evaluation eval = createHighRiskEvaluation(
                String.format('High-value transaction: ${0}',
                    new String[]{ String.valueOf(totalAmount) })
            );
            eval.action = UoWEnums.PolicyAction.REQUIRE_APPROVAL;
            eval.evidence.put('totalAmount', totalAmount);
            eval.evidence.put('recordCount', recordCount);
            ctx.addRiskFactor('high_value_financial', 30.0);
            evaluations.add(eval);
        } else if (totalAmount > 5000) {
            // Medium-value transaction
            UoWPolicyEvaluation.Evaluation eval = createMediumRiskEvaluation(
                String.format('Medium-value transaction: ${0}',
                    new String[]{ String.valueOf(totalAmount) })
            );
            ctx.addRiskFactor('medium_value_financial', 15.0);
            evaluations.add(eval);
        } else {
            evaluations.add(createLowRiskEvaluation('Low-value transaction'));
        }

        return evaluations;
    }
}
```

---

## Custom Plugins

Plugins hook into transaction lifecycle for cross-cutting concerns like auditing and notifications.

### IPlugin Interface

```apex
public interface IPlugin {
    String getName();
    UoWEnums.PluginCategory getCategory();
    Boolean isCritical();
    UoWPluginExecutor.PhaseResult onBeforeCommit(UoWContext ctx, UoWPlan plan, UoWResult result);
    UoWPluginExecutor.PhaseResult onAfterCommit(UoWContext ctx, UoWResult result);
    UoWPluginExecutor.PhaseResult onError(UoWContext ctx, Exception ex, UoWResult result);
    UoWPluginExecutor.PhaseResult onFinally(UoWContext ctx, UoWResult result);
}
```

### PhaseResult Enum

Plugin lifecycle methods return `UoWPluginExecutor.PhaseResult` to indicate whether they performed work:

```apex
public enum PhaseResult {
    EXECUTED,           // Plugin ran and performed work
    SKIPPED,            // Plugin ran but conditions not met (e.g., dry run, feature disabled)
    NOT_IMPLEMENTED     // Plugin doesn't implement this phase (default from base class)
}
```

**Why PhaseResult?**
- **Accurate Trace Events**: Only `EXECUTED` phases generate trace events for third-party systems
- **Clear Semantics**: Distinguishes "did nothing" from "ran but skipped"
- **Self-Documenting**: Plugin author explicitly declares their intent

### Implementation Pattern

```apex
public class MyCustomPlugin extends UoWBasePlugin implements UoWInterfaces.IPlugin {

    // Constructor with settings
    public MyCustomPlugin(Map<String, Object> settings) {
        super('MyCustomPlugin', false, settings); // false = non-critical
    }

    // No-arg constructor for registry
    public MyCustomPlugin() {
        this(new Map<String, Object>());
    }

    /**
     * @description Called before transaction execution
     * @return PhaseResult indicating whether work was performed
     */
    public override UoWPluginExecutor.PhaseResult onBeforeCommit(UoWContext ctx, UoWPlan plan, UoWResult result) {
        // Validation, setup, logging
        result.info('MyCustomPlugin: Before commit', this.pluginName);
        return UoWPluginExecutor.PhaseResult.EXECUTED;
    }

    /**
     * @description Called after successful commit
     * @return PhaseResult indicating whether work was performed
     */
    public override UoWPluginExecutor.PhaseResult onAfterCommit(UoWContext ctx, UoWResult result) {
        // Post-processing, notifications
        result.info('MyCustomPlugin: After commit', this.pluginName);
        return UoWPluginExecutor.PhaseResult.EXECUTED;
    }

    /**
     * @description Called on transaction error
     * @return PhaseResult indicating whether work was performed
     */
    public override UoWPluginExecutor.PhaseResult onError(UoWContext ctx, Exception ex, UoWResult result) {
        // Error logging, alerting
        result.error('MyCustomPlugin: Error - ' + ex.getMessage(), this.pluginName);
        return UoWPluginExecutor.PhaseResult.EXECUTED;
    }

    /**
     * @description Always called (finally block)
     * @return PhaseResult indicating whether work was performed
     */
    public override UoWPluginExecutor.PhaseResult onFinally(UoWContext ctx, UoWResult result) {
        // Cleanup, resource release
        result.info('MyCustomPlugin: Finally', this.pluginName);
        return UoWPluginExecutor.PhaseResult.EXECUTED;
    }

    /**
     * @return True if plugin failure should abort transaction
     */
    public override Boolean isCritical() {
        return false; // Non-critical plugin
    }
}
```

### Critical vs Non-Critical Plugins

Plugins can be marked as **critical** or **non-critical** to control transaction failure behavior when the plugin throws an exception.

#### Critical Plugins

**Critical plugins** (`isCritical() = true`) are essential to transaction integrity. If a plugin throws an exception, the transaction **fails**.

```apex
public class SecurityValidationPlugin extends UoWBasePlugin {

    public SecurityValidationPlugin() {
        super('SecurityValidationPlugin', UoWEnums.PluginCategory.STANDARD);
    }

    public override Boolean isCritical() {
        return true;  // Critical - exceptions fail transaction
    }

    public override UoWPluginExecutor.PhaseResult onBeforeCommit(UoWContext ctx, UoWPlan plan, UoWResult result) {
        // Critical security checks
        if (!validateSecurityToken(ctx)) {
            throw new UoWExceptionService.UoWException('Security validation failed');
            // → Transaction will be rolled back
        }
        return UoWPluginExecutor.PhaseResult.EXECUTED;
    }
}
```

**Behavior:**
- Exception message: `"CRITICAL PLUGIN FAILURE - {PluginName} failed during {phase}: {error}"`
- Transaction status: `FAILED` (plugin execution happens before savepoint)
- Error added to `result.errors` collection

**Use Cases:**
- Idempotency checks (prevent duplicate processing)
- Security validation (token verification, authorization)
- Data integrity enforcement (referential integrity)

#### Non-Critical Plugins (Default)

**Non-critical plugins** (`isCritical() = false`) provide auxiliary functionality. If a plugin throws an exception, a warning is logged and the transaction **continues**.

```apex
public class AuditLogPlugin extends UoWBasePlugin {

    public AuditLogPlugin() {
        super('AuditLogPlugin', UoWEnums.PluginCategory.AUDIT);
    }

    public override Boolean isCritical() {
        return false;  // Non-critical - exceptions logged as warnings
    }

    public override UoWPluginExecutor.PhaseResult onAfterCommit(UoWContext ctx, UoWResult result) {
        // External logging might fail
        ExternalLogger.log(result);
        // If this throws, framework logs warning and continues
        return UoWPluginExecutor.PhaseResult.EXECUTED;
    }
}
```

**Behavior:**
- Warning message: `"Plugin {PluginName} failed during {phase} but transaction continues (non-critical plugin)"`
- Transaction status: `SUCCESS` (continues normally)
- Warning logged via `ctx.warn()`

**Use Cases:**
- Audit logging (external systems)
- Telemetry/analytics (metrics collection)
- Notifications (Slack, email alerts)
- Optional integrations

#### Default Behavior

`UoWBasePlugin` returns `false` by default (non-blocking):

```apex
public virtual class UoWBasePlugin implements UoWInterfaces.IPlugin {

    public virtual Boolean isCritical() {
        return false;  // Default: non-critical (non-blocking)
    }
}
```

**Rationale:** Most plugins (auditing, logging, notifications) should **not block** transactions. Critical behavior must be explicitly opted into.

#### Plugin Categories

Plugins can also be categorized by purpose using `PluginCategory`:

```apex
public enum PluginCategory {
    STANDARD,   // Standard plugins (idempotency, security, etc.) - execute first
    AUDIT,      // Audit/logging plugins - execute last after final status is set
    APPROVAL,   // Approval services - manage approval workflow lifecycle
    CUSTOM      // Custom user plugins - execute in between
}
```

**Example:**
```apex
public class IdempotencyPlugin extends UoWBasePlugin {

    public IdempotencyPlugin() {
        super('IdempotencyPlugin', UoWEnums.PluginCategory.STANDARD);
    }

    public override Boolean isCritical() {
        return true;  // Idempotency failures must block transaction
    }

    public override UoWEnums.PluginCategory getCategory() {
        return UoWEnums.PluginCategory.STANDARD;
    }
}
```

#### Best Practices

**✅ DO:**
- Use `isCritical() = true` for idempotency, security, and data integrity plugins
- Use `isCritical() = false` for audit, logging, and notification plugins (default)
- Document why a plugin is critical in comments
- Test both success and exception scenarios

**❌ DON'T:**
- Make all plugins critical - most should be non-critical
- Use critical plugins for external integrations (Slack, email) - these should be non-critical
- Assume plugins block by default - they don't (default is `false`)

**Example Decision Matrix:**

| Plugin Type | Critical? | Reason |
|-------------|-----------|--------|
| Idempotency Check | ✅ Yes | Prevents duplicate processing |
| Security Validation | ✅ Yes | Transaction integrity requirement |
| Audit Logging | ❌ No | Should not block transactions |
| Slack Notifications | ❌ No | External service, optional |
| Telemetry Collection | ❌ No | Metrics should not affect transactions |

### Registration

Create `UoWPluginSetting__mdt` record:

```
Label: My Custom Plugin
Plugin Setting Name: My_Custom_Plugin
Plugin Class Name: MyCustomPlugin
Is Enabled: ☑
Execution Order: 50
Is Critical: ☐
Settings:
{
  "notificationEmail": "admin@example.com"
}
```

### Real-World Example: Slack Notification Plugin

```apex
public class SlackNotificationPlugin extends UoWBasePlugin implements UoWInterfaces.IPlugin {

    private String webhookUrl;
    private String channel;

    public SlackNotificationPlugin(Map<String, Object> settings) {
        super('SlackNotificationPlugin', false, settings);
        this.webhookUrl = (String) settings.get('webhookUrl');
        this.channel = (String) settings.get('channel');
    }

    public SlackNotificationPlugin() {
        this(new Map<String, Object>());
    }

    public override UoWPluginExecutor.PhaseResult onAfterCommit(UoWContext ctx, UoWResult result) {
        // Send success notification to Slack
        if (result.isSuccess() && result.getStatistics().totalRecordsProcessed > 100) {
            sendSlackMessage(
                ':white_check_mark: Large transaction succeeded',
                String.format('Processed {0} records in {1}ms',
                    new String[]{
                        String.valueOf(result.getStatistics().totalRecordsProcessed),
                        String.valueOf(result.executionTimeMs)
                    }
                ),
                'good'
            );
            return UoWPluginExecutor.PhaseResult.EXECUTED;
        }
        return UoWPluginExecutor.PhaseResult.SKIPPED;
    }

    public override UoWPluginExecutor.PhaseResult onError(UoWContext ctx, Exception ex, UoWResult result) {
        // Send error notification to Slack
        sendSlackMessage(
            ':x: Transaction failed',
            String.format('Error: {0}\nCorrelation ID: {1}',
                new String[]{ ex.getMessage(), ctx.correlationId }
            ),
            'danger'
        );
        return UoWPluginExecutor.PhaseResult.EXECUTED;
    }

    private void sendSlackMessage(String title, String text, String color) {
        if (String.isBlank(webhookUrl)) {
            return; // No webhook configured
        }

        HttpRequest req = new HttpRequest();
        req.setEndpoint(webhookUrl);
        req.setMethod('POST');
        req.setHeader('Content-Type', 'application/json');

        Map<String, Object> payload = new Map<String, Object>{
            'channel' => channel,
            'attachments' => new List<Map<String, Object>>{
                new Map<String, Object>{
                    'title' => title,
                    'text' => text,
                    'color' => color
                }
            }
        };

        req.setBody(JSON.serialize(payload));

        try {
            Http http = new Http();
            HttpResponse res = http.send(req);
        } catch (Exception ex) {
            // Non-critical - log but don't throw
            System.debug('Failed to send Slack notification: ' + ex.getMessage());
        }
    }
}
```

---

## Custom DML Strategies

DML strategies control **how** records are executed (insert, update, delete, etc.), not **what** SObjectTypes they apply to. The framework registry (`UoWDmlStrategyRegistry`) controls strategy selection via configuration and runtime overrides.

### IDmlStrategy Interface

```apex
public interface IDmlStrategy {
    String getName();
    void executeInsert(UoWDmlWorkItem workItem, UoWContext ctx);
    void executeUpdate(UoWDmlWorkItem workItem, UoWContext ctx);
    void executeUpsert(UoWDmlWorkItem workItem, UoWContext ctx);
    void executeDelete(UoWDmlWorkItem workItem, UoWContext ctx);
    void executeUndelete(UoWDmlWorkItem workItem, UoWContext ctx);
}
```

**Note**: Strategies do NOT have `appliesTo()` logic. The registry controls which strategy is used for each SObjectType.

### Implementation Pattern

```apex
public class MyDmlStrategy extends UoWBaseDmlStrategy implements UoWInterfaces.IDmlStrategy {

    public MyDmlStrategy() {
        super('MyDmlStrategy');
    }

    public override void executeInsert(UoWDmlWorkItem workItem, UoWContext ctx) {
        // Custom insert logic - focus on execution, not applicability
        // Use getDmlRecords() to get field-masked or actual data
        List<SObject> recordsForDml = workItem.getDmlRecords();

        // Invert continueOnError: false (fail-fast) → allOrNone=true, true (partial success) → allOrNone=false
        Database.SaveResult[] results = Database.insert(
            recordsForDml,
            !workItem.continueOnError
        );
        workItem.saveResults = results;
    }

    public override void executeUpdate(UoWDmlWorkItem workItem, UoWContext ctx) {
        // Custom update logic
        List<SObject> recordsForDml = workItem.getDmlRecords();

        Database.SaveResult[] results = Database.update(
            recordsForDml,
            !workItem.continueOnError
        );
        workItem.saveResults = results;
    }
}
```

**Key Principles**:
- ✅ **Focus on execution logic only** - Don't check SObjectType within strategy
- ✅ **Use `workItem.getDmlRecords()`** - Returns field-masked or actual data
- ✅ **Respect `continueOnError` flag** - Use `!workItem.continueOnError` for allOrNone parameter
- ❌ **Don't implement `appliesTo()`** - Registry controls strategy selection
- ❌ **Don't add applicability fields** - No `applicableTypes` or similar state

### Base Class Helpers

`UoWBaseDmlStrategy` provides:

```apex
// Default implementations for all DML operations
executeInsert(workItem, ctx)
executeUpdate(workItem, ctx)
executeUpsert(workItem, ctx)
executeDelete(workItem, ctx)
executeUndelete(workItem, ctx)

// Security enforcement helper (protected, @TestVisible)
enforceSecurityIfNeeded(records, accessType, ctx)
```

### Security Enforcement

`UoWBaseDmlStrategy` includes built-in CRUD/FLS enforcement via `Security.stripInaccessible()`. When `SecurityMode.ENFORCED` is configured, the base class automatically:

1. **Strips inaccessible fields** - Fields the user cannot access are removed before DML
2. **Logs warnings** - Removed fields are logged as warnings in the result messages
3. **Throws NoAccessException** - If user has no object-level access at all

**Custom Strategy Security**:

When extending `UoWBaseDmlStrategy`, call `enforceSecurityIfNeeded()` to apply security enforcement:

```apex
public override void executeInsert(UoWDmlWorkItem workItem, UoWContext ctx) {
    List<SObject> recordsForDml = workItem.getDmlRecords();

    // Apply CRUD/FLS enforcement if configured
    recordsForDml = enforceSecurityIfNeeded(recordsForDml, AccessType.CREATABLE, ctx);

    Database.SaveResult[] results = Database.insert(recordsForDml, !workItem.continueOnError);
    workItem.saveResults = results;
}
```

**Access Types by Operation**:
| DML Operation | AccessType |
|---------------|------------|
| Insert | `CREATABLE` |
| Update | `UPDATABLE` |
| Upsert | `UPSERTABLE` |
| Delete | `READABLE` |
| Undelete | `CREATABLE` |

For testing security enforcement in custom strategies, see [Security](Security).

### Strategy Selection

The framework registry (`UoWDmlStrategyRegistry`) controls strategy selection using a **4-tier priority hierarchy**:

#### 1. Runtime Override (Highest Priority)

Use `withDmlStrategy()` for dynamic per-SObjectType strategy assignment:

```apex
UnitOfWork uow = new UnitOfWork('Default')
    .withDmlStrategy(Account.SObjectType, new MyDmlStrategy())
    .withDmlStrategy(Contact.SObjectType, new MyDmlStrategy());

uow.registerInsert(acc);  // Uses MyDmlStrategy
uow.registerInsert(con);  // Uses MyDmlStrategy
```

#### 2. Object-Specific Setting (Metadata)

Create `UoWObjectSetting__mdt` record for per-object strategy:

```
Label: Account Custom Strategy
Object Setting Name: Account_Custom_Strategy
SObject API Name: Account
DML Strategy Class Name: MyDmlStrategy
```

Registry instantiates `MyDmlStrategy` for all Account DML operations.

#### 3. Global Configuration (Metadata)

Set global default in `UoWConfiguration__mdt`:

```
Label: Default Configuration
Configuration Name: Default
DML Strategy Class Name: MyDmlStrategy
```

All SObjectTypes use `MyDmlStrategy` unless overridden.

#### 4. Default Fallback

Framework always uses `UoWBaseDmlStrategy` if no other strategy is configured.

### Real-World Example: Retry Strategy with Exponential Backoff

```apex
public class RetryDmlStrategy extends UoWBaseDmlStrategy implements UoWInterfaces.IDmlStrategy {

    private Integer maxRetries = 3;
    private Integer baseDelayMs = 100;

    public RetryDmlStrategy() {
        super('RetryDmlStrategy');
    }

    public override void executeInsert(UoWDmlWorkItem workItem, UoWContext ctx) {
        executeWithRetry(workItem, ctx, 'INSERT');
    }

    public override void executeUpdate(UoWDmlWorkItem workItem, UoWContext ctx) {
        executeWithRetry(workItem, ctx, 'UPDATE');
    }

    private void executeWithRetry(
        UoWDmlWorkItem workItem,
        UoWContext ctx,
        String operation
    ) {
        Integer attemptCount = 0;
        Boolean success = false;
        Exception lastException = null;

        while (attemptCount < maxRetries && !success) {
            attemptCount++;

            try {
                if (operation == 'INSERT') {
                    workItem.saveResults = Database.insert(workItem.records, ctx.allOrNone);
                } else if (operation == 'UPDATE') {
                    workItem.saveResults = Database.update(workItem.records, ctx.allOrNone);
                }
                success = true;
            } catch (System.DmlException ex) {
                lastException = ex;

                // Check if retryable
                if (!isRetryable(ex)) {
                    throw ex; // Non-retryable - throw immediately
                }

                // Exponential backoff
                if (attemptCount < maxRetries) {
                    Integer delayMs = baseDelayMs * (Integer) Math.pow(2, attemptCount - 1);
                    ctx.warn(
                        String.format('Retry attempt {0}/{1} after {2}ms: {3}',
                            new String[]{
                                String.valueOf(attemptCount),
                                String.valueOf(maxRetries),
                                String.valueOf(delayMs),
                                ex.getMessage()
                            }
                        ),
                        'RetryDmlStrategy'
                    );

                    // Simulate delay (use Platform Events in real implementation)
                    Long startTime = System.currentTimeMillis();
                    while (System.currentTimeMillis() - startTime < delayMs) {
                        // Busy wait (not recommended for production)
                    }
                }
            }
        }

        if (!success) {
            throw lastException; // All retries exhausted
        }
    }

    private Boolean isRetryable(Exception ex) {
        String message = ex.getMessage().toLowerCase();
        return message.contains('unable to lock row') ||
               message.contains('deadlock') ||
               message.contains('timeout');
    }
}

// Register via runtime override or metadata - registry controls selection
// uow.withDmlStrategy(Account.SObjectType, new RetryDmlStrategy());
```

---

## Custom Approval Channels

Approval channels manage the complete approval lifecycle for transactions requiring approval (triggered by policies or risk assessment).

### IApprovalChannel Interface

```apex
public interface IApprovalChannel {
    String getChannelName();
    UoWResult requestApproval(UoWContext context, UoWPlan plan, UoWResult result);
    UoWResult continueAfterApproval(String approvalId, UoWContext context, UoWPlan plan);
}
```

### Methods

| Method | Purpose | When Called |
|--------|---------|-------------|
| `getChannelName()` | Return channel identifier | Resolution, logging |
| `requestApproval()` | Initiate approval process | When `PolicyAction.REQUIRE_APPROVAL` or risk assessment triggers approval |
| `continueAfterApproval()` | Resume transaction after approval | When approval is granted (callback/trigger) |

### Implementation Pattern

```apex
public class SalesforceApprovalChannel implements UoWInterfaces.IApprovalChannel {

    public String getChannelName() {
        return 'Salesforce Native Approval';
    }

    /**
     * @description Initiate approval process
     * Creates approval record, sends notification, returns partial result
     */
    public UoWResult requestApproval(UoWContext context, UoWPlan plan, UoWResult result) {
        // 1. Serialize context and plan for later resumption
        String contextJson = UoWSerializationService.serializeContext(context);
        String planJson = UoWSerializationService.serializePlan(plan);

        // 2. Create approval record
        UoWApprovalRequest__c approvalRecord = new UoWApprovalRequest__c(
            TransactionId__c = result.correlationId,
            ContextJson__c = contextJson,
            PlanJson__c = planJson,
            Status__c = 'Pending',
            RequestedAt__c = DateTime.now()
        );
        insert approvalRecord;

        // 3. Submit for approval (Salesforce native)
        Approval.ProcessSubmitRequest req = new Approval.ProcessSubmitRequest();
        req.setObjectId(approvalRecord.Id);
        req.setComments('Transaction requires approval');
        Approval.ProcessResult submitResult = Approval.process(req);

        // 4. Set result metadata
        result.setMetadata('approvalRecordId', approvalRecord.Id);
        result.setMetadata('approvalProcessInstanceId', submitResult.getInstanceId());
        result.markComplete(UoWEnums.TransactionStatus.PENDING_APPROVAL);
        result.info('Approval requested - ID: ' + approvalRecord.Id);

        return result;
    }

    /**
     * @description Resume transaction after approval
     * Called by approval callback (trigger on ProcessInstanceWorkitem)
     */
    public UoWResult continueAfterApproval(String approvalId, UoWContext context, UoWPlan plan) {
        // Resume transaction execution
        UnitOfWork uow = new UnitOfWork(context, plan);
        UoWResult finalResult = uow.commitWork(UoWEnums.CommitMode.SYNC);

        return finalResult;
    }
}
```
### Approval Flow

<!-- TODO: Create approval-flow.svg diagram -->

### Best Practices

1. **Serialize Context & Plan**: Store for resumption after approval
2. **Return Partial Result**: Status = `PENDING_APPROVAL`, include approval record ID
3. **Handle Callbacks**: Implement trigger/webhook to call `continueAfterApproval()`
4. **Audit Trail**: Log approval requests and outcomes
5. **Timeout Handling**: Implement expiration logic for stale approvals

### Example: Slack Approval Channel

```apex
public class SlackApprovalChannel implements UoWInterfaces.IApprovalChannel {

    public String getChannelName() {
        return 'Slack Approval';
    }

    public UoWResult requestApproval(UoWContext context, UoWPlan plan, UoWResult result) {
        // 1. Serialize and store
        String contextJson = UoWSerializationService.serializeContext(context);
        String planJson = UoWSerializationService.serializePlan(plan);

        UoWApprovalRequest__c approvalRecord = new UoWApprovalRequest__c(
            TransactionId__c = result.correlationId,
            ContextJson__c = contextJson,
            PlanJson__c = planJson,
            Status__c = 'Pending'
        );
        insert approvalRecord;

        // 2. Send to Slack with interactive buttons
        HttpRequest req = new HttpRequest();
        req.setEndpoint('callout:Slack_Webhook');
        req.setMethod('POST');
        req.setHeader('Content-Type', 'application/json');

        String slackPayload = JSON.serialize(new Map<String, Object>{
            'text' => 'Transaction approval required',
            'blocks' => new List<Object>{
                new Map<String, Object>{
                    'type' => 'section',
                    'text' => new Map<String, String>{
                        'type' => 'mrkdwn',
                        'text' => '*Transaction*: ' + result.correlationId
                    }
                },
                new Map<String, Object>{
                    'type' => 'actions',
                    'elements' => new List<Object>{
                        new Map<String, Object>{
                            'type' => 'button',
                            'text' => new Map<String, String>{'type' => 'plain_text', 'text' => 'Approve'},
                            'value' => approvalRecord.Id,
                            'action_id' => 'approve_' + approvalRecord.Id
                        },
                        new Map<String, Object>{
                            'type' => 'button',
                            'text' => new Map<String, String>{'type' => 'plain_text', 'text' => 'Reject'},
                            'value' => approvalRecord.Id,
                            'action_id' => 'reject_' + approvalRecord.Id
                        }
                    }
                }
            }
        });

        req.setBody(slackPayload);
        Http http = new Http();
        HttpResponse res = http.send(req);

        // 3. Return partial result
        result.setMetadata('approvalRecordId', approvalRecord.Id);
        result.setMetadata('slackChannel', 'approvals');
        result.markComplete(UoWEnums.TransactionStatus.PENDING_APPROVAL);

        return result;
    }

    public UoWResult continueAfterApproval(String approvalId, UoWContext context, UoWPlan plan) {
        // Resume execution
        UnitOfWork uow = new UnitOfWork(context, plan);
        return uow.commitWork(UoWEnums.CommitMode.SYNC);
    }
}
```

---

## Custom Flow Channels

Flow channels control how flows are executed.

### IFlowChannel Interface

```apex
public interface IFlowChannel {
    String getName();
    void executeFlow(UoWFlowWorkItem workItem, UoWContext ctx);
}
```

### Implementation Pattern

```apex
public class MyFlowChannel implements UoWInterfaces.IFlowChannel {

    public String getName() {
        return 'My Custom Flow Channel';
    }

    public void executeFlow(UoWFlowWorkItem workItem, UoWContext ctx) {
        // Custom flow execution logic
        Flow.Interview flowInterview = Flow.Interview.createInterview(
            workItem.flowApiName,
            workItem.flowInputs
        );

        flowInterview.start();

        // Retrieve output variables if needed
        workItem.flowOutputs = new Map<String, Object>();
        // workItem.flowOutputs.put('OutputVar', flowInterview.getVariableValue('OutputVar'));
    }
}
```

### Registration

#### Via Configuration Metadata

Create `UoWConfiguration__mdt` record with `FlowChannelClassName__c`:

```
Label: Production Flow Config
Configuration Name: Production
Flow Channel Class Name: MyFlowChannel
```

#### Via Runtime Override

```apex
UnitOfWork uow = new UnitOfWork('Default')
    .withFlowChannel(new MyFlowChannel());
```

### Real-World Example: Async Flow Execution

```apex
public class AsyncFlowChannel implements UoWInterfaces.IFlowChannel {

    public String getName() {
        return 'Async Flow Channel';
    }

    public void executeFlow(UoWFlowWorkItem workItem, UoWContext ctx) {
        // Queue flow for async execution via Platform Events
        FlowExecutionRequest__e event = new FlowExecutionRequest__e(
            FlowApiName__c = workItem.flowApiName,
            InputVariablesJson__c = JSON.serialize(workItem.flowInputs),
            CorrelationId__c = ctx.correlationId
        );

        // Publish event
        Database.SaveResult result = EventBus.publish(event);

        if (!result.isSuccess()) {
            throw new UoWExceptionService.UoWException(
                'Failed to queue flow execution: ' + result.getErrors()[0].getMessage()
            );
        }

        ctx.info('Flow queued for async execution: ' + workItem.flowApiName, 'AsyncFlowChannel');
    }
}
```

---

## Custom Email Channels

Email channels control how emails are sent.

### IEmailChannel Interface

```apex
public interface IEmailChannel {
    String getName();
    void sendEmails(UoWEmailWorkItem workItem, UoWContext ctx);
}
```

### Implementation Pattern

```apex
public class MyEmailChannel implements UoWInterfaces.IEmailChannel {

    public String getName() {
        return 'My Custom Email Channel';
    }

    public void sendEmails(UoWEmailWorkItem workItem, UoWContext ctx) {
        // Custom email delivery logic
        if (workItem.emails != null && !workItem.emails.isEmpty()) {
            // Option 1: Use standard Salesforce email
            workItem.sendResults = Messaging.sendEmail(workItem.emails);

            // Option 2: Use external email service
            // sendViaExternalService(workItem.emails);
        }
    }
}
```

### Registration

#### Via Configuration Metadata

Create `UoWConfiguration__mdt` record with `EmailChannelClassName__c`:

```
Label: Production Email Config
Configuration Name: Production
Email Channel Class Name: MyEmailChannel
```

#### Via Runtime Override

```apex
UnitOfWork uow = new UnitOfWork('Default')
    .withEmailChannel(new MyEmailChannel());
```

### Real-World Example: External Email Service

```apex
public class SendGridEmailChannel implements UoWInterfaces.IEmailChannel {

    private String apiKey;

    public SendGridEmailChannel() {
        // Load API key from custom metadata or settings
        this.apiKey = getSendGridApiKey();
    }

    public String getName() {
        return 'SendGrid Email Service';
    }

    public void sendEmails(UoWEmailWorkItem workItem, UoWContext ctx) {
        if (workItem.emails == null || workItem.emails.isEmpty()) {
            return;
        }

        List<Messaging.SendEmailResult> results = new List<Messaging.SendEmailResult>();

        for (Messaging.Email email : workItem.emails) {
            if (email instanceof Messaging.SingleEmailMessage) {
                Messaging.SingleEmailMessage sem = (Messaging.SingleEmailMessage) email;

                // Convert to SendGrid format
                Map<String, Object> payload = new Map<String, Object>{
                    'personalizations' => new List<Map<String, Object>>{
                        new Map<String, Object>{
                            'to' => formatAddresses(sem.getToAddresses())
                        }
                    },
                    'from' => new Map<String, Object>{
                        'email' => sem.getReplyTo()
                    },
                    'subject' => sem.getSubject(),
                    'content' => new List<Map<String, Object>>{
                        new Map<String, Object>{
                            'type' => 'text/html',
                            'value' => sem.getHtmlBody() != null ? sem.getHtmlBody() : sem.getPlainTextBody()
                        }
                    }
                };

                // Send via SendGrid API
                HttpRequest req = new HttpRequest();
                req.setEndpoint('callout:SendGrid/v3/mail/send');
                req.setMethod('POST');
                req.setHeader('Authorization', 'Bearer ' + apiKey);
                req.setHeader('Content-Type', 'application/json');
                req.setBody(JSON.serialize(payload));

                try {
                    Http http = new Http();
                    HttpResponse res = http.send(req);

                    // Create result (would need to parse SendGrid response)
                    // For simplicity, using mock result builder in tests
                } catch (Exception ex) {
                    ctx.error('Failed to send email via SendGrid: ' + ex.getMessage(), 'SendGridEmailChannel');
                }
            }
        }

        workItem.sendResults = results;
    }

    private String getSendGridApiKey() {
        // Load from Named Credential or Custom Setting
        return 'your-api-key';
    }

    private List<Map<String, Object>> formatAddresses(List<String> addresses) {
        List<Map<String, Object>> formatted = new List<Map<String, Object>>();
        if (addresses != null) {
            for (String addr : addresses) {
                formatted.add(new Map<String, Object>{ 'email' => addr });
            }
        }
        return formatted;
    }
}
```

---

## Custom Event Publish Failure Handlers

Event Publish Failure Handlers detect and respond to **asynchronous** platform event delivery failures. When `EventBus.publish()` succeeds synchronously but the platform fails to deliver events after commit, the handler is invoked in a **separate transaction** via `EventBus.EventPublishFailureCallback`.

### The Problem

Platform events published with `PublishAfterCommit` behavior can silently fail after the transaction commits. The synchronous `Database.SaveResult[]` from `EventBus.publish()` shows success, but downstream delivery may still fail. This is the **only** work type with this async gap - DML, email, flow, and callout errors are all synchronous.

### IEventPublishFailureHandler Interface

```apex
public interface IEventPublishFailureHandler {
    String getName();
    void handleFailure(UoWEventPublishFailureContext failureContext);
}
```

### UoWEventPublishFailureContext

Standalone context class passed to `handleFailure()`:

```apex
public class UoWEventPublishFailureContext {
    public String correlationId;       // Correlation ID from the publishing transaction
    public String transactionId;       // Transaction ID from the publishing transaction
    public String workId;              // Work item ID that published the events
    public Integer failedEventCount;   // Number of events that failed to deliver
    public Integer publishedEventCount; // Total events originally published
    public DateTime failedAt;          // Timestamp when the failure callback executed
    public Map<String, String> metadata; // Optional domain-specific metadata
}
```

**Key Constraints:**
- `handleFailure()` runs in a **separate transaction** with fresh governor limits
- No access to the original transaction's state or context objects
- Only primitive data captured at publish time is available (stored in the callback for safe platform serialization)
- The entire event batch is considered failed (no per-event granularity)

### Implementation Pattern

```apex
public class MyEventPublishFailureHandler implements UoWInterfaces.IEventPublishFailureHandler {

    public String getName() {
        return 'My Event Publish Failure Handler';
    }

    public void handleFailure(UoWEventPublishFailureContext failureCtx) {
        try {
            // Create failure record, send alert, etc.
            FailureLog__c log = new FailureLog__c(
                CorrelationId__c = failureCtx.correlationId,
                TransactionId__c = failureCtx.transactionId,
                WorkId__c = failureCtx.workId,
                FailedEvents__c = failureCtx.failedEventCount,
                TotalEvents__c = failureCtx.publishedEventCount,
                FailedAt__c = failureCtx.failedAt
            );
            Database.insert(log, false);
        } catch (Exception ex) {
            // Handler errors must not propagate - log and continue
            System.debug(LoggingLevel.ERROR,
                'Failure handler error: ' + ex.getMessage());
        }
    }
}
```

### How It Works

The framework's default platform event channel (`UoWDefaultPlatformEventChannel`) automatically registers a `DefaultPublishFailureCallback` when publishing events. This callback:

1. **Always logs** the failure via `System.debug`
2. **Always captures** the failure context in a `@TestVisible` static list for test assertions
3. **Delegates** to the configured `IEventPublishFailureHandler` if one is present

<!-- TODO: Create event-publish-failure-flow.svg diagram -->

### Registration

**Via Fluent API (runtime):**
```apex
UnitOfWork uow = new UnitOfWork('Default')
    .withEventPublishFailureHandler(new MyEventPublishFailureHandler());
```

**Via Configuration (metadata):**
```
UoWConfiguration__mdt:
  EventPublishFailureHandlerClassName__c = 'MyEventPublishFailureHandler'
```

### Resolution Priority

1. **Runtime Override** - `.withEventPublishFailureHandler()` (highest)
2. **Configuration** - `EventPublishFailureHandlerClassName__c` from metadata
3. **None** - No handler (default) - failures are still logged but not persisted

### Audit Package Implementation

The `uow-audit` package provides `UoWEventPublishFailureHandler`, which creates `UoWEventPublishFailure__c` records when **business** platform events fail async delivery. It attempts to link the failure record to the corresponding `UoWAuditTransaction__c` via `TransactionId__c` lookup.

Configure it in `UoWConfiguration__mdt`:
```
EventPublishFailureHandlerClassName__c = 'UoWEventPublishFailureHandler'
```

See [Audit System - Async Event Failure Handling](Audit-System#async-event-failure-handling) for full details.

### Best Practices

1. **Always catch exceptions** - The handler runs in a callback context; unhandled exceptions are swallowed by the platform
2. **Use `Database.insert(record, false)`** - Partial success mode prevents DML exceptions from escaping
3. **Don't rely on transaction state** - The handler has no access to the original UoWContext or UoWResult
4. **Store primitives only** - The callback serializes across transaction boundaries; only primitives survive
5. **Log defensively** - Include correlationId in all debug statements for troubleshooting

---

## Custom Transaction Finalizers

Transaction Finalizers leverage Salesforce's native platform capability (introduced in Winter '22) to guarantee execution even on unhandled exceptions. This is the recommended pattern for reliable async error handling and completion callbacks.

### ITransactionFinalizer Interface

```apex
public interface ITransactionFinalizer extends Finalizer {
    String getName();
    // execute(FinalizerContext fc) - inherited from Finalizer
}
```

**Key Points:**
- Extends Salesforce's native `Finalizer` interface
- Platform guarantees `execute()` runs even on unhandled exceptions
- Access UoW state via `UoWQueueable.getFinalizerContext()` and `UoWQueueable.getFinalizerResult()`

### Implementation Pattern

```apex
public class MyTransactionFinalizer implements UoWInterfaces.ITransactionFinalizer {

    public String getName() {
        return 'My Transaction Finalizer';
    }

    public void execute(FinalizerContext fc) {
        // Access UoW state via static accessors
        UoWContext ctx = UoWQueueable.getFinalizerContext();
        UoWResult result = UoWQueueable.getFinalizerResult();

        // Check how the parent queueable completed
        ParentJobResult jobResult = fc.getResult();

        switch on jobResult {
            when SUCCESS {
                handleSuccess(ctx, result);
            }
            when UNHANDLED_EXCEPTION {
                handleException(ctx, result, fc.getException());
            }
        }
    }

    private void handleSuccess(UoWContext ctx, UoWResult result) {
        if (result != null && result.isSuccess()) {
            // Log successful transaction
            System.debug('Transaction succeeded: ' + ctx.correlationId);
        } else if (result != null && result.hasErrors()) {
            // Transaction completed but had errors (partial success)
            logErrors(ctx, result);
        }
    }

    private void handleException(UoWContext ctx, UoWResult result, Exception ex) {
        // Log unhandled exception
        System.debug('Transaction failed with exception: ' + ex.getMessage());

        // Publish to platform event for monitoring
        UoWTransactionError__e errorEvent = new UoWTransactionError__e(
            CorrelationId__c = ctx?.correlationId,
            ErrorMessage__c = ex.getMessage(),
            StackTrace__c = ex.getStackTraceString()
        );
        EventBus.publish(errorEvent);
    }

    private void logErrors(UoWContext ctx, UoWResult result) {
        for (UoWExceptionService.ErrorInfo error : result.errors) {
            System.debug('Error: ' + error.errorMessage);
        }
    }
}
```

### Example: Platform Event Error Logger

```apex
public class PlatformEventErrorFinalizer implements UoWInterfaces.ITransactionFinalizer {

    public String getName() {
        return 'Platform Event Error Finalizer';
    }

    public void execute(FinalizerContext fc) {
        UoWContext ctx = UoWQueueable.getFinalizerContext();
        UoWResult result = UoWQueueable.getFinalizerResult();

        // Only log errors
        if (fc.getResult() != ParentJobResult.SUCCESS || (result != null && result.hasErrors())) {
            publishErrorEvent(ctx, result, fc.getException());
        }
    }

    private void publishErrorEvent(UoWContext ctx, UoWResult result, Exception ex) {
        UoWTransactionError__e errorEvent = new UoWTransactionError__e();
        errorEvent.CorrelationId__c = ctx?.correlationId;
        errorEvent.TransactionStatus__c = result?.transactionStatus?.name();
        errorEvent.ErrorCount__c = result?.errors?.size() ?? 0;

        if (ex != null) {
            errorEvent.ExceptionType__c = ex.getTypeName();
            errorEvent.ExceptionMessage__c = ex.getMessage().left(32000);
            errorEvent.StackTrace__c = ex.getStackTraceString().left(32000);
        }

        Database.SaveResult sr = EventBus.publish(errorEvent);
        if (!sr.isSuccess()) {
            System.debug(LoggingLevel.ERROR, 'Failed to publish error event');
        }
    }
}
```

### Registration

**Via Fluent API (runtime):**
```apex
UnitOfWork uow = new UnitOfWork('Default')
    .withTransactionFinalizer(new MyTransactionFinalizer());
```

**Via Configuration (metadata):**
```
UoWConfiguration__mdt:
  TransactionFinalizerClassName__c = 'MyTransactionFinalizer'
```

### Resolution Priority

1. **Runtime Override** - `.withTransactionFinalizer()` (highest)
2. **Configuration** - `TransactionFinalizerClassName__c` from metadata
3. **None** - No finalizer attached (default)

---

## Best Practices

### 1. Use Base Classes

Extend framework base classes for common patterns:
- `UoWBasePolicy` - Policy helpers
- `UoWBasePlugin` - Plugin lifecycle
- `UoWBaseDmlStrategy` - DML operations

### 2. Settings via Metadata

Store configuration in custom metadata settings:
```apex
Object setting = getSetting('threshold', 100);
```

### 3. Error Handling

Non-critical extensions should catch exceptions:
```apex
try {
    // Extension logic
} catch (Exception ex) {
    ctx.error('Extension failed: ' + ex.getMessage(), 'MyExtension');
    // Don't rethrow if non-critical
}
```

### 4. Performance

- Minimize SOQL queries (use `UoWCacheService`)
- Batch large operations
- Avoid synchronous callouts in lifecycle hooks

### 5. Testing

Test extensions in isolation:
```apex
@isTest
static void test_customPolicy_highRisk() {
    MyCustomPolicy policy = new MyCustomPolicy();
    UoWContext ctx = new UoWContext();
    UoWPlan plan = new UoWPlan();
    // ... add work items ...

    List<UoWPolicyEvaluation.Evaluation> evals = policy.evaluatePlan(ctx, plan);

    Assert.areEqual(1, evals.size());
    Assert.areEqual(UoWEnums.PolicyAction.REQUIRE_APPROVAL, evals[0].action);
}
```

---

## Next Steps

- [Configuration Guide](Configuration-Guide) - Register extensions
- [API Reference](API-Reference) - Interface details
- [Best Practices](Best-Practices) - Design patterns
- [Troubleshooting](Troubleshooting) - Common issues

---

**Ready to build?** Start with custom policies or plugins following the patterns in this guide.

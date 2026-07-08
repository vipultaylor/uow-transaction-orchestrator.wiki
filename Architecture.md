The UoW Transaction Orchestrator implements the **Unit of Work pattern** with enterprise-grade extensions for governance, observability, and extensibility. This document provides a comprehensive overview of the framework architecture.

![UoW Transaction Orchestrator - Architecture Overview](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/uow-architecture-overview.svg)

---

## Table of Contents

- [Design Principles](#design-principles)
- [Component Architecture](#component-architecture)
- [Execution Flow](#execution-flow)
- [Package Structure](#package-structure)
- [Extension Points](#extension-points)
- [Design Patterns](#design-patterns)

---

## Design Principles

### 1. Separation of Concerns
- **Core** - Transaction orchestration and DML
- **Audit** - Observability and tracing
- **Extensions** - Governance and integration
- **Agentforce** - AI/Agent capabilities (future)

### 2. Metadata-Driven Configuration
- No code changes required for governance rules
- Custom metadata defines policies, plugins, masking rules
- Per-object and per-feature configuration

### 3. Extensibility First
- Pluggable interfaces for policies, plugins, strategies
- Registry pattern for component management
- Base classes for common extension scenarios

### 4. Policy-Suggests, Framework-Enforces
- Policies evaluate and suggest actions
- Framework enforces feature flags and constraints
- Clear separation between policy logic and enforcement

### 5. Progressive Enhancement
- Core package provides foundation
- Optional packages add capabilities
- No dependencies on optional features

---

## Component Architecture

---

## Execution Flow

### Transaction Lifecycle

![Transaction Lifecycle Flow](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/transaction-lifecycle-flow.svg)

### Phase Architecture

The framework uses **3 distinct phase enums** for different levels of granularity:

#### 1. **OrchestratorPhase** (Coarse-Grained State Machine)

Used by `UoWTransactionStateService` to manage transaction lifecycle:

| Phase | Purpose | Transitions To |
|-------|---------|----------------|
| **NOT_STARTED** | Initial state | STARTED |
| **STARTED** | Transaction initialized | POLICY_EVALUATION |
| **POLICY_EVALUATION** | Policy evaluation | RISK_ASSESSMENT |
| **RISK_ASSESSMENT** | Risk assessment | BEFORE_COMMIT |
| **BEFORE_COMMIT** | onBeforeCommit plugins | CALLOUTS, SAVEPOINT_CREATION |
| **CALLOUTS** | HTTP callouts (before savepoint) | SAVEPOINT_CREATION |
| **SAVEPOINT_CREATION** | Create transaction savepoint | EXECUTING |
| **EXECUTING** | Main execution (PRE_DML → DML → POST_DML → ON_SUCCESS) | AFTER_COMMIT, ON_FAILURE |
| **AFTER_COMMIT** | onAfterCommit plugins | FINALIZING, ON_FAILURE |
| **ON_FAILURE** | Exception handling | FINALIZING |
| **FINALIZING** | Cleanup, status determination | COMPLETED |
| **COMPLETED** | Terminal state | N/A |

#### 2. **WorkPhase** (Fine-Grained Work Item Timing)

Used by execution services to determine WHEN work items execute:

| Phase | Purpose | Work Types |
|-------|---------|------------|
| **PRE_DML** | Before DML operations | Events, Emails, Notifications, Flows |
| **POST_DML** | After DML operations | Events, Emails, Notifications, Flows |
| **ON_SUCCESS** | Only if transaction succeeds | Events, Emails, Notifications, Flows |
| **ON_FAILURE** | Only if transaction fails | Events, Emails, Notifications, Flows |
| **ON_FINALIZATION** | Always executes | Events, Emails, Notifications, Flows |

#### 3. **SpanPhase** (Very Fine-Grained OpenTelemetry Tracing)

Used by `UoWTracer` for detailed observability (~37 phases):

- Transaction lifecycle: `TRANSACT`, `EXECUTION`, `ASYNC_QUEUED`
- Policy/Risk: `POLICY_EVALUATION`, `POLICY_ACTIONS`, `RISK_ASSESSMENT`
- Approval: `APPROVAL_REQUEST`, `APPROVAL_GRANTED`, `APPROVAL_DENIED`
- Plugins: `PLUGINS_BEFORE_COMMIT`, `PLUGINS_AFTER_COMMIT`, `PLUGINS_FINALLY`, `PLUGINS_AUDIT`
- DML: `DML_INSERT`, `DML_UPDATE`, `DML_DELETE`, `DML_UPSERT`, `DML_UNDELETE`
- Communication: `EVENTS`, `EMAILS`, `FLOWS`, `NOTIFICATIONS`, `CALLOUTS`
- Finalization: `ON_SUCCESS`, `ON_FAILURE`, `ON_FINALIZATION`

**Key Differences:**

- **OrchestratorPhase**: State machine transitions (controlled by state service)
- **WorkPhase**: Execution timing (when work items run relative to DML)
- **SpanPhase**: Tracing/profiling (detailed observability for monitoring)

### Work Types

![Work Types](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/work-type-legend.svg)

---

## Package Structure

### Class Organization (uow-core)

The **uow-core** package organizes its ~107 classes into **7 logical folders** with nested subfolders for improved maintainability and discoverability:

```
packages/uow-core/main/default/classes/
│
├── core/                    (23 classes) - Core Framework Components
│   ├── UnitOfWork.cls                     # Main API entry point
│   ├── UoWContext.cls                     # Execution context and state
│   ├── UoWPlan.cls                        # Work item planning
│   ├── UoWTransactionStateService.cls     # State machine & orchestration
│   ├── UoWResult.cls                      # Execution results
│   ├── UoWQueueable.cls                   # Async execution adapter
│   ├── UoWDependencyGraph.cls             # Relationship resolution
│   ├── UoWFeatureSettings.cls             # Feature configuration
│   │
│   ├── workitems/           (8 classes) - Work Item Domain Classes
│   │   ├── UoWWorkItem.cls                # Base work item class
│   │   ├── UoWDmlWorkItem.cls             # DML operations work item
│   │   ├── UoWEventWorkItem.cls           # Platform events work item
│   │   ├── UoWEmailWorkItem.cls           # Email work item
│   │   ├── UoWNotificationWorkItem.cls    # Notification work item
│   │   ├── UoWCalloutWorkItem.cls         # Callout work item
│   │   ├── UoWFlowWorkItem.cls            # Flow execution work item
│   │   └── UoWRelationship.cls            # Parent-child relationship definition
│   │
│   └── execution/           (7 classes) - Specialized Work Type Executors
│       ├── UoWWorkItemExecutor.cls        # Base executor with lifecycle management
│       ├── UoWDmlExecutionService.cls     # DML operations executor
│       ├── UoWEventExecutionService.cls   # Platform events executor
│       ├── UoWEmailExecutionService.cls   # Email executor
│       ├── UoWFlowExecutionService.cls    # Flow executor
│       ├── UoWNotificationExecutionService.cls # Notification executor
│       └── UoWCalloutExecutionService.cls # HTTP callout executor
│
├── services/                (11 classes) - Service Layer
│   ├── UoWCacheService.cls                # Schema describe caching
│   ├── UoWConfigurationLoader.cls         # Configuration loading
│   ├── UoWExceptionService.cls            # Error handling
│   ├── UoWExtensibilityInstantiator.cls   # Dynamic class instantiation
│   ├── UoWMaskingService.cls              # Data masking orchestration
│   ├── UoWSamplingService.cls             # Audit sampling logic
│   ├── UoWSerializationConfig.cls         # Serialization configuration
│   ├── UoWSerializationService.cls        # Serialization/deserialization
│   ├── UoWStackTraceParser.cls            # Stack trace parsing
│   ├── UoWStatisticsTracker.cls           # Performance metrics
│   └── UoWTracer.cls                      # OpenTelemetry tracing service
│
├── extensibility/           (26 classes) - Extensibility Layer
│   ├── UoWInterfaces.cls                  # Extension point interfaces
│   ├── UoWPluginExecutor.cls              # Plugin lifecycle executor
│   ├── UoWPolicyEvaluation.cls            # Policy evaluation results
│   ├── UoWStandardRiskAssessor.cls        # Default risk assessment
│   ├── UoWEventPublishFailureContext.cls   # Event publish failure context
│   │
│   ├── defaults/            (9 classes) - Default Implementations
│   │   ├── UoWBasePlugin.cls              # Base plugin implementation
│   │   ├── UoWBasePolicy.cls              # Base policy implementation
│   │   ├── UoWBaseDmlStrategy.cls         # Base DML strategy
│   │   ├── UoWBaseCalloutStrategy.cls     # Base callout strategy
│   │   ├── UoWDefaultPlatformEventChannel.cls # Platform event publishing
│   │   ├── UoWDefaultEmailChannel.cls     # Email sending
│   │   ├── UoWDefaultNotificationChannel.cls  # Custom notification sending
│   │   ├── UoWDefaultFlowChannel.cls      # Flow execution
│   │   └── UoWDefaultPublishFailureCallback.cls # Publish failure handling
│   │
│   ├── registries/          (3 classes) - Registry Pattern
│   │   ├── UoWPluginRegistry.cls          # Plugin registration
│   │   ├── UoWPolicyRegistry.cls          # Policy registration
│   │   └── UoWDmlStrategyRegistry.cls     # DML strategy registration
│   │
│   └── resolvers/           (9 classes) - Channel & Strategy Resolvers
│       ├── UoWApprovalChannelResolver.cls         # Approval channel resolution
│       ├── UoWCalloutStrategyResolver.cls         # Callout strategy resolution
│       ├── UoWEmailChannelResolver.cls            # Email channel resolution
│       ├── UoWEventChannelResolver.cls            # Event channel resolution
│       ├── UoWEventPublishFailureHandlerResolver.cls # Publish failure handler resolution
│       ├── UoWFlowChannelResolver.cls             # Flow channel resolution
│       ├── UoWNotificationChannelResolver.cls     # Notification channel resolution
│       ├── UoWRiskAssessorResolver.cls            # Risk assessor resolution
│       └── UoWTransactionFinalizerResolver.cls    # Transaction finalizer resolution
│
├── flow/                    (15 classes) - Flow Integration (Invocable Actions)
│   ├── UoWFlowActionHelpers.cls           # Shared helpers for flow actions
│   ├── UoWFlowTransactionRegistry.cls     # Flow-scoped transaction registry
│   ├── UoWFlowDmlWorkItemRegistry.cls     # Flow-scoped DML work item registry
│   ├── UoWFlowInitializeAction.cls        # Initialize a UoW transaction
│   ├── UoWFlowCommitAction.cls            # Commit the UoW transaction
│   ├── UoWFlowRegisterInsertAction.cls    # Register insert operation
│   ├── UoWFlowRegisterUpdateAction.cls    # Register update operation
│   ├── UoWFlowRegisterUpsertAction.cls    # Register upsert operation
│   ├── UoWFlowRegisterDeleteAction.cls    # Register delete operation
│   ├── UoWFlowRegisterUndeleteAction.cls  # Register undelete operation
│   ├── UoWFlowRegisterPlatformEventAction.cls   # Register platform event
│   ├── UoWFlowRegisterEmailAction.cls     # Register email send
│   ├── UoWFlowRegisterNotificationAction.cls    # Register notification
│   ├── UoWFlowRegisterFlowExecutionAction.cls   # Register flow execution
│   └── UoWFlowRegisterCalloutAction.cls   # Register HTTP callout
│
├── utilities/               (11 classes) - Utilities, Enums & Domain Types
│   ├── UoWEnums.cls                       # Framework enumerations (OrchestratorPhase, WorkPhase, SpanPhase)
│   ├── UoWUtils.cls                       # General utility methods
│   ├── UoWMessage.cls                     # Message domain class
│   ├── UoWGovernorLimits.cls              # Governor limit snapshot
│   ├── UoWRiskTypes.cls                   # Risk assessment types
│   ├── UoWTransactionState.cls            # Transaction state tracking
│   ├── UoWSessionContext.cls              # User/org session context
│   ├── UoWRetryConfig.cls                 # Retry configuration
│   ├── UoWRetryConfigs.cls                # Retry configuration presets
│   ├── UoWCoreParameter.cls               # Core parameter definitions
│   └── UoWParameterUtil.cls               # Parameter utility methods
│
└── tests/                   (21 classes) - Test Classes & Utilities
    ├── UoWCoreTests.cls                   # Core functionality tests
    ├── UoWCoreErrorHandlingTests.cls      # Error handling tests
    ├── UoWCoreExtensibilityTests.cls      # Extensibility tests
    ├── UoWCoreSerializationTests.cls      # Serialization tests
    ├── UoWCorrelationPropagationTests.cls # Correlation propagation tests
    ├── UoWDefaultImplementationTests.cls  # Default implementation tests
    ├── UoWFlowActionsTests.cls            # Flow actions tests
    ├── UoWMaskingServiceTests.cls         # Masking service tests
    ├── UoWMessageTracerTests.cls          # Message/tracer tests
    ├── UoWParameterTests.cls              # Parameter tests
    ├── UoWPlanExecutionTests.cls          # Plan execution tests
    ├── UoWCacheServiceTests.cls           # Cache service tests
    ├── UoWContextTests.cls                # Context tests
    ├── UoWStackTraceParserTests.cls       # Stack trace parser tests
    ├── UoWUtilsTests.cls                  # Utils tests
    │
    └── utilities/           (6 classes) - Test Utilities
        ├── UoWTestHelpers.cls             # Test assertion helpers
        ├── UoWTestMocks.cls               # Mock implementations
        ├── UoWMockResultBuilder.cls        # Mock result builder
        ├── UoWCoreTestDataFactory.cls     # Test data factory
        ├── UoWChaosEngine.cls             # Failure simulation engine
        └── UoWFlowTestHelpers.cls         # Flow test helpers
```

**Organization Principles:**

| Folder | Classes | Purpose | Pattern/Layer |
|--------|---------|---------|---------------|
| **core/** | 8 | Core framework components, main API, state machine | Domain + API Layer |
| **core/workitems/** | 8 | Work item domain classes with fluent API | Domain Layer |
| **core/execution/** | 7 | Specialized executors for work types (DML, Event, Email, etc.) | Execution Layer |
| **services/** | 11 | Service layer for configuration, serialization, caching, tracing | Service Layer |
| **extensibility/** | 5 | Interfaces, plugin executor, policy evaluation, risk assessment | Extension Layer |
| **extensibility/defaults/** | 9 | Base classes and default channel implementations | Extension Layer |
| **extensibility/registries/** | 3 | Registry pattern for plugins, policies, strategies | Registry Pattern |
| **extensibility/resolvers/** | 9 | Channel and strategy resolution logic | Resolver Pattern |
| **flow/** | 15 | Invocable actions for Flow Builder integration | Integration Layer |
| **utilities/** | 11 | Enums, domain types, and general-purpose utilities | Utility Layer |
| **tests/** | 15 | Test classes for all framework features | Test Layer |
| **tests/utilities/** | 6 | Mocks, helpers, data factories, chaos engine | Test Layer |

**Note on Other Metadata Types:**

Other metadata types (objects, customMetadata, permissionsets, etc.) remain **flat** in their respective folders as required by Salesforce DX metadata API structure. Only `classes/` and `triggers/` support subfolder organization in Salesforce DX source format.

### Package Dependency Graph

![Package Architecture](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/package-architecture.svg)

### Package Contents

#### **uow-core** (Foundation) - ~107 Apex classes
- UnitOfWork API and execution engine
- Work item types (DML, Event, Email, Notification, Flow, Callout)
- State machine orchestration (UoWTransactionStateService)
- Specialized execution services per work type
- Relationship management and dependency resolution
- Policy, plugin, and DML strategy registries and resolvers
- Flow integration (15 invocable actions for Flow Builder)
- Services (caching, masking, serialization, tracing, configuration)
- Base classes and default channel implementations
- Test utilities (mocks, chaos engine, helpers)

#### **uow-audit** (Observability)
- **Audit Plugin**: Captures transaction and work item data on finalization
- **Platform Events**: `UoWAuditEvent__e` for decoupled, rollback-safe persistence
- **Storage Modes**:
  - CUSTOM_OBJECT: Parent-child records (UoWAuditTransaction__c, UoWAuditWorkItem__c)
  - BIG_OBJECT: Denormalized records (UoWAuditHistory__b) for high-volume storage
  - PLATFORM_EVENT: Events only for external subscribers
- **Writer Services**: Storage-mode-specific writers (UoWAuditCustomObjectWriter, UoWAuditBigObjectWriter)
- **Retention Management**: UoWAuditArchivalJob for Custom Object retention (PURGE or ARCHIVE to Big Object)
- **Payload Builders**: Size-managed JSON payloads (131KB limit handling)
- Governor limit tracking and timeline visualization

#### **uow-agentforce** (AI Integration) - Future
- Agent-specific policies
- Confidence-based evaluation
- Agent action definitions
- AI-powered risk assessors

---

## Extension Points

### Extension Registration

All extensions are registered via custom metadata:

| Extension Type | Metadata Type | Registry / Resolver |
|----------------|---------------|---------------------|
| Policies | `UoWPolicySetting__mdt` | `UoWPolicyRegistry` |
| Plugins | `UoWPluginSetting__mdt` | `UoWPluginRegistry` |
| DML Strategies | `UoWObjectSetting__mdt` | `UoWDmlStrategyRegistry` |
| Masking Rules | `UoWDataMaskRule__mdt` | `UoWMaskingService` |
| Channels | `UoWConfiguration__mdt` | Individual resolvers (e.g., `UoWEmailChannelResolver`) |
| Risk Assessor | `UoWConfiguration__mdt` | `UoWRiskAssessorResolver` |

---

## Design Patterns

### 1. Registry Pattern
Centralized component management with lazy initialization:
```apex
UoWPolicyRegistry registry = UoWPolicyRegistry.getInstance();
```

### 2. Separate Relationship Definition
Relationships are defined separately from registration:
```apex
uow.registerInsert(record);
uow.relate(record, childField, parentRecord);
```

### 3. Strategy Pattern
Pluggable algorithms for DML, masking, channels:
```apex
IDmlStrategy strategy = UoWDmlStrategyRegistry.getStrategyFor(Account.SObjectType);
```

**DML Strategy Selection**: The framework uses a **registry-driven** approach where the `UoWDmlStrategyRegistry` has 100% control over strategy selection. Strategies are pure executors focused on "how" to execute DML, not "what" SObjectTypes they apply to.

**4-Tier Priority Hierarchy**:
1. **Runtime Override** - `uow.withDmlStrategy(Account.SObjectType, strategy)` (highest priority)
2. **Object-Specific Setting** - `UoWObjectSetting__mdt.DmlStrategyClassName__c`
3. **Global Configuration** - `UoWConfiguration__mdt.DmlStrategyClassName__c`
4. **Default Fallback** - `UoWBaseDmlStrategy` (always available)

**Key Principle**: Strategies do NOT have `appliesTo()` logic. The registry selects strategies based on configuration and runtime overrides only.

### 4. Plugin Pattern
Lifecycle hooks with critical/non-critical distinction:
```apex
public class MyPlugin implements UoWInterfaces.IPlugin {
    public Boolean isCritical() { return true; }
    // ... lifecycle methods
}
```

### 5. Hybrid Wrapper Pattern
Serialization of domain objects with transient types:
```apex
public class UoWContext {
    public transient List<IPolicy> runtimePolicies; // Not serializable
}
public class ContextWrapper {
    public UoWContext context; // Embeds domain
    public List<String> policyClassNames; // Serializable alternative
}
```

### 6. Lazy Loading
Feature settings lazy-loaded to break circular dependencies:
```apex
public UoWFeatureSettings getFeatureSettings() {
    if (this.featureSettings == null) {
        this.featureSettings = config.toFeatureSettings();
    }
    return this.featureSettings;
}
```

---

## Async Execution Architecture

### Async Execution Flow

![Async Transaction Hierarchy](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/async-parent-child-flow.svg)

> ![Related Transactions UI](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/screenshots/related-transactions-hierarchy.png)
> *The Related Transactions tab in the Audit UI shows the actual parent-child hierarchy, matching the async execution flow above.*

The framework uses **early async detection** to prevent duplicate policy/risk/plugin execution.

### Key Architecture Improvements

1. **Early Async Detection**: `commitWork(ASYNC)` enqueues BEFORE policy/risk/beforeCommit (parent skips expensive work)
2. **No Duplication**: Policy/risk/beforeCommit only execute in async child (not in parent)
3. **Parent Tracking**: `parentTransactionId` and `asyncDepth` enable full audit trail
4. **Loop Protection**: `maxAsyncDepth` configuration prevents infinite queueable chains
5. **Approval Before Plugins**: Approval check happens BEFORE `executeBeforeCommit()` (plugins don't run if approval needed)

---

## Tracing Architecture

### OpenTelemetry Integration

The framework provides distributed tracing following [OpenTelemetry](https://opentelemetry.io) standards for production observability.

### OTel Semantic Conventions

The framework follows OpenTelemetry Semantic Conventions for standardized attribute naming:

| Convention | Attributes | Example Values |
|------------|-----------|----------------|
| **Database** | `db.operation`, `db.sobject`, `db.record.count` | `INSERT`, `Account`, `5` |
| **UoW Framework** | `uow.phase`, `uow.category`, `uow.correlation_id` | `DML_EXECUTION`, `DATA_OPERATIONS`, `abc123` |
| **Salesforce** | `salesforce.org.id`, `salesforce.user.id`, `salesforce.context` | `00D...`, `005...`, `SYNC` |
| **Plugin** | `plugin.name`, `plugin.critical` | `UoWAuditPlugin`, `true` |
| **Policy** | `policy.name`, `policy.action` | `MyCrudFlsPolicy`, `ALLOW` |

**See Also:** [OpenTelemetry Integration](OpenTelemetry-Integration) for complete APM tool setup guide.

---

## Next Steps

- [API Reference](API-Reference) - Complete API documentation
- [Extending Framework](Extending-Framework) - Build custom extensions
- [Configuration Guide](Configuration-Guide) - Metadata setup
- [OpenTelemetry Integration](OpenTelemetry-Integration) - Distributed tracing and APM tools

---

**Questions?** See [FAQ](FAQ) or [Troubleshooting](Troubleshooting).

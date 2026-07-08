**Enterprise-grade transaction orchestration framework for Salesforce**

The Unit of Work (UoW) Transaction Orchestrator is a comprehensive framework that provides transactional integrity, governance, and observability for complex Salesforce operations. It implements the Unit of Work pattern with advanced features like policy-based governance, risk assessment, approval workflows, and comprehensive audit trails.

---

## Why UoW Transaction Orchestrator?

### Enterprise-Ready Features
- **Transactional Integrity**: All-or-none mode with automatic rollback on failure
- **Relationship Management**: Automatic parent-child relationship resolution with dependency analysis
- **Policy-Based Governance**: Pluggable policy infrastructure for custom governance rules (CRUD/FLS, governor limits, PII detection, etc.)
- **Risk Assessment**: Dynamic risk scoring with approval triggers for high-risk transactions
- **OpenTelemetry Tracing**: Distributed tracing with OTel-compatible export for APM tools (Datadog, New Relic, Honeycomb)
- **Comprehensive Audit**: Full transaction timeline with phase execution metrics and governor limit tracking
- **Record Audit Activity**: Record-page component linking any business record to the transactions and work items that touched it
- **Data Masking**: Configuration-driven PII masking with multiple strategies
- **Security Enforcement**: CRUD/FLS validation with ENFORCED and PERMISSIVE modes

### Developer Experience
- **Fluent API**: Intuitive builder pattern for transaction assembly
- **Extensible Architecture**: Interfaces for policies, plugins, strategies, and channels
- **Metadata-Driven Configuration**: No code changes required for governance rules
- **Comprehensive Logging**: Structured messages with severity levels for debugging
- **Distributed Tracing**: OpenTelemetry-compatible observability with span hierarchy and attributes

### Production-Grade Capabilities
- **Asynchronous Execution**: Queueable-based async with serialization support
- **Approval Workflows**: Multi-channel approval with timeout management
- **Partial Success**: Continue on record failures with detailed error tracking
- **Dry Run Mode**: Preview transactions without committing changes
- **Idempotency**: Built-in duplicate prevention
- **Flow Integration**: Execute UoW transactions from flows

---

## Quick Example

```apex
// Simple parent-child transaction
UnitOfWork uow = new UnitOfWork('Default');

Account acc = new Account(Name = 'Acme Corp');
Contact con = new Contact(FirstName = 'John', LastName = 'Doe');

// Register work and define relationship
uow.registerInsert(acc);
uow.registerInsert(con);
uow.relate(con, Contact.AccountId, acc);

// Commit with all-or-none semantics
UoWResult result = uow.commitWork();

if (result.isSuccess()) {
    System.debug('Transaction succeeded: ' + result.correlationId);
} else {
    System.debug('Transaction failed: ' + result.getErrors());
}
```

---

## Key Concepts

### Work Items

![Work Types](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/work-type-legend.svg)

The framework supports multiple work types:
- **DML Operations**: INSERT, UPSERT, UPDATE, DELETE, UNDELETE
- **Platform Events**: Event publishing with execution phase control
- **Emails**: Single and mass email with template support
- **Custom Notifications**: Bell notifications with recipient targeting
- **Flows**: Synchronous flow invocation
- **Callouts**: HTTP requests with timeout management

### Execution Lifecycle

![Transaction Lifecycle Flow](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/transaction-lifecycle-flow.svg)

Transactions execute in phases:
1. **POLICY_ACTIONS**: Policy evaluation and data masking
2. **RISK_ASSESSMENT**: Assess any risk associated with the work items registered in the plan
3. **PRE_DML**: Before any DML operations
4. **DML_EXECUTION**: Database operations with dependency resolution
5. **POST_DML**: After successful DML
6. **ON_SUCCESS**: Only on successful transaction
7. **ON_FAILURE**: Only on transaction failure
8. **ON_FINALIZATION**: Always executes (finally block)

### Policy System
Policies evaluate transactions and suggest actions:
- **ALLOW**: Transaction can proceed
- **ALLOW_WITH_JUSTIFICATION**: Requires justification metadata
- **REQUIRE_TRACING**: Force tracing for this transaction
- **REQUIRE_MASKING**: Apply data masking to sensitive fields
- **REQUIRE_APPROVAL**: Pauses for approval workflow
- **DENY**: Block transaction execution

### Risk Assessment
Dynamic risk scoring based on:
- Transaction size and complexity
- Policy violations and warnings
- Data sensitivity (PII, financial data)
- Custom risk factors from policies

Risk levels trigger different actions:
- **LOW/MEDIUM**: Automatic execution
- **HIGH**: Approval required (configurable threshold)
- **CRITICAL**: Blocked (configurable threshold)

---

## Package Architecture

![Package Architecture](https://raw.githubusercontent.com/wiki/vipultaylor/uow-transaction-orchestrator/images/package-architecture.svg)

The framework is distributed as 3 unlocked packages:

| Package | Purpose | Dependencies |
|---------|---------|--------------|
| **uow-core** | Foundation framework with DML, policies, plugins | None |
| **uow-audit** | Observability with audit trails and timeline visualization | uow-core |
| **uow-agentforce** | AI/Agent integration (future) | All |

See [Architecture](Architecture) for detailed component listings and package structure.

---

## Feature Highlights

### Relationship Management
```apex
// Multi-level hierarchy with automatic resolution
UnitOfWork uow = new UnitOfWork('Default');

Account grandparent = new Account(Name = 'Corp');
Account parent = new Account(Name = 'Division');
Contact con = new Contact(FirstName = 'Jane', LastName = 'Smith');

uow.registerInsert(grandparent);
uow.registerInsert(parent);
uow.registerInsert(con);
uow.relate(parent, Account.ParentId, grandparent);
uow.relate(con, Contact.AccountId, parent);

uow.commitWork(); // Executes in correct order with IDs populated
```

### Policy-Based Governance
```apex
// Policies evaluate automatically
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(new Contact(LastName = 'Doe', Email = 'john.doe@example.com'));

UoWResult result = uow.commitWork();

// Check policy evaluation summary
UoWPolicyEvaluation.Summary summary = result.policyEvalSummary;
for (UoWPolicyEvaluation.Evaluation eval : summary.getEvaluations()) {
    System.debug(eval.policyName + ': ' + eval.action + ' - ' + eval.reason);
}
```

### Approval Workflows
```apex
// High-risk transaction requiring approval
UnitOfWork uow = new UnitOfWork('Default');
// ... register operations that trigger high risk score ...

// Policies automatically trigger approval workflow
UoWResult result = uow.commitWork();

if (result.transactionStatus == UoWEnums.TransactionStatus.PENDING_APPROVAL) {
    System.debug('Approval requested by policy: ' + result.correlationId);
    // Approval request sent to configured channel (Salesforce, Slack, custom)
    // Transaction resumes automatically after approval
}
```

### Asynchronous Execution
```apex
// Execute in background with Queueable
UnitOfWork uow = new UnitOfWork('Default');
// ... register operations ...

UoWResult result = uow.commitWork(UoWEnums.CommitMode.ASYNC);
System.debug('Async job queued: ' + result.correlationId);
// Result available immediately with job ID
```

### Data Masking
```apex
// Automatic PII masking based on configured rules
UnitOfWork uow = new UnitOfWork('Default');
Contact con = new Contact(
    FirstName = 'John',
    LastName = 'Doe',
    Email = 'john.doe@example.com',
    Phone = '555-123-4567'
);
uow.registerInsert(con);

// With EnableMasking__c = true, framework detects email/phone via masking rules
// and applies configured masking strategy automatically
UoWResult result = uow.commitWork();
// Record inserted with masked values: j***@***.com, ***-3467
```

### OpenTelemetry Tracing
```apex
// Enable tracing in configuration (UoWConfiguration__mdt.EnableTracing__c = true)
UnitOfWork uow = new UnitOfWork('Default');
// ... register operations ...

UoWResult result = uow.commitWork();

// Get distributed trace data
UoWTracer.TraceSummary trace = result.getTraceSummary();
if (trace != null) {
    System.debug('Trace ID: ' + trace.traceId);
    System.debug('Total Spans: ' + trace.totalSpans);
    System.debug('Duration: ' + trace.totalDurationMs + 'ms');

    // Export to APM tool (Datadog, New Relic, Honeycomb, etc.)
    String otelJson = result.getSpansJson();
    // Send to external observability platform
}
```

---

## Getting Started

### Installation
See [Installation](Installation) for package deployment instructions.

### Quick Start
Follow the [Quick Start Guide](Getting-Started) for your first transaction.

### Your First Transaction
The [Quick Start Guide](Getting-Started) includes hands-on examples to build your first transaction.

---

## Documentation Navigation

**Core Documentation:**
- [Architecture Overview](Architecture) - Framework design and component relationships
- [API Reference](API-Reference) - Complete API documentation
- [Configuration Guide](Configuration-Guide) - Metadata setup and feature flags

**Feature Guides:**
- [DML Operations](DML-Operations) - Database operations and relationships
- [Policy System](Policy-System) - Governance, risk assessment, and approval workflows
- [Security & CRUD/FLS](Security) - Security enforcement modes
- [Data Masking](Data-Masking) - PII protection and masking strategies
- [Flow Integration](Flow-Integration) - Execute UoW from flows
- [OpenTelemetry Integration](OpenTelemetry-Integration) - Distributed tracing and APM tool integration
- [Audit System](Audit-System) - Transaction monitoring and timeline visualization

**Extension Guides:**
- [Extending the Framework](Extending-Framework) - Custom policies, plugins, strategies, and channels

**Operations:**
- [Troubleshooting](Troubleshooting) - Common issues and solutions

---

## Support & Community

**Resources:**
- [FAQ](FAQ) - Frequently asked questions
- [Known Limitations](Known-Limitations) - Current limitations
- [Troubleshooting](Troubleshooting) - Common issues
- [Best Practices](Best-Practices) - Design patterns and recommendations

**Contributing:**
Contributions welcome! See the project repository for contribution guidelines.

---

## License

[Include your license information here]

---

## Credits

Built with enterprise Salesforce best practices. Inspired by the Unit of Work pattern and modern transaction orchestration systems.

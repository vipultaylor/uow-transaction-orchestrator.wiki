Complete guide to policy-based governance in the UoW Transaction Orchestrator.

---

## Overview

The **Policy System** provides pluggable governance that evaluates transactions and suggests actions based on configurable rules.

### Key Concepts

- **Policies** evaluate transactions and return **Evaluations**
- **Evaluations** contain a suggested **Action** and **Evidence**
- The **Framework** enforces actions based on feature flags and thresholds
- **Risk Factors** accumulate to calculate a **Risk Score**
- **Thresholds** trigger approval or blocking based on risk score

---

## Policy Actions

Policies suggest one of 6 actions:

| Action | Description | Framework Behavior |
|--------|-------------|-------------------|
| **ALLOW** | Proceed without restrictions | Executes transaction |
| **ALLOW_WITH_JUSTIFICATION** | Require justification metadata | Checks for justification, else converts to DENY |
| **REQUIRE_TRACING** | Force tracing for this transaction | Enables tracing regardless of configuration |
| **REQUIRE_MASKING** | Apply data masking | Applies masking if enabled, else converts to REQUIRE_APPROVAL |
| **REQUIRE_APPROVAL** | Pause for approval workflow | Sets status to PENDING_APPROVAL |
| **DENY** | Block execution | Sets status to DENIED_BY_POLICY, no DML |

---

## Risk Assessment

### Risk Factors

Policies add risk factors to the context:

```apex
// In policy
ctx.addRiskFactor('pii_detected', 25.0);
ctx.addRiskFactor('large_volume', 15.0);
ctx.addRiskFactor('mixed_dml', 15.0);
```

### Risk Score Calculation

Total risk score = Sum of all risk factors

```apex
Decimal totalRisk = ctx.getTotalRiskScore();
// = 25.0 + 15.0 + 15.0 = 55.0
```

### Risk Levels

Risk score determines the level:

| Score | Level | Description |
|-------|-------|-------------|
| 0-24 | **LOW** | Auto-execute |
| 25-49 | **MEDIUM** | Auto-execute with monitoring |
| 50-74 | **HIGH** | Require approval (if >= threshold) |
| 75+ | **CRITICAL** | Block execution (if >= threshold) |

### Risk Thresholds

Configured in `UoWConfiguration__mdt`:

```
Risk Approval Threshold: 50   ← HIGH risk requires approval
Risk Block Threshold: 75      ← CRITICAL risk blocked
```

**Example:**
```apex
// Risk Score: 55 (HIGH)
// Approval Threshold: 50
// Result: REQUIRE_APPROVAL (55 >= 50)

// Risk Score: 80 (CRITICAL)
// Block Threshold: 75
// Result: DENY (80 >= 75)
```

---

## Policy Registration

Register policies via `UoWPolicySetting__mdt`.

### Registration Example

> **Note**: The framework **does not ship any concrete policies** — only the infrastructure (`IPolicy`, `UoWBasePolicy`, `UoWPolicyRegistry`, `UoWPolicyEvaluation`). All policies shown below are examples of what you can implement.

```
Label: My Custom Policy
Policy Setting Name: My_Custom_Policy
Policy Class Name: MyCustomPolicy
Is Enabled: ☑
Evaluation Order: 10
Settings:
{
  "strictMode": true
}
```

### Evaluation Order

Policies evaluate in order (lower number first). Here is an example ordering for custom policies:

```
10 - CRUD/FLS Policy       (validates access)        [custom]
15 - Mixed DML Policy      (detects setup objects)    [custom]
20 - Governor Limit Policy (checks thresholds)        [custom]
30 - PII Data Policy       (detects sensitive data)   [custom]
40 - Business Rule Policies                           [custom]
```

**Best Practice:** Order by dependency and criticality.

---

## Framework Enforcement

The framework enforces policy actions via `UoWPolicyRegistry.filterPolicyAction()`.

### Feature Flag Enforcement

**REQUIRE_MASKING Action with Masking Disabled:**
```apex
// Policy suggests: REQUIRE_MASKING
// Feature Flag: EnableMasking = false

// Framework converts:
eval.action = UoWEnums.PolicyAction.REQUIRE_APPROVAL;
eval.reason = '[MASKING_DISABLED] ' + eval.reason;

// Warning logged:
ctx.warn('Policy "MyPolicy" suggested REQUIRE_MASKING but masking disabled...');
```

### Threshold Enforcement

**High Risk Score:**
```apex
// Risk Score: 55
// Approval Threshold: 50

// Framework adds evaluation:
finalEval.action = UoWEnums.PolicyAction.REQUIRE_APPROVAL;
finalEval.reason = 'Risk score (55) exceeds approval threshold (50)';
```

**Critical Risk Score:**
```apex
// Risk Score: 80
// Block Threshold: 75

// Framework adds evaluation:
finalEval.action = UoWEnums.PolicyAction.DENY;
finalEval.reason = 'Risk score (80) exceeds block threshold (75)';
```

---

## Policy Evaluation API

### Get Policy Summary

```apex
UoWResult result = uow.commitWork();
UoWPolicyEvaluation.Summary summary = result.policyEvalSummary;

// Get all evaluations
List<UoWPolicyEvaluation.Evaluation> evaluations = summary.getEvaluations();

// Get final action
UoWEnums.PolicyAction finalAction = summary.getFinalAction();
// ALLOW, ALLOW_WITH_JUSTIFICATION, REQUIRE_TRACING, REQUIRE_MASKING, REQUIRE_APPROVAL, DENY

// Get risk assessment
UoWRiskTypes.RiskAssessment riskAssessment = summary.getRiskAssessment();
Decimal riskScore = riskAssessment.totalRiskScore;
UoWRiskTypes.RiskLevel riskLevel = riskAssessment.riskLevel;
```

### Iterate Evaluations

```apex
for (UoWPolicyEvaluation.Evaluation eval : summary.getEvaluations()) {
    System.debug('Policy: ' + eval.policyName);
    System.debug('Action: ' + eval.action);
    System.debug('Reason: ' + eval.reason);
    System.debug('Risk Added: ' + eval.riskFactors);
    System.debug('Evidence: ' + JSON.serializePretty(eval.evidence));
}
```

### Check Specific Policy

```apex
UoWPolicyEvaluation.Evaluation targetEval = null;
for (UoWPolicyEvaluation.Evaluation eval : summary.getEvaluations()) {
    if (eval.policyName == 'MyCustomPolicy') {
        targetEval = eval;
        break;
    }
}

if (targetEval != null && targetEval.action == UoWEnums.PolicyAction.REQUIRE_MASKING) {
    Set<String> maskedFields = (Set<String>) targetEval.evidence.get('fieldsToMask');
    System.debug('Masked Fields: ' + maskedFields);
}
```

---

## Custom Policies

Create custom policies by implementing `IPolicy` interface.

### Simple Example

```apex
public class RecordCountPolicy extends UoWBasePolicy implements UoWInterfaces.IPolicy {

    public RecordCountPolicy() {
        super('RecordCountPolicy', new Map<String, Object>());
    }

    public override List<UoWPolicyEvaluation.Evaluation> evaluatePlan(
        UoWContext ctx,
        UoWPlan plan
    ) {
        List<UoWPolicyEvaluation.Evaluation> evaluations = new List<UoWPolicyEvaluation.Evaluation>();

        Integer recordCount = 0;
        for (UoWDmlWorkItem workItem : plan.getPlannedDmlWork()) {
            recordCount += workItem.records.size();
        }

        if (recordCount > 1000) {
            // High volume - require approval
            UoWPolicyEvaluation.Evaluation eval = createHighRiskEvaluation(
                'Transaction exceeds 1000 records: ' + recordCount
            );
            eval.action = UoWEnums.PolicyAction.REQUIRE_APPROVAL;
            eval.evidence.put('recordCount', recordCount);
            ctx.addRiskFactor('high_volume', 20.0);
            evaluations.add(eval);
        } else {
            evaluations.add(createLowRiskEvaluation('Record count acceptable'));
        }

        return evaluations;
    }
}
```

See [Custom Policies](#custom-policies) section above for more details.

---

## Critical vs Non-Critical Policies

Policies can be marked as **critical** or **non-critical** to control transaction failure behavior when policy evaluation throws an exception.

### isCritical() Method

The `IPolicy` interface includes an `isCritical()` method that determines how the framework handles policy exceptions:

```apex
public interface IPolicy {
    String getName();
    Boolean isCritical();  // ← Determines exception handling
    UoWPolicyEvaluation.Evaluation evaluate(UoWContext ctx, UoWWorkItem workItem);
    List<UoWPolicyEvaluation.Evaluation> evaluatePlan(UoWContext ctx, UoWPlan plan);
}
```

### Critical Policies (Default)

**Critical policies** (`isCritical() = true`) are essential to transaction integrity. If evaluation throws an exception, the transaction **fails**.

```apex
public class SecurityPolicy extends UoWBasePolicy {

    public SecurityPolicy() {
        super('SecurityPolicy', UoWEnums.PolicyCategory.SECURITY);
    }

    public override Boolean isCritical() {
        return true;  // Critical - exceptions fail transaction
    }

    public override List<UoWPolicyEvaluation.Evaluation> evaluatePlan(UoWContext ctx, UoWPlan plan) {
        // Security checks - must succeed for transaction to proceed
        if (!hasRequiredPermissions()) {
            throw new UoWExceptionService.UoWException('Security check failed');
            // → Transaction will be rolled back
        }
        return new List<UoWPolicyEvaluation.Evaluation>{ createAllowEvaluation() };
    }
}
```

**Behavior:**
- Exception message: `"CRITICAL POLICY FAILURE - {PolicyName} failed during evaluation: {error}"`
- Transaction status: `ROLLED_BACK` (if savepoint exists) or `FAILED`
- Error logged at `ERROR` level

**Use Cases:**
- Security policies (authorization, access control)
- Compliance policies (regulatory requirements)
- Data integrity policies (validation rules)

### Non-Critical Policies

**Non-critical policies** (`isCritical() = false`) provide advisory evaluations. If evaluation throws an exception, a warning is logged and the transaction **continues**.

```apex
public class RecommendationPolicy extends UoWBasePolicy {

    public RecommendationPolicy() {
        super('RecommendationPolicy', UoWEnums.PolicyCategory.ANALYTICS);
    }

    public override Boolean isCritical() {
        return false;  // Non-critical - exceptions logged as warnings
    }

    public override List<UoWPolicyEvaluation.Evaluation> evaluatePlan(UoWContext ctx, UoWPlan plan) {
        // Analytics service might be unavailable
        try {
            Decimal score = AnalyticsService.calculateScore(plan);
            return new List<UoWPolicyEvaluation.Evaluation>{ createAllowEvaluation() };
        } catch (Exception ex) {
            // Service unavailable - framework will log warning and continue
            throw ex;
        }
    }
}
```

**Behavior:**
- Warning message: `"Non-critical policy evaluation failed: {PolicyName} - {error}"`
- Transaction status: `SUCCESS` (continues normally)
- Warning logged at `WARN` level
- Error added to policy summary `errorMessages`

**Use Cases:**
- Analytics policies (recommendations, insights)
- Monitoring policies (telemetry, auditing)
- Optional business rules (nice-to-have validations)

### Default Behavior

`UoWBasePolicy` returns `true` by default (fail-safe):

```apex
public virtual class UoWBasePolicy implements UoWInterfaces.IPolicy {

    public virtual Boolean isCritical() {
        return true;  // Default: critical (fail-safe)
    }
}
```

**Rationale:** Security and compliance failures should **block** transactions by default. Non-critical behavior must be explicitly opted into.

### Policy Categories

Policies can also be categorized by purpose using `PolicyCategory`:

```apex
public enum PolicyCategory {
    SECURITY,       // Authorization, access control
    COMPLIANCE,     // Regulatory, audit requirements
    DATA_QUALITY,   // Validation, integrity
    BUSINESS_RULES, // Workflow, approval (default)
    ANALYTICS,      // Recommendations, insights
    CUSTOM          // User-defined
}
```

**Example:**
```apex
public class DataQualityPolicy extends UoWBasePolicy {

    public DataQualityPolicy() {
        super('DataQualityPolicy', UoWEnums.PolicyCategory.DATA_QUALITY);
    }

    public override Boolean isCritical() {
        return true;  // Data quality failures block transaction
    }

    public override UoWEnums.PolicyCategory getCategory() {
        return UoWEnums.PolicyCategory.DATA_QUALITY;
    }
}
```

### Best Practices

**✅ DO:**
- Use `isCritical() = true` for security, compliance, and data integrity policies
- Use `isCritical() = false` for analytics, monitoring, and optional validations
- Document why a policy is non-critical in comments
- Test both success and exception scenarios

**❌ DON'T:**
- Make critical policies non-critical to "work around" errors - fix the policy instead
- Throw exceptions for business logic - use `DENY` action
- Assume all policies are critical - evaluate based on impact

**Example Decision Matrix:**

| Policy Type | Critical? | Reason |
|-------------|-----------|--------|
| CRUD/FLS Security | ✅ Yes | Prevents unauthorized access |
| PII Data Detection | ✅ Yes | Compliance requirement |
| Governor Limit Warning | ✅ Yes | Prevents platform limits |
| Analytics Scoring | ❌ No | Advisory only, not blocking |
| Telemetry Collection | ❌ No | Should not affect transactions |

---

## Policy Configuration Patterns

> **Note**: The policies shown below are examples of custom policies you would implement. The framework ships the infrastructure — you build the policies.

### Pattern 1: Strict Security

```json
// CRUD/FLS Policy (custom)
{
  "strictMode": true,
  "denyOnViolation": true
}

// Mixed DML Policy
{
  "denyMixedDml": true
}

// PII Data Policy
{
  "autoMask": true,
  "denyUnmaskedPii": true
}

// Risk Thresholds
Risk Approval Threshold: 40
Risk Block Threshold: 60
```

### Pattern 2: Balanced Governance

```json
// CRUD/FLS Policy
{
  "strictMode": true,
  "denyOnViolation": false
}

// Mixed DML Policy
{
  "denyMixedDml": false,
  "requireAsyncForMixedDml": true
}

// PII Data Policy
{
  "autoMask": true,
  "bulkPiiThreshold": 10
}

// Risk Thresholds (defaults)
Risk Approval Threshold: 50
Risk Block Threshold: 75
```

### Pattern 3: Permissive Mode

```json
// CRUD/FLS Policy
{
  "strictMode": false,
  "denyOnViolation": false
}

// Mixed DML Policy
{
  "denyMixedDml": false
}

// PII Data Policy
{
  "autoMask": false,
  "bulkPiiThreshold": 100
}

// Risk Thresholds
Risk Approval Threshold: 75
Risk Block Threshold: 95
```

---

## Debugging Policy Decisions

### Enable Debug Logging

```apex
UnitOfWork uow = new UnitOfWork('Default');
uow.getContext().debug('Policy debugging enabled', 'Troubleshooting');
```

### Analyze Policy Summary

```apex
UoWResult result = uow.commitWork();

System.debug('=== POLICY EVALUATION SUMMARY ===');
System.debug('Final Action: ' + result.policyEvalSummary.getFinalAction());
System.debug('Risk Score: ' + result.getContext().getTotalRiskScore());
System.debug('Risk Level: ' + result.policyEvalSummary.getRiskAssessment().riskLevel);

for (UoWPolicyEvaluation.Evaluation eval : result.policyEvalSummary.getEvaluations()) {
    System.debug('---');
    System.debug('Policy: ' + eval.policyName);
    System.debug('Action: ' + eval.action);
    System.debug('Reason: ' + eval.reason);
    System.debug('Risk Factors: ' + eval.riskFactors);
    System.debug('Evidence: ' + JSON.serializePretty(eval.evidence));
}
```

### Check Risk Factors

```apex
Map<String, Decimal> riskFactors = result.getContext().getRiskFactors();
for (String factor : riskFactors.keySet()) {
    System.debug(factor + ': ' + riskFactors.get(factor));
}
```

---

## Best Practices

### ✅ DO

- **Order policies by dependency** (CRUD/FLS first, business rules last)
- **Use risk factors** to influence approval decisions
- **Provide evidence** in policy evaluations for transparency
- **Test policies in isolation** before enabling in production
- **Document policy settings** in custom metadata descriptions
- **Use `isCritical()` appropriately** - Critical for security/compliance, non-critical for analytics

### ❌ DON'T

- **Throw exceptions for business logic** - Use DENY action for expected failures, exceptions for unexpected errors
- **Perform DML in policies** - Policies should be read-only
- **Ignore feature flags** - Framework enforces, but policies should respect
- **Hardcode thresholds** - Use custom metadata settings
- **Make all policies non-critical** - Evaluate impact on transaction integrity

---

## Next Steps

- [Data Masking](Data-Masking) - PII protection
- [Extending Framework](Extending-Framework) - Build custom policies
- [API Reference](API-Reference) - Complete API documentation

---

**Questions?** See [Troubleshooting](Troubleshooting) or [FAQ](FAQ).

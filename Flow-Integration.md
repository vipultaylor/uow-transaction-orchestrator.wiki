The UoW framework provides comprehensive **Flow invocable actions** for declarative transaction orchestration. Flow builders can use these actions to create sophisticated multi-step transactions without writing code.

## Table of Contents

- [Overview](#overview)
- [Important Limitations](#important-limitations)
- [Flow Pattern](#flow-pattern)
- [Available Actions](#available-actions)
- [Examples](#examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

### Why Use UoW in Flow?

**Traditional Flow Limitations:**
- ❌ No transaction rollback on errors (partial commits)
- ❌ No relationship resolution between records in same transaction
- ❌ Limited error handling and recovery
- ❌ No policy-based governance
- ❌ Difficult to manage complex multi-object operations

**UoW Flow Actions Benefits:**
- ✅ **Atomic transactions** - All-or-nothing execution with automatic rollback
- ✅ **Relationship resolution** - Parent-child relationships without IDs
- ✅ **Comprehensive operations** - DML, emails, notifications, events, callouts, flows
- ✅ **Policy enforcement** - Automatic governance and risk assessment
- ✅ **Detailed statistics** - Complete execution metrics
- ✅ **Error handling** - Structured error information and recovery

### Core Concepts

**Transaction Lifecycle:**
```
Initialize → Register Work Items → Commit Transaction
```

**Work Item Registry:**
Flow actions are stateless, so the framework uses:
- **Transaction Registry** - Maps transaction IDs to UnitOfWork instances
- **Work Item Registry** - Maps work item IDs to builders (for relationships)

---

## Important Limitations

### ⚠️ Single-Transaction Flows Only

**CRITICAL**: The current Flow integration **ONLY supports single-transaction, autolaunched flows**. It does **NOT** support screen flows or flows with waits/pauses.

**Why?**
- The framework uses **static maps** to store transaction state (`UoWFlowTransactionRegistry`)
- Static variables are **transaction-scoped** in Salesforce - they're lost when the transaction ends
- Screen flows and waits cause transaction boundaries, clearing all static state

**✅ Supported Flow Types:**
- **Autolaunched flows** (triggered by Process Builder, Apex, Platform Events, etc.)
- **Record-Triggered flows** (before-save, after-save)
- **Scheduled flows**
- Any flow that executes **Initialize → Register → Commit** in a single transaction

**❌ NOT Supported:**
- **Screen flows** (user interaction creates transaction boundaries)
- **Flows with Wait elements** (pauses create transaction boundaries)
- **Flows with Pause elements**
- Any flow where Initialize and Commit happen in different transactions

**Future Enhancement**:
A pluggable `IFlowTransactionStore` interface could enable multi-transaction support via:
- Custom Object storage for transaction state
- Platform Cache for cross-transaction persistence
- External system integration for saga patterns

For now, use the framework only in flows that complete in a single execution.

---

## Flow Pattern

### Basic Pattern

```
1. [UoW: Initialize Transaction]
   ↓ outputs: transactionId

2. [UoW: Register Insert] (or other registration actions)
   Transaction ID: {!transactionId}
   ↓ outputs: success, workItemId

3. [UoW: Commit Transaction]
   Transaction ID: {!transactionId}
   ↓ outputs: success, correlationId, statistics, errors

4. [Decision: Success?]
   {!success} = true → Continue flow
   {!success} = false → Error handling
```

### Parent-Child Relationship Pattern

```
1. [UoW: Initialize Transaction]
   ↓ transactionId

2. [UoW: Register Insert] - Parent (Account)
   Transaction ID: {!transactionId}
   Records: {!parentAccount}
   ↓ outputs: parentWorkItemId

3. [UoW: Register Insert] - Child (Contact)
   Transaction ID: {!transactionId}
   Records: {!childContact}
   Parent Work Item ID: {!parentWorkItemId}
   Relationship Field: AccountId
   ↓ outputs: childWorkItemId

4. [UoW: Commit Transaction]
   Transaction ID: {!transactionId}
   ↓ Framework resolves Account.Id → Contact.AccountId
```

---

## Available Actions

### Lifecycle Actions

#### UoW: Initialize Transaction

**Purpose:** Start a new Unit of Work transaction and obtain a transaction ID.

**Inputs:**
- `Configuration Name` (Text) - Configuration to load (default: "Default")
- `Dry Run` (Boolean) - Preview mode without DML (default: false)
- `Security Mode` (Text) - ENFORCED, PERMISSIVE (default: from config)
- `Agent Context ID` (Text) - Optional agent context for AI integration
- `Override Risk Level` (Text) - LOW, MEDIUM, HIGH, CRITICAL

**Outputs:**
- `Success` (Boolean) - True if initialization succeeded
- `Transaction ID` (Text) - Use this in all subsequent actions
- `Message` (Text) - Success or error message

**Example:**
```
[Initialize Transaction]
  Configuration Name: Default
  Dry Run: false
→ transactionId: "FLOW-TXN-abc123..."
```

---

#### UoW: Commit Transaction

**Purpose:** Execute all registered work items and return results.

**Inputs:**
- `Transaction ID` (Text, required) - From Initialize Transaction
- `Commit Mode` (Text) - SYNC (default), ASYNC

**Outputs:**

**Status:**
- `Success` (Boolean)
- `Correlation ID` (Text) - Unique execution ID
- `Transaction Status` (Text) - SUCCESS, PARTIAL_SUCCESS, FAILED, ROLLED_BACK
- `Execution Time (ms)` (Number)

**Statistics:**
- `Total Records Processed` (Number)
- `DML Inserts` (Number)
- `DML Updates` (Number)
- `DML Deletes` (Number)
- `DML Errors` (Number)
- `Events Published` (Number)
- `Emails Sent` (Number)
- `Notifications Sent` (Number)
- `Flows Executed` (Number)
- `Callouts Made` (Number)

**Errors & Messages:**
- `Has Errors` (Boolean)
- `Error Details (JSON)` (Text) - Structured error array
- `Error Messages (JSON)` (Text) - ERROR-level messages
- `Warning Messages (JSON)` (Text) - WARN-level messages
- `Error Summary` (Text) - User-friendly summary

**Policy & Risk:**
- `Policy Evaluation (JSON)` (Text)
- `Policy Action` (Text) - ALLOW, REQUIRE_APPROVAL, DENY, etc.
- `Risk Assessment (JSON)` (Text)
- `Risk Level` (Text) - LOW, MEDIUM, HIGH, CRITICAL
- `Risk Score` (Number) - 0.0 to 1.0

**Example:**
```
[Decision: Success?]
  Formula: {!commitResult.success}
  Outcome 1 (True): Continue
  Outcome 2 (False):
    [Display Error]
      Message: {!commitResult.errorSummary}
```

---

### DML Actions

#### UoW: Register Insert

**Purpose:** Register records for insert operation.

**Inputs:**
- `Transaction ID` (Text, required)
- `Records` (Record Collection, required) - Records to insert
- `Parent Work Item ID` (Text) - For relationships
- `Relationship Field` (Text) - Field name (e.g., "AccountId")
- `Continue On Error` (Boolean) - Allow partial success (default: false)

**Outputs:**
- `Success` (Boolean)
- `Work Item ID` (Text) - Use for child relationships
- `Message` (Text)

---

#### UoW: Register Update

**Purpose:** Register records for update operation.

**Inputs:**
- `Transaction ID` (Text, required)
- `Records` (Record Collection, required) - Records to update (must have IDs)
- `Continue On Error` (Boolean)

**Outputs:**
- `Success`, `Work Item ID`, `Message`

---

#### UoW: Register Delete

**Purpose:** Register records for deletion.

**Inputs:**
- `Transaction ID` (Text, required)
- `Records` (Record Collection, required)
- `Continue On Error` (Boolean)

---

#### UoW: Register Upsert

**Purpose:** Register records for upsert (insert or update).

**Inputs:**
- `Transaction ID` (Text, required)
- `Records` (Record Collection, required)
- `External ID Field` (Text, required) - Field name for matching (e.g., "Id" or "ExternalId__c")
- `Continue On Error` (Boolean)

---

#### UoW: Register Undelete

**Purpose:** Register records for restoration from Recycle Bin.

**Inputs:**
- `Transaction ID` (Text, required)
- `Records` (Record Collection, required) - Deleted records with IDs
- `Continue On Error` (Boolean)

---

### Communication Actions

#### UoW: Register Email

**Purpose:** Register email to send on transaction success.

**Inputs:**

**Recipients:**
- `To Addresses` (Text) - Comma-separated (required if no template)
- `CC Addresses` (Text)
- `BCC Addresses` (Text)

**Content (Template OR Custom):**
- `Email Template ID` (Text)
- `Target Object ID` (Text) - WhoId for template
- `What ID` (Text) - Related record for merge fields
- `Subject` (Text) - Required if not using template
- `Plain Text Body` (Text)
- `HTML Body` (Text)

**Options:**
- `Org-Wide Email Address ID` (Text)
- `Save As Activity` (Boolean) - Create Task record (default: true)
- `Execution Phase` (Text) - POST_DML, ON_SUCCESS (default), ON_FAILURE, ON_FINALIZATION
- `Continue On Error` (Boolean) - Default: true (emails are auxiliary)

**Example:**
```
[Register Email]
  Transaction ID: {!transactionId}
  To Addresses: {!contactEmail}
  Subject: Welcome to Our Service
  Plain Text Body: Thank you for signing up!
  Execution Phase: ON_SUCCESS
```

---

#### UoW: Register Notification

**Purpose:** Register custom notification to send.

**Inputs:**
- `Notification Type` (Text, required) - Custom Notification Type API name
- `Recipient User ID` (Text) - Single recipient
- `Recipient User IDs` (Text) - Comma-separated for multiple
- `Title` (Text, required)
- `Body` (Text, required)
- `Target Record ID` (Text) - Navigation target
- `Execution Phase` (Text) - Default: ON_SUCCESS
- `Continue On Error` (Boolean) - Default: true

---

#### UoW: Register Platform Event

**Purpose:** Register platform events for publishing.

**Inputs:**
- `Platform Events` (Record Collection, required) - Event records (e.g., RecordCreated__e)
- `Execution Phase` (Text) - PRE_DML, POST_DML (default), ON_SUCCESS, etc.
- `Continue On Error` (Boolean) - Default: false

---

### Integration Actions

#### UoW: Register Callout

**Purpose:** Register HTTP callout to external system.

**Inputs:**

**Request:**
- `Endpoint` (Text, required) - URL or Named Credential (callout:MyNC/api/resource)
- `HTTP Method` (Text, required) - GET, POST, PUT, PATCH, DELETE
- `Request Body` (Text) - JSON or XML
- `Content Type` (Text) - Default: application/json
- `Custom Headers (JSON)` (Text) - {"Header-Name":"Value"}
- `Query Parameters (JSON)` (Text) - {"param1":"value1"}
- `Timeout (ms)` (Number)

**Options:**
- `Continue On Error` (Boolean) - Default: false

**Example:**
```
[Register Callout]
  Transaction ID: {!transactionId}
  Endpoint: callout:MyAPI/create
  HTTP Method: POST
  Request Body: {"name":"Test","active":true}
  Content Type: application/json
```

---

#### UoW: Register Flow Execution

**Purpose:** Register autolaunched Flow to execute.

**Inputs:**
- `Flow API Name` (Text, required)
- `Flow Input Variables (JSON)` (Text) - {"recordId":"001xxx","status":"Active"}
- `Execution Phase` (Text) - Default: POST_DML
- `Continue On Error` (Boolean) - Default: false

**Example:**
```
[Register Flow Execution]
  Transaction ID: {!transactionId}
  Flow API Name: ProcessRecordFlow
  Flow Input Variables (JSON): {"recordId":"{!recordId}","action":"approve"}
  Execution Phase: POST_DML
```

---

## Examples

### Example 1: Simple Account Insert

```
[UoW: Initialize Transaction]
  Configuration Name: Default
→ transactionId

[Assignment: Create Account]
  {!newAccount} = New Account
    Name: ACME Corporation
    Industry: Technology

[UoW: Register Insert]
  Transaction ID: {!transactionId}
  Records: {!newAccount}

[UoW: Commit Transaction]
  Transaction ID: {!transactionId}
→ success, correlationId, dmlInserts

[Decision: Success?]
  {!success} = true
```

---

### Example 2: Account + Contact with Relationship

```
[UoW: Initialize Transaction]
→ transactionId

[Assignment: Create Account]
  {!account} = New Account(Name: 'ACME')

[UoW: Register Insert] - Account
  Transaction ID: {!transactionId}
  Records: {!account}
→ parentWorkItemId

[Assignment: Create Contact]
  {!contact} = New Contact(
    FirstName: 'John',
    LastName: 'Doe'
  )

[UoW: Register Insert] - Contact
  Transaction ID: {!transactionId}
  Records: {!contact}
  Parent Work Item ID: {!parentWorkItemId}
  Relationship Field: AccountId

[UoW: Commit Transaction]
  Transaction ID: {!transactionId}
→ Framework auto-links Contact.AccountId = Account.Id
```

---

### Example 3: Update with Email Notification

```
[UoW: Initialize Transaction]
→ transactionId

[Get Records: Account]
  Id = {!recordId}
→ account

[Assignment: Update Account]
  {!account.Status__c} = 'Approved'

[UoW: Register Update]
  Transaction ID: {!transactionId}
  Records: {!account}

[UoW: Register Email]
  Transaction ID: {!transactionId}
  To Addresses: {!account.Owner.Email}
  Subject: Account Approved
  Plain Text Body: Your account has been approved.
  Execution Phase: ON_SUCCESS

[UoW: Commit Transaction]
  Transaction ID: {!transactionId}
```

---

### Example 4: Error Handling

```
[UoW: Initialize Transaction]
→ transactionId

[UoW: Register Insert]
  Transaction ID: {!transactionId}
  Records: {!accounts}

[UoW: Commit Transaction]
  Transaction ID: {!transactionId}
→ success, errorSummary, errorDetailsJson

[Decision: Has Errors?]
  {!success} = false

  [Screen: Display Error]
    Title: Transaction Failed
    Message: {!errorSummary}

  [Create Case]
    Subject: Flow Error
    Description: {!errorDetailsJson}
```

---

## Best Practices

### 1. Always Initialize and Commit

```
✅ CORRECT:
Initialize → Register → Commit

❌ WRONG:
Register (without Initialize) → Error
```

### 2. Use Work Item IDs for Relationships

```
✅ CORRECT:
Register Parent → Get Work Item ID → Register Child (with Parent Work Item ID)

❌ WRONG:
Trying to manually set parent ID before commit
```

### 3. Check Success Before Proceeding

```
✅ CORRECT:
[Commit]
[Decision: success = true?]
  Yes → Continue
  No → Error handling

❌ WRONG:
Assuming commit always succeeds
```

### 4. Use Execution Phases Appropriately

```
✅ Email on Success:
Execution Phase: ON_SUCCESS

✅ Notification on Failure:
Execution Phase: ON_FAILURE

✅ Platform Event After DML:
Execution Phase: POST_DML
```

### 5. Handle Errors Gracefully

```
✅ Display user-friendly error:
{!commitResult.errorSummary}

✅ Parse detailed errors:
{!commitResult.errorDetailsJson}

✅ Log warnings:
{!commitResult.warningMessagesJson}
```

---

## Troubleshooting

### Transaction ID Not Found

**Error:** "Transaction not found: FLOW-TXN-xxx"

**Cause:** Transaction was already committed or timed out.

**Solution:**
- Ensure Initialize and Commit are in the same Flow execution
- Check `FlowTransactionTimeoutMinutes` configuration (default: 30 minutes)

---

### Work Item ID Not Found

**Error:** "Work item not found: FLOW-WORK-xxx"

**Cause:** Parent work item ID is invalid or from different transaction.

**Solution:**
- Verify parentWorkItemId output variable is correctly mapped
- Ensure parent registration succeeded before child registration

---

### Records Missing IDs

**Error:** "Records must have IDs for UPDATE operation"

**Cause:** Trying to update records without Salesforce IDs.

**Solution:**
- Use Get Records or Query to retrieve existing records with IDs
- Or use Register Upsert instead of Register Update

---

### Relationship Field Not Found

**Error:** "Field does not exist: InvalidField__c"

**Cause:** Incorrect relationship field API name.

**Solution:**
- Use exact API name: `AccountId` (not `Account`)
- Check field exists on child object
- Field must be lookup or master-detail

---

## See Also

- [Architecture](Architecture) - Framework design and components
- [DML Operations](DML-Operations) - Detailed DML patterns
- [API Reference](API-Reference) - Complete API documentation
- [Known Limitations](Known-Limitations) - Platform limitations

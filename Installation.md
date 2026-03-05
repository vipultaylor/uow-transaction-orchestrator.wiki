Complete guide to installing and configuring the UoW Transaction Orchestrator framework.

---

## Prerequisites

Before installing the framework, ensure you have:

- ✅ **Salesforce CLI** installed and configured
- ✅ **Target org** (Scratch org, Sandbox, or Developer Edition)
- ✅ **System Administrator** or equivalent permissions
- ✅ **API Access** enabled in the org

### Minimum Salesforce API Version

- **API Version 60.0+** (Spring '24 or later)

---

## Package Overview

The framework is distributed as **3 unlocked packages** with clear dependencies:

```
uow-core              ← Install first (no dependencies)
  └── uow-audit       ← Install second (depends on core)
        └── uow-agentforce  ← Install third (depends on all) [FUTURE]
```

### Package Descriptions

| Package | Purpose | Required? |
|---------|---------|-----------|
| **uow-core** | Foundation framework with DML, policies, plugins | **Yes** |
| **uow-audit** | Observability with audit trails and timeline | Recommended |
| **uow-agentforce** | AI/Agent integration | Future |

---

## Installation Methods

### Method 1: Package Installation (Recommended)

Install packages using Salesforce CLI.

#### Step 1: Install uow-core

```bash
# Install core package
sf package install --package 04tJ5000000HHajIAG --wait 10 --no-prompt

# Or with specific version
sf package install --package uow-core@1.0.0-1 --wait 10 --no-prompt
```

**Wait for installation to complete** (typically 2-5 minutes).

#### Step 2: Install uow-audit

```bash
# Install audit package
sf package install --package 04tJ5000000HHaoIAG --wait 10 --no-prompt
```

#### Step 3: Verify Installation

```bash
# Check installed packages
sf package installed list
```

**Expected Output:**
```
Package Name              Version    Subscriber Package Version Id
────────────────────────  ─────────  ──────────────────────────────
UoW Core                  1.0.0.1    04tJ5000000HHajIAG
UoW Audit                 1.0.0.1    04tJ5000000HHaoIAG
```

---

### Method 2: Source Deployment

Deploy directly from source code.

#### Step 1: Clone Repository

```bash
git clone https://github.com/vipultaylor/uow-transaction-orchestrator.git
cd uow-transaction-orchestrator
```

#### Step 2: Deploy Packages in Order

```bash
# Deploy core package
sf project deploy start --source-dir packages/uow-core --wait 10

# Deploy audit package
sf project deploy start --source-dir packages/uow-audit --wait 10

```

#### Step 3: Verify Deployment

```bash
# Run tests to verify deployment
sf apex run test --test-level RunLocalTests --wait 10 --result-format human
```

---

## Permission Set Assignment

After installation, assign permission sets to users.

### Permission Sets Overview

| Permission Set | Purpose | Required For |
|----------------|---------|--------------|
| **UoW_Core_User** | Basic framework access | All users |
| **UoW_Audit_User** | Read audit trails | Users viewing audit data |

> **Note:** The package also includes `UoWCoreSecurityTest` permission set which is for **automated testing only**. This permission set grants minimal Account object access for testing `Security.stripInaccessible()` behavior. **Do NOT assign this to real users.**

### Assign Permission Sets

#### Option 1: Via Salesforce CLI

```bash
# Assign all permission sets to current user
sf org assign permset --name UoW_Core_User
sf org assign permset --name UoW_Audit_User
```

#### Option 2: Via Setup UI

1. Navigate to **Setup** > **Users** > **Permission Sets**
2. Click **UoW_Core_User**
3. Click **Manage Assignments**
4. Click **Add Assignments**
5. Select users and click **Assign**
6. Repeat for other permission sets

### Batch Assignment Script

Assign to multiple users at once:

```apex
// Execute in Developer Console or Execute Anonymous
Set<Id> userIds = new Set<Id>{
    '005XXXXXXXXXXXXXXX',  // User 1 ID
    '005YYYYYYYYYYYYYYY'   // User 2 ID
};

List<PermissionSetAssignment> assignments = new List<PermissionSetAssignment>();

// Get permission sets
Map<String, Id> permSetIds = new Map<String, Id>();
for (PermissionSet ps : [SELECT Id, Name FROM PermissionSet WHERE Name IN ('UoW_Core_User', 'UoW_Audit_User')]) {
    permSetIds.put(ps.Name, ps.Id);
}

// Create assignments
for (Id userId : userIds) {
    for (Id permSetId : permSetIds.values()) {
        assignments.add(new PermissionSetAssignment(
            PermissionSetId = permSetId,
            AssigneeId = userId
        ));
    }
}

insert assignments;
```

---

## Post-Installation Configuration

### Step 1: Verify Default Configuration

The framework includes a default configuration (`UoWConfiguration__mdt` with DeveloperName = `Default`).

**Verify it exists:**

```apex
List<UoWConfiguration__mdt> configs = [SELECT DeveloperName, MasterLabel, DmlSecurityMode__c FROM UoWConfiguration__mdt];
System.debug('Configurations: ' + configs);
```

**Expected Output:**
```
Configurations: (UoWConfiguration__mdt:{
  DeveloperName=Default,
  MasterLabel=Default Configuration,
  DmlSecurityMode__c=ENFORCED
})
```

### Step 2: Run Quick Start Test

```apex
// Execute in Developer Console or Execute Anonymous
UnitOfWork uow = new UnitOfWork('Default');
uow.registerInsert(new Account(Name = 'Installation Test'));
UoWResult result = uow.commitWork();

if (result.isSuccess()) {
    System.debug('✅ Installation successful!');
    System.debug('Account created: ' + [SELECT Id, Name FROM Account WHERE Name = 'Installation Test']);
} else {
    System.debug('❌ Installation failed: ' + result.getErrors());
}
```

### Step 3: Enable Optional Features

#### Enable Data Masking

```sql
-- Via Workbench or Developer Console
UPDATE UoWConfiguration__mdt
SET EnableMasking__c = true
WHERE DeveloperName = 'Default'
```

**Note:** Custom metadata updates require deployment. Use `sf project deploy start` with metadata files.

#### Enable Performance Profiling

```sql
UPDATE UoWConfiguration__mdt
SET EnableProfiling__c = true
WHERE DeveloperName = 'Default'
```

---

## Scratch Org Installation

For development and testing.

### Step 1: Create Scratch Org

```bash
# Create scratch org with alias
sf org create scratch --definition-file config/project-scratch-def.json --alias uow-scratch --set-default --duration-days 7
```

### Step 2: Push Source

```bash
# Push all source to scratch org
sf project deploy start
```

### Step 3: Assign Permission Sets

```bash
# Assign permission sets to default user
sf org assign permset --name UoW_Core_User
sf org assign permset --name UoW_Audit_User
```

### Step 4: Open Org

```bash
sf org open
```

---

## Upgrade Process

### Upgrading Packages

```bash
# Check current version
sf package installed list

# Install new version
sf package install --package 04tXXXXXXXXXXXXXX --wait 10 --no-prompt --upgrade-type mixed

# Verify upgrade
sf package installed list
```

---

## Uninstallation

### Remove Packages

```bash
# Uninstall in reverse order
sf package uninstall --package 04tJ5000000HHaoIAG --wait 10  # uow-audit
sf package uninstall --package 04tJ5000000HHajIAG --wait 10  # uow-core
```

---

## Troubleshooting Installation

### Issue: Package Installation Failed

**Error:** "This package can't be installed"

**Solutions:**
1. Check org limits: Setup > System Overview > Data Storage
2. Verify API version compatibility
3. Check for conflicting packages
4. Try installation with `--security-type AdminsOnly`

```bash
sf package install --package 04tXXXXXXXXXXXXXX --security-type AdminsOnly --wait 10
```

### Issue: Permission Set Assignment Failed

**Error:** "Insufficient access rights"

**Solutions:**
1. Verify you have "Manage Users" permission
2. Check user is active
3. Verify permission set exists:
   ```bash
   sf data query --query "SELECT Id, Name FROM PermissionSet WHERE Name LIKE 'UoW%'"
   ```

### Issue: Tests Failing After Installation

**Error:** "Test failures detected"

**Solutions:**
1. Check test class access to custom settings
2. Verify permission sets assigned to test user
3. Run tests individually to isolate failures:
   ```bash
   sf apex run test --tests UoWCoreTests --result-format human
   ```

### Issue: Configuration Not Found

**Error:** "Configuration 'Default' not found"

**Solution:** The Default configuration should be included in the package. If missing, create it manually:

1. Setup > Custom Metadata Types > UoW Configuration
2. Click "Manage Records" > "New"
3. Create with DeveloperName = `Default`

---

## Verification Checklist

After installation, verify:

- ☑ All packages installed: `sf package installed list`
- ☑ Permission sets assigned: Check Setup > Permission Sets
- ☑ Default configuration exists: Query `UoWConfiguration__mdt`
- ☑ Tests passing: Run `sf apex run test --test-level RunLocalTests`

---

## Next Steps

- [Getting Started](Getting-Started) - Quick start guide
- [Configuration Guide](Configuration-Guide) - Configure framework settings
- [API Reference](API-Reference) - Complete API documentation

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [FAQ](FAQ) for common questions.

# Phase 1 — Identity, Governance & Monitoring

**AZ-305 Domain:** Design Identity & Governance Solutions (25–30%)

> In this phase you build the control plane for Contoso Health — the rules, roles, and visibility that govern every resource across the platform. These are the first things a real architect designs before touching compute or networking.

---

## Table of Contents

1. [Study Notes — Management Groups](#1-management-groups)
2. [Study Notes — Azure Policy](#2-azure-policy)
3. [Study Notes — RBAC & Custom Roles](#3-rbac--custom-roles)
4. [Study Notes — PIM](#4-privileged-identity-management-pim)
5. [Study Notes — Log Analytics & Monitor](#5-log-analytics--azure-monitor)
6. [Hands-On — Portal Steps](#hands-on--portal-steps)
7. [Hands-On — Terraform Deployment](#hands-on--terraform-deployment)
8. [Exam Checkpoints](#exam-checkpoints)

---

## 1. Management Groups

### What They Are

Management Groups sit **above subscriptions** in the Azure hierarchy. They let you apply governance at scale — one policy or RBAC assignment trickles down to every subscription and resource group below.

```
Tenant Root Group  (one per Azure AD tenant, cannot be deleted)
└── Contoso Health MG
    ├── Platform MG
    │   ├── Identity Subscription     ← Azure AD DS, AAD Connect
    │   ├── Connectivity Subscription ← VNets, Firewall, ExpressRoute
    │   └── Management Subscription   ← Log Analytics, Automation, Backup
    └── Landing Zones MG
        ├── Corp MG
        │   └── Contoso-Health-Prod   ← production workloads
        └── Online MG
            └── Contoso-Health-Dev    ← dev/test workloads
```

### Key Rules

- Max **6 levels** deep (not counting root or subscriptions)
- Each entity has **one parent only** (no multi-parent)
- A subscription can only be in **one management group** at a time
- Policy and RBAC assigned at an MG scope **inherit downward** to all children
- Moving a subscription between MGs takes effect within **30 minutes**

### Why Platform vs Landing Zones?

This is the **Cloud Adoption Framework (CAF)** landing zone pattern:

| Platform MG | Landing Zones MG |
|---|---|
| Shared services (networking, identity, monitoring) | Actual workloads |
| Managed by central platform team | Managed by application teams |
| Subscriptions are not deleted | Subscriptions come and go |
| Strict policy: lock down networking changes | More permissive for dev iteration |

> **Exam tip:** The exam loves to ask which scope to assign a policy. The answer is always the highest scope that covers exactly the target resources — no higher, no lower.

---

## 2. Azure Policy

### What It Does

Azure Policy evaluates your resources against business rules and either **blocks non-compliant deployments** or **flags them** for remediation. Think of it as automated compliance enforcement.

### Policy Effects (know all of these)

| Effect | When It Fires | What It Does |
|---|---|---|
| `Deny` | At deployment time | **Blocks** the resource from being created/updated |
| `Audit` | At deployment time + compliance scan | Creates a compliance finding, does NOT block |
| `AuditIfNotExists` | After a resource exists | Audits if a **related** resource is missing (e.g. VM has no extension) |
| `DeployIfNotExists` | After a resource exists | **Automatically deploys** a related resource if missing |
| `Modify` | At deployment time | **Adds/changes tags or properties** without blocking |
| `Append` | At deployment time | Adds fields to the resource definition (rarely used now) |
| `Disabled` | Never | Policy exists but does nothing — useful for testing |

### Policy vs Initiative

- **Policy definition**: a single rule ("deny storage accounts with HTTP access")
- **Initiative (Policy Set)**: a collection of policies applied together ("HIPAA baseline" = 50 individual policies bundled)

### Remediation

When you assign a `DeployIfNotExists` or `Modify` policy, existing non-compliant resources are NOT fixed automatically. You must create a **remediation task** which scans existing resources and triggers the effect.

### Policy Evaluation Order

```
Explicit Deny → Append → DeployIfNotExists/AuditIfNotExists → Audit → Allow
```

Exemptions can be scoped to resource groups or individual resources.

### Contoso Health Policies

| Policy | Scope | Effect | Business Reason |
|---|---|---|---|
| Require HTTPS on Storage | Landing Zones MG | Deny | HIPAA data in transit |
| Allowed regions: East US, West US 2 | Corp MG | Deny | Data residency |
| Require `CostCenter` tag on RGs | Contoso Health MG | Deny | Chargeback |
| Enable Defender for SQL | Landing Zones MG | DeployIfNotExists | Security baseline |
| TLS 1.2 minimum | Corp MG | Deny | Security baseline |

---

## 3. RBAC & Custom Roles

### The Hierarchy

Permissions flow **downward** and are **additive** (except Deny assignments which override):

```
Management Group → Subscription → Resource Group → Resource
```

### Built-in Roles to Know

| Role | Can Do | Cannot Do |
|---|---|---|
| Owner | Everything, including manage access | — |
| Contributor | Create/manage all resources | Cannot manage RBAC |
| Reader | View everything | Cannot create or change |
| User Access Administrator | Manage RBAC only | Cannot manage resources |
| Network Contributor | Manage networks | Cannot manage other resources |

### Least Privilege Principle

Always grant the **minimum permissions** needed for the task. For Contoso Health's app team:
- They need to deploy and manage App Service
- They should NOT be able to change networking or view secrets
- Solution: custom role scoped to the production resource group

### Custom Role Limits

- Max **5,000 custom roles** per Azure AD tenant
- Defined at subscription or MG scope
- Can span multiple subscriptions if scopes include them

### Service Principals vs Managed Identities

| | Service Principal | Managed Identity |
|---|---|---|
| Credential | Client ID + Secret (or certificate) | None — Azure manages it |
| Rotation | Manual or automated | Automatic |
| Works outside Azure | Yes | No (must run in Azure) |
| Use for | Terraform, external apps | Azure VMs, App Service, AKS |

> **Exam tip:** Always prefer Managed Identities over Service Principals for Azure-hosted workloads. There are no credentials to rotate or accidentally commit to Git.

---

## 4. Privileged Identity Management (PIM)

### What It Does

PIM makes privileged access **just-in-time (JIT)** and time-limited. Instead of permanently being an Owner, you are **eligible** to become an Owner — and you activate that role only when you need it, for a limited window, with justification and MFA required.

### Assignment Types

| Type | Meaning |
|---|---|
| **Eligible** | User can activate the role when needed. Requires approval/MFA. |
| **Active (time-limited)** | Role is active for a specific window, then expires automatically. |
| **Active (permanent)** | Role never expires. Should only be used for emergency break-glass accounts. |

### PIM Workflow

```
User requests activation
    → MFA challenge
    → (optional) approval by a designated approver
    → Role becomes active for configured duration (max 8 hours typical)
    → Azure AD audit log records the activation
    → Role expires automatically
```

### Access Reviews

PIM supports **access reviews** — periodic checks where resource owners or reviewers confirm that users still need their eligible or active assignments. If no response, the access can be auto-revoked.

### Exam Scenarios

- **Break-glass accounts**: Two accounts with permanent Global Administrator, no PIM, stored offline — for emergencies only
- **External auditors**: Eligible Reader on a specific subscription for 30 days, then access expires
- **DBA team**: Eligible SQL Server Contributor — activated for 4-hour maintenance windows only

---

## 5. Log Analytics & Azure Monitor

### The Monitoring Stack

```
Data Sources                    Collection              Analysis & Action
─────────────                   ──────────              ─────────────────
Azure Resources ─────────────►  Log Analytics  ──────► Azure Monitor Alerts
VMs (Azure Monitor Agent) ───►  Workspace      ──────► Azure Dashboards
App Service (App Insights) ──►                 ──────► Azure Workbooks
Azure AD Audit Logs ─────────►                 ──────► Microsoft Sentinel
Activity Log ────────────────►                 ──────► Power BI
```

### Key Services

| Service | Purpose | Data Type |
|---|---|---|
| **Log Analytics Workspace** | Central store for all log and metric data | Tables (Kusto query) |
| **Azure Monitor** | Alerting, metrics, dashboards, autoscale | Metrics + Logs |
| **Application Insights** | APM for web apps — requests, dependencies, exceptions | App telemetry |
| **Microsoft Sentinel** | SIEM/SOAR — security event correlation and response | Security logs |
| **Azure Monitor Agent (AMA)** | Replaces legacy MMA/OMS agents on VMs | VM guest logs |

### Diagnostic Settings

Every Azure resource can send logs and metrics to:
- Log Analytics Workspace (for querying and alerting)
- Storage Account (for long-term archive, cheap)
- Event Hub (for streaming to external SIEM)
- Partner solutions (Datadog, Splunk, etc.)

### Data Retention

- Default: 30 days (free in Log Analytics)
- Extended: up to 2 years (charged per GB per month)
- Archive tier: up to 7 years at very low cost (query-on-demand only)
- For Contoso Health (HIPAA): set to 90 days interactive + 2 years archive

### Kusto Query Language (KQL) — Key Queries

```kusto
-- Failed sign-ins in the last 24 hours
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != 0
| summarize FailureCount = count() by UserPrincipalName
| order by FailureCount desc

-- Policy compliance summary
PolicyStates
| where ComplianceState == "NonCompliant"
| summarize Count = count() by PolicyDefinitionName
| order by Count desc

-- Security alerts by severity
SecurityAlert
| where TimeGenerated > ago(7d)
| summarize Count = count() by AlertSeverity
```

> **Exam tip:** You won't write KQL in the exam, but you need to know which workspace to send which data to, and the difference between metrics (numerical, short retention, real-time) and logs (structured events, longer retention, queryable).

---

## Hands-On — Portal Steps

### Before Terraform: Management Group Setup

Management groups must be set up in the portal or via CLI before Terraform can reference them (unless you have an Enterprise Agreement):

```bash
# Login
az login
az account set --subscription "<your-subscription-id>"

# Create management group hierarchy
az account management-group create --name "ContosoHealth" --display-name "Contoso Health"
az account management-group create --name "Platform" --display-name "Platform" --parent "ContosoHealth"
az account management-group create --name "LandingZones" --display-name "Landing Zones" --parent "ContosoHealth"
az account management-group create --name "Corp" --display-name "Corp" --parent "LandingZones"
az account management-group create --name "Online" --display-name "Online" --parent "LandingZones"

# Move your subscription under Corp
SUBSCRIPTION_ID=$(az account show --query id -o tsv)
az account management-group subscription add --name "Corp" --subscription $SUBSCRIPTION_ID
```

---

## Hands-On — Terraform Deployment

### File: `phase1-governance/terraform/backend.tf`

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "YOUR_STORAGE_ACCOUNT_NAME"
    container_name       = "tfstate"
    key                  = "phase1-governance.tfstate"
  }
}
```

### File: `phase1-governance/terraform/variables.tf`

```hcl
variable "subscription_id" {
  type        = string
  description = "Azure subscription ID"
}

variable "location" {
  type        = string
  default     = "eastus"
  description = "Primary Azure region"
}

variable "environment" {
  type        = string
  default     = "prod"
  description = "Environment tag"
}

variable "cost_center" {
  type        = string
  default     = "IT"
  description = "Cost center tag for billing"
}

variable "log_retention_days" {
  type        = number
  default     = 90
  description = "Log Analytics retention period in days"
}
```

### File: `phase1-governance/terraform/terraform.tfvars` (gitignored)

```hcl
subscription_id    = "your-subscription-id-here"
location           = "eastus"
environment        = "prod"
cost_center        = "IT"
log_retention_days = 90
```

### File: `phase1-governance/terraform/main.tf`

```hcl
terraform {
  required_version = ">= 1.7.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.110"
    }
    azuread = {
      source  = "hashicorp/azuread"
      version = "~> 2.50"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

provider "azuread" {}

# ─────────────────────────────────────────
# RESOURCE GROUPS
# ─────────────────────────────────────────

resource "azurerm_resource_group" "management" {
  name     = "rg-management"
  location = var.location

  tags = {
    Environment = var.environment
    CostCenter  = var.cost_center
    Phase       = "1-governance"
  }
}

# ─────────────────────────────────────────
# LOG ANALYTICS WORKSPACE (central)
# ─────────────────────────────────────────

resource "azurerm_log_analytics_workspace" "central" {
  name                = "law-contoso-central"
  location            = azurerm_resource_group.management.location
  resource_group_name = azurerm_resource_group.management.name
  sku                 = "PerGB2018"
  retention_in_days   = var.log_retention_days

  tags = azurerm_resource_group.management.tags
}

# ─────────────────────────────────────────
# AZURE POLICY — Require CostCenter tag on RGs
# ─────────────────────────────────────────

resource "azurerm_policy_definition" "require_costcenter_tag" {
  name         = "require-costcenter-tag"
  display_name = "Require CostCenter tag on Resource Groups"
  description  = "Denies creation of Resource Groups without a CostCenter tag"
  policy_type  = "Custom"
  mode         = "All"

  policy_rule = jsonencode({
    if = {
      allOf = [
        { field = "type", equals = "Microsoft.Resources/resourceGroups" },
        { field = "tags['CostCenter']", exists = "false" }
      ]
    }
    then = { effect = "deny" }
  })
}

# Assign at subscription scope (management group requires extra permissions)
resource "azurerm_subscription_policy_assignment" "require_costcenter_tag" {
  name                 = "require-costcenter-tag"
  display_name         = "Require CostCenter tag on Resource Groups"
  policy_definition_id = azurerm_policy_definition.require_costcenter_tag.id
  subscription_id      = "/subscriptions/${var.subscription_id}"
}

# ─────────────────────────────────────────
# AZURE POLICY — Allowed regions
# ─────────────────────────────────────────

resource "azurerm_subscription_policy_assignment" "allowed_locations" {
  name                 = "allowed-locations"
  display_name         = "Allowed Locations — East US and West US 2 only"
  policy_definition_id = "/providers/Microsoft.Authorization/policyDefinitions/e56962a6-4747-49cd-b67b-bf8b01975c4c"
  subscription_id      = "/subscriptions/${var.subscription_id}"

  parameters = jsonencode({
    listOfAllowedLocations = {
      value = ["eastus", "westus2", "global"]
    }
  })
}

# ─────────────────────────────────────────
# AZURE POLICY — Deny public blob access on Storage Accounts
# ─────────────────────────────────────────

resource "azurerm_subscription_policy_assignment" "no_public_blob" {
  name                 = "deny-public-blob-access"
  display_name         = "Deny public blob access on Storage Accounts"
  policy_definition_id = "/providers/Microsoft.Authorization/policyDefinitions/4fa4b6c0-31ca-4c0d-b10d-24b96f62a751"
  subscription_id      = "/subscriptions/${var.subscription_id}"

  parameters = jsonencode({
    effect = { value = "Deny" }
  })
}

# ─────────────────────────────────────────
# CUSTOM RBAC ROLE — App Operator
# ─────────────────────────────────────────

resource "azurerm_role_definition" "app_operator" {
  name        = "Contoso Health App Operator"
  scope       = "/subscriptions/${var.subscription_id}"
  description = "Can manage App Service and view monitoring. Cannot change networking or IAM."

  permissions {
    actions = [
      "Microsoft.Web/sites/*",
      "Microsoft.Web/serverfarms/read",
      "Microsoft.Insights/*/read",
      "Microsoft.Resources/subscriptions/resourceGroups/read",
      "Microsoft.Resources/deployments/*"
    ]
    not_actions = [
      "Microsoft.Web/sites/config/list/action",  # blocks publishing profile (contains secrets)
      "Microsoft.Authorization/*/write",          # cannot change RBAC
      "Microsoft.Network/*/write"                 # cannot change networking
    ]
    data_actions     = []
    not_data_actions = []
  }

  assignable_scopes = ["/subscriptions/${var.subscription_id}"]
}

# ─────────────────────────────────────────
# ACTIVITY LOG DIAGNOSTIC SETTINGS
# Send subscription Activity Log to central workspace
# ─────────────────────────────────────────

resource "azurerm_monitor_diagnostic_setting" "activity_log" {
  name               = "activity-log-to-law"
  target_resource_id = "/subscriptions/${var.subscription_id}"
  log_analytics_workspace_id = azurerm_log_analytics_workspace.central.id

  enabled_log {
    category = "Administrative"
  }
  enabled_log {
    category = "Security"
  }
  enabled_log {
    category = "Policy"
  }
  enabled_log {
    category = "Alert"
  }
}

# ─────────────────────────────────────────
# ACTION GROUP — Operations team alerts
# ─────────────────────────────────────────

resource "azurerm_monitor_action_group" "operations" {
  name                = "ag-operations"
  resource_group_name = azurerm_resource_group.management.name
  short_name          = "ops"

  email_receiver {
    name                    = "ops-team"
    email_address           = "ops@contosoh.health"   # replace with your email for testing
    use_common_alert_schema = true
  }
}

# ─────────────────────────────────────────
# ALERT — Policy non-compliance
# ─────────────────────────────────────────

resource "azurerm_monitor_activity_log_alert" "policy_noncompliance" {
  name                = "alert-policy-noncompliance"
  resource_group_name = azurerm_resource_group.management.name
  scopes              = ["/subscriptions/${var.subscription_id}"]
  description         = "Fires whenever a resource is denied by policy"

  criteria {
    category       = "Policy"
    operation_name = "Microsoft.Authorization/policies/deny/action"
  }

  action {
    action_group_id = azurerm_monitor_action_group.operations.id
  }
}
```

### File: `phase1-governance/terraform/outputs.tf`

```hcl
output "log_analytics_workspace_id" {
  description = "Resource ID of central Log Analytics workspace — needed by all other phases"
  value       = azurerm_log_analytics_workspace.central.id
}

output "log_analytics_workspace_name" {
  description = "Name of central Log Analytics workspace"
  value       = azurerm_log_analytics_workspace.central.name
}

output "action_group_id" {
  description = "Resource ID of the operations action group"
  value       = azurerm_monitor_action_group.operations.id
}

output "app_operator_role_id" {
  description = "Resource ID of the custom App Operator role"
  value       = azurerm_role_definition.app_operator.role_definition_resource_id
}
```

### Deploy It

```bash
cd phase1-governance/terraform

# Initialise Terraform (downloads providers, connects to remote state)
terraform init

# Preview what will be created
terraform plan -var-file="terraform.tfvars" -out=tfplan

# Apply
terraform apply tfplan

# Note the outputs — you will need them in Phase 2 and beyond
terraform output
```

---

## Post-Deployment — Portal Tasks

These items must be done manually in the portal (Terraform support is limited for PIM):

### Set Up PIM for Owner Role
1. Go to **Azure AD > Privileged Identity Management**
2. Select **Azure resources** > find your subscription
3. Under **Roles**, select **Owner**
4. Click **Assignments** > **Add assignments**
5. Set assignment type to **Eligible** (not Active)
6. Under **Settings**: enable **Require MFA**, require **Justification**, max duration **4 hours**

### Enable Microsoft Sentinel
1. Go to your Log Analytics workspace
2. Select **Microsoft Sentinel** from the left blade
3. Click **Add Microsoft Sentinel** and select the workspace
4. Under **Data connectors**, enable **Azure Active Directory**, **Azure Activity**, and **Microsoft Defender for Cloud**

### Create Compliance Workbook
1. In **Azure Monitor > Workbooks**, click **+ New**
2. Add a KQL tile with this query:
   ```kusto
   PolicyStates
   | where ComplianceState == "NonCompliant"
   | summarize Count = count() by PolicyDefinitionName
   | order by Count desc
   ```
3. Add a second tile for security score:
   ```kusto
   SecurityResources
   | where type == "microsoft.security/assessments"
   | summarize Count = count() by tostring(properties.status.code)
   ```
4. Save and pin to your Azure Dashboard

---

## Exam Checkpoints

> Work through these questions. If you cannot answer them confidently, revisit the study notes above.

- [ ] At which scope should you assign a policy that must apply to all subscriptions across the company?
- [ ] What is the difference between `AuditIfNotExists` and `DeployIfNotExists`?
- [ ] You need an external auditor to have read-only access for 60 days with no action needed at the end. How do you configure this?
- [ ] What is the maximum number of custom RBAC roles per tenant?
- [ ] Why would you use a Managed Identity instead of a Service Principal for an Azure VM?
- [ ] What is a PIM access review and when would you use one?
- [ ] What is the difference between Log Analytics, Application Insights, and Microsoft Sentinel?
- [ ] A resource group was created without a CostCenter tag. You have a Deny policy assigned. How did this happen? (Answer: Deny only applies at creation/update time — the RG was created before the policy was assigned. Create a remediation task or re-apply the policy.)
- [ ] You want diagnostic logs from an Azure SQL Database to be queryable and also archived cheaply for 3 years. What is the target configuration?

---

## Next Step

Go to **[Phase 2 — Networking](../phase2-networking/README.md)** →

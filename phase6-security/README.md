# Phase 6 — Security & Key Management

**AZ-305 Domain:** Cross-cutting (embedded in all domains; 25–30% of questions touch security)

> Security in AZ-305 is not a standalone domain — it's layered into every other domain. Every network has security controls. Every identity decision has security implications. Every data store needs encryption and access control. This phase consolidates the key security services and concepts.

---

## Table of Contents

1. [Study Notes — Azure Key Vault](#1-azure-key-vault)
2. [Study Notes — Microsoft Defender for Cloud](#2-microsoft-defender-for-cloud)
3. [Study Notes — Microsoft Sentinel](#3-microsoft-sentinel)
4. [Study Notes — Encryption](#4-encryption)
5. [Study Notes — Azure AD Security Features](#5-azure-ad-security-features)
6. [Hands-On — Terraform Deployment](#hands-on--terraform-deployment)
7. [Exam Checkpoints](#exam-checkpoints)

---

## 1. Azure Key Vault

### What It Stores

| Object Type | Examples | Notes |
|---|---|---|
| **Secrets** | Database connection strings, API keys, passwords | Versioned, can be rotated |
| **Keys** | RSA and EC keys for encryption/signing | HSM-backed (Premium SKU) or software-backed |
| **Certificates** | TLS/SSL certificates | Auto-renewal via DigiCert/GlobalSign integration |

### SKUs

| SKU | Key Storage | Compliance |
|---|---|---|
| Standard | Software-protected keys | General use |
| Premium | HSM-protected keys (FIPS 140-2 Level 2) | HIPAA, PCI-DSS, FedRAMP |

**Contoso Health uses Premium** — HSM-protected keys for HIPAA compliance.

### Access Models

| Model | How | Use |
|---|---|---|
| **Access Policies** (legacy) | Vault-level permissions per identity | Simple but coarse-grained. Cannot restrict to individual secrets. |
| **RBAC** (recommended) | Standard Azure RBAC roles at any scope | Per-secret, per-key permissions. Consistent with rest of Azure. |

**Always use RBAC** for new deployments. Access Policies are being deprecated for new features.

### Key Vault Roles (RBAC model)

| Role | Can Do |
|---|---|
| Key Vault Administrator | Full management of vault and all objects |
| Key Vault Secrets Officer | Create/delete/update secrets. Cannot purge. |
| Key Vault Secrets User | Read secret values only (what your app needs) |
| Key Vault Crypto Officer | Create/delete/update keys |
| Key Vault Crypto User | Use keys for encrypt/decrypt/sign/verify |
| Key Vault Certificate Officer | Create/delete/update certificates |
| Key Vault Reader | Read metadata — cannot read secret values |

### Protection Features

**Soft Delete:** deleted objects retained for 7–90 days (configurable). Can be recovered during this window. Cannot be disabled on new vaults.

**Purge Protection:** once enabled, prevents permanent deletion during the soft-delete period — even by administrators. Cannot be disabled. Required for HIPAA.

**Private Endpoint:** removes public internet access to Key Vault. Access only via VNet.

**Firewall rules:** restrict access to specific VNets or IP ranges (used alongside or instead of Private Endpoint for less strict requirements).

### Key Rotation

For HIPAA and security best practices, keys and secrets must be rotated regularly. Key Vault supports:
- **Automatic secret rotation** via Event Grid + Azure Function (trigger on expiry event)
- **Automatic key rotation policy** (built-in, set expiry and rotation period directly on the key)

---

## 2. Microsoft Defender for Cloud

### What It Does

Defender for Cloud (formerly Security Center + Azure Defender) provides:
1. **CSPM (Cloud Security Posture Management):** assesses your environment against best practices and produces a **Secure Score**
2. **Workload protection plans:** real-time threat detection for specific Azure services

### Secure Score

A percentage (0–100%) representing how well your environment follows security recommendations. Higher = more secure. The exam may ask what improves the score.

**Common recommendations that affect score:**
- Enable MFA for all users with Owner rights
- Enable Azure Defender for all supported services
- Disable public access on storage accounts
- Apply system updates to VMs
- Enable encryption at rest
- Configure JIT VM access (prevents always-open RDP/SSH ports)

### Defender Plans (Workload Protection)

| Plan | Protects | Example Alerts |
|---|---|---|
| Defender for Servers (Plan 1/2) | VMs, on-premises servers | Brute force SSH, malware detected, process injection |
| Defender for SQL | SQL Database, SQL MI, SQL on VMs | SQL injection, anomalous access patterns |
| Defender for Storage | Blob, Files, ADLS | Malware upload, anomalous access from Tor exit node |
| Defender for Key Vault | Key Vault | Access from unusual location, high volume of operations |
| Defender for Containers | AKS, ACR | Exposed Docker socket, privilege escalation |
| Defender for App Service | App Service | Phishing site detected, dangling DNS |
| Defender for DNS | All Azure resources | DNS exfiltration, malicious domain communication |

### Just-In-Time (JIT) VM Access

JIT closes RDP (3389) and SSH (22) ports by default. When a user needs access, they request it through Defender for Cloud — the NSG is temporarily updated to allow their IP for the duration they requested (max 3 hours), then reverts automatically.

**Benefit:** eliminates the "we opened port 22 for debugging and forgot to close it" vulnerability.

### Workflow Automation

Defender for Cloud can trigger a **Logic App** automatically when an alert is raised. Use cases:
- Send Teams notification on High severity alerts
- Create a ServiceNow incident ticket
- Trigger an automated response (e.g. disable a compromised identity)

---

## 3. Microsoft Sentinel

### What It Is

A cloud-native SIEM (Security Information and Event Management) and SOAR (Security Orchestration, Automation, and Response) built on Log Analytics.

### Components

| Component | Purpose |
|---|---|
| **Data connectors** | Ingest logs from Azure, M365, AWS, firewalls, 3rd-party SIEMs |
| **Analytics rules** | Detect suspicious patterns in log data. Produces incidents. |
| **Incidents** | Grouped alerts requiring investigation. Assigned to analysts. |
| **Playbooks** | Logic Apps triggered by incidents. Automated response. |
| **Workbooks** | Dashboards visualising security data |
| **Hunting** | Proactive threat hunting using KQL queries |
| **UEBA** | User and Entity Behaviour Analytics — detects anomalous user activity |

### Common Analytics Rules (built-in)

- Failed sign-ins followed by successful sign-in from different country
- Bulk download of sensitive data
- Service principal created and immediately used with privileged role
- Anomalous number of resources deleted in short period
- Azure Firewall — high volume of denied traffic from same source

### Sentinel vs Defender for Cloud

| | Microsoft Sentinel | Defender for Cloud |
|---|---|---|
| Primary role | SIEM/SOAR — investigation and response | CSPM + workload threat detection |
| Data | Any log source (Azure, on-prem, multi-cloud) | Azure workloads only |
| Analyst workflow | Incident queue, investigation graph, hunting | Alert list, recommendations |
| Automation | Playbooks (Logic Apps) | Workflow automation (Logic Apps) |
| Relationship | Sentinel ingests Defender alerts as a data source | Sends alerts to Sentinel |

---

## 4. Encryption

### Encryption at Rest

| Level | Who Manages the Key | Name |
|---|---|---|
| Platform-managed (default) | Microsoft | PME (Platform-managed encryption) |
| Customer-managed | You (in Key Vault) | CMK (Customer-managed key) |
| Infrastructure (double) | Microsoft + You | Infrastructure encryption |

**Contoso Health:** CMK for SQL Database (BYOK — Bring Your Own Key) + infrastructure encryption on Storage. Maintains control of keys for HIPAA.

### Transparent Data Encryption (TDE) with CMK

For Azure SQL with CMK:
1. Create an asymmetric RSA key in Key Vault (Premium, HSM-backed)
2. Grant SQL Server's managed identity access to the key
3. Set the TDE protector to the Key Vault key
4. If the key is deleted/disabled, the database becomes inaccessible — test this carefully

### Encryption in Transit

- All Azure PaaS services support TLS — ensure minimum TLS 1.2 is enforced
- VPN Gateway: IPsec/IKE (always encrypted)
- ExpressRoute: NOT encrypted by default — add MACsec or IPsec overlay
- App Service: `httpsOnly = true` redirects all HTTP to HTTPS

### Azure Disk Encryption (ADE) vs Server-Side Encryption (SSE)

| | SSE (default) | Azure Disk Encryption (ADE) |
|---|---|---|
| Where | Storage layer | OS level (BitLocker/DM-Crypt) |
| What | Encrypts data at rest in Azure storage | Encrypts VM disks using OS-level encryption |
| Key management | PME or CMK in Key Vault | Keys in Key Vault |
| Required by | Nothing — default | Compliance frameworks requiring OS-level encryption |

For most scenarios: SSE with CMK is sufficient. ADE adds OS-level encryption on top.

---

## 5. Azure AD Security Features

### Conditional Access

Conditional access policies enforce access controls based on signals:

**Signals:** user identity, group membership, IP location, device compliance, application being accessed, sign-in risk

**Controls:** require MFA, require compliant device, block access, require password change, limit session duration

**Common policies for Contoso Health:**
- Require MFA for all users accessing from outside corporate network
- Block access from countries with no Contoso Health users
- Require compliant device for access to patient data applications
- Block legacy authentication (SMTP, IMAP, basic auth — cannot enforce MFA)

### Identity Protection

Detects risks in sign-ins and user accounts:

| Risk Type | Examples |
|---|---|
| Sign-in risk | Anonymous IP, atypical travel, malware-linked IP, unfamiliar location |
| User risk | Leaked credentials (found on dark web), anomalous behaviour |

Policies can automatically:
- Require MFA for medium/high sign-in risk
- Require password change for high user risk
- Block sign-in entirely for confirmed compromised identities

### Microsoft Entra (formerly Azure AD) Key Concepts

| Feature | Purpose |
|---|---|
| **PIM** | Just-in-time privileged access (covered in Phase 1) |
| **Access Reviews** | Periodic certification of role assignments |
| **Entitlement Management** | Self-service access packages for groups, apps, SharePoint sites |
| **B2B (Guest Access)** | Invite external users into your tenant with limited access |
| **B2C** | Identity platform for customer-facing applications |
| **Hybrid Identity** | Azure AD Connect — sync on-prem AD to Azure AD |

---

## Hands-On — Terraform Deployment

### File: `phase6-security/terraform/variables.tf`

```hcl
variable "subscription_id"               { type = string }
variable "location"                      { type = string; default = "eastus" }
variable "environment"                   { type = string; default = "prod" }
variable "law_workspace_id"              { type = string; description = "From Phase 1" }
variable "keyvault_private_dns_zone_id"  { type = string; description = "From Phase 2" }
variable "data_subnet_id"               { type = string; description = "From Phase 2" }
variable "portal_managed_identity_id"   { type = string; description = "From Phase 3" }
variable "aks_managed_identity_id"      { type = string; description = "From Phase 3" }
variable "tenant_id" {
  type        = string
  description = "Azure AD Tenant ID"
}
```

### File: `phase6-security/terraform/main.tf`

```hcl
terraform {
  required_version = ">= 1.7.0"
  required_providers {
    azurerm = { source = "hashicorp/azurerm"; version = "~> 3.110" }
    azuread = { source = "hashicorp/azuread"; version = "~> 2.50" }
  }
}

provider "azurerm" {
  features {
    key_vault {
      purge_soft_delete_on_destroy    = false   # Never purge KV in prod scripts
      recover_soft_deleted_key_vaults = true
    }
  }
  subscription_id = var.subscription_id
}

provider "azuread" {}

data "azurerm_client_config" "current" {}

resource "azurerm_resource_group" "security" {
  name     = "rg-security"
  location = var.location
  tags     = { Environment = var.environment; CostCenter = "Security" }
}

# ─────────────────────────────────────────
# KEY VAULT (Premium — HSM-backed keys)
# ─────────────────────────────────────────

resource "azurerm_key_vault" "main" {
  name                       = "kv-contoso-secrets"
  location                   = azurerm_resource_group.security.location
  resource_group_name        = azurerm_resource_group.security.name
  tenant_id                  = var.tenant_id
  sku_name                   = "premium"   # HSM-backed keys
  enable_rbac_authorization  = true        # RBAC model (not access policies)
  purge_protection_enabled   = true        # Cannot be disabled once enabled
  soft_delete_retention_days = 90          # Max retention

  network_acls {
    default_action = "Deny"
    bypass         = "AzureServices"   # Allow Backup, Monitor, Defender to access
    ip_rules       = []
    virtual_network_subnet_ids = []    # Private endpoint used for main access
  }

  tags = azurerm_resource_group.security.tags
}

# Private endpoint for Key Vault
resource "azurerm_private_endpoint" "keyvault" {
  name                = "pe-keyvault"
  location            = azurerm_resource_group.security.location
  resource_group_name = azurerm_resource_group.security.name
  subnet_id           = var.data_subnet_id

  private_service_connection {
    name                           = "conn-keyvault"
    private_connection_resource_id = azurerm_key_vault.main.id
    subresource_names              = ["vault"]
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "kv-dns-zone-group"
    private_dns_zone_ids = [var.keyvault_private_dns_zone_id]
  }
}

# ─────────────────────────────────────────
# KEY VAULT RBAC ASSIGNMENTS
# ─────────────────────────────────────────

# Your own account: Admin (for setup)
resource "azurerm_role_assignment" "kv_admin_self" {
  scope                = azurerm_key_vault.main.id
  role_definition_name = "Key Vault Administrator"
  principal_id         = data.azurerm_client_config.current.object_id
}

# App Service managed identity: read secrets only
resource "azurerm_role_assignment" "kv_portal_secrets" {
  scope                = azurerm_key_vault.main.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = var.portal_managed_identity_id
}

# AKS managed identity: read secrets (for workload identity use)
resource "azurerm_role_assignment" "kv_aks_secrets" {
  scope                = azurerm_key_vault.main.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = var.aks_managed_identity_id
}

# ─────────────────────────────────────────
# KEY VAULT — Sample secrets (use TF_VAR for values)
# ─────────────────────────────────────────

resource "azurerm_key_vault_secret" "sql_connection" {
  name         = "sql-patients-connection-string"
  value        = "Server=sql-contoso-primary.privatelink.database.windows.net;..."   # Replace
  key_vault_id = azurerm_key_vault.main.id

  content_type    = "text/plain"
  expiration_date = timeadd(timestamp(), "8760h")   # Expires in 1 year — set rotation policy

  tags = { ManagedBy = "Terraform"; Rotate = "Annually" }

  depends_on = [azurerm_role_assignment.kv_admin_self]

  lifecycle {
    ignore_changes = [value]   # Don't overwrite if secret value changes outside Terraform
  }
}

# ─────────────────────────────────────────
# KEY VAULT — Key rotation policy
# ─────────────────────────────────────────

resource "azurerm_key_vault_key" "sql_tde" {
  name         = "sql-tde-key"
  key_vault_id = azurerm_key_vault.main.id
  key_type     = "RSA"
  key_size     = 2048
  key_opts     = ["wrapKey", "unwrapKey"]

  rotation_policy {
    automatic {
      time_before_expiry = "P30D"   # Rotate 30 days before expiry
    }
    expire_after         = "P90D"   # Keys expire after 90 days
    notify_before_expiry = "P29D"
  }

  depends_on = [azurerm_role_assignment.kv_admin_self]
}

# ─────────────────────────────────────────
# DEFENDER FOR CLOUD — Enable plans
# ─────────────────────────────────────────

resource "azurerm_security_center_subscription_pricing" "servers" {
  tier          = "Standard"
  resource_type = "VirtualMachines"
  subplan       = "P2"   # Plan 2 includes Defender for Endpoint integration
}

resource "azurerm_security_center_subscription_pricing" "sql" {
  tier          = "Standard"
  resource_type = "SqlServers"
}

resource "azurerm_security_center_subscription_pricing" "storage" {
  tier          = "Standard"
  resource_type = "StorageAccounts"
}

resource "azurerm_security_center_subscription_pricing" "keyvault" {
  tier          = "Standard"
  resource_type = "KeyVaults"
}

resource "azurerm_security_center_subscription_pricing" "containers" {
  tier          = "Standard"
  resource_type = "Containers"
}

resource "azurerm_security_center_subscription_pricing" "appservice" {
  tier          = "Standard"
  resource_type = "AppServices"
}

# ─────────────────────────────────────────
# DEFENDER FOR CLOUD — Contact & notifications
# ─────────────────────────────────────────

resource "azurerm_security_center_contact" "main" {
  email = "security@contosoh.health"
  phone = "+1-555-000-0000"

  alert_notifications = true   # Email on High alerts
  alerts_to_admins    = true   # Email subscription admins
}

# ─────────────────────────────────────────
# DIAGNOSTIC SETTINGS — Key Vault audit logs
# ─────────────────────────────────────────

resource "azurerm_monitor_diagnostic_setting" "keyvault_logs" {
  name                       = "kv-to-law"
  target_resource_id         = azurerm_key_vault.main.id
  log_analytics_workspace_id = var.law_workspace_id

  enabled_log {
    category = "AuditEvent"   # All read/write operations on the vault
  }
  enabled_log {
    category = "AzurePolicyEvaluationDetails"
  }

  metric {
    category = "AllMetrics"
    enabled  = true
  }
}
```

### File: `phase6-security/terraform/outputs.tf`

```hcl
output "key_vault_id"   { value = azurerm_key_vault.main.id }
output "key_vault_uri"  { value = azurerm_key_vault.main.vault_uri }
output "tde_key_id"     { value = azurerm_key_vault_key.sql_tde.id }
```

### Deploy

```bash
cd phase6-security/terraform

# Pass your tenant ID
export TF_VAR_tenant_id=$(az account show --query tenantId -o tsv)

terraform init
terraform plan -var-file="terraform.tfvars" -out=tfplan
terraform apply tfplan
```

---

## Post-Deployment Portal Tasks

### Enable Conditional Access Policies (Azure AD Premium required)

1. Go to **Azure AD > Security > Conditional Access > New Policy**
2. Create: **"Require MFA — External Access"**
   - Users: All users
   - Cloud apps: All cloud apps
   - Conditions: Locations — exclude Named Location "Corporate Network"
   - Grant: Require MFA
   - Enable: On (Report-only first, then On)
3. Create: **"Block Legacy Authentication"**
   - Client apps: Exchange ActiveSync, other clients
   - Grant: Block access
4. Create: **"Require Compliant Device — Patient Data Apps"**
   - Cloud apps: Select specific apps (patient portal app registration)
   - Grant: Require device to be marked as compliant
   - Enable device compliance in Intune

### Review Defender for Cloud Secure Score

1. Go to **Defender for Cloud > Recommendations**
2. Sort by **Potential score increase** — tackle the highest-impact items first
3. Target: Secure Score > 75% before AZ-305 exam
4. Document: which recommendations you remediated and why

### Set Up Key Vault Monitoring Workbook

Run this KQL query in Log Analytics to monitor Key Vault access:
```kusto
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| where Category == "AuditEvent"
| summarize count() by OperationName, ResultType, CallerIPAddress
| order by count_ desc
```

---

## Complete Architecture Security Review

Now that all phases are deployed, do a full security pass:

| Control | Verified? | Notes |
|---|---|---|
| All PaaS services use Private Endpoints | | |
| Public network access disabled on SQL, Storage, KV | | |
| NSGs applied to all subnets | | |
| Azure Firewall logging to Log Analytics | | |
| MFA enforced via Conditional Access | | |
| PIM enabled for privileged roles | | |
| Key Vault audit logs flowing to workspace | | |
| Defender for Cloud plans enabled | | |
| Secure Score > 70% | | |
| Soft delete + purge protection on Key Vault | | |
| TLS 1.2 minimum on all services | | |
| Customer-managed keys on SQL (optional) | | |
| Sentinel enabled and data connectors active | | |

---

## Exam Checkpoints

- [ ] What is the difference between Key Vault access policies and RBAC model?
- [ ] Purge protection is enabled on a Key Vault. An admin accidentally deletes a secret. Can it be recovered? For how long?
- [ ] What is the difference between Defender for Cloud and Microsoft Sentinel?
- [ ] A Conditional Access policy requires MFA for external IPs. A user connects via VPN (appears as internal IP). Do they get MFA?
- [ ] An App Service needs to read secrets from Key Vault. What is the most secure way to grant access?
- [ ] What does JIT VM Access do to the NSG when access is not actively requested?
- [ ] Azure SQL TDE with CMK — what happens if the Key Vault key is disabled?
- [ ] ExpressRoute provides private connectivity to Azure. Does it also provide encryption?
- [ ] What is the difference between ADE and SSE? When would you need both?
- [ ] Defender for Cloud Secure Score is 45%. Name three actions that would increase it significantly.

---

## Congratulations — Project Complete!

You have built and documented the full Contoso Health enterprise Azure architecture across all 6 phases. You have deployed:

- Governance hierarchy with Policy, RBAC, and PIM
- Hub-and-spoke network with Firewall, Private Endpoints, and Private DNS
- Zone-redundant App Service, private AKS cluster, and API Management
- SQL Business Critical with geo-replication and 7-year LTR
- Cosmos DB with multi-region writes
- GZRS blob storage with lifecycle management
- Traffic Manager with health probes
- Key Vault (Premium, RBAC, purge protection) with private endpoint
- Defender for Cloud plans across all workloads
- Central Log Analytics with alerts, workbooks, and Sentinel

**Go back to any phase's exam checkpoints and answer them without looking at the notes. That's your readiness indicator.**

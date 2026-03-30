# Phase 5 — Business Continuity & Disaster Recovery

**AZ-305 Domain:** Design Business Continuity Solutions (15–20%)

> BCDR is about answering one question: *if something goes wrong, how quickly can we recover, and how much data can we afford to lose?* The exam tests whether you can match the right Azure BCDR tool to the right workload and business requirement.

---

## Table of Contents

1. [Study Notes — RTO & RPO](#1-rto--rpo)
2. [Study Notes — Azure Backup](#2-azure-backup)
3. [Study Notes — Azure Site Recovery](#3-azure-site-recovery)
4. [Study Notes — High Availability vs Disaster Recovery](#4-high-availability-vs-disaster-recovery)
5. [Study Notes — Traffic Manager & Front Door](#5-traffic-manager--azure-front-door)
6. [Contoso Health BCDR Plan](#contoso-health-bcdr-plan)
7. [Hands-On — Terraform Deployment](#hands-on--terraform-deployment)
8. [Exam Checkpoints](#exam-checkpoints)

---

## 1. RTO & RPO

### Definitions

**RTO (Recovery Time Objective):** The maximum acceptable downtime. How long before the business is impacted irreversibly? Measured from the moment of failure to the moment service is restored.

**RPO (Recovery Point Objective):** The maximum acceptable data loss. If a failure occurred now, how far back in time can we restore to without unacceptable business impact? Measured in time.

```
                  Failure occurs
                       │
Last backup/sync       │              Service restored
        │              │                    │
────────┼──────────────┼────────────────────┼──────► time
        │←── RPO ─────►│←──── RTO ─────────►│
        │               │
   "How much data       "How long can
   can we lose?"        we be down?"
```

### Cost vs BCDR Capability

Lower RTO/RPO = higher cost. Always match the tier to the business criticality:

| Tier | RTO | RPO | Typical Pattern |
|---|---|---|---|
| Mission critical | < 5 min | 0 min | Active-active, synchronous replication |
| Business critical | < 1 hr | < 15 min | Active-passive, async replication, auto-failover |
| Standard | < 4 hrs | < 1 hr | Warm standby, periodic backup |
| Non-critical | < 24 hrs | < 24 hrs | Cold standby or restore from backup |

---

## 2. Azure Backup

### What Azure Backup Protects

| Workload | Agent/Extension | Vault Requirement |
|---|---|---|
| Azure VMs | Snapshot extension (agentless) | Recovery Services Vault |
| Azure SQL in VMs | SQL Server extension | Recovery Services Vault |
| Azure SQL Database (PaaS) | Built-in (no agent) | Native backup only |
| Azure Files | Snapshot-based | Recovery Services Vault |
| Azure Blobs | Operational backup | Backup Vault |
| Azure Disks | Snapshot-based | Backup Vault |
| On-premises (MARS agent) | MARS agent installed on server | Recovery Services Vault |

### Recovery Services Vault vs Backup Vault

| | Recovery Services Vault | Backup Vault |
|---|---|---|
| Age | Older (still actively used) | Newer |
| Workloads | VMs, SQL in VMs, Files, SAP HANA, on-premises | Blobs, Disks, PostgreSQL |
| Cross-region restore | Yes | Yes (for supported workloads) |
| Immutability | Yes | Yes |

### Backup Policies

A policy defines **what** is backed up, **how often**, and **how long it's kept**.

**GFS (Grandfather-Father-Son) retention:**
- **Daily** backups kept for N days (son)
- **Weekly** backups kept for N weeks (father)
- **Monthly** backups kept for N months (grandfather)
- **Yearly** backups kept for N years (great-grandfather)

For Contoso Health (HIPAA compliance):
```
Daily:   35 days
Weekly:  12 weeks
Monthly: 12 months
Yearly:  7 years
```

### Soft Delete

Deleted backup data is retained for **14 additional days** (free of charge). Protects against accidental deletion and ransomware (attacker can't immediately destroy your backups).

**Immutable vault:** once enabled, backup data cannot be deleted or modified during the retention period — even by subscription administrators. Cannot be disabled once enabled. Recommended for regulated industries.

### Backup Frequency & Types

| Type | Description | When Used |
|---|---|---|
| Crash consistent | Snapshot of disk — like pulling the power | Fast, no application coordination. Data consistent at OS level. |
| Application consistent | Snapshot using VSS (Windows) or fsfreeze (Linux) | Applications in a clean state. Recommended for DBs. |
| File system consistent | FSFreeze then snapshot | Between crash and app consistent — Linux without VSS. |

---

## 3. Azure Site Recovery (ASR)

### What ASR Does

ASR **continuously replicates** VMs (or physical servers) from a source location to a target location. In a disaster, you can **fail over** to the replica within minutes. ASR is NOT a backup solution — it's a replication/failover solution.

| | Azure Backup | Azure Site Recovery |
|---|---|---|
| Purpose | Protect against data loss (backup/restore) | Protect against site outage (replication/failover) |
| Recovery | Restore from a point in time | Fail over to a running replica |
| Granularity | Individual files, databases, VMs | Entire VMs |
| RPO | Hours (backup frequency) | Seconds to minutes (continuous replication) |
| RTO | Minutes to hours (restore time) | Minutes (failover) |
| Data persisted | Until retention expires | Only the most recent recovery points |

### ASR Replication Types

- **Azure VM to Azure VM** (cross-region): replicate East US VMs to West US 2
- **On-premises VMware to Azure**: replicate VMware VMs to Azure (using ASR appliance on-prem)
- **On-premises Hyper-V to Azure**: replicate Hyper-V VMs to Azure (using MARS + Azure Site Recovery provider)
- **On-premises to on-premises**: replicate between two on-prem datacenters via Azure as a transit

### Recovery Plans

A Recovery Plan is a sequenced, automated failover runbook:
1. Group 1: DNS servers, domain controllers
2. Group 2: Database VMs (with wait: 5 min)
3. Group 3: Application servers
4. Group 4: Web servers

Each group can include **Azure Automation runbooks** (e.g. update DNS records, update connection strings).

### Testing Failover

Run a **test failover** using an isolated test VNet — this simulates failover without affecting production or replication. Run at least quarterly. After testing, use "Cleanup test failover" to remove test resources.

---

## 4. High Availability vs Disaster Recovery

The exam often uses these terms loosely. Be precise:

| | High Availability | Disaster Recovery |
|---|---|---|
| Protects against | Individual component failures (hardware, OS, AZ) | Site-level failures (region outage, catastrophic event) |
| Scope | Same region | Cross-region |
| Failover | Automatic, transparent | Usually manual (or automated with significant testing) |
| Examples | Availability Zones, SQL Business Critical replicas, App Service zone redundancy | Geo-replication, ASR, GRS storage |

### Availability Zones vs Availability Sets

| | Availability Zones | Availability Sets |
|---|---|---|
| Protects against | Datacenter (AZ) failure | Rack/hardware failure within a datacenter |
| Number | 3 AZs per region | Up to 20 update domains, 3 fault domains |
| Latency | Slightly higher (< 2ms between AZs) | Near-zero (same datacenter) |
| VM SLA with 2+ | 99.99% | 99.95% |
| Modern choice | Yes — prefer AZs when available | Legacy, for regions without AZs |

---

## 5. Traffic Manager & Azure Front Door

### Traffic Manager

DNS-based global load balancer. Routes traffic to the healthiest endpoint based on routing method.

| Routing Method | How It Works | Use Case |
|---|---|---|
| **Priority** | Send all traffic to primary; failover to secondary if primary unhealthy | Active-passive DR |
| **Weighted** | Distribute traffic by percentage | Canary deployments, gradual migration |
| **Performance** | Route to the endpoint with lowest latency for that client | Global apps — route users to closest healthy region |
| **Geographic** | Route based on client's geographic location | Data residency, regional compliance |
| **MultiValue** | Return multiple endpoints in DNS response | IPv4/IPv6 endpoint pairs |
| **Subnet** | Route based on client's IP subnet | A/B testing for specific user groups |

**Contoso Health**: Performance routing — patients in East US routed to East US App Service, patients in West US routed to West US 2 replica.

**Important limitation:** Traffic Manager is **DNS-based** — it doesn't proxy traffic. Failover depends on DNS TTL (typically 30–60 seconds). It is NOT real-time.

### Azure Front Door (AFD)

Global anycast load balancer that proxies HTTP/S traffic. Unlike Traffic Manager, AFD terminates connections at Microsoft edge PoPs.

| | Traffic Manager | Azure Front Door |
|---|---|---|
| Protocol | Any (DNS-based) | HTTP/S only |
| Proxy | No (DNS redirect) | Yes (traffic terminates at PoP) |
| WAF | No | Yes (WAF integrated) |
| CDN | No | Yes |
| SSL offload | No | Yes |
| Failover speed | DNS TTL (30-60 sec) | Near-instant (anycast) |
| Use for | Non-HTTP apps, multi-protocol | Web apps, APIs, global HTTP load balancing |

**For Contoso Health's patient portal (HTTPS web app):** Azure Front Door is the better choice in production (WAF + CDN + fast failover). Traffic Manager is used here for simplicity in the exam context.

---

## Contoso Health BCDR Plan

| Workload | RTO | RPO | Azure Solution | Automated? |
|---|---|---|---|---|
| Patient Portal (App Service) | 15 min | 0 | Traffic Manager (Performance) + geo-replicated App Service | Auto |
| Patient Records (SQL BC) | 30 min | 5 min | Active Geo-Replication + Manual Failover Group | Manual trigger |
| Appointments (Cosmos DB) | 5 min | 0 | Multi-region writes — automatic | Auto |
| Medical Images (Blob GZRS) | 4 hrs | 1 hr | RA-GZRS + Azure Backup | Manual restore |
| AKS Microservices | 30 min | 15 min | ASR for stateful components + Helm re-deploy for stateless | Mixed |
| Key Vault | Near-zero | Near-zero | Geo-redundant by default, soft delete + purge protection | Auto |

### Failover Runbook (simplified)

```
1. Incident declared by operations team
2. Traffic Manager detects endpoint failure → reroutes automatically (if probe configured)
3. DBA team manually fails over SQL Failover Group to West US 2 (or auto-failover policy triggers)
4. App Service in West US 2 is warmed up (staging slot already running)
5. AKS: redeploy stateless services via Helm from ACR (replicated to West US 2)
6. Communicate status to patients via status page
7. RCA within 48 hours
```

---

## Hands-On — Terraform Deployment

### File: `phase5-bcdr/terraform/variables.tf`

```hcl
variable "subscription_id"        { type = string }
variable "location"               { type = string; default = "eastus" }
variable "dr_location"            { type = string; default = "westus2" }
variable "environment"            { type = string; default = "prod" }
variable "law_workspace_id"       { type = string }
variable "portal_app_service_id"  { type = string; description = "App Service ID from Phase 3" }
variable "portal_hostname"        { type = string; description = "App Service default hostname from Phase 3" }
variable "ops_email"              { type = string; default = "ops@contosoh.health" }
```

### File: `phase5-bcdr/terraform/main.tf`

```hcl
terraform {
  required_version = ">= 1.7.0"
  required_providers {
    azurerm = { source = "hashicorp/azurerm"; version = "~> 3.110" }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

resource "azurerm_resource_group" "bcdr" {
  name     = "rg-bcdr"
  location = var.location
  tags     = { Environment = var.environment; CostCenter = "IT" }
}

# ─────────────────────────────────────────
# RECOVERY SERVICES VAULT
# ─────────────────────────────────────────

resource "azurerm_recovery_services_vault" "main" {
  name                = "rsv-contoso-backup"
  location            = azurerm_resource_group.bcdr.location
  resource_group_name = azurerm_resource_group.bcdr.name
  sku                 = "Standard"
  storage_mode_type   = "GeoRedundant"   # Backup data replicated to paired region

  soft_delete_enabled = true   # 14-day retention on deleted backups
  immutability        = "Locked"   # Backups cannot be deleted during retention period

  tags = azurerm_resource_group.bcdr.tags
}

# ─────────────────────────────────────────
# BACKUP POLICY — VMs (GFS retention)
# ─────────────────────────────────────────

resource "azurerm_backup_policy_vm" "daily" {
  name                = "policy-vm-gfs"
  resource_group_name = azurerm_resource_group.bcdr.name
  recovery_vault_name = azurerm_recovery_services_vault.main.name

  backup {
    frequency = "Daily"
    time      = "02:00"
  }

  retention_daily {
    count = 35   # 35 days PITR
  }

  retention_weekly {
    count    = 12
    weekdays = ["Sunday"]
  }

  retention_monthly {
    count    = 12
    weekdays = ["Sunday"]
    weeks    = ["First"]
  }

  retention_yearly {
    count    = 7   # 7-year retention for HIPAA
    weekdays = ["Sunday"]
    weeks    = ["First"]
    months   = ["January"]
  }
}

# ─────────────────────────────────────────
# TRAFFIC MANAGER — Global load balancing for Patient Portal
# ─────────────────────────────────────────

resource "azurerm_traffic_manager_profile" "portal" {
  name                = "tm-contoso-portal"
  resource_group_name = azurerm_resource_group.bcdr.name

  traffic_routing_method = "Performance"

  dns_config {
    relative_name = "contoso-portal"
    ttl           = 30   # 30 seconds — faster failover detection
  }

  monitor_config {
    protocol                     = "HTTPS"
    port                         = 443
    path                         = "/health"
    interval_in_seconds          = 30
    timeout_in_seconds           = 10
    tolerated_number_of_failures = 3   # Fail over after 3 consecutive failures
  }

  tags = azurerm_resource_group.bcdr.tags
}

# Primary endpoint — East US App Service
resource "azurerm_traffic_manager_azure_endpoint" "primary" {
  name               = "endpoint-eastus"
  profile_id         = azurerm_traffic_manager_profile.portal.id
  target_resource_id = var.portal_app_service_id
  priority           = 1
  weight             = 100
  enabled            = true
}

# ─────────────────────────────────────────
# MONITOR ALERT — Traffic Manager endpoint unhealthy
# ─────────────────────────────────────────

resource "azurerm_monitor_metric_alert" "tm_degraded" {
  name                = "alert-tm-endpoint-degraded"
  resource_group_name = azurerm_resource_group.bcdr.name
  scopes              = [azurerm_traffic_manager_profile.portal.id]
  description         = "Traffic Manager endpoint is degraded or offline"
  severity            = 1   # Error

  criteria {
    metric_namespace = "Microsoft.Network/trafficManagerProfiles"
    metric_name      = "EndpointStatus"
    aggregation      = "Minimum"
    operator         = "LessThan"
    threshold        = 1
  }

  action {
    action_group_id = azurerm_monitor_action_group.bcdr.id
  }
}

resource "azurerm_monitor_action_group" "bcdr" {
  name                = "ag-bcdr-alerts"
  resource_group_name = azurerm_resource_group.bcdr.name
  short_name          = "bcdr"

  email_receiver {
    name                    = "ops-team"
    email_address           = var.ops_email
    use_common_alert_schema = true
  }
}

# ─────────────────────────────────────────
# SQL AUTO-FAILOVER GROUP (requires secondary server — see Phase 4 DR notes)
# ─────────────────────────────────────────

# Note: The secondary SQL server must exist in West US 2.
# Create it with a separate provider alias targeting the DR region.
# Then create the failover group referencing both servers.

# Example (uncomment after creating secondary server in rg-data-dr):
#
# resource "azurerm_mssql_failover_group" "patients" {
#   name      = "fog-patients"
#   server_id = data.azurerm_mssql_server.primary.id
#
#   partner_server {
#     id = data.azurerm_mssql_server.secondary.id
#   }
#
#   databases = [data.azurerm_mssql_database.patients.id]
#
#   read_write_endpoint_failover_policy {
#     mode          = "Automatic"
#     grace_minutes = 60   # Wait 60 min before auto-failover (avoid spurious failovers)
#   }
#
#   readonly_endpoint_failover_policy_enabled = true
# }
```

### File: `phase5-bcdr/terraform/outputs.tf`

```hcl
output "vault_id"           { value = azurerm_recovery_services_vault.main.id }
output "backup_policy_id"   { value = azurerm_backup_policy_vm.daily.id }
output "traffic_manager_fqdn" {
  value       = "${azurerm_traffic_manager_profile.portal.dns_config[0].relative_name}.trafficmanager.net"
  description = "FQDN to use for the patient portal (via Traffic Manager)"
}
```

---

## Portal Tasks (Not Terraform)

### Set Up ASR for AKS Nodes / VMs

1. In the Recovery Services Vault, go to **Site Recovery** > **Enable replication**
2. Source: Azure, East US | Target: West US 2 | Select your VMs
3. Replication policy: RPO threshold 1 hour, app-consistent snapshot every 4 hours
4. Target VNet: create a DR VNet in West US 2 (mirror of your app spoke)
5. Enable replication — initial sync takes hours depending on VM size

### Run a Test Failover (do this at least once)

1. In the vault, go to **Replicated Items**, select a VM
2. Click **Test Failover** > Select latest recovery point > Select isolated test VNet
3. Verify the VM boots and the application works in West US 2
4. Go back and click **Cleanup test failover**
5. Document: what worked, what needed manual intervention, estimated actual RTO

---

## Exam Checkpoints

- [ ] What is the difference between RTO and RPO?
- [ ] You need automatic failover of an Azure SQL Database across regions with RPO < 5 minutes. Which feature do you use?
- [ ] Azure Backup vs Azure Site Recovery — when do you use each?
- [ ] What is soft delete in Azure Backup and what does it protect against?
- [ ] Traffic Manager routing method for routing each user to the closest healthy region?
- [ ] An immutable vault has been locked. Can you disable the immutability setting?
- [ ] Cosmos DB multi-region write mode has RPO of 0. Why might you NOT enable it by default?
- [ ] What is a Traffic Manager health probe and what happens when an endpoint fails 3 consecutive probes?
- [ ] Application consistent backup vs crash consistent backup — what's the difference?
- [ ] You need to test your DR plan without impacting production. What ASR feature do you use?
- [ ] Azure Front Door vs Traffic Manager — which should you use for a global HTTPS web application and why?

---

## Next Step

Go to **[Phase 6 — Security](../phase6-security/README.md)** →

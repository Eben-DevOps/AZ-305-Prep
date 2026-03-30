# Phase 4 — Data Storage Solutions

**AZ-305 Domain:** Design Data Storage Solutions (20–25%)

> Choosing the right storage service is one of the most-tested areas in AZ-305. The exam will give you a scenario and ask you to choose between SQL, Cosmos DB, Table Storage, Blob, Files, and more. Each has a specific purpose — learn the decision criteria, not just the services.

---

## Table of Contents

1. [Study Notes — Choosing the Right Storage](#1-choosing-the-right-storage)
2. [Study Notes — Azure SQL Database](#2-azure-sql-database)
3. [Study Notes — Cosmos DB](#3-cosmos-db)
4. [Study Notes — Azure Storage Accounts](#4-azure-storage-accounts)
5. [Study Notes — Synapse Analytics](#5-azure-synapse-analytics)
6. [Hands-On — Terraform Deployment](#hands-on--terraform-deployment)
7. [Exam Checkpoints](#exam-checkpoints)

---

## 1. Choosing the Right Storage

### The Decision Tree

```
Is the data relational (tables, relationships, ACID transactions)?
├── Yes → Azure SQL Database / SQL Managed Instance
│         (SQL MI if you need SQL Agent, full SQL Server compatibility)
└── No → Is it document/JSON data?
         ├── Yes + Need global distribution + low latency → Cosmos DB
         ├── Yes + Single region OK → Azure SQL (JSON support) or Cosmos DB
         └── No → Is it files/blobs/media?
                  ├── Unstructured files → Azure Blob Storage
                  ├── Shared files (SMB/NFS) → Azure Files
                  ├── Key-value pairs → Azure Table Storage or Cosmos DB Table API
                  └── Analytics/data warehouse → Azure Synapse Analytics
```

### Quick Reference

| Service | Best For | Not For |
|---|---|---|
| Azure SQL Database | OLTP relational data, ACID transactions | Big data analytics, unstructured data |
| SQL Managed Instance | Lift-and-shift with SQL Server features (Agent, CLR) | New projects (use SQL Database) |
| Cosmos DB | Global distribution, low latency, flexible schema | Complex relational queries, cheap high-volume analytics |
| Blob Storage | Large unstructured files (media, backups, logs) | Structured queries, file shares |
| Azure Files | Shared file system over SMB/NFS | Large binary files, analytics |
| Table Storage | Simple key-value with cheap storage | Complex queries, global distribution (use Cosmos Table API instead) |
| Azure Data Lake Gen2 | Big data analytics input | OLTP, small files |
| Synapse Analytics | Data warehousing, analytical queries | OLTP, real-time transactional data |

---

## 2. Azure SQL Database

### Deployment Models

| Model | Description | Key Difference |
|---|---|---|
| **Single Database** | One database, own compute and storage | Most flexible, pay per database |
| **Elastic Pool** | Multiple databases share a pool of resources (eDTUs or vCores) | Cost efficient when databases have variable and unpredictable peaks |
| **SQL Managed Instance** | Full SQL Server engine instance in Azure | Full compatibility — SQL Agent, cross-db queries, CLR, linked servers |

### Service Tiers

| Tier | Intended For | SLA | Max IOPS |
|---|---|---|---|
| General Purpose | OLTP workloads, balanced performance | 99.99% | 7,000 |
| Business Critical | High-performance OLTP, in-memory OLTP, readable replica included | 99.99% | 204,800 |
| Hyperscale | Very large databases (up to 100 TB), rapid scale-out | 99.99% | 200,000+ |

**Contoso Health uses Business Critical** because:
- Patient record writes are frequent and performance-sensitive
- A free, readable secondary replica is included (offload reporting)
- In-memory OLTP for high-throughput write scenarios

### High Availability Built-In

| Tier | How HA Works |
|---|---|
| General Purpose | Locally redundant storage + replication; compute and storage are separated. Recovery takes 20–30 seconds. |
| Business Critical | AlwaysOn availability group with 3–4 replicas. Failover in < 30 seconds. One replica readable. |

### Geo-Replication vs Failover Groups

| | Active Geo-Replication | Auto-Failover Groups |
|---|---|---|
| Scope | Single database | Multiple databases in a server, or all databases in SQL MI |
| Failover | Manual only | Automatic (with policy) or manual |
| Readable secondary | Yes | Yes |
| Secondary naming | Separate connection string | Single read-write and read-only listener endpoint (DNS-based) |
| Exam preference | When asked about cross-region DR for a single DB | When asked about automatic failover or multiple DBs |

### Backup & Retention

| Backup Type | Frequency | Kept For |
|---|---|---|
| Full | Weekly | PITR retention period |
| Differential | Every 12–24 hours | PITR retention period |
| Transaction log | Every 5–10 minutes | PITR retention period |

- **PITR (Point-in-time restore)**: 1–35 days (configurable). Can restore to any point.
- **Long-Term Retention (LTR)**: Weekly, monthly, yearly backups kept up to **10 years**. Required for Contoso Health (HIPAA 7-year requirement).
- Backup storage is geo-redundant by default (GRS).

---

## 3. Cosmos DB

### API Options

| API | Use When |
|---|---|
| **NoSQL (Core SQL)** | New projects, JSON documents, SQL-like query language |
| **MongoDB** | Migrating from MongoDB, team knows Mongo query syntax |
| **Cassandra** | Migrating from Cassandra / wide-column store |
| **Gremlin** | Graph data (relationships, social networks, fraud detection) |
| **Table** | Migrating from Azure Table Storage but need global distribution |

**Contoso Health uses NoSQL API** for appointment scheduling — JSON documents, flexible schema.

### Consistency Levels (Critical for AZ-305)

From strongest to weakest — stronger = slower, weaker = faster and cheaper:

| Level | What It Guarantees | Latency | Use Case |
|---|---|---|---|
| **Strong** | Always reads the most recent committed write. No divergence across regions. | Highest | Financial transactions, inventory |
| **Bounded Staleness** | Reads lag behind writes by at most K operations or T seconds. | High | Leaderboards, aggregate monitoring |
| **Session** | Within a session, reads are consistent (read your own writes). Different sessions may diverge. | Medium | User-specific data (shopping carts, profiles) |
| **Consistent Prefix** | Reads never see out-of-order writes, but may lag. | Low | Social media feeds, activity logs |
| **Eventual** | No ordering guarantees. Reads may see stale data. | Lowest | Non-critical aggregates, DNS-style lookups |

**Contoso Health uses Session** — a patient always sees their own appointments consistently, and global distribution gives low latency.

### Partition Key Selection

Critical for performance and scale. A good partition key:
- Has **high cardinality** (many distinct values) — distributes data across many partitions
- Aligns with your **most common query patterns** — queries stay within one partition = cheaper and faster
- Avoids **hot partitions** — one value shouldn't receive 90% of the writes

For appointments: `/patientId` — patients query their own appointments, each patient is a distinct partition, no patient has millions of appointments (no hot partition risk).

### Throughput Models

| Model | How You Pay | When |
|---|---|---|
| **Provisioned (manual)** | Set RU/s upfront, pay whether used or not | Predictable workloads |
| **Provisioned (autoscale)** | Set max RU/s, Azure scales from 10% to 100% automatically | Variable workloads |
| **Serverless** | Pay per request (RU consumed) | Dev/test, very low traffic |

**RU/s sizing rule of thumb:** 1 RU ≈ 1 point read of a 1 KB document. 1 document write costs ~5 RU. 1 cross-partition query costs ~10+ RU.

### Multi-Region Writes

- Default: one write region, all others are read replicas
- Multi-region writes: any region can accept writes — data merges automatically
- Trade-off: must handle conflict resolution (last-write-wins by default, or custom)
- Required for Contoso Health's near-zero RPO SLA on appointments

---

## 4. Azure Storage Accounts

### Storage Account Types

| Type | Supports | Best For |
|---|---|---|
| General Purpose v2 (GPv2) | Blob, Files, Queues, Tables | All new deployments — most flexible |
| Premium Block Blobs | Block blobs only | High-throughput blob workloads |
| Premium File Shares | Files only | Low-latency file share (SMB/NFS) |
| Premium Page Blobs | Page blobs only | VM disks (though managed disks are preferred) |

Always use **GPv2** unless you specifically need Premium performance.

### Redundancy Options

| Option | Copies | Protects Against | Cost |
|---|---|---|---|
| LRS (Locally Redundant) | 3 in one datacenter | Hardware failure | Lowest |
| ZRS (Zone Redundant) | 3 across AZs in one region | Datacenter / AZ failure | Medium |
| GRS (Geo-Redundant) | LRS + 3 in secondary region (async) | Region failure | Higher |
| GZRS (Geo-Zone Redundant) | ZRS + 3 in secondary region (async) | AZ failure + region failure | Highest |

- GRS and GZRS have a **RA variant** (Read-Access GRS / GZRS) — can read from secondary even when primary is healthy
- **Contoso Health medical images**: GZRS — protects against both zone and region failures

### Blob Access Tiers

| Tier | Storage Cost | Access Cost | Retrieval Time |
|---|---|---|---|
| Hot | Highest | Lowest | Immediate |
| Cool | Medium | Medium | Immediate |
| Cold | Lower | Higher | Immediate |
| Archive | Lowest | Highest | Hours (rehydration required) |

**Lifecycle management** automates tier transitions based on rules:
- Move to Cool after 30 days without modification
- Move to Archive after 90 days
- Delete after 7 years (HIPAA compliance)

### Shared Access Signatures (SAS)

A SAS is a URI that grants limited, time-bound access to storage resources without sharing the account key.

| SAS Type | Scope |
|---|---|
| Account SAS | All services in a storage account |
| Service SAS | One service (blob, file, queue, or table) |
| User Delegation SAS | Blob/ADLS Gen2 only — backed by Azure AD (preferred) |

Always prefer **User Delegation SAS** — backed by Azure AD credentials, can be revoked via the user identity. Account SAS cannot be revoked without rotating the key.

---

## 5. Azure Synapse Analytics

### Components

```
Synapse Workspace
├── Dedicated SQL Pool    ← Data warehouse. MPP engine. Pay per DWU.
├── Serverless SQL Pool   ← Query data lake files with SQL. Pay per TB scanned.
├── Spark Pools           ← Apache Spark for big data transformation. Pay per vCore-hour.
└── Data Integration      ← Synapse Pipelines (same as Azure Data Factory)
```

### When to Use Each

| Scenario | Synapse Component |
|---|---|
| Regular analytical queries on a data warehouse (months of patient data) | Dedicated SQL Pool |
| Ad-hoc exploration of raw data in Data Lake | Serverless SQL Pool |
| ETL/ELT data transformation pipelines | Synapse Pipelines |
| ML feature engineering, complex transformations | Spark Pool |

### Data Lake Architecture (3-zone pattern)

```
Raw zone (Bronze)  → Curated zone (Silver) → Enriched zone (Gold)
  ↕                       ↕                       ↕
As-is from source    Cleaned, standardised    Analytics-ready
ADLS Gen2             ADLS Gen2               ADLS Gen2 / Synapse
Parquet files         Parquet/Delta            Star schema / Delta Lake
```

**Contoso Health Synapse use:** Population health analytics — which patient cohorts have the highest readmission rates, by region, by condition.

---

## Hands-On — Terraform Deployment

### File: `phase4-data/terraform/variables.tf`

```hcl
variable "subscription_id"          { type = string }
variable "location"                 { type = string; default = "eastus" }
variable "dr_location"              { type = string; default = "westus2" }
variable "environment"              { type = string; default = "prod" }
variable "data_subnet_id"           { type = string; description = "From Phase 2 output" }
variable "connectivity_rg"          { type = string; default = "rg-connectivity" }
variable "sql_private_dns_zone_id"  { type = string; description = "From Phase 2 output" }
variable "blob_private_dns_zone_id" { type = string; description = "From Phase 2 output" }
variable "sql_admin_password" {
  type      = string
  sensitive = true
  description = "SQL admin password — pass via environment variable TF_VAR_sql_admin_password"
}
variable "synapse_admin_password" {
  type      = string
  sensitive = true
}
```

### File: `phase4-data/terraform/main.tf`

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

resource "azurerm_resource_group" "data" {
  name     = "rg-data"
  location = var.location
  tags     = { Environment = var.environment; CostCenter = "Data" }
}

# ─────────────────────────────────────────
# AZURE SQL — Logical Server
# ─────────────────────────────────────────

resource "azurerm_mssql_server" "primary" {
  name                         = "sql-contoso-primary"
  resource_group_name          = azurerm_resource_group.data.name
  location                     = azurerm_resource_group.data.location
  version                      = "12.0"
  administrator_login          = "sqladmin"
  administrator_login_password = var.sql_admin_password
  minimum_tls_version          = "1.2"

  public_network_access_enabled = false   # Private endpoint only

  azuread_administrator {
    login_username = "AzureAD Admin"
    object_id      = data.azurerm_client_config.current.object_id   # Set to your Azure AD group
  }

  tags = azurerm_resource_group.data.tags
}

data "azurerm_client_config" "current" {}

# ─────────────────────────────────────────
# AZURE SQL — Business Critical Database
# ─────────────────────────────────────────

resource "azurerm_mssql_database" "patients" {
  name                        = "db-patients"
  server_id                   = azurerm_mssql_server.primary.id
  collation                   = "SQL_Latin1_General_CP1_CI_AS"
  max_size_gb                 = 256
  sku_name                    = "BC_Gen5_8"   # Business Critical, Gen5, 8 vCores
  zone_redundant              = true
  geo_backup_enabled          = true
  storage_account_type        = "Geo"         # Geo-redundant backup storage

  short_term_retention_policy {
    retention_days           = 35   # Max for PITR
    backup_interval_in_hours = 12
  }

  long_term_retention_policy {
    weekly_retention  = "P4W"
    monthly_retention = "P12M"
    yearly_retention  = "P7Y"   # 7 years for HIPAA
    week_of_year      = 1
  }

  tags = azurerm_resource_group.data.tags
}

# ─────────────────────────────────────────
# SQL PRIVATE ENDPOINT
# ─────────────────────────────────────────

resource "azurerm_private_endpoint" "sql" {
  name                = "pe-sql-patients"
  location            = azurerm_resource_group.data.location
  resource_group_name = azurerm_resource_group.data.name
  subnet_id           = var.data_subnet_id

  private_service_connection {
    name                           = "conn-sql-patients"
    private_connection_resource_id = azurerm_mssql_server.primary.id
    subresource_names              = ["sqlServer"]
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "sql-dns-zone-group"
    private_dns_zone_ids = [var.sql_private_dns_zone_id]
  }

  tags = azurerm_resource_group.data.tags
}

# ─────────────────────────────────────────
# COSMOS DB — Appointments
# ─────────────────────────────────────────

resource "azurerm_cosmosdb_account" "appointments" {
  name                = "cosmos-contoso-appointments"
  location            = azurerm_resource_group.data.location
  resource_group_name = azurerm_resource_group.data.name
  offer_type          = "Standard"
  kind                = "GlobalDocumentDB"

  consistency_policy {
    consistency_level       = "Session"
    max_interval_in_seconds = 5
    max_staleness_prefix    = 100
  }

  geo_location {
    location          = var.location
    failover_priority = 0   # Primary
  }

  geo_location {
    location          = var.dr_location
    failover_priority = 1   # Secondary
  }

  is_virtual_network_filter_enabled = true

  virtual_network_rule {
    id = var.data_subnet_id
  }

  ip_range_filter = ""   # No public IP access beyond VNet rules

  enable_automatic_failover       = true
  enable_multiple_write_locations = true   # Both regions can write

  capabilities {
    name = "EnableServerless"
  }

  tags = azurerm_resource_group.data.tags
}

resource "azurerm_cosmosdb_sql_database" "scheduling" {
  name                = "SchedulingDB"
  resource_group_name = azurerm_resource_group.data.name
  account_name        = azurerm_cosmosdb_account.appointments.name
}

resource "azurerm_cosmosdb_sql_container" "appointments" {
  name                  = "Appointments"
  resource_group_name   = azurerm_resource_group.data.name
  account_name          = azurerm_cosmosdb_account.appointments.name
  database_name         = azurerm_cosmosdb_sql_database.scheduling.name
  partition_key_path    = "/patientId"
  partition_key_version = 2

  indexing_policy {
    indexing_mode = "consistent"
    included_path { path = "/*" }
    excluded_path { path = "/\"_etag\"/?" }
  }

  # TTL: automatically delete appointments 3 years after last update
  default_ttl = 94608000   # 3 years in seconds (-1 to disable)
}

# ─────────────────────────────────────────
# STORAGE ACCOUNT — Medical Images (HIPAA)
# ─────────────────────────────────────────

resource "azurerm_storage_account" "medical" {
  name                            = "stcontosomedical"
  resource_group_name             = azurerm_resource_group.data.name
  location                        = azurerm_resource_group.data.location
  account_tier                    = "Standard"
  account_replication_type        = "GZRS"          # Zone + geo redundant
  account_kind                    = "StorageV2"
  access_tier                     = "Hot"
  enable_https_traffic_only       = true
  min_tls_version                 = "TLS1_2"
  allow_nested_items_to_be_public = false            # No public blob access
  infrastructure_encryption_enabled = true           # Double encryption at rest

  network_rules {
    default_action             = "Deny"              # Deny all by default
    bypass                     = ["AzureServices"]   # Allow Azure Monitor, Backup
    virtual_network_subnet_ids = [var.data_subnet_id]
  }

  blob_properties {
    versioning_enabled = true   # Track every change to blobs
    delete_retention_policy {
      days = 30   # Soft delete for 30 days
    }
    container_delete_retention_policy {
      days = 30
    }
  }

  tags = azurerm_resource_group.data.tags
}

# Lifecycle management — hot → cool → archive → delete
resource "azurerm_storage_management_policy" "medical" {
  storage_account_id = azurerm_storage_account.medical.id

  rule {
    name    = "archive-medical-images"
    enabled = true
    filters {
      prefix_match = ["images/"]
      blob_types   = ["blockBlob"]
    }
    actions {
      base_blob {
        tier_to_cool_after_days_since_modification_greater_than    = 30
        tier_to_archive_after_days_since_modification_greater_than = 90
        delete_after_days_since_modification_greater_than          = 2555   # 7 years
      }
    }
  }
}

# Storage private endpoint
resource "azurerm_private_endpoint" "storage" {
  name                = "pe-storage-medical"
  location            = azurerm_resource_group.data.location
  resource_group_name = azurerm_resource_group.data.name
  subnet_id           = var.data_subnet_id

  private_service_connection {
    name                           = "conn-storage-medical"
    private_connection_resource_id = azurerm_storage_account.medical.id
    subresource_names              = ["blob"]
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "blob-dns-zone-group"
    private_dns_zone_ids = [var.blob_private_dns_zone_id]
  }
}

# ─────────────────────────────────────────
# SYNAPSE ANALYTICS
# ─────────────────────────────────────────

resource "azurerm_storage_account" "datalake" {
  name                     = "stcontosoanalytics"
  resource_group_name      = azurerm_resource_group.data.name
  location                 = azurerm_resource_group.data.location
  account_tier             = "Standard"
  account_replication_type = "GRS"
  account_kind             = "StorageV2"
  is_hns_enabled           = true   # Hierarchical namespace = Data Lake Gen2

  network_rules {
    default_action = "Deny"
    bypass         = ["AzureServices"]
  }

  tags = azurerm_resource_group.data.tags
}

resource "azurerm_storage_data_lake_gen2_filesystem" "analytics" {
  name               = "analytics"
  storage_account_id = azurerm_storage_account.datalake.id
}

resource "azurerm_synapse_workspace" "main" {
  name                                 = "synapse-contoso-analytics"
  resource_group_name                  = azurerm_resource_group.data.name
  location                             = azurerm_resource_group.data.location
  storage_data_lake_gen2_filesystem_id = azurerm_storage_data_lake_gen2_filesystem.analytics.id
  sql_administrator_login              = "synapseadmin"
  sql_administrator_login_password     = var.synapse_admin_password

  aad_admin {
    login     = "AzureAD Admin"
    object_id = data.azurerm_client_config.current.object_id
    tenant_id = data.azurerm_client_config.current.tenant_id
  }

  identity {
    type = "SystemAssigned"
  }

  tags = azurerm_resource_group.data.tags
}

# Dedicated SQL Pool (data warehouse)
resource "azurerm_synapse_sql_pool" "dw" {
  name                 = "DW_PatientAnalytics"
  synapse_workspace_id = azurerm_synapse_workspace.main.id
  sku_name             = "DW200c"
  create_mode          = "Default"

  # Auto-pause when idle to save costs
  tags = azurerm_resource_group.data.tags
}
```

### Set Sensitive Variables via Environment Variables

```bash
# Instead of putting passwords in terraform.tfvars (which might be committed):
export TF_VAR_sql_admin_password="YourStr0ngP@ssword!"
export TF_VAR_synapse_admin_password="AnotherStr0ng@Pass!"

terraform plan -var-file="terraform.tfvars" -out=tfplan
terraform apply tfplan
```

---

## Exam Checkpoints

- [ ] A patient portal needs to store session state globally with consistent reads for each user session. Cosmos DB consistency level?
- [ ] You need to retain patient records for 7 years. Which SQL Database feature enables this beyond the 35-day PITR window?
- [ ] What is the difference between Active Geo-Replication and Auto-Failover Groups?
- [ ] Your storage account contains HIPAA data. Which redundancy option protects against both AZ and region failure?
- [ ] A team is migrating from MongoDB. Which Cosmos DB API should they use?
- [ ] Why would you use the Synapse Serverless SQL Pool instead of the Dedicated SQL Pool?
- [ ] A blob storage SAS token was compromised. What is the fastest way to revoke all SAS tokens on the account?
- [ ] What is a partition key and why is it important in Cosmos DB?
- [ ] When would you use Azure Table Storage vs Cosmos DB Table API?
- [ ] An application writes 100 documents per second to Cosmos DB, each document ~2 KB. Estimate the required RU/s.

---

## Next Step

Go to **[Phase 5 — Business Continuity](../phase5-bcdr/README.md)** →

# Phase 3 — Compute & Application Services

**AZ-305 Domain:** Design Infrastructure Solutions (30–35%)

> You're deploying the application tier for Contoso Health: a patient-facing web portal, an API gateway, and a microservices platform. The decisions here affect cost, availability, scalability, and compliance.

---

## Table of Contents

1. [Study Notes — App Service](#1-app-service)
2. [Study Notes — Azure Kubernetes Service (AKS)](#2-azure-kubernetes-service-aks)
3. [Study Notes — API Management](#3-api-management-apim)
4. [Study Notes — Compute Decision Guide](#4-compute-decision-guide)
5. [Hands-On — Terraform Deployment](#hands-on--terraform-deployment)
6. [Exam Checkpoints](#exam-checkpoints)

---

## 1. App Service

### Plans & Tiers

| Tier | SKU | Key Features | Use Case |
|---|---|---|---|
| Free / Shared | F1, D1 | No SLA, shared infrastructure | Dev/test only |
| Basic | B1-B3 | Dedicated VMs, no auto-scale, no VNet | Small internal apps |
| Standard | S1-S3 | Auto-scale, deployment slots (5), VNet integration | Production web apps |
| Premium v2 | P1v2-P3v2 | Faster VMs, 20 slots, VNet integration | High-traffic production |
| Premium v3 | P1v3-P3v3 | Latest gen VMs, zone redundancy, private endpoints | Enterprise production |
| Isolated v2 | I1v2-I3v2 | Dedicated environment (ASE), no shared infrastructure | Regulatory compliance |

**Contoso Health uses Premium v3** — needed for zone redundancy and private endpoint support.

### Key Features

**Deployment Slots:**
- Separate environments (staging, canary) sharing the same App Service Plan
- Swap traffic between slots without downtime — routing is at DNS level
- "Slot sticky" settings don't swap — e.g. connection strings, instrumentation keys
- Standard: 5 slots, Premium v3: 20 slots

**VNet Integration:**
- Allows App Service to make outbound calls into your VNet (to reach SQL on private endpoint)
- Does NOT allow inbound private access by default — for that, add a Private Endpoint on the App Service
- Requires a delegated subnet (`Microsoft.Web/serverFarms`)

**Auto-scale:**
- Scale out (add instances) based on CPU, memory, HTTP queue, or custom metrics
- Scale in only happens after a cooldown period (prevent thrashing)
- Zone redundancy requires **minimum 3 instances** spread across 3 AZs

### App Service Environment (ASE)

A fully isolated, single-tenant deployment of App Service — your own VNet, dedicated hardware, no shared resources with other Azure customers. Used when regulatory requirements mandate complete isolation (some HIPAA interpretations, PCI-DSS).

ASE v3 deploys entirely inside your VNet — all inbound and outbound traffic stays private.

| | App Service Premium v3 | ASE v3 |
|---|---|---|
| Isolation | Shared infrastructure | Fully dedicated |
| Network | VNet Integration + Private Endpoint | Entirely in your VNet |
| Cost | Lower | Much higher (dedicated stamp fee ~$5-10k/month) |
| Zone redundancy | Yes (3+ instances) | Yes |
| Use for Contoso Health | Patient portal | Consider only if full isolation mandated |

---

## 2. Azure Kubernetes Service (AKS)

### Architecture Concepts

**Control plane** — Managed by Microsoft (free). Includes API server, etcd, scheduler, controller manager. You don't have access to the nodes running the control plane.

**Node pools:**
- **System node pool**: runs AKS system components (CoreDNS, metrics server). Tainted — user workloads shouldn't run here.
- **User node pool**: runs your application workloads. Can have multiple with different VM SKUs.

**Node pool design for Contoso Health:**
```
System pool:  3 × Standard_D4s_v5  (zones 1,2,3)  — AKS system pods
Workload pool: 3–20 × Standard_D8s_v5 (zones 1,2,3) — microservices (autoscaler)
```

### Networking Modes

| Mode | What Happens | Use Case |
|---|---|---|
| **Kubenet** | Pods get IPs from a pod CIDR (non-routable from VNet) | Simple setups, pods don't need to be reached from VNet directly |
| **Azure CNI** | Pods get real VNet IPs (routable, but consumes more IPs) | Pods need direct connectivity from other VNet resources |
| **Azure CNI Overlay** | Pods get IPs from an overlay network — not real VNet IPs but more efficient | Large clusters where Azure CNI runs out of IPs |

**Contoso Health uses Azure CNI** — required for pods to connect to SQL private endpoints.

IP planning for AKS with Azure CNI: plan for `nodes × max_pods_per_node` IPs. Default max pods = 30. 20 nodes × 30 pods = 600 IPs minimum. Hence the `/23` subnet (510 usable IPs + room to grow).

### Identity & RBAC

**Managed Identity (recommended):** AKS uses a system-assigned managed identity to pull images from ACR, create load balancers, manage disks, etc.

**Workload Identity:** Modern replacement for pod identity. Each pod gets an Azure AD service account that maps to a managed identity — no secrets needed in the pod.

**AKS RBAC vs Azure RBAC:**
- AKS RBAC: controls who can do what inside Kubernetes (view pods, deploy workloads)
- Azure RBAC: controls who can manage the AKS cluster resource itself

### Scaling

| Method | How | When |
|---|---|---|
| Manual | Set `--node-count` | Predictable load |
| Cluster Autoscaler | Adds/removes nodes based on pending pods | Variable load |
| Horizontal Pod Autoscaler (HPA) | Adds/removes pods based on CPU/memory | Application-level scaling |
| KEDA | Scales pods based on event sources (queue depth, HTTP requests) | Event-driven workloads |

### Private Cluster

In a private AKS cluster, the Kubernetes API server is only accessible from within your VNet (or via VPN/ER). No public endpoint. Required for Contoso Health.

---

## 3. API Management (APIM)

### Tiers

| Tier | VNet Support | Zone Redundancy | Dev Portal | Use Case |
|---|---|---|---|---|
| Consumption | None | No | Limited | Serverless, pay-per-call |
| Developer | Internal/External | No | Full | Dev/test only (no SLA) |
| Basic | None | No | Full | Small production |
| Standard | None | No | Full | Medium production |
| Premium | Internal/External | Yes | Full | Enterprise |

**Contoso Health uses Premium** — needed for VNet integration and zone redundancy.

### VNet Modes

| Mode | What It Means |
|---|---|
| **None** | APIM is public-facing, no VNet connectivity |
| **External** | APIM is in a VNet but its public endpoint is accessible from the internet. Backends can be internal. |
| **Internal** | APIM is fully internal — only accessible from within the VNet or via VPN/ER. No public endpoint. |

### Key APIM Concepts

**Products**: a bundle of APIs exposed to developers. A subscription key is tied to a product.

**Policies**: XML-based transformations applied to requests and responses. Applied at product, API, or operation level.

**Common policies:**
```xml
<!-- Rate limiting: 100 calls per minute per subscription key -->
<rate-limit-by-key calls="100" renewal-period="60"
  counter-key="@(context.Subscription.Id)" />

<!-- JWT validation: validate Azure AD token -->
<validate-jwt header-name="Authorization" failed-validation-httpcode="401">
  <openid-config url="https://login.microsoftonline.com/{tenant-id}/v2.0/.well-known/openid-configuration"/>
  <audiences><audience>api://contoso-health-api</audience></audiences>
</validate-jwt>

<!-- Response caching -->
<cache-lookup vary-by-developer="false" vary-by-developer-groups="false" />
<cache-store duration="300" />

<!-- Remove internal headers before passing to backend -->
<set-header name="X-Internal-Trace-Id" exists-action="delete" />
```

---

## 4. Compute Decision Guide

The exam frequently presents a scenario and asks which compute option is best. Use this framework:

| If the requirement is... | Choose |
|---|---|
| Lift-and-shift Windows/.NET app, no container expertise | App Service |
| Complex microservices, team knows Kubernetes | AKS |
| Short-lived event-driven workloads (< 5 min) | Azure Functions |
| Legacy app requiring full OS control | Azure VMs |
| Strict compliance requiring completely isolated infrastructure | ASE v3 |
| Batch processing, HPC, parallel workloads | Azure Batch |
| ML inference at scale | AKS with GPU node pool |

**Key differentiators:**
- **App Service** = managed PaaS, best for web apps and APIs — no container/OS knowledge needed
- **AKS** = managed Kubernetes — best for complex, microservices architectures
- **Functions** = serverless, consumption-based — best for event-driven, intermittent workloads
- **VMs** = most control, most maintenance, highest cost — only when PaaS cannot meet requirements

---

## Hands-On — Terraform Deployment

### File: `phase3-compute/terraform/variables.tf`

```hcl
variable "subscription_id"      { type = string }
variable "location"             { type = string; default = "eastus" }
variable "environment"          { type = string; default = "prod" }
variable "law_workspace_id"     { type = string; description = "From Phase 1 output" }
variable "web_subnet_id"        { type = string; description = "From Phase 2 output" }
variable "aks_subnet_id"        { type = string; description = "From Phase 2 output" }
variable "api_subnet_id"        { type = string; description = "From Phase 2 output" }
variable "app_spoke_vnet_id"    { type = string; description = "From Phase 2 output" }
variable "acr_name"             { type = string; default = "acrcontosoh" }
```

### File: `phase3-compute/terraform/main.tf`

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

resource "azurerm_resource_group" "app" {
  name     = "rg-app"
  location = var.location
  tags     = { Environment = var.environment; CostCenter = "PatientPortal" }
}

# ─────────────────────────────────────────
# AZURE CONTAINER REGISTRY
# ─────────────────────────────────────────

resource "azurerm_container_registry" "main" {
  name                = var.acr_name
  resource_group_name = azurerm_resource_group.app.name
  location            = azurerm_resource_group.app.location
  sku                 = "Premium"   # Premium supports private endpoints and geo-replication
  admin_enabled       = false       # Use managed identity instead of admin credentials

  zone_redundancy_enabled = true

  tags = azurerm_resource_group.app.tags
}

# ─────────────────────────────────────────
# APPLICATION INSIGHTS
# ─────────────────────────────────────────

resource "azurerm_application_insights" "portal" {
  name                = "ai-contoso-portal"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  workspace_id        = var.law_workspace_id
  application_type    = "web"
  tags                = azurerm_resource_group.app.tags
}

# ─────────────────────────────────────────
# APP SERVICE PLAN (Premium v3, zone redundant)
# ─────────────────────────────────────────

resource "azurerm_service_plan" "portal" {
  name                = "asp-contoso-portal"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  os_type             = "Linux"
  sku_name            = "P2v3"
  worker_count        = 3             # Minimum 3 for zone redundancy
  zone_balancing_enabled = true       # Spread workers across AZs

  tags = azurerm_resource_group.app.tags
}

# ─────────────────────────────────────────
# WEB APP (Patient Portal)
# ─────────────────────────────────────────

resource "azurerm_linux_web_app" "portal" {
  name                = "wa-contoso-portal"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  service_plan_id     = azurerm_service_plan.portal.id

  https_only = true   # Enforce HTTPS

  identity {
    type = "SystemAssigned"   # Managed Identity for Key Vault, ACR access
  }

  site_config {
    always_on                               = true
    ftps_state                              = "Disabled"
    minimum_tls_version                     = "1.2"
    health_check_path                       = "/health"
    health_check_eviction_time_in_min       = 5
    application_stack {
      dotnet_version = "8.0"
    }
  }

  app_settings = {
    "APPLICATIONINSIGHTS_CONNECTION_STRING" = azurerm_application_insights.portal.connection_string
    "ApplicationInsightsAgent_EXTENSION_VERSION" = "~3"
    "WEBSITE_RUN_FROM_PACKAGE" = "1"
  }

  tags = azurerm_resource_group.app.tags
}

# ─────────────────────────────────────────
# VNET INTEGRATION — App Service <-> App Spoke
# ─────────────────────────────────────────

resource "azurerm_app_service_virtual_network_swift_connection" "portal" {
  app_service_id = azurerm_linux_web_app.portal.id
  subnet_id      = var.web_subnet_id
}

# ─────────────────────────────────────────
# DEPLOYMENT SLOT — Staging
# ─────────────────────────────────────────

resource "azurerm_linux_web_app_slot" "staging" {
  name           = "staging"
  app_service_id = azurerm_linux_web_app.portal.id

  https_only = true

  identity {
    type = "SystemAssigned"
  }

  site_config {
    always_on           = true
    ftps_state          = "Disabled"
    minimum_tls_version = "1.2"
    application_stack {
      dotnet_version = "8.0"
    }
  }

  app_settings = {
    "APPLICATIONINSIGHTS_CONNECTION_STRING" = azurerm_application_insights.portal.connection_string
  }

  tags = azurerm_resource_group.app.tags
}

# ─────────────────────────────────────────
# AUTO-SCALE for App Service Plan
# ─────────────────────────────────────────

resource "azurerm_monitor_autoscale_setting" "portal" {
  name                = "autoscale-portal"
  resource_group_name = azurerm_resource_group.app.name
  location            = azurerm_resource_group.app.location
  target_resource_id  = azurerm_service_plan.portal.id

  profile {
    name = "Default"
    capacity {
      default = 3
      minimum = 3   # Keep 3 for zone redundancy
      maximum = 10
    }

    rule {
      metric_trigger {
        metric_name        = "CpuPercentage"
        metric_resource_id = azurerm_service_plan.portal.id
        time_grain         = "PT1M"
        statistic          = "Average"
        time_window        = "PT5M"
        time_aggregation   = "Average"
        operator           = "GreaterThan"
        threshold          = 70
      }
      scale_action {
        direction = "Increase"
        type      = "ChangeCount"
        value     = "1"
        cooldown  = "PT5M"
      }
    }

    rule {
      metric_trigger {
        metric_name        = "CpuPercentage"
        metric_resource_id = azurerm_service_plan.portal.id
        time_grain         = "PT1M"
        statistic          = "Average"
        time_window        = "PT10M"
        time_aggregation   = "Average"
        operator           = "LessThan"
        threshold          = 30
      }
      scale_action {
        direction = "Decrease"
        type      = "ChangeCount"
        value     = "1"
        cooldown  = "PT10M"   # Longer cooldown on scale-in to prevent flapping
      }
    }
  }

  tags = azurerm_resource_group.app.tags
}

# ─────────────────────────────────────────
# AKS CLUSTER
# ─────────────────────────────────────────

resource "azurerm_kubernetes_cluster" "main" {
  name                = "aks-contoso-services"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  dns_prefix          = "aks-contoso"
  kubernetes_version  = "1.29"

  # System node pool (cannot be removed)
  default_node_pool {
    name                 = "system"
    node_count           = 3
    vm_size              = "Standard_D4s_v5"
    vnet_subnet_id       = var.aks_subnet_id
    zones                = ["1", "2", "3"]
    only_critical_addons_enabled = true   # Keep system nodes clean — no user workloads
    enable_auto_scaling  = true
    min_count            = 3
    max_count            = 5
    os_disk_size_gb      = 128
    os_disk_type         = "Ephemeral"   # Faster, cheaper, no data persists after node recycle
  }

  identity {
    type = "SystemAssigned"
  }

  network_profile {
    network_plugin    = "azure"           # Azure CNI — pods get VNet IPs
    network_policy    = "calico"          # Network policy enforcement between pods
    load_balancer_sku = "standard"
    outbound_type     = "userDefinedRouting"   # Force egress through our Firewall (UDR)
  }

  oms_agent {
    log_analytics_workspace_id = var.law_workspace_id
  }

  # Workload identity (modern pod identity replacement)
  workload_identity_enabled = true
  oidc_issuer_enabled       = true

  # Private cluster — API server not accessible from internet
  private_cluster_enabled = true

  # Role-based access control
  azure_active_directory_role_based_access_control {
    managed            = true
    azure_rbac_enabled = true
  }

  tags = azurerm_resource_group.app.tags
}

# ─────────────────────────────────────────
# AKS — Workload Node Pool
# ─────────────────────────────────────────

resource "azurerm_kubernetes_cluster_node_pool" "workload" {
  name                  = "workload"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.main.id
  vm_size               = "Standard_D8s_v5"
  node_count            = 3
  zones                 = ["1", "2", "3"]
  vnet_subnet_id        = var.aks_subnet_id
  enable_auto_scaling   = true
  min_count             = 3
  max_count             = 20
  os_disk_type          = "Ephemeral"

  node_taints = []   # No taints — workloads can schedule here

  tags = azurerm_resource_group.app.tags
}

# Grant AKS access to pull from ACR
resource "azurerm_role_assignment" "aks_acr_pull" {
  principal_id                     = azurerm_kubernetes_cluster.main.kubelet_identity[0].object_id
  role_definition_name             = "AcrPull"
  scope                            = azurerm_container_registry.main.id
  skip_service_principal_aad_check = true
}
```

### File: `phase3-compute/terraform/outputs.tf`

```hcl
output "portal_url"                    { value = "https://${azurerm_linux_web_app.portal.default_hostname}" }
output "portal_managed_identity_id"    { value = azurerm_linux_web_app.portal.identity[0].principal_id }
output "aks_cluster_name"              { value = azurerm_kubernetes_cluster.main.name }
output "aks_managed_identity_id"       { value = azurerm_kubernetes_cluster.main.identity[0].principal_id }
output "app_insights_connection_string" { value = azurerm_application_insights.portal.connection_string; sensitive = true }
output "acr_login_server"             { value = azurerm_container_registry.main.login_server }
```

### Deploy

```bash
cd phase3-compute/terraform

terraform init
terraform plan -var-file="terraform.tfvars" -out=tfplan
terraform apply tfplan

# Get AKS credentials
az aks get-credentials \
  --resource-group rg-app \
  --name aks-contoso-services

# Verify nodes are healthy
kubectl get nodes -o wide
kubectl get pods -n kube-system
```

---

## Exam Checkpoints

- [ ] An application needs to run with no downtime during deployments. Which App Service feature enables this?
- [ ] You need App Service to connect to a SQL database on a private endpoint. What must you configure on the App Service?
- [ ] What is the minimum number of App Service instances to achieve zone redundancy on Premium v3?
- [ ] What is the difference between system node pools and user node pools in AKS?
- [ ] A team needs pods to be able to connect to a SQL private endpoint in a Data VNet. Which AKS network plugin is required?
- [ ] APIM Premium with External VNet mode — can the APIM gateway be called from the internet? Can it connect to internal backends?
- [ ] When would you choose App Service over AKS for a new microservices project?
- [ ] What is Workload Identity in AKS and why is it preferred over pod-managed identity?
- [ ] Auto-scale scale-in has a longer cooldown than scale-out. Why?

---

## Next Step

Go to **[Phase 4 — Data Storage](../phase4-data/README.md)** →

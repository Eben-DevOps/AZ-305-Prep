# Phase 2 — Networking

**AZ-305 Domain:** Design Infrastructure Solutions (30–35%)

> Networking is the foundation everything else sits on. A misconfigured VNet or missing Private Endpoint can expose patient data or break connectivity in ways that are hard to debug. Get this right before building compute or data.

---

## Table of Contents

1. [Study Notes — Hub-and-Spoke](#1-hub-and-spoke-topology)
2. [Study Notes — VNet Peering](#2-vnet-peering)
3. [Study Notes — Azure Firewall](#3-azure-firewall)
4. [Study Notes — Private Endpoints vs Service Endpoints](#4-private-endpoints-vs-service-endpoints)
5. [Study Notes — Network Security Groups](#5-network-security-groups)
6. [Study Notes — Azure DNS](#6-azure-dns--private-dns-zones)
7. [Study Notes — VPN & ExpressRoute](#7-vpn-gateway--expressroute)
8. [Hands-On — Terraform Deployment](#hands-on--terraform-deployment)
9. [Exam Checkpoints](#exam-checkpoints)

---

## 1. Hub-and-Spoke Topology

### IP Address Plan

```
Hub VNet         10.0.0.0/16    — East US
├── GatewaySubnet        10.0.0.0/27    (min /27 required for VPN GW)
├── AzureFirewallSubnet  10.0.1.0/26    (min /26 required for AzFW)
├── AzureBastionSubnet   10.0.2.0/27    (min /26 recommended, /27 OK for small)
└── ManagementSubnet     10.0.3.0/24

App Spoke VNet   10.1.0.0/16    — East US
├── WebSubnet            10.1.1.0/24    — App Service VNet Integration
├── ApiSubnet            10.1.2.0/24    — API Management
└── AksSubnet            10.1.3.0/23    — AKS (needs larger range for pods)

Data Spoke VNet  10.2.0.0/16    — East US
├── DataSubnet           10.2.1.0/24    — SQL, Cosmos private endpoints
└── CacheSubnet          10.2.2.0/24    — Redis Cache

DR Spoke VNet    10.3.0.0/16    — West US 2
└── (mirrors App Spoke for BCDR)
```

### Why Hub-and-Spoke?

- **Centralised security**: all traffic flows through the hub Firewall — one place to enforce policy
- **Cost**: shared Firewall and VPN Gateway instead of one per spoke
- **Scalability**: add new spoke VNets (new teams, new environments) without redesigning the network
- **Blast radius**: a compromised spoke cannot directly reach other spokes — must go through the firewall

### Alternatives to Know

| Topology | When to Use |
|---|---|
| Hub-and-Spoke | Most enterprise deployments. Central IT team controls the hub. |
| Azure Virtual WAN | Very large deployments, multiple regions, many spokes (50+). Microsoft-managed hub. |
| Mesh (all-to-all peering) | Small deployments (2-3 VNets). Simple but doesn't scale — peering is N*(N-1)/2. |
| Single VNet | Dev/test only. No isolation between tiers. |

---

## 2. VNet Peering

### Key Properties

- **Non-transitive by default**: if Hub peers with Spoke-A and Hub peers with Spoke-B, Spoke-A **cannot** reach Spoke-B without traffic going through Hub and being routed (via Firewall UDRs)
- **Low latency**: peering uses Microsoft backbone, not the public internet
- **Global peering**: you can peer VNets in different regions (incurs data transfer charges)
- **Two-sided**: you must create a peering in **both** directions (Hub→Spoke AND Spoke→Hub)

### Peering Settings

| Setting | Use Case |
|---|---|
| `Allow virtual network access` | Basic connectivity between VNets — always enable |
| `Allow forwarded traffic` | Spoke receives traffic forwarded from Hub (needed for non-transitive routing via firewall) |
| `Allow gateway transit` | Hub side: allows spokes to use Hub's VPN/ER gateway |
| `Use remote gateways` | Spoke side: tells spoke to use Hub's gateway for on-prem connectivity |

> **Exam tip:** `Allow gateway transit` is set on the **hub** peering. `Use remote gateways` is set on the **spoke** peering. They must be configured as a pair.

---

## 3. Azure Firewall

### Tiers

| Tier | Features | Use Case |
|---|---|---|
| Basic | Network rules, app rules, no IDPS | Small/dev environments |
| Standard | Network rules, app rules, threat intelligence | Most enterprise deployments |
| Premium | Standard + IDPS, TLS inspection, URL filtering, Web categories | High-security environments (financial, healthcare) |

Contoso Health uses **Premium** due to HIPAA requirements for TLS inspection.

### Rule Types (process in this order)

1. **DNAT rules** — translate inbound public IPs to internal IPs (e.g. port-forwarding for jump servers)
2. **Network rules** — Layer 3/4 rules (IP, port, protocol). Stateful.
3. **Application rules** — Layer 7 rules (FQDNs, URLs). For HTTPS, requires TLS inspection (Premium) or FQDN-based matching.

If no rule matches: **deny by default**.

### Forced Tunnelling (User Defined Routes)

Spokes don't automatically route through the Firewall. You must create **User Defined Routes (UDR)** on each spoke subnet:

```
Route: 0.0.0.0/0  → Next hop: Azure Firewall (Private IP)
```

This forces all outbound traffic from spokes through the Hub Firewall.

### Firewall Policy vs Classic Rules

- **Firewall Policy**: recommended approach. A separate resource that can be shared across multiple firewalls. Supports rule inheritance (parent/child policies).
- **Classic Rules**: configured directly on the firewall. Cannot be shared. Being deprecated.

---

## 4. Private Endpoints vs Service Endpoints

This distinction is **heavily tested** on AZ-305.

| | Service Endpoints | Private Endpoints |
|---|---|---|
| **How it works** | Optimises routing from VNet to Azure PaaS (stays on Microsoft backbone). The PaaS service still has a public IP. | Creates a **private IP** in your VNet for the PaaS service. The service is no longer reachable via its public endpoint (if configured). |
| **DNS** | No DNS changes needed | Requires **Private DNS Zone** to resolve the service name to the private IP |
| **Network isolation** | Traffic stays on backbone but source IP is public VNet range | Full private connectivity — PaaS service has no public endpoint |
| **Cost** | Free | Charged per endpoint + data processing |
| **Cross-subscription** | VNet to same-subscription service only | Works cross-subscription, cross-tenant |
| **Use for HIPAA** | Not sufficient alone | Required — must use Private Endpoints |

### Private DNS Zone Names

| Service | DNS Zone |
|---|---|
| Azure SQL | `privatelink.database.windows.net` |
| Azure Storage (blob) | `privatelink.blob.core.windows.net` |
| Key Vault | `privatelink.vaultcore.azure.net` |
| Cosmos DB | `privatelink.documents.azure.com` |
| App Service | `privatelink.azurewebsites.net` |

> **Key rule:** Private DNS Zones must be **linked to the VNet** that needs to resolve them. One zone can be linked to many VNets.

---

## 5. Network Security Groups

### What They Are

NSGs are stateful Layer 3/4 packet filters. Rules have a priority (100–4096, lower = higher priority) and apply to **inbound** or **outbound** traffic on a NIC or subnet.

### Default Rules (cannot be deleted, but can be overridden)

| Priority | Name | Effect |
|---|---|---|
| 65000 | AllowVnetInBound | Allow all traffic from within the VNet |
| 65001 | AllowAzureLoadBalancerInBound | Allow health probes from load balancer |
| 65500 | DenyAllInBound | **Deny everything else** |

### NSG vs Azure Firewall

| | NSG | Azure Firewall |
|---|---|---|
| Layer | 3/4 only | 3/4 + 7 (app rules) |
| Scope | Subnet or NIC | Centralised for VNet egress/ingress |
| Logging | Flow logs to Storage/Log Analytics | Full packet inspection, FQDN logs |
| Cost | Free | ~$1.25/hr+ |
| Use for | Micro-segmentation within a VNet | Centralised outbound/inbound filtering |

**Best practice:** Use both — NSG for subnet-level isolation, Firewall for centralised policy.

---

## 6. Azure DNS & Private DNS Zones

### Public DNS Zones

For `contosoh.health` — managed in Azure DNS. Delegate from your domain registrar to Azure DNS name servers.

### Private DNS Zones

Used to resolve **private endpoint** FQDNs within your VNets. The zone is a private, non-internet-facing zone linked to one or more VNets.

**Resolution flow for `sql-contoso.database.windows.net`:**
1. App in AKS queries its configured DNS server (168.63.129.16 — Azure DNS)
2. Azure DNS checks Private DNS Zone `privatelink.database.windows.net`
3. Zone has A record: `sql-contoso` → `10.2.1.5` (private IP of the endpoint)
4. Traffic goes to the private endpoint NIC in the Data VNet — never touches the internet

---

## 7. VPN Gateway & ExpressRoute

### VPN Gateway

Encrypted tunnel over the public internet. Connects on-premises networks or remote users to Azure VNets.

| SKU | Throughput | Zone Redundant |
|---|---|---|
| VpnGw1 | 650 Mbps | No |
| VpnGw2 | 1 Gbps | No |
| VpnGw1AZ | 650 Mbps | Yes |
| VpnGw2AZ | 1 Gbps | Yes |

Contoso Health uses VpnGw2AZ for zone-redundant connectivity to the HQ datacenter.

**Gateway SKU must be in `GatewaySubnet`** — this subnet name is reserved and mandatory.

### ExpressRoute

Private, dedicated circuit from on-premises to Azure — NOT over the public internet. Comes from a connectivity provider (BT, AT&T, Equinix, etc.).

| | VPN Gateway | ExpressRoute |
|---|---|---|
| Path | Public internet (encrypted) | Private circuit |
| SLA | 99.9% | 99.95% |
| Max bandwidth | 10 Gbps | 100 Gbps |
| Latency | Variable | Predictable |
| Cost | Lower | Higher (circuit + gateway) |
| Setup time | Hours | Weeks to months |

> **Exam tip:** ExpressRoute does NOT encrypt by default — the circuit is private but not encrypted. For compliance, use **ExpressRoute with MACsec** or add a Site-to-Site VPN as an overlay.

---

## Hands-On — Terraform Deployment

### File: `phase2-networking/terraform/backend.tf`

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "YOUR_STORAGE_ACCOUNT_NAME"
    container_name       = "tfstate"
    key                  = "phase2-networking.tfstate"
  }
}
```

### File: `phase2-networking/terraform/variables.tf`

```hcl
variable "subscription_id" { type = string }
variable "location"        { type = string; default = "eastus" }
variable "environment"     { type = string; default = "prod" }

variable "law_workspace_id" {
  type        = string
  description = "Resource ID of Log Analytics workspace from Phase 1 output"
}
```

### File: `phase2-networking/terraform/terraform.tfvars` (gitignored)

```hcl
subscription_id  = "your-subscription-id"
location         = "eastus"
environment      = "prod"
law_workspace_id = "/subscriptions/.../resourcegroups/rg-management/providers/microsoft.operationalinsights/workspaces/law-contoso-central"
```

### File: `phase2-networking/terraform/main.tf`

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

# ─────────────────────────────────────────
# RESOURCE GROUPS
# ─────────────────────────────────────────

resource "azurerm_resource_group" "connectivity" {
  name     = "rg-connectivity"
  location = var.location
  tags     = { Environment = var.environment; CostCenter = "IT" }
}

resource "azurerm_resource_group" "landing_zones" {
  name     = "rg-landing-zones"
  location = var.location
  tags     = { Environment = var.environment; CostCenter = "IT" }
}

# ─────────────────────────────────────────
# HUB VNET
# ─────────────────────────────────────────

resource "azurerm_virtual_network" "hub" {
  name                = "vnet-hub-eastus"
  location            = azurerm_resource_group.connectivity.location
  resource_group_name = azurerm_resource_group.connectivity.name
  address_space       = ["10.0.0.0/16"]
  tags                = azurerm_resource_group.connectivity.tags
}

resource "azurerm_subnet" "gateway" {
  name                 = "GatewaySubnet"   # Must be exactly this name
  resource_group_name  = azurerm_resource_group.connectivity.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.0.0/27"]
}

resource "azurerm_subnet" "firewall" {
  name                 = "AzureFirewallSubnet"   # Must be exactly this name
  resource_group_name  = azurerm_resource_group.connectivity.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.1.0/26"]
}

resource "azurerm_subnet" "bastion" {
  name                 = "AzureBastionSubnet"   # Must be exactly this name
  resource_group_name  = azurerm_resource_group.connectivity.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.2.0/27"]
}

resource "azurerm_subnet" "management" {
  name                 = "ManagementSubnet"
  resource_group_name  = azurerm_resource_group.connectivity.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.3.0/24"]
}

# ─────────────────────────────────────────
# APP SPOKE VNET
# ─────────────────────────────────────────

resource "azurerm_virtual_network" "app_spoke" {
  name                = "vnet-app-eastus"
  location            = azurerm_resource_group.landing_zones.location
  resource_group_name = azurerm_resource_group.landing_zones.name
  address_space       = ["10.1.0.0/16"]
  tags                = azurerm_resource_group.landing_zones.tags
}

resource "azurerm_subnet" "web" {
  name                 = "WebSubnet"
  resource_group_name  = azurerm_resource_group.landing_zones.name
  virtual_network_name = azurerm_virtual_network.app_spoke.name
  address_prefixes     = ["10.1.1.0/24"]
  delegation {
    name = "app-service-delegation"
    service_delegation {
      name    = "Microsoft.Web/serverFarms"
      actions = ["Microsoft.Network/virtualNetworks/subnets/action"]
    }
  }
}

resource "azurerm_subnet" "api" {
  name                 = "ApiSubnet"
  resource_group_name  = azurerm_resource_group.landing_zones.name
  virtual_network_name = azurerm_virtual_network.app_spoke.name
  address_prefixes     = ["10.1.2.0/24"]
}

resource "azurerm_subnet" "aks" {
  name                 = "AksSubnet"
  resource_group_name  = azurerm_resource_group.landing_zones.name
  virtual_network_name = azurerm_virtual_network.app_spoke.name
  address_prefixes     = ["10.1.3.0/23"]   # /23 = 512 IPs needed for AKS pods
}

# ─────────────────────────────────────────
# DATA SPOKE VNET
# ─────────────────────────────────────────

resource "azurerm_virtual_network" "data_spoke" {
  name                = "vnet-data-eastus"
  location            = azurerm_resource_group.landing_zones.location
  resource_group_name = azurerm_resource_group.landing_zones.name
  address_space       = ["10.2.0.0/16"]
  tags                = azurerm_resource_group.landing_zones.tags
}

resource "azurerm_subnet" "data" {
  name                 = "DataSubnet"
  resource_group_name  = azurerm_resource_group.landing_zones.name
  virtual_network_name = azurerm_virtual_network.data_spoke.name
  address_prefixes     = ["10.2.1.0/24"]
  # Disable private endpoint policies to allow private endpoints in this subnet
  private_endpoint_network_policies_enabled = false
}

resource "azurerm_subnet" "cache" {
  name                 = "CacheSubnet"
  resource_group_name  = azurerm_resource_group.landing_zones.name
  virtual_network_name = azurerm_virtual_network.data_spoke.name
  address_prefixes     = ["10.2.2.0/24"]
}

# ─────────────────────────────────────────
# VNET PEERING (Hub <-> App Spoke)
# ─────────────────────────────────────────

resource "azurerm_virtual_network_peering" "hub_to_app" {
  name                         = "hub-to-app"
  resource_group_name          = azurerm_resource_group.connectivity.name
  virtual_network_name         = azurerm_virtual_network.hub.name
  remote_virtual_network_id    = azurerm_virtual_network.app_spoke.id
  allow_virtual_network_access = true
  allow_forwarded_traffic      = true
  allow_gateway_transit        = true   # Hub shares its gateway with spokes
}

resource "azurerm_virtual_network_peering" "app_to_hub" {
  name                         = "app-to-hub"
  resource_group_name          = azurerm_resource_group.landing_zones.name
  virtual_network_name         = azurerm_virtual_network.app_spoke.name
  remote_virtual_network_id    = azurerm_virtual_network.hub.id
  allow_virtual_network_access = true
  allow_forwarded_traffic      = true
  use_remote_gateways          = false   # Set to true once VPN GW is deployed
}

# ─────────────────────────────────────────
# VNET PEERING (Hub <-> Data Spoke)
# ─────────────────────────────────────────

resource "azurerm_virtual_network_peering" "hub_to_data" {
  name                         = "hub-to-data"
  resource_group_name          = azurerm_resource_group.connectivity.name
  virtual_network_name         = azurerm_virtual_network.hub.name
  remote_virtual_network_id    = azurerm_virtual_network.data_spoke.id
  allow_virtual_network_access = true
  allow_forwarded_traffic      = true
  allow_gateway_transit        = true
}

resource "azurerm_virtual_network_peering" "data_to_hub" {
  name                         = "data-to-hub"
  resource_group_name          = azurerm_resource_group.landing_zones.name
  virtual_network_name         = azurerm_virtual_network.data_spoke.name
  remote_virtual_network_id    = azurerm_virtual_network.hub.id
  allow_virtual_network_access = true
  allow_forwarded_traffic      = true
  use_remote_gateways          = false
}

# ─────────────────────────────────────────
# AZURE FIREWALL (Standard — upgrade to Premium for TLS inspection)
# ─────────────────────────────────────────

resource "azurerm_public_ip" "firewall" {
  name                = "pip-firewall-hub"
  resource_group_name = azurerm_resource_group.connectivity.name
  location            = azurerm_resource_group.connectivity.location
  allocation_method   = "Static"
  sku                 = "Standard"
  zones               = ["1", "2", "3"]   # Zone-redundant
  tags                = azurerm_resource_group.connectivity.tags
}

resource "azurerm_firewall_policy" "hub" {
  name                = "fp-hub-policy"
  resource_group_name = azurerm_resource_group.connectivity.name
  location            = azurerm_resource_group.connectivity.location
  sku                 = "Standard"

  threat_intelligence_mode = "Alert"   # Change to "Deny" for production

  insights {
    enabled                            = true
    default_log_analytics_workspace_id = var.law_workspace_id
    retention_in_days                  = 30
  }
}

resource "azurerm_firewall_policy_rule_collection_group" "hub" {
  name               = "rcg-hub-rules"
  firewall_policy_id = azurerm_firewall_policy.hub.id
  priority           = 100

  application_rule_collection {
    name     = "arc-allow-azure-services"
    priority = 100
    action   = "Allow"
    rule {
      name = "allow-azure-monitor"
      source_addresses  = ["10.1.0.0/16", "10.2.0.0/16"]
      destination_fqdns = ["*.monitor.azure.com", "*.ods.opinsights.azure.com"]
      protocols { type = "Https"; port = 443 }
    }
    rule {
      name = "allow-windows-update"
      source_addresses  = ["10.0.0.0/8"]
      destination_fqdn_tags = ["WindowsUpdate"]
      protocols { type = "Http"; port = 80 }
      protocols { type = "Https"; port = 443 }
    }
  }

  network_rule_collection {
    name     = "nrc-allow-internal"
    priority = 200
    action   = "Allow"
    rule {
      name                  = "allow-app-to-data"
      source_addresses      = ["10.1.0.0/16"]
      destination_addresses = ["10.2.0.0/16"]
      destination_ports     = ["1433", "443", "6380"]
      protocols             = ["TCP"]
    }
    rule {
      name                  = "allow-management-ssh-rdp"
      source_addresses      = ["10.0.3.0/24"]   # ManagementSubnet only
      destination_addresses = ["10.1.0.0/16", "10.2.0.0/16"]
      destination_ports     = ["22", "3389"]
      protocols             = ["TCP"]
    }
  }
}

resource "azurerm_firewall" "hub" {
  name                = "fw-hub-eastus"
  location            = azurerm_resource_group.connectivity.location
  resource_group_name = azurerm_resource_group.connectivity.name
  sku_name            = "AZFW_VNet"
  sku_tier            = "Standard"
  zones               = ["1", "2", "3"]
  firewall_policy_id  = azurerm_firewall_policy.hub.id

  ip_configuration {
    name                 = "fw-ipconfig"
    subnet_id            = azurerm_subnet.firewall.id
    public_ip_address_id = azurerm_public_ip.firewall.id
  }

  tags = azurerm_resource_group.connectivity.tags
}

# ─────────────────────────────────────────
# USER DEFINED ROUTE — Force App Spoke traffic through Firewall
# ─────────────────────────────────────────

resource "azurerm_route_table" "app_spoke_to_hub" {
  name                          = "rt-app-spoke-to-hub"
  location                      = azurerm_resource_group.landing_zones.location
  resource_group_name           = azurerm_resource_group.landing_zones.name
  disable_bgp_route_propagation = true   # Prevents on-prem routes overriding our UDR

  route {
    name                   = "force-to-firewall"
    address_prefix         = "0.0.0.0/0"
    next_hop_type          = "VirtualAppliance"
    next_hop_in_ip_address = azurerm_firewall.hub.ip_configuration[0].private_ip_address
  }

  tags = azurerm_resource_group.landing_zones.tags
}

resource "azurerm_subnet_route_table_association" "web_to_fw" {
  subnet_id      = azurerm_subnet.web.id
  route_table_id = azurerm_route_table.app_spoke_to_hub.id
}

resource "azurerm_subnet_route_table_association" "aks_to_fw" {
  subnet_id      = azurerm_subnet.aks.id
  route_table_id = azurerm_route_table.app_spoke_to_hub.id
}

# ─────────────────────────────────────────
# AZURE BASTION
# ─────────────────────────────────────────

resource "azurerm_public_ip" "bastion" {
  name                = "pip-bastion-hub"
  resource_group_name = azurerm_resource_group.connectivity.name
  location            = azurerm_resource_group.connectivity.location
  allocation_method   = "Static"
  sku                 = "Standard"
  tags                = azurerm_resource_group.connectivity.tags
}

resource "azurerm_bastion_host" "hub" {
  name                = "bastion-hub"
  location            = azurerm_resource_group.connectivity.location
  resource_group_name = azurerm_resource_group.connectivity.name
  sku                 = "Standard"   # Standard supports native client + file transfer

  ip_configuration {
    name                 = "bastion-ipconfig"
    subnet_id            = azurerm_subnet.bastion.id
    public_ip_address_id = azurerm_public_ip.bastion.id
  }

  tags = azurerm_resource_group.connectivity.tags
}

# ─────────────────────────────────────────
# PRIVATE DNS ZONES
# ─────────────────────────────────────────

locals {
  private_dns_zones = [
    "privatelink.database.windows.net",
    "privatelink.blob.core.windows.net",
    "privatelink.vaultcore.azure.net",
    "privatelink.documents.azure.com",
    "privatelink.azurewebsites.net"
  ]
}

resource "azurerm_private_dns_zone" "zones" {
  for_each            = toset(local.private_dns_zones)
  name                = each.key
  resource_group_name = azurerm_resource_group.connectivity.name
  tags                = azurerm_resource_group.connectivity.tags
}

resource "azurerm_private_dns_zone_virtual_network_link" "hub_links" {
  for_each              = toset(local.private_dns_zones)
  name                  = "link-${replace(each.key, ".", "-")}-to-hub"
  resource_group_name   = azurerm_resource_group.connectivity.name
  private_dns_zone_name = azurerm_private_dns_zone.zones[each.key].name
  virtual_network_id    = azurerm_virtual_network.hub.id
  registration_enabled  = false
}

resource "azurerm_private_dns_zone_virtual_network_link" "data_links" {
  for_each              = toset(local.private_dns_zones)
  name                  = "link-${replace(each.key, ".", "-")}-to-data"
  resource_group_name   = azurerm_resource_group.connectivity.name
  private_dns_zone_name = azurerm_private_dns_zone.zones[each.key].name
  virtual_network_id    = azurerm_virtual_network.data_spoke.id
  registration_enabled  = false
}

resource "azurerm_private_dns_zone_virtual_network_link" "app_links" {
  for_each              = toset(local.private_dns_zones)
  name                  = "link-${replace(each.key, ".", "-")}-to-app"
  resource_group_name   = azurerm_resource_group.connectivity.name
  private_dns_zone_name = azurerm_private_dns_zone.zones[each.key].name
  virtual_network_id    = azurerm_virtual_network.app_spoke.id
  registration_enabled  = false
}

# ─────────────────────────────────────────
# NSG — Web Subnet
# ─────────────────────────────────────────

resource "azurerm_network_security_group" "web" {
  name                = "nsg-web-subnet"
  location            = azurerm_resource_group.landing_zones.location
  resource_group_name = azurerm_resource_group.landing_zones.name

  security_rule {
    name                       = "allow-https-inbound"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "Internet"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "deny-all-inbound"
    priority                   = 4000
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  tags = azurerm_resource_group.landing_zones.tags
}

resource "azurerm_subnet_network_security_group_association" "web" {
  subnet_id                 = azurerm_subnet.web.id
  network_security_group_id = azurerm_network_security_group.web.id
}
```

### File: `phase2-networking/terraform/outputs.tf`

```hcl
output "hub_vnet_id"        { value = azurerm_virtual_network.hub.id }
output "app_spoke_vnet_id"  { value = azurerm_virtual_network.app_spoke.id }
output "data_spoke_vnet_id" { value = azurerm_virtual_network.data_spoke.id }
output "web_subnet_id"      { value = azurerm_subnet.web.id }
output "aks_subnet_id"      { value = azurerm_subnet.aks.id }
output "api_subnet_id"      { value = azurerm_subnet.api.id }
output "data_subnet_id"     { value = azurerm_subnet.data.id }
output "firewall_private_ip" { value = azurerm_firewall.hub.ip_configuration[0].private_ip_address }

output "sql_private_dns_zone_id" {
  value = azurerm_private_dns_zone.zones["privatelink.database.windows.net"].id
}
output "blob_private_dns_zone_id" {
  value = azurerm_private_dns_zone.zones["privatelink.blob.core.windows.net"].id
}
output "keyvault_private_dns_zone_id" {
  value = azurerm_private_dns_zone.zones["privatelink.vaultcore.azure.net"].id
}
```

### Deploy

```bash
cd phase2-networking/terraform

terraform init
terraform plan -var-file="terraform.tfvars" -out=tfplan
terraform apply tfplan
terraform output   # save these for Phase 3 and Phase 4
```

---

## Exam Checkpoints

- [ ] Traffic from App Spoke to Data Spoke goes through which resource? (Azure Firewall — because peering is non-transitive and the UDR routes 0.0.0.0/0 via the firewall)
- [ ] A storage account has a private endpoint. Someone can still access it via its public URL. Why? (The public access setting wasn't disabled. Private endpoint alone doesn't block public access — you must also set `publicNetworkAccess = Disabled`)
- [ ] What two settings must be configured as a pair for a spoke to use the hub's VPN Gateway?
- [ ] You need to connect 50+ VNets across 5 Azure regions. Hub-and-spoke is getting complex. What alternative should you consider?
- [ ] What is the minimum subnet size for `AzureFirewallSubnet`?
- [ ] What is the minimum subnet size for `GatewaySubnet`?
- [ ] ExpressRoute provides private connectivity. Does it provide encryption? (No — must add MACsec or IPsec overlay)
- [ ] NSG rules are applied at which two levels?
- [ ] You apply a Deny NSG rule at priority 200 and an Allow rule at priority 100 for the same traffic. Which wins?

---

## Next Step

Go to **[Phase 3 — Compute](../phase3-compute/README.md)** →

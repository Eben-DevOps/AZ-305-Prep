# AZ-305 Capstone Project — Contoso Health Enterprise Azure Architecture

> **Scenario:** You are the lead Azure Architect for **Contoso Health**, a mid-sized healthcare company migrating from on-premises to Azure. Every decision in this project maps directly to an AZ-305 exam domain.

---

## Repository Structure

```
az305-capstone/
├── README.md                        ← You are here
├── terraform-setup/
│   └── README.md                    ← Install & configure Terraform for Azure
├── phase1-governance/
│   ├── README.md                    ← Management Groups, Policy, RBAC, PIM, Monitor
│   └── terraform/                   ← Terraform configs for Phase 1
├── phase2-networking/
│   ├── README.md                    ← Hub-Spoke, Firewall, Private Endpoints
│   └── terraform/
├── phase3-compute/
│   ├── README.md                    ← App Service, AKS, APIM
│   └── terraform/
├── phase4-data/
│   ├── README.md                    ← SQL, Cosmos DB, Storage, Synapse
│   └── terraform/
├── phase5-bcdr/
│   ├── README.md                    ← Backup, ASR, Traffic Manager, Failover
│   └── terraform/
└── phase6-security/
    ├── README.md                    ← Key Vault, Defender, Sentinel, Policies
    └── terraform/
```

---

## AZ-305 Exam Domain Map

| Domain | Weight | Phases Covered |
|---|---|---|
| Design Identity, Governance & Monitoring | 25–30% | Phase 1, Phase 6 |
| Design Data Storage Solutions | 20–25% | Phase 4 |
| Design Business Continuity Solutions | 15–20% | Phase 5 |
| Design Infrastructure Solutions | 30–35% | Phase 2, Phase 3 |

---

## Project Architecture

```
Internet Users (patients, clinicians)
        │
        ▼
  Traffic Manager  ──────────────────────────┐
        │                                    │
  App Service (East US)              App Service (West US 2)
  Patient Portal                     DR replica
        │
  API Management (Premium)
        │
  ┌─────┴──────┐
  │            │
AKS Cluster   Azure Functions
Microservices  Event processing
  │            │
  └─────┬──────┘
        │
  ┌─────┴──────┐
  │            │
SQL Database  Cosmos DB
(patients)    (appointments)
        │
  Synapse Analytics
  (population health)
        │
  Power BI dashboards
```

**Hub-and-Spoke Networking:**
```
On-premises ──VPN/ER──► Hub VNet (Firewall, Gateway, Bastion)
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
        App Spoke VNet                 Data Spoke VNet
    (App Service, AKS, APIM)      (SQL, Cosmos, Storage)
```

---

## How to Work Through This Project

1. **Start with `terraform-setup/`** — get your local environment ready
2. **Work phases in order** — each phase builds on the previous
3. **Read the study notes first** — then deploy with Terraform
4. **Use the exam checkpoints** — they flag exactly what the exam tests
5. **Tear down between sessions** to control costs

---

## Cost Estimates

| Resource | Hourly | Notes |
|---|---|---|
| Azure Firewall | ~$1.25/hr | Delete between sessions |
| AKS (3× D4s_v5) | ~$0.58/hr | Scale to 0 when not studying |
| SQL Business Critical (8 vCore) | ~$3.20/hr | Use serverless for dev |
| App Service P2v3 | ~$0.20/hr | Fine to leave running |
| Cosmos DB (4000 RU/s) | ~$0.32/hr | Scale down to 400 RU/s for study |

**Recommended:** Set a $50/month budget alert in Azure Cost Management.

---

## Prerequisites

- [ ] Azure subscription (free trial or Visual Studio subscription)
- [ ] Terraform installed (`terraform -version`)
- [ ] Azure CLI installed (`az version`)
- [ ] Git installed (`git --version`)
- [ ] VS Code with Terraform extension (optional but helpful)

Start with **[terraform-setup/README.md](./terraform-setup/README.md)** →

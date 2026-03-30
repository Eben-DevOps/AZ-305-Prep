# Terraform Setup for Azure

> Get Terraform talking to Azure on your local machine. No pipelines, no CI/CD — just you, your terminal, and Azure.

---

## What You Will Set Up

```
Your Machine
├── Terraform CLI
├── Azure CLI (for authentication)
└── terraform/
    ├── main.tf          ← provider config
    ├── variables.tf     ← input variables
    ├── terraform.tfvars ← your actual values (gitignored)
    └── backend.tf       ← remote state in Azure Blob
```

State is stored in an **Azure Storage Account** so it persists across machines and sessions. This is the standard enterprise approach and what the exam expects you to understand.

---

## Step 1 — Install Terraform

### Windows (using winget)
```powershell
winget install HashiCorp.Terraform
terraform -version   # verify
```

### Windows (manual)
1. Download from [developer.hashicorp.com/terraform/downloads](https://developer.hashicorp.com/terraform/downloads)
2. Extract the `.exe` to `C:\terraform\`
3. Add `C:\terraform` to your PATH environment variable
4. Open a new terminal and run `terraform -version`

### macOS
```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
terraform -version
```

### Linux (Ubuntu/Debian)
```bash
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
terraform -version
```

---

## Step 2 — Install Azure CLI

### Windows
```powershell
winget install Microsoft.AzureCLI
# or download from: aka.ms/installazurecliwindows
```

### macOS
```bash
brew install azure-cli
```

### Linux
```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

**Verify:**
```bash
az version
```

---

## Step 3 — Authenticate to Azure

```bash
# Login interactively (opens browser)
az login

# Verify you're in the right subscription
az account show

# If you have multiple subscriptions, list and select
az account list --output table
az account set --subscription "<subscription-name-or-id>"

# Confirm the active subscription
az account show --query "{Name:name, ID:id, State:state}" --output table
```

> **Exam note:** Terraform uses your Azure CLI session for authentication when you use the `AzureRM` provider with `use_cli = true`. In production, a Service Principal or Managed Identity is used instead — you'll set that up in Phase 1.

---

## Step 4 — Create Remote State Storage

Terraform needs somewhere to store its state file. We create a dedicated Storage Account for this **before** running any Terraform.

```bash
# Variables — change these to match your setup
RESOURCE_GROUP="rg-tfstate"
STORAGE_ACCOUNT="sttfstatecontoso$(openssl rand -hex 4)"   # must be globally unique
CONTAINER="tfstate"
LOCATION="eastus"

# Create resource group
az group create \
  --name $RESOURCE_GROUP \
  --location $LOCATION

# Create storage account (locally redundant is fine for state)
az storage account create \
  --name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --sku Standard_LRS \
  --kind StorageV2 \
  --allow-blob-public-access false \
  --min-tls-version TLS1_2

# Create the blob container
az storage container create \
  --name $CONTAINER \
  --account-name $STORAGE_ACCOUNT

# Print the values you'll need for backend.tf
echo "storage_account_name: $STORAGE_ACCOUNT"
echo "container_name:        $CONTAINER"
echo "resource_group_name:   $RESOURCE_GROUP"
```

> **Tip:** Write down the storage account name — you will need it in every phase's `backend.tf`.

---

## Step 5 — Create a Service Principal (Optional but Recommended)

Using a Service Principal instead of your user account is better practice and mirrors how production deployments work.

```bash
# Create a service principal with Contributor on the subscription
az ad sp create-for-rbac \
  --name "sp-terraform-az305" \
  --role Contributor \
  --scopes /subscriptions/$(az account show --query id -o tsv)

# Output looks like:
# {
#   "appId": "xxxxxxxx-...",         ← ARM_CLIENT_ID
#   "displayName": "sp-terraform-az305",
#   "password": "xxxxxxxx-...",      ← ARM_CLIENT_SECRET
#   "tenant": "xxxxxxxx-..."         ← ARM_TENANT_ID
# }
```

Save these values. Then export them as environment variables (or add to your shell profile):

### Windows (PowerShell)
```powershell
$env:ARM_CLIENT_ID       = "your-app-id"
$env:ARM_CLIENT_SECRET   = "your-password"
$env:ARM_TENANT_ID       = "your-tenant"
$env:ARM_SUBSCRIPTION_ID = "your-subscription-id"
```

### macOS / Linux (Bash)
```bash
export ARM_CLIENT_ID="your-app-id"
export ARM_CLIENT_SECRET="your-password"
export ARM_TENANT_ID="your-tenant"
export ARM_SUBSCRIPTION_ID="your-subscription-id"
```

> **Security:** Never commit these values to Git. Use environment variables or a `.env` file that is listed in `.gitignore`.

---

## Step 6 — Project-Level Terraform Structure

Each phase folder has the same file layout:

```
phase1-governance/terraform/
├── main.tf           ← resources
├── variables.tf      ← variable declarations
├── terraform.tfvars  ← variable values (gitignored)
├── outputs.tf        ← output values
└── backend.tf        ← remote state config
```

### backend.tf (same template for every phase, change the `key`)

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "YOUR_STORAGE_ACCOUNT_NAME"   # from Step 4
    container_name       = "tfstate"
    key                  = "phase1-governance.tfstate"   # unique per phase
  }
}
```

### provider.tf (same for every phase)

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
  features {
    key_vault {
      purge_soft_delete_on_destroy    = false   # protect production state
      recover_soft_deleted_key_vaults = true
    }
    resource_group {
      prevent_deletion_if_contains_resources = false  # easier cleanup for study
    }
  }
}

provider "azuread" {}
```

### terraform.tfvars (create this in each phase — gitignored)

```hcl
subscription_id = "your-subscription-id"
location        = "eastus"
environment     = "prod"
cost_center     = "IT"
```

### .gitignore (add to repo root)

```
# Terraform state and secrets
**/.terraform/
**/*.tfstate
**/*.tfstate.backup
**/.terraform.lock.hcl
**/terraform.tfvars
**/*.tfvars
**/.env

# OS
.DS_Store
Thumbs.db
```

---

## Step 7 — Terraform Workflow (Core Commands)

You will use these same commands in every phase:

```bash
cd phase1-governance/terraform

# 1. Initialise — downloads providers, connects to remote state
terraform init

# 2. Validate — syntax check
terraform validate

# 3. Plan — preview what will be created/changed/destroyed
terraform plan -out=tfplan

# 4. Apply — deploy the plan
terraform apply tfplan

# 5. Show current state
terraform show

# 6. List all resources in state
terraform state list

# 7. Destroy everything in this phase (use with care)
terraform destroy
```

> **Study tip:** Always run `terraform plan` before `terraform apply` and read the output carefully. The exam tests your understanding of what Terraform does, not just that it works.

---

## Terraform Concepts to Know for AZ-305

The exam doesn't test Terraform directly, but understanding IaC concepts underpins many architecture questions:

| Concept | What It Means |
|---|---|
| **State file** | Terraform's record of what it has deployed. Stored remotely in Azure Blob for team use. |
| **Idempotent** | Running `apply` twice produces the same result — safe to re-run. |
| **Plan** | A dry-run showing adds, changes, and destroys before they happen. |
| **Backend** | Where state is stored. Azure Blob with versioning enabled is the Azure standard. |
| **Provider** | The plugin that knows how to talk to Azure (azurerm), Azure AD (azuread), etc. |
| **Module** | A reusable block of Terraform config — like a function. |
| **Remote state** | State stored in the cloud, enabling team collaboration and CI/CD. |
| **Workspace** | Separate state environments (dev, staging, prod) within one config. |
| **Data source** | Read existing Azure resources into Terraform without managing them. |

---

## Troubleshooting

### "Error: subscription not found"
```bash
az account show   # check you're logged in
az account set --subscription "<id>"
export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)
```

### "Error: A resource with the ID already exists"
The resource exists in Azure but not in Terraform state. Import it:
```bash
terraform import azurerm_resource_group.example /subscriptions/<sub-id>/resourceGroups/rg-name
```

### "Backend config changed"
```bash
terraform init -reconfigure
```

### Provider version mismatch
```bash
terraform init -upgrade
```

---

## Next Step

Go to **[Phase 1 — Governance](../phase1-governance/README.md)** →

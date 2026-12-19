# Azure Resource Group and Storage Account Module

This module creates an Azure Resource Group and Storage Account.

## Prerequisites

- Terraform >= 1.8.4
- Azure CLI
- Azure subscription

## Usage

```hcl
provider "azurerm" {
  features {}
}

module "resource_group_storage" {
  source  = "Khrystyna-tkach/resource-group-storage/azurerm"
  version = "1.0.0"

  resource_group_name      = "example-rg"
  location                 = "Sweden Central"
  storage_account_name     = "examplestorage58321"
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

The Storage Account name must be globally unique.

## Deployment

```bash
az login
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

## Cleanup

```bash
terraform destroy
```
<!-- @format -->

# Terraform Creating Infrastructure

# Install Terraform

brew tap hashicorp/tap

brew install hashicorp/tap/terraform

terraform --version

# Terraform Init

azurerm have to be one of the latest versions

```json
provider "azurerm" {
  version = "3.0.1"
}
```

terraform init

terraform apply

terraform destroy

terraform apply -auto-approve

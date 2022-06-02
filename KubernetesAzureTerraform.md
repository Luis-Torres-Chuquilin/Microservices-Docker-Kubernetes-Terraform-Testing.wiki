<!-- @format -->

# Kubernetes with Terraform - AZURE

To create a Kubernetes with Terraform first we need to create a service principal. We create it throw Azure CLI

# Azure CLI Service Principal

az account show
Output:

```json
{
  "environmentName": "AzureCloud",
  "homeTenantId": "66e44254-c0ce-4745-9255-907eee03faf6",
  "id": "0043e04a-84b8-437f-9f0b-b8e777c77b44",
  "isDefault": true,
  "managedByTenants": [],
  "name": "Azure subscription 1",
  "state": "Enabled",
  "tenantId": "66e44254-c0ce-4745-9255-907eee03faf6",
  "user": {
    "name": "Luis.Chuquilin@Student.Torrens.edu.au",
    "type": "user"
  }
}
```

az ad sp create-for-rbac --role="Contributor"-scopes="/subscriptions/<0043e04a-84b8-437f-9f0b-b8e777c77b44>"

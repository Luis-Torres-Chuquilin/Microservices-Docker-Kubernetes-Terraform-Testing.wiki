<!-- @format -->

# Install AZURE CLI

brew update && brew install azure-cli

az --version

# Authenticating with Azure

az login

az account show

az account list

# Kubernetes Version in Azure

az aks get-versions --location westus

az aks get-versions --location westus --output table

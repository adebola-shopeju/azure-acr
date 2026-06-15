# Lab 12 — Azure ACR Docker Image Management

## Registry Details
- **Name:** acrlab11193
- **SKU:** Basic
- **Login Server:** acrlab11193.azurecr.io
- **Region:** East US

## Tagging Strategy
Images were tagged using the format `<registry>/<app>:<version>`
e.g. `acrlab11193.azurecr.io/myapp:v3.0`
Versioning (v1.0, v2.0, v3.0) was used to track iterative builds.

## RBAC Roles Assigned
- **Role:** AcrPush
- **Assigned to:** Signed-in user (pelumishopeju@yahoo.com)
- **Scope:** acrlab11193 registry only

## Deployment
App was deployed to Azure Container Instances (ACI) at:
http://myapp-aci-lab12.eastus.azurecontainer.io:5000

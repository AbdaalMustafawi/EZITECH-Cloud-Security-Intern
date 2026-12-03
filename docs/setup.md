# Project Setup – Azure Storage

This document provides the setup instructions and configuration details for the Azure Storage project.

## 1. Install and Configure Azure CLI

First, I registered for an **Azure for Students** account. After that, I installed the Azure CLI to manage Azure resources and create a storage account.

### Verify Azure CLI Installation

```powershell
az --version
```

### Log in to Azure

```powershell
az login --use-device-code
```

### Check the Active Subscription

```powershell
az account show
```

**Result:** Successfully installed Azure CLI and connected to my Azure for Students subscription.

## 2. Create a Resource Group

Before creating the storage account, I created a resource group to organize and manage all project-related Azure resources.

**Azure Region:** `Central India`

### Create Resource Group

```powershell
az group create --name ezitech-cloud-intern --location centralindia
```

### Verify Resource Group Creation

```powershell
az group show --name ezitech-cloud-intern --output table
```

**Result:** Successfully created the resource group `ezitech-cloud-intern` in the Central India region.

## 3. Create an Azure Storage Account

After creating the resource group, I created an Azure Storage Account within it.

**Storage Account Name:** `ezitechdeliverylogs2026`

### Create Storage Account

```powershell
az storage account create `
  --name ezitechdeliverylogs2026 `
  --resource-group ezitech-cloud-intern `
  --location centralindia `
  --sku Standard_LRS
```

**Result:** Successfully created the Azure Storage Account using Standard Locally Redundant Storage (Standard_LRS).

## 4. Create a Blob Container

Next, I created a Blob Container inside the storage account to store project files and delivery logs.

**Container Name:** `delivery-logs`

### Create Blob Container

```powershell
az storage container create `
  --name delivery-logs `
  --account-name ezitechdeliverylogs2026 `
  --auth-mode login
```

**Result:** Successfully created the `delivery-logs` container.

## 5. Configure Storage Logging

I enabled Azure Storage logging to monitor storage operations and maintain records of the following activities:

- **Read:** Monitors read operations.
- **Write:** Monitors write operations.
- **Delete:** Monitors delete operations.

Logging was configured to help monitor storage activity and support security auditing.

**Result:** Successfully enabled storage logging for the project.

*Screenshot: Storage logging configuration is attached for verification.*

## 6. Create and Configure GitHub Repository

Finally, I created a GitHub repository to maintain the project files, scripts, and documentation.

The repository was organized using the recommended folder structure and project files.

**Result:** Successfully created the GitHub repository and uploaded the initial project files.

---

## Project Setup Summary

The initial Azure Storage environment was successfully configured with the following resources:

| Resource | Name / Configuration |
|---|---|
| Azure Subscription | Azure for Students |
| Resource Group | `ezitech-cloud-intern` |
| Region | Central India |
| Storage Account | `ezitechdeliverylogs2026` |
| Blob Container | `delivery-logs` |
| Storage Logging | Read, Write, Delete |
| GitHub Repository | Created and configured |

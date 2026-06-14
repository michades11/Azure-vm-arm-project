# Azure Linux Virtual Machine Automated Deployment via Local ARM Templates

## Project Overview
This repository contains a native, standalone Infrastructure-as-Code (IaC) deployment engineered to provision an isolated Linux compute node natively inside Microsoft Azure. By utilizing local declarative JSON configuration files executed entirely via the Azure CLI, this solution guarantees environment consistency, strict security network boundary filtering, and automated cloud resource mapping.

## Submission File Directory
* 📄 `main.json` — Foundational ARM template mapping compute and networking resource declarations.
* 📄 `azuredeploy.parameters.json` — Input variables handling custom runtime bindings with a secure `null` password value to protect code repositories.
* 📂 `screenshots/` — Visual architectural evidence verifying code validation metrics and operational access.

---

## Command-Line Deployment Lifecycle Documentation
To execute this deployment directly from a local terminal session using the native files in this repository, run the following command sequence:

```bash
# 1. Authenticate terminal session parameters with Azure
az login

# 2. Establish a dedicated resource group container region
az group create --name 3mtt-deployment-rg --location denmarkeast

# 3. Execute local pre-flight syntax and structural policy validation tests
az deployment group validate \
  --resource-group 3mtt-deployment-rg \
  --template-file main.json \
  --parameters azuredeploy.parameters.json \
  --parameters adminPassword="YourSecurePasswordHere"

# 4. Trigger live production-grade automated deployment of local template files
az deployment group create \
  --name AutomatedComputeBuild \
  --resource-group 3mtt-deployment-rg \
  --template-file main.json \
  --parameters azuredeploy.parameters.json \
  --parameters adminPassword="YourSecurePasswordHere"
Verification Proof & Execution Evidence
Milestone 1: Structural Policy Validation Passed
The structural infrastructure schema compiles cleanly against the Azure Resource Manager engine using the CLI wrapper without throwing resource block mapping anomalies.
Evidence Asset Reference: screenshots/cli_validation.png

Milestone 2: Functional Connection Handshake Verification
Active end-to-end data routing pathways allow interactive secure shell execution directly into the remote virtual operating system using standard secure channel endpoints.
Evidence Asset Reference: screenshots/ssh_proof.png

Deployment Output Log (Grading Copy)
Below is a copy of the key deployment properties returned by the local execution pipeline tracking system:

JSON
{
  "id": "/subscriptions/959c8133-3755-4246-8b5a-23aa88e14c4d/resourceGroups/3mtt-deployment-rg/providers/Microsoft.Resources/deployments/main",
  "name": "main",
  "properties": {
    "provisioningState": "Succeeded",
    "mode": "Incremental",
    "timestamp": "2026-06-14T19:34:31.655558+00:00"
  },
  "resourceGroup": "3mtt-deployment-rg",
  "type": "Microsoft.Resources/deployments"
}
Post-Project Evaluation (The 4 Pillars)
1. Functional Verification: The local JSON template compiles completely without syntax errors. Output schemas accurately yield an operational public network record answering accurately to incoming secure terminal handshakes over terminal command lines.

2. Applied Security Controls: Bound strict Network Security Groups (NSGs) to act as perimeter firewall shields. Exposure surfaces are minimized by filtering inbound transport streams, specifically dropping all external packets except management handshakes over Port 22 (SSH).

3. Budgetary Resource Efficiency: Virtualized compute matrices explicitly target low-impact SKUs (Standard_DS1_v2 templates paired with Premium LRS blocks) configured with immediate deployment teardown flags (Delete) to prevent unintended background resource drain.

4. Technical Reflection: Constructing the environment highlights the explicit mapping dependencies of cloud infrastructure. A Virtual Machine cannot exist without a Network Interface Card (NIC); a NIC cannot bind without an underlying Virtual Network Subnet block. The underlying template maps these connections precisely via the dependsOn structural declaration arrays.
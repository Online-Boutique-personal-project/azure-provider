# Azure Hands-on Labs

These labs focus on working in the Azure portal. Each lab describes a scenario, the resources to create, and completion criteria; you choose how to carry it out. When finished, share the resource group and resource names so they can be checked with Azure CLI. Do not share passwords, tokens, or secrets in chat.

## How to work through the labs

1. Read the task and prerequisites, then complete it in the [Azure portal](https://portal.azure.com/).
2. Use an Azure for Students subscription and a separate resource group for each lab. Choose a supported region and SKU, and check pricing before creating resources. Stop and report back if the subscription or quota does not support the task.
3. Share the resource group and resource names when done. If an appropriately authenticated Azure CLI session is available, the reviewer will verify the subscription and run the read-only commands in the lab. Results will be marked PASS, FAIL, or INSUFFICIENT PERMISSIONS with evidence. An access error does not mean the resource was configured incorrectly.
4. After verification, review the resources in the resource group and delete the lab group yourself in the portal. Some services have soft delete or resources outside the group; check each lab's cleanup notes.

Check the selected subscription with `az account show --output table`. If you have multiple subscriptions, select the right one with `az account set --subscription <subscription-id>`. You do not need to share the ID in chat. Do not run a deletion command provided by someone else until you have checked its scope.

## Core learning path

| Lab | Topic | Prerequisites |
|---|---|---|
| [01](labs/01-resource-group.md) | Resource groups, tags, and locks | None |
| [02](labs/02-storage.md) | Storage account and blob | None |
| [03](labs/03-app-service.md) | App Service | None |
| [04](labs/04-key-vault.md) | Key Vault and managed identity | Lab 03 resources must still exist |
| [05](labs/05-monitor.md) | Azure Monitor and alerts | Lab 03 resources must still exist |
| [06](labs/06-bicep.md) | Bicep and deployments | Azure CLI and Bicep |

These are hands-on exercises designed around the goals you described. I could not cross-check every item against the AZ-401 list because the reference page was unavailable. You do not need to create an Azure DevOps organization.

## Additional labs based on the AZ-400 list

| Lab | Topic | Prerequisites |
|---|---|---|
| [07](labs/07-container-apps.md) | Deploying to Azure Container Apps | None |
| [08](labs/08-app-configuration.md) | Azure App Configuration and feature flags | None |
| [09](labs/09-load-testing.md) | Azure Load Testing against your endpoint | Lab 03 or 07 resources must still exist |
| [10](labs/10-github-deployment.md) | Deploying App Service with GitHub Actions | GitHub and Lab 03 |

These labs provide tasks, hints, and references, but do not give click-by-click instructions. If you are unsure how to proceed, start with the Hints section. If you encounter an error, share the step and a redacted error message. Verification commands are suggestions, not an automated grading script; they may not prove every criterion if the required permissions or evidence are unavailable.

## Capstone project

Read the [Azure Lab Store design](AZURE-PROJECT.md) for the stages, permission matrix, and security requirements. It is a project design, not yet a complete sequence of lab instructions or a deployed application. The current labs have not yet been converted into a complete end-to-end project.

## Online Boutique on Azure

Start with [Online Boutique on Azure](online-boutique-labs/README.md). The labs cover foundations, networking, identity, Terraform, GitHub Actions, AKS, and troubleshooting, using the `../microservices-demo` repository.

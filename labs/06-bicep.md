# Lab 06 — Deploying Azure Resources with Bicep

**Time:** 60–90 minutes. **Goal:** Create repeatable resources and inspect deployment history.

## Scenario

The team wants to recreate a storage account without entering every field in the portal. This lab uses the CLI because the goal is to practice infrastructure as code.

## Requirements

- Create resource group `rg-azurelab-06`. Write a Bicep file that deploys a StorageV2, Standard_LRS account in the resource group's region. Make the account name a valid, unique parameter.
- Disable anonymous blob access, require HTTPS, and add tag `project=azure-labs` to the storage account.
- Run `az deployment group what-if` to review changes, then `az deployment group create` with deployment name `lab06`. Inspect deployment history in the portal and explain the difference between a template, parameters, and a deployment.
- Run the deployment again with the same inputs and observe the changes. Do not use a secret as a parameter.

Example command structure (replace the file name and parameter with yours):

~~~bash
az deployment group what-if --resource-group rg-azurelab-06 --template-file main.bicep --parameters storageName=<account-name>
az deployment group create --resource-group rg-azurelab-06 --name lab06 --template-file main.bicep --parameters storageName=<account-name>
~~~

## Verification

Share the resource group and storage account names. The reviewer will use `az deployment group show -g <group> -n lab06` to check provisioning state and `az storage account show -g <group> -n <account>` to check SKU, kind, tag, HTTPS, and anonymous access. The Bicep source and the second run are needed to verify the source and repeatability criteria; one successful deployment is not enough.

## Questions

1. What can `what-if` reveal before deployment?
2. Why does one successful deployment not guarantee that later runs will make no changes?

## Cleanup

Delete the group after verification and keep the Bicep source locally if you want to continue learning. Do not store important data in the lab account.

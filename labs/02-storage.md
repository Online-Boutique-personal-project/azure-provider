# Lab 02 — Storage Accounts and Blobs

**Time:** 45–60 minutes. **Goal:** Distinguish an account, container, and blob, and authenticate with Entra ID.

## Scenario

The team needs to store a sample report in private storage and prevent anonymous blob access.

## Requirements

- Create resource group `rg-azurelab-02` and a StorageV2, Standard, LRS storage account. The account name must be globally unique in Azure.
- Configure the account to require HTTPS and disable anonymous blob access at the account level.
- Create a private container named `reports`. Upload a non-sensitive text file named `hello.txt` containing `Azure lab 02`.
- In the portal, use Microsoft Entra ID authentication to access the data. If access is denied, investigate data-plane RBAC and grant an appropriate role if you are authorized. Do not use an account key to complete this lab.

## Verification

Share the resource group and storage account names. Check the account with `az storage account show -g <group> -n <account>`, the container with `az storage container show --account-name <account> --name reports --auth-mode login`, and the blob with `az storage blob show --account-name <account> --container-name reports --name hello.txt --auth-mode login`. Reading content requires data permissions; missing permissions or network restrictions will be reported as not checked. Do not print secrets or keys. The blob's existence does not prove its contents if they cannot be read.

## Questions

1. How does permission to manage a storage account differ from permission to read blobs?
2. What changes when anonymous access is disabled?

## Cleanup

Delete the resource group after verification. Deleting the blob also deletes your data, so use only sample data. Check soft-delete settings if enabled.

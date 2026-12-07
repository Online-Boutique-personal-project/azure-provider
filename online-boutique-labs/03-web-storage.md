# Lab 03 — Web App and Blob Access with Managed Identity

**Time:** 90–150 minutes. **Prerequisite:** Lab 01. **Cost:** App Service plan, Storage, and requests; check SKU pricing before creation.

## Scenario

You need a small web app that reads a sample file from Blob Storage without storing a storage key. Online Boutique does not include this feature; this lab uses a separate sample app and does not assume the repository's frontend already integrates with Storage.

## Requirements

1. Create a StorageV2 Standard LRS account, require HTTPS, disable anonymous blob access, and create a private container named `lab-content`. Upload a file named `welcome.txt` containing synthetic content.
2. Create an App Service Linux app with a suitable runtime and SKU. Enable a system-assigned managed identity and HTTPS only.
3. Assign the identity the `Storage Blob Data Reader` role at the container scope if available. In a sample app of your own, use Azure Identity and the Blob SDK to read `welcome.txt` with managed identity; have the endpoint return the sample content. Do not use an access key, connection string, or SAS in source/settings.
4. Test the endpoint and verify anonymous access to the blob is denied. If you do not yet have app source, create a small app using the Azure SDK documentation; keep its source separate and do not modify the Online Boutique repository unless asked.

## Hints

Portal → Storage account → Data storage → Containers; App Service → Identity → System assigned; Storage container → Access Control (IAM). Role assignments may take time to propagate. The app can use `DefaultAzureCredential` or an appropriate managed identity credential; check the SDK and runtime version. See [Authorize Blob access with managed identity](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory).

## Verification

Read resource configuration, identity, and direct/inherited role assignments with Azure CLI. Test the HTTP endpoint and anonymous blob access with a request that has no credentials. The correct role does not prove the code actually uses the identity; inspect source/configuration and runtime evidence. If source or data-plane access cannot be inspected, mark that criterion NOT CHECKED.

## Troubleshooting and cleanup

For 403, inspect the identity, data-plane scope/role, network restrictions, and role propagation delay. For 500, inspect logs after redacting secrets. When finished, delete the App Service plan, app, Storage, and lab-specific role assignment; the sample data will be deleted.

## Hints by level

- Start with a small app in a language you know, with a `/health` endpoint and an endpoint that reads `welcome.txt`. Test locally with synthetic data first.
- Separate the work into three steps: grant the identity access, configure the non-sensitive account/container/blob names, then call the Blob SDK from code. Find the [Azure Identity guide for Python](https://learn.microsoft.com/en-us/azure/developer/python/sdk/authentication/azure-hosted-apps) or documentation for your chosen language. A connection string is not needed.
- For 403, verify the principal ID, data-plane role, and scope; wait for propagation and then inspect networking. For 500, inspect logs after redacting secrets. The default App Service page does not prove your app was deployed.

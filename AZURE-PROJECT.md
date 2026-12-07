# Practice Project: Azure Lab Store

Build a sample storefront and operate it on Azure one component at a time. Use the portal for most tasks; use files and CLI for Bicep and GitHub Actions. This document is a **project design and security criteria**, not a complete set of lab instructions or a deployed application. Labs 01–10 are standalone exercises and should not be assumed to meet every criterion below.

## Target architecture

User → HTTPS → App Service → App Configuration, Key Vault, and Storage. App Service uses a managed identity. GitHub Actions deploys through OIDC using a separate deployment identity. Azure Monitor observes the application; Azure Load Testing runs only against your endpoint. Bicep manages infrastructure after you understand the resources in the portal.

Use synthetic data, a dedicated lab resource group, and a budget/alert to monitor costs. A budget alert does not automatically stop spending. Check SKU, quota, pricing, and subscription support before each stage. Do not design this system to hold real data.

## Stages and completion criteria

1. **Foundation:** resource group, tags, budget alert, and understanding subscription and scope. Confirm resources belong to the dedicated group and configure a cost alert. Lab 01 is a reference; remove the lock before cleanup.
2. **Application:** deploy a sample app to App Service; require HTTPS, provide a health endpoint, and do not expose sensitive data or stack traces to users. Check the endpoint, TLS, runtime, and HTTPS settings in Azure; confirm logs contain no secrets.
3. **Data and configuration:** store synthetic files in Storage; disable anonymous blob access and require HTTPS. The app uses Entra ID and a managed identity to read the data. Store a feature flag in App Configuration that changes a visible app behavior; the app reads it using its identity. Verify both the configuration and the behavior when the flag is toggled, and confirm anonymous blob access is denied where possible.
4. **Key Vault:** use a synthetic secret only when practicing a service credential that does not support Entra ID. Never put the secret in code, logs, or HTTP responses. The app accesses a Key Vault reference through its managed identity. Check the role, scope, and reference resolution status without reading the secret value. Use App Configuration for ordinary settings.
5. **Monitoring and load:** configure Application Insights/Azure Monitor; inspect logs, metrics, and alerts. Ensure logs contain no sensitive data and choose retention with cost in mind. Run a small load test against your endpoint; review run status, errors, and latency. Do not infer maximum capacity from a small test.
6. **Infrastructure as code:** recreate suitable resources with Bicep and review what-if output before deployment. Never put secrets in templates, parameters, or outputs. Verify the deployment and actual resource state. Do not let IaC delete existing resources unexpectedly.
7. **CI/CD:** GitHub Actions builds and deploys through OIDC, with federated credentials restricted to the repository and branch or environment. Give the workflow minimal GitHub permissions and separate deployment identity from runtime identity. Check the workflow run, RBAC, and deployed version. Pin actions to full commit SHAs and review updates regularly.
8. **Extension:** move the application to Container Apps for comparison when appropriate. Design identity, ingress, secrets, and observability separately for that environment; create resources only after checking cost and quota.

## Proposed permission matrix

| Principal | Need | Proposed role / scope |
|---|---|---|
| App Service managed identity | Read sample blobs | Storage Blob Data Reader on the container if appropriate and supported; no write access |
| App Service managed identity | Read configuration and flags | App Configuration Data Reader on the store |
| App Service managed identity | Read a required secret | Key Vault Secrets User on a vault dedicated to the lab; check other secrets first because this role can read secrets within its scope |
| GitHub deployment identity | Deploy the app | Consider Websites Contributor at the web app scope for the specific deployment flow; verify actual requirements, which may include other permissions. Do not grant subscription-wide Contributor by default |
| Reviewer | Read configuration and evidence | Reader at the required resource/group scope; some data-plane, role assignment, or Entra details may require additional read permissions. No access to secret values is needed |
| Setup operator | Create resources and role assignments | Appropriate management permissions at the lab scope; role-assignment permissions are sensitive and should be granted separately only when needed. Do not use the deployment identity to grant itself permissions |

Grant the minimum role needed for each task, check inherited roles from the subscription/group, and remove temporary permissions afterward. Reader on the control plane does not grant access to blobs or other data. The exact scope and permissions depend on the task; investigate insufficient permissions instead of granting Owner.

## Security checks

- Check identity and role assignments on each resource **and inherited scopes**. Do not claim least privilege merely because one expected role is present.
- Check HTTPS, public access, and data-plane permissions. Use managed identity for Key Vault and Storage access. A public endpoint with RBAC still has a public network exposure. Private endpoints/network isolation are advanced steps that require VNet, DNS, and additional cost; do not claim the default lab is production-ready.
- Verify that the feature flag changes app behavior, the Key Vault reference resolves, and the app does not expose secrets. Check the repository and logs for secrets without printing sensitive values in the report.
- For OIDC, verify issuer, audience, and subject are restricted to the correct repository/ref or environment; confirm there is no long-lived client secret and review branch/environment protections. Verify a workflow run actually deployed the observed version.
- Mark each criterion PASS, FAIL, or NOT CHECKED. Lack of permission is not a resource failure. Verify only with an appropriate Azure/GitHub session; never ask someone to send credentials in chat.

## References

- [App Service Key Vault references](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references)
- [Managed identity with App Configuration](https://learn.microsoft.com/en-us/azure/azure-app-configuration/howto-integrate-azure-managed-service-identity)
- [OIDC from GitHub to Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect)
- [AZ-400 lab list](https://msfthub.com/certs/labs/azure/az-400/)

## Cleanup

Before deleting a lab resource group, verify the subscription, scope, and resource list. Check for resources outside the group, app registrations, federated credentials, role assignments, GitHub secrets/variables, and soft-deleted vaults; remove only items created for the lab that are no longer needed. Do not automatically purge a vault.

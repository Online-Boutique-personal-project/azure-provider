# Lab 04 — Key Vault and Managed Identity

**Time:** 60–90 minutes. **Prerequisite:** Lab 03. **Goal:** Access a secret using the web app's identity.

## Scenario

The application needs a configuration value, but the team does not want to put the value directly in application settings.

## Requirements

- In `rg-azurelab-03`, create a uniquely named Key Vault using the Azure RBAC permission model. Create a sample secret named `lab-message` with a non-sensitive value.
- Enable a system-assigned managed identity on the Lab 03 web app. Grant that identity an appropriate role to read secrets at the Key Vault scope. Creating the secret or role assignment requires the corresponding permissions; if you lack them, record the error.
- Add application setting `LAB_MESSAGE` as a Key Vault reference to the secret. In the portal, check whether the reference has resolved. Do not share the actual value in chat.

## Verification

Share the web app, vault, and resource group names. The reviewer will use `az webapp identity show`, `az keyvault show`, and `az role assignment list --assignee-object-id <principal-id> --scope <vault-resource-id>` to compare the principal, role, and scope. Use `az webapp config appsettings list` filtered to `LAB_MESSAGE` to inspect the reference without listing other settings. Check resolution status in the portal or a supported API; a reference and role assignment alone do not prove that the secret resolved. Do not read or print the secret value.

## Questions

1. How does a managed identity differ from a service principal with a client secret?
2. Why might a newly created role assignment take time to become effective?

## Cleanup

Keep the group for Lab 05 if you are continuing. When the group is deleted, the Key Vault may remain soft-deleted. Review retention and purge protection before deciding whether permanent deletion is appropriate. Do not purge vaults outside the lab.

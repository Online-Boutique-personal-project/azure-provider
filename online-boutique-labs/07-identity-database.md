# Lab 07 — Workload Identity, Key Vault, and a Database

**Time:** 2–3 hours. **Prerequisites:** AKS Lab 05; role assignments and federated credentials require appropriate permissions. **Cost:** Key Vault, database, and optional private DNS/networking.

## Scenario

Give a Kubernetes workload its own Azure identity and explore how to integrate a real database.

## Requirements

1. Enable the AKS OIDC issuer and Workload Identity. Create a user-assigned identity and federated credential matching the issuer, namespace, and Kubernetes ServiceAccount. Attach the required ServiceAccount and label to the workload. Do not create a service-principal client secret for a Pod.
2. Create a Key Vault dedicated to the lab using the Azure RBAC model; add a **synthetic** secret. Grant the workload identity the required read permission at the scope of the vault dedicated to the lab, and inspect inherited permissions. Use a demo workload or existing app code with the Azure SDK to read the secret. Do not print its contents to logs, HTTP, or the terminal. Verify success using a status or marker that does not contain the secret.
3. Optional, after checking the cost: create an Azure Database supported by your subscription, with appropriate network restrictions and authentication. If using a private endpoint/VNet integration, create and verify the related private DNS/network setup. Connect a demo app and test with synthetic data. The original Online Boutique uses Redis for cart; do not assume it already supports Azure SQL/PostgreSQL without modifying it or selecting a compatible app.
4. Document the roles of Workload Identity and Key Vault CSI. You can use the SDK through Workload Identity or mount a secret with CSI; choose one flow and verify it. Never use a real secret in this lab.

## Hints

[AKS Workload Identity](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview) explains ServiceAccount mapping and federated credentials. Check issuer/subject/audience, ServiceAccount annotations, Pod labels, and roles. For 403, inspect RBAC, networking, and propagation delay. A private endpoint does not automatically configure DNS correctly for every network.

## Verification

Use Azure CLI/API to inspect the issuer, identity, federated credential, vault, networking, and roles. Use Kubernetes to inspect the ServiceAccount, Pod spec, and status. Confirm success using a marker that does not expose the secret. For a database, check networking/DNS and the result of a synthetic-data query if authorized. Identity configuration alone does not prove that a workload used the identity; runtime evidence is required.

## Cleanup

Delete the workload, dedicated role assignment, and federated credential. Delete the database and private endpoints/DNS when no longer needed, after confirming they are not shared. Key Vault may use soft delete/purge protection; do not purge automatically.

## Required addition — identity boundaries

Record the mapping: namespace + Kubernetes ServiceAccount → federated credential subject/audience → user-assigned identity → role + scope. Give each workload its own identity as needed; do not use the kubelet identity to read secrets. Inspect inherited roles; the lab vault should contain only synthetic secrets. Assigning `Key Vault Secrets User` at the vault scope permits reading every secret in that vault, so use a dedicated vault and record the scope. If finer separation is required, design and verify the role/scope according to Azure documentation.

Check vault/database connectivity and DNS: RBAC does not make a public endpoint private. If using a private endpoint, verify DNS from the workload, routes, and public-access policy. Prove success with a marker that does not expose the secret, and prove that an identity without permission is denied. Distinguish network failures from authorization failures.

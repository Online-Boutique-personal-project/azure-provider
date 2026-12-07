# Lab 04 — Terraform, Remote State, and GitHub Actions

**Time:** 2–3 hours. **Prerequisites:** Lab 01 and a GitHub repository you own; the portal labs help explain the resources. **Cost:** State storage, ACR, and resources you create; review estimates before applying.

## Scenario

The team wants repeatable infrastructure, reviewed changes before deployment, and OIDC instead of long-lived client secrets.

## Requirements

1. Create a dedicated state storage account and private container, require HTTPS, and disable anonymous access. Document how the backend is bootstrapped and its lifecycle. State may contain secrets: do not commit state, plans containing sensitive data, `.terraform/`, credentials, or kubeconfig.
2. Create Terraform code in a separate Azure workspace/repository. Create a dedicated infrastructure group, VNet/subnets, and ACR. Use appropriate variables/outputs and controlled Terraform/provider versions. Do not manage the same resource with two states at once.
3. Run `terraform fmt -check`, `init`, `validate`, and `plan`. Review the plan, apply only after understanding the changes, run plan again, and explain drift/no changes. Use Microsoft Entra ID/OIDC for the remote backend if the environment supports it; do not hardcode an access key.
4. In GitHub Actions, run fmt, validate, and plan on pull requests; allow apply only after merge to main. Use an environment with approval if available; restrict the OIDC subject to the repository and ref/environment. Do not give untrusted fork pull requests access to sensitive Azure permissions. State read access is often broader than read-only because state is sensitive; protect plan output/artifacts.
5. Separate PR and apply identities when their permissions differ. Give apply only the permissions needed for resources and do not let it modify its own role assignments. If permissions are insufficient, document where an administrator is needed instead of granting Owner.

## Hints

The [Terraform azurerm backend](https://developer.hashicorp.com/terraform/language/backend/azurerm) documents the backend and Entra/OIDC; [Azure OIDC](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect) explains federated identities. Verify credential mode, Blob data-plane permissions for the backend, state locking, scope, and branch protection. Never run apply from a pull request.

## Verification

Inspect the code, backend configuration for secrets, plan, state access, and roles. In GitHub, check workflow triggers, `permissions`, federated subject, and PR/main runs. If you cannot access the repository, verify the Azure resource separately and mark GitHub NOT CHECKED. Azure CLI can verify resources but cannot prove they were created by the intended workflow.

## Cleanup

Review the destroy plan first; destroy only resources managed by the state. Keep the backend until the state is safely handled; check locks and backups according to policy, then delete the backend if it was created only for this lab. Clean up app registrations, federated credentials, and role assignments outside the group.

## Required addition — identity, state, and pull requests

Before starting, complete the [permission matrix](ARCHITECTURE-AND-PERMISSIONS.md) for the actual principals: bootstrap, plan, apply, and build. For the backend, record group/account/container, owner, OIDC/Entra setup, data-plane role, and locking. Confirm backup/restore before using data that must be retained; consider disabling Shared Key after confirming all tools use Entra. For a locked plan, Azure control-plane Reader alone is insufficient for the state lease; backend permissions are sensitive and must be checked separately.

Untrusted pull requests should run offline checks only; do not give them OIDC or state access. Internal pull requests may run plan only after the code and repository policy have been reviewed; plan output may contain secrets. Clearly identify where plan runs, who approves it, which job has `id-token` permission, and ensure apply occurs only after merge with environment approval where supported. Pin actions by SHA; test permissions and do not use `pull_request_target` to run pull-request code with credentials.

**Additional verification criteria:** compare federated subject, role, and inherited scope; verify state locking and backend permissions, and confirm out-of-policy PRs receive no credentials. Confirm the plan does not apply and the apply workflow runs only under the intended conditions. If GitHub/backend access is unavailable, mark NOT CHECKED.

## Hints by level

- Draw two layers: a separate backend bootstrap and the lab stack. Create the backend in the portal before configuring the Terraform backend; record its container, Entra permissions, and lifecycle. Do not put the backend inside the stack that will be destroyed.
- First write Terraform for only a resource group and VNet in a new stack. Add ACR after you understand the plan. If a resource was created manually, choose a reviewed import or create a new group; do not blindly declare a duplicate and apply.
- Run offline fmt/validate checks on pull requests before adding OIDC plan. Compare the repository, ref/environment, and audience with the federated credential; create separate plan/apply identities and verify backend/state-lock permissions. Never share state, plans, or tokens in chat.

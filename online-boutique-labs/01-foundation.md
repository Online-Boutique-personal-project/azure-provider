# Lab 01 — Resource Group, Costs, and RBAC

**Time:** 60–90 minutes. **Prerequisite:** Lab 00. **Cost:** Check pricing; a resource group and tags typically do not represent compute charges.

## Scenario

Set up an isolated scope and a read-only reviewer before the team deploys infrastructure.

## Requirements

1. In the portal, confirm the correct subscription, create `rg-ob-lab` in your chosen region, and add the three tags listed in the README.
2. In Cost Management, create a budget appropriate for your available credit. Choose a valid scope and, if the interface allows, configure alerts at 50%, 80%, and 100% to your own email. Record the budget scope, period, and amount; do not share your email or personal ID with the reviewer.
3. Inspect the resource group's IAM. If you have the required permission, choose a separate reviewer principal that you control and assign Reader at the `rg-ob-lab` scope. If you have no separate principal or cannot create role assignments, record that and stop the RBAC criterion. Do not assign Owner or Contributor to fix a read-access problem.
4. Use the CLI to inspect the group, tags, and resource list. Answer: who can create resources? Can Reader access blob contents?

## Hints

Portal: Resource groups → Create → Tags; Cost Management + Billing → Budgets; Resource group → Access control (IAM) → Role assignments. Budgets depend on billing permissions and scope. Compare direct roles with inherited subscription roles; a user who already has a broad role may have more access than Reader. Data-plane permissions are separate.

~~~bash
AZURE_CONFIG_DIR=../azure-X/.azure-cli az group show -n rg-ob-lab --query '{name:name,location:location,tags:tags}' -o json
~~~

Adjust `AZURE_CONFIG_DIR` for your current location, or use your terminal's default configuration.

## Verification

PASS if the group and tags match; the budget has the correct scope, period, and thresholds; and the assignment specifies the intended principal, Reader role, and group scope. Check inherited roles too. Do not claim full effective-permission coverage if you cannot inspect group membership, deny assignments, or conditions. The budget email and principal do not need to be disclosed in your report. If billing or RBAC cannot be inspected, mark NOT CHECKED.

## Troubleshooting and cleanup

If you cannot create a budget, check the selected subscription, scope, billing permissions, and service availability; do not grant broad permissions to yourself. Keep the group for later labs. At the end of the project, remove any budget/assignment whose lifecycle is outside the resource group.

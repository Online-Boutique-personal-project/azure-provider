# Lab 01 — Resource Groups, Tags, and Resource Locks

**Time:** 30–45 minutes. **Goal:** Understand resource group scope, metadata, and deletion protection.

## Scenario

You are setting up an isolated space for a learning project. The team needs to identify project costs and reduce the chance of deleting the wrong resource group.

## Requirements

- Create resource group `rg-azurelab-01` in the Students subscription, using an allowed region.
- Add these tags to the resource group: `project=azure-labs`, `environment=lab`, `owner=student`.
- Add a **CanNotDelete** lock named `protect-lab` to the resource group.
- In the portal, inspect the resource group, tags, and lock. Explain why a lock does not replace RBAC permissions.

## Verification

Share the resource group name and confirm when you are done. The reviewer will use `az group show -n rg-azurelab-01` and `az lock list --resource-group rg-azurelab-01` to verify the subscription, tags, and lock scope. If the lock cannot be inspected due to missing permissions, that will be reported separately.

## Questions

1. Are resource group tags automatically applied to every resource inside it?
2. Does a CanNotDelete lock allow resources to be modified? What happens when you delete the group?

## Cleanup

In the portal, remove the lock first, then verify the group name and delete the group. If you continue with other labs, use a separate group for each one.

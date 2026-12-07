# Lab 07 — Deploying Azure Container Apps

**Time:** 60–90 minutes. **Goal:** Understand a container app, environment, revision, and ingress. **Preparation:** An active subscription, permission to create a resource group and resources, and a region that supports Container Apps. Check pricing before creating resources, especially for the environment and log workspace.

## Scenario and requirements

The development team wants to run a web container with a public endpoint, update its version, and scale to zero when there is no traffic.

1. Create resource group `rg-azurelab-07` and a Container Apps environment in a supported region.
2. Create container app `lab-web` using the Azure Container Apps quickstart image shown in the portal. Enable external ingress, set the correct target port for the image, and set minimum replicas to 0 and maximum replicas to 2 if the SKU supports it.
3. Open the URL from Overview and record the HTTP status. Inspect the revision and find where to view the application logs. Record the environment name and FQDN.
4. Change a revision configuration, such as a valid CPU/memory limit, create a new revision, and inspect the active revision. You do not need to delete the old revision.

## Hints

In the portal, find **Container Apps** → Create. The create screen usually has Environment, Container, Ingress, and Scale sections; look for the quickstart image in the container settings. If the app is unreachable, check ingress, target port, and revision status before changing the image. With minimum replicas set to zero, the first request may take longer while the app starts.

See the [Container Apps quickstart](https://learn.microsoft.com/en-us/azure/container-apps/get-started) and [Ingress overview](https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview).

## Verification and questions

Share the resource group and app names. The reviewer will use `az containerapp show -g rg-azurelab-07 -n lab-web` to check the environment, ingress, image, target port, minimum/maximum replicas, and FQDN; `az containerapp revision list -g rg-azurelab-07 -n lab-web` lists revisions. Test the HTTP endpoint if network access permits. Missing extensions or permissions will be reported separately. The number of revisions does not prove exactly what you did unless suitable history is available.

- How does a Container Apps environment differ from a container app?
- What do external ingress and target port do?
- Why does setting minimum replicas to zero affect the first request?

## Cleanup

Verify the resource group and its resources, then delete the group in the portal after review. Check whether the log workspace, public IP, or related resources are outside the group; delete only resources created for this lab.

# Lab 03 — App Service in the Portal

**Time:** 45–75 minutes. **Goal:** Distinguish an App Service plan from a web app, and inspect configuration and endpoints.

## Scenario

A team needs a web endpoint as the basis for identity and monitoring exercises.

## Requirements

- Create resource group `rg-azurelab-03`, an App Service plan, and a Linux Web App using a runtime supported in the portal. Choose an SKU supported by your subscription and check pricing first. The web app name must be unique.
- Add application setting `LAB_ENVIRONMENT=student`. Do not store a password in this setting.
- Open the default domain from the Overview page. Record the HTTP status and displayed content. If the default page works, you do not need to deploy a separate app yet.
- Find the logs, metrics, and runtime configuration in the portal; explain what the plan determines.

## Verification

Share the resource group and web app names. The reviewer will use `az webapp show -g <group> -n <app>` to inspect status, hostname, and plan; `az webapp config show` to inspect the runtime; and `az webapp config appsettings list` to check only the name and value of `LAB_ENVIRONMENT` without printing other settings. The hostname will be tested over HTTP if the environment permits. A default page proves only that the web app responds, not that a custom application has been deployed.

## Questions

1. How are a web app and an App Service plan related?
2. Can changing an application setting affect the running app process?

## Cleanup

Keep the group for Labs 04 and 05. After completing all three, review the resources and delete the group. The plan may incur charges while it exists.

# Lab 08 — App Configuration and Feature Flags

**Time:** 45–60 minutes. **Goal:** Distinguish configuration from feature flags and practice enabling/disabling a feature.

## Scenario and requirements

The team wants to control a feature rollout without changing the source code each time the feature is turned on or off.

1. Create `rg-azurelab-08` and an Azure App Configuration store. Choose a tier supported by your subscription and check pricing before creation.
2. Create key-value `app:environment` with value `lab` and label `dev`.
3. Create a feature flag named `new-checkout`, initially disabled. Inspect it, enable it, then disable it again; record that its final state is disabled.
4. Explain what an application must do for the flag state to change its behavior. This lab does not require deploying an app that reads the flag.

## Hints

In the portal, find **App Configuration** → Create. In the store, look for **Configuration explorer** for key-values and **Feature manager** for flags; the UI labels may change. A label distinguishes configuration variants. A feature flag in the store does not change an app unless the app integrates with it.

See the [App Configuration portal quickstart](https://learn.microsoft.com/en-us/azure/azure-app-configuration/quickstart-azure-app-configuration-create) and [feature management](https://learn.microsoft.com/en-us/azure/azure-app-configuration/concept-feature-management).

## Verification and questions

Share the resource group and store names. Check the resource with `az appconfig show -g <group> -n <store>`. Check the key and flag with `az appconfig kv show --name <store> --key 'app:environment' --label dev --auth-mode login` and `az appconfig feature show --name <store> --feature new-checkout --auth-mode login`. Data-plane commands require data permissions, and role assignments may take time to propagate. Report insufficient permissions instead of concluding the resource is incorrect. The final state does not prove the flag was previously enabled; that requires history or your own notes.

- What is a label used for?
- How is a feature flag different from a new deployment?

## Cleanup

Delete the group after verification. The store may use soft delete; check the policy and do not purge resources outside the lab.

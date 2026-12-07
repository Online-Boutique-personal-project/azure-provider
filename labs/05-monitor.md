# Lab 05 — Azure Monitor and Alerts

**Time:** 45–60 minutes. **Prerequisite:** Lab 03. **Goal:** Read a metric and configure an alert condition.

## Scenario

The team needs to detect server-side HTTP errors from the web app during the exercise.

## Requirements

- Open Metrics for the web app, select the HTTP server errors (HTTP 5xx) metric, and inspect the data over time. Record the time range and aggregation.
- Create a metric alert named `lab-http5xx` scoped to the correct web app. Set the condition to total HTTP 5xx greater than 0 over a 5-minute window, evaluated every minute if supported by the portal/SKU. Enable the alert. An action group is optional; skip it to avoid sending notifications unintentionally.
- Review the Alerts page and explain the difference between an enabled alert rule and an alert instance that has actually fired. Do not intentionally cause errors in another service.

## Verification

Share the resource group and app names. `az monitor metrics alert show -g <group> -n lab-http5xx` can verify whether the rule is enabled and inspect its scopes, condition, window, and frequency. `az monitor metrics list --resource <web-app-resource-id> --metric Http5xx` may show the metric if that name is available; confirm the namespace and metric name in the portal or with `az monitor metrics list-definitions`. The absence of an alert instance does not prove the rule is wrong if no error has occurred.

## Questions

1. How do evaluation frequency and window size differ?
2. Why can a correct alert rule exist without any alerts?

## Cleanup

Review the resource group before deleting it. Metric alerts and monitoring services may incur charges; remove lab resources when finished.

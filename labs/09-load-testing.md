# Lab 09 — Azure Load Testing

**Time:** 60–90 minutes. **Prerequisite:** An endpoint you control from Lab 03 or 07. **Goal:** Run a small load test, interpret results, and recognize measurement limits.

## Scenario and requirements

The team wants to see how an endpoint responds to a small amount of traffic before deploying a change.

1. Check Azure Load Testing pricing and quota, and set a suitable cost limit. If the service is unavailable for your subscription, record the error and stop.
2. Create resource group `rg-azurelab-09` and an Azure Load Testing resource. Create a URL-based test against an HTTPS endpoint you own; use the smallest configuration the portal allows, a short duration, and one engine instance if available.
3. Run the test once. Record total requests, error rate, response-time percentiles, and duration. Do not repeat the test or increase load before understanding the cost.
4. If possible, connect server-side metrics from the target Azure resource to observe its resources during the test. Record if permissions or resource type prevent this.

## Hints

In the portal, find **Azure Load Testing** → Create. In the resource, choose **Tests** → Create → URL-based test, enter your own application URL, and review the load configuration before running it. Make sure the endpoint is running and reachable before creating the test. Review the results after the run completes; a small test cannot establish the application's maximum capacity.

See [Create a URL-based load test](https://learn.microsoft.com/en-us/azure/load-testing/quickstart-create-and-run-load-test) and [Azure Load Testing pricing](https://azure.microsoft.com/pricing/details/load-testing/).

## Verification and questions

Share the resource group, resource, test name, and run time. Verify the ARM resource with `az resource list -g <group> -o table`. Test/run data may require a supported API or CLI extension, or inspection in the portal. Mark the resource PASS if it is found; confirm the run and metrics only if you can read the actual results. Resource existence does not prove performance.

- What does a response-time percentile describe?
- Why can't a low-request test prove that a system handles heavy load?

## Cleanup

Delete the load-testing resource group after review. If the endpoint was created just for the test, delete its resource group after all dependent labs are complete. Stopping a test does not delete its resources.

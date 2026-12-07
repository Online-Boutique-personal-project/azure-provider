# Lab 00A — Build Online Boutique with Helm on kind

**Time:** 4–8 hours, split across sessions if needed. **Prerequisites:** Lab 00; Docker, kind, kubectl, and Helm on your local machine. **Azure cost:** No Azure resources are created. Pulling Docker images and using local machine resources still have a cost.

## Goal

Write your own Kubernetes chart for Online Boutique, deploy it on kind from one service through the complete shopping flow, then diagnose and recover from failures. This is a Kubernetes/Helm exercise before creating AKS.

In this lab, “write the services” means writing Kubernetes `Service` and `Deployment` resources for the existing applications. You do not need to rewrite the source code for the 11 microservices. Keep your chart in the `k8s` repository if you have separated it; otherwise, continue using the custom chart at `microservices-demo/k8s-manifests/online-boutique`. Do not modify the upstream `helm-chart/` chart or original manifests.

## Preparation

1. Check `git status` in each repository and create a learning branch. Do not overwrite uncommitted work.
2. Read `flow.md`, the README, `kubernetes-manifests/`, and `release/kubernetes-manifests.yaml` in the Online Boutique repository. Use the source manifests to understand probes, security contexts, ports, and environment variables; use the release manifest to look up prebuilt images.
3. Draw the dependency map and record each workload's Service DNS name, Service port, container port, and image. Note that `emailservice` has Service port 5000 and container port 8080.
4. Check `helm version`, `kubectl version --client`, `kind version`, Docker, and the current context. Deploy only to the lab cluster `kind-boutique-demo`; verify the context before every Helm operation.
5. Create or select a separate chart. Each template should render one resource; a Deployment and a Service are separate resources. Use a specific image tag, not `latest`.

## Exercises

### 1. Create and render the chart

- Create `Chart.yaml`, `values.yaml`, and `templates/`; add `values-kind.yaml` for local configuration.
- Define values for images, replicas, ports, environment variables, resources, probes, and Services. Do not put secrets in values.
- Run `helm lint` and `helm template`, then inspect the rendered YAML before installing. Confirm the chart does not render a namespace or resources outside the lab scope.

**Checkpoint:** The chart passes linting, and you can trace a value from `values.yaml` to a rendered resource.

### 2. Deploy the first service

- Write a Deployment and ClusterIP Service for `productcatalogservice`.
- Make the Service selector match the Pod labels. Check container port 3550, Service port 3550, image, probes, security context, and resources.
- Install the chart in namespace `online-boutique`. Check rollout status, Pod readiness, Service, and EndpointSlice.

**Checkpoint:** The Pod is Ready and the EndpointSlice points to the Pod on the expected port.

### 3. Add backend services by dependency

Add one workload at a time, rendering and inspecting the chart before upgrading the release:

1. `currencyservice`, `shippingservice`, `paymentservice`, `emailservice`, and `adservice`.
2. `recommendationservice`, with `PRODUCT_CATALOG_SERVICE_ADDR=productcatalogservice:3550`.
3. Redis and `cartservice`. Prefer the `redis-cart` Service DNS name used in the reference manifest, with `REDIS_ADDR=redis-cart:6379`. If you choose another name, update the environment variable and explain why.
4. `checkoutservice`, configuring the addresses of the backends it calls.

For each workload, check Deployment selectors, Pod labels, Service selectors, `port`/`targetPort`, environment variables, probes, image, and resources. Redis data is temporary in this lab; record that it will be lost if the Pod or storage is replaced.

**Checkpoint:** Required Services have endpoints; cart connects to Redis; recommendation connects to product catalog.

### 4. Add the frontend and test the shopping flow

- Add a frontend Deployment and ClusterIP Service. Configure backend addresses, the `/_healthz` probe, security context, and resources.
- Set `SHOPPING_ASSISTANT_SERVICE_ADDR` as required by the selected application version even if you do not deploy the shopping assistant; keep the assistant disabled if it is outside the lab scope.
- Access the app with `kubectl port-forward`; do not create a LoadBalancer.
- Reuse the same session/cookie to browse products, add an item to the cart, and complete checkout. Record the result and logs/evidence if a step fails.
- Enable the optional `loadgenerator` only after the manual flow succeeds.

**Checkpoint:** The smoke test completes an order and returns a success code; every required Service has the expected EndpointSlice.

### 5. Inject and recover from failures

On a lab branch, introduce each failure separately, record symptoms and at least two pieces of evidence, then restore the working configuration:

- Change a Service selector so it no longer matches the Pod labels; inspect the EndpointSlice and request to the Service.
- Change a backend `targetPort` to an incorrect port; explain why the Pod can remain Ready while checkout fails.
- Set a nonexistent image tag; observe `ImagePullBackOff`, fix the tag, and wait for the rollout to recover.

After each recovery, rerun the smoke test. Do not delete the namespace, logs, or resources outside the lab.

## Deliverables

- The Helm chart and local values in the selected Kubernetes repository.
- A dependency map, render/install/port-forward commands, smoke-test results, and a short runbook for the three failures.
- The chart commit/tag to use in Lab 06. Record the repository and commit so AKS uses the intended artifact.

## Cleanup and questions

- Check the context and namespace before uninstalling the release. `helm uninstall` does not delete the namespace; inspect resources before deleting the namespace separately.
- Why does a Deployment not create a Service automatically? Why is Pod readiness insufficient to prove Service DNS or checkout works?
- Which settings are portable Kubernetes configuration, and which are specific to AKS/EKS?

## References

- [Helm chart templates](https://helm.sh/docs/topics/charts/)
- [Helm upgrade/install](https://helm.sh/docs/helm/helm_upgrade/)
- In the `microservices-demo` repository, use `flow.md`, `kubernetes-manifests/`, `release/kubernetes-manifests.yaml`, and `helm-chart/` for reference only.

# Lab 06 — Online Boutique, Services, Ingress, and HPA

**Time:** 3–5 hours. **Prerequisites:** Labs 00A and 05. **Cost:** Nodes, public IP/load balancer/ingress, metrics, and related components.

## Scenario

Deploy the complete storefront to AKS using your own chart, expose only the frontend, and inspect behavior when scaling. Treat the chart tested on kind as the reference configuration; do not manually maintain a second set of Deployments/Services for AKS.

## Requirements

1. Based on the README, manifests, and Lab 00A, map the frontend and checkout dependencies. Use your Helm chart to deploy the Deployments, ClusterIP Services, and Redis required for the shopping flow. Check images, ServiceAccounts, selectors, ports, probes, and resource requests/limits. Keep `loadgenerator` disabled initially. Do not blindly apply the full release manifest because `frontend-external` is a LoadBalancer Service.
2. Use ClusterIP for backends. Route frontend traffic through one supported Ingress controller/Gateway, with TLS when you have a valid domain and certificate. If the lab temporarily uses public HTTP, record it as a lab limitation and do not use real data. Avoid creating an additional load balancer.
3. Run the same smoke-test flow that passed on kind: browse products, add an item to the cart, and check out. Remember this is a demo application, not a real payment system. Check readiness/liveness, resource requests/limits, and EndpointSlices.
4. Create a CPU-based HPA for an appropriate service, with minimum 1 and maximum 2 replicas. Ensure the metrics API works and the Pod has CPU requests. Observe current HPA metrics; use only a small, controlled load and set a cost limit. Do not claim scaling succeeded without metric evidence.

## Hints

Use `kubectl get deploy,pods,svc,ingress -n <namespace>`, `kubectl describe`, `kubectl top`, and `kubectl get hpa` for inspection. Review frontend environment variables in the release manifest and `redis-cart` for cart. Choose ingress based on currently supported options; do not rely on an old controller guide without checking its lifecycle. An ingress controller may create an Azure Load Balancer and charge for a public IP.

## Verification

Inspect cluster resources, endpoints, HPA, and controller. Use Azure CLI to verify load balancer/public IP. Send HTTP(S) requests and verify the route and application result. An HPA object alone does not prove scaling; inspect metrics/events and timing. Check the certificate/hostname if TLS is configured.

## Questions and cleanup

- How does an Ingress resource differ from an Ingress controller?
- What do readiness and liveness probes do when a dependency fails?

Delete resources through the Helm release/manifests that created them. Check for created load balancers and public IPs. Keep the cluster only if you are continuing the lab and monitoring costs.

## Required addition — GitOps and traffic control

After Lab 09, hand application management over to Argo CD according to a clear ownership plan: Terraform manages infrastructure, Argo CD manages workloads, and no resource is managed by both controllers. Keep the frontend on one public ingress path; ensure `frontend-external` does not create another LoadBalancer. Restrict API/ingress access according to the design and enable TLS for public traffic when you have a domain/certificate.

Build a minimal NetworkPolicy from the dependency map, including DNS and required gRPC traffic. Test both allowed and blocked connections. Do not put production manifests in Git until you have reviewed Pod security, requests, limits, probes, and image digests. If temporary public HTTP is used, record it as a time-limited exception and do not use real data.

**Additional verification criteria:** Argo CD shows the correct commit/digest, there are no public paths outside the design, NetworkPolicy is effective with the selected CNI, and application traffic/endpoints are verified. `Synced` alone does not prove checkout works.

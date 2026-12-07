# Lab 05 — AKS, ACR, and Two gRPC Services

**Time:** 2–3 hours. **Prerequisites:** Lab 04; Docker, Terraform, kubectl; completing Lab 00A first is recommended so you have a chart and dependency map tested on kind. You need permission to create AKS and ACR; check quota and region. **Cost:** Node VMs, disks, ACR, networking, and logs may incur charges even with the AKS Free tier.

## Scenario

Create the AKS/ACR foundation, then deploy product catalog and recommendation to compare the local configuration with the cloud. Lab 06 deploys all of Boutique to AKS.

## Requirements

1. Estimate requests from the manifests and choose a node count/size that can run both the workload and system Pods; do not assume the smallest SKU is sufficient. Create AKS with Terraform, an appropriate node pool, and identity. Record the cluster, resource group, and node resource group names. Do not enable paid features before checking estimates.
2. Build the `productcatalogservice` and `recommendationservice` images from source, tag them by version/commit, and push them to ACR using a dedicated push identity. Use the kubelet managed identity and the appropriate pull role for the ACR RBAC/ABAC mode. Do not enable the admin user or store registry passwords in manifests.
3. Create a lab namespace and deploy two Deployments, ClusterIP Services, and ServiceAccounts. Point images to ACR and retain probes/security contexts from the repository where appropriate. Recommendation must use `productcatalogservice:3550`. Compare the configuration with your Lab 00A chart and record AKS-specific differences; do not modify uncommitted upstream checkout work.
4. Check rollout, Pod readiness, Service endpoints, logs, and gRPC using an appropriate tool for the proto. An HTTP `curl` request to a gRPC port is not a functional test. If you use a debug Pod, choose a trusted image and remove it afterward.
5. Intentionally use a wrong image tag on a lab branch/manifest, observe `ImagePullBackOff`, then fix it and restore readiness. Do not delete logs or resources outside the lab.

## Hints

Read `src/productcatalogservice`, `src/recommendationservice`, `protos/demo.proto`, `kubernetes-manifests/*`, and `release/kubernetes-manifests.yaml`. Check Dockerfiles, build context, and node architecture before building. Microsoft's [AKS–ACR integration guide](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration) explains the integration; ABAC-enabled ACR uses repository reader roles rather than the usual attach-acr flow. Access the AKS API and kubeconfig only from a trusted machine; never commit kubeconfig.

## Verification

Use Azure CLI to inspect AKS, ACR, kubelet identity, and RBAC. Use `kubectl` to inspect the namespace, deployments, Pods, Services, endpoints, events, and rollouts. Confirm a gRPC result or appropriate logs; check image digest/tag and registry source. If kubeconfig or Kubernetes permissions are missing, mark the cluster portion NOT CHECKED. The final state alone cannot prove each failure/recovery step; keep event/log evidence.

## Questions and cleanup

- How does the kubelet identity that pulls images differ from the application identity used to access Blob?
- Why does readiness not prove that every dependency and business flow works?

When pausing, check whether AKS supports stop/start and review its limitations; disks, registry, and networking may still incur charges. At project end, destroy the cluster from the correct Terraform state and inspect the node resource group.

## Required addition — administration and isolation

Design AKS API access before creation: use a private endpoint if you have a separate management path; if the lab uses a public API, restrict authorized IP ranges where supported, record the management IP, and plan for IP changes. Enable Entra authentication and choose Kubernetes/Azure RBAC; create a reviewer principal with read access to the lab namespace instead of routinely using cluster-admin. Use `kubectl auth can-i` with the appropriate identity to inspect permissions; do not impersonate another identity unless authorized.

Choose a network plugin/policy that supports Kubernetes NetworkPolicy. Identify namespaces, DNS, egress, and required gRPC traffic before configuring policies. Check Pod Security admission and security contexts appropriate to each service; do not enable a blocking policy before proving the required flows. Separate AKS control plane, kubelet image-pull, image-push, and workload permissions.

**Additional verification criteria:** inspect API access, Entra/RBAC, kubelet role, and registry mode. Confirm the reviewer principal cannot write workloads under the granted permissions and inspect inherited access. Test allowed and blocked traffic to verify effective policy. If permissions or the reviewer's network location prevent verification, mark NOT CHECKED.

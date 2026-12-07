# Architecture and Permissions Matrix — Online Boutique on Azure

## Goals and boundaries

Argo CD runs on the host's local Kubernetes cluster, not on AKS. Prometheus, Grafana, the Collector, and the trace backend should preferably run on the host; AKS traffic sending telemetry to the host requires private, bidirectional networking. GitHub Actions checks, builds, and pushes images to ACR, then proposes an image-digest update in Git. After review and merge, Argo CD reads Git and syncs workloads to AKS. Terraform manages Azure infrastructure; GitOps manages Kubernetes application resources. Terraform, Argo CD, and manual operations must not own the same resource at the same time. Record who owns Argo CD bootstrap and cluster-scoped resources.

~~~text
GitHub PR -> CI checks/build -> ACR -> PR updates digest -> Git
                                                       -> Argo CD on local Kubernetes -> AKS API -> workloads
AKS kubelet identity ----------------------------------> ACR pull
Pod service account -> Workload Identity -> Blob/Key Vault
Terraform plan/apply -> Azure resources; backend -> separate state container
Learner/reviewer -> Entra + Azure RBAC / Kubernetes RBAC
~~~

Lab baseline: a dedicated resource group, synthetic data, TLS for public endpoints when a domain/certificate is available, no secrets in Git or logs, cost monitoring, and cleanup according to the documentation. A controlled public endpoint is acceptable for a lab when no separate management path exists; document the exception and do not treat it as production. Private endpoints, DNS, WAF, and HA are extensions that require separate design and cost estimates.

## Identity and intended permissions

Treat the permissions below as targets to verify against actual operations, scope, and resource mode; do not grant all of them by default. When visibility is available, check direct and inherited roles, groups, denies, and conditions. If visibility is insufficient, report NOT CHECKED.

| Principal | Action | Suggested scope / permission | Not granted by default |
| --- | --- | --- | --- |
| Bootstrap operator | Create backend, identity, and role assignments | Resource creation and role assignment permissions within the delegated scope; grant only as long as needed | Permanent subscription Owner |
| Learner | Create/update lab resources | Suitable role for each lab group/resource; separate permission to grant roles | Subscription-wide administration |
| Reviewer | Inspect the control plane | Reader at lab scope; add separate data-plane or Entra read access only when a criterion requires it | Secret reads or resource writes |
| Terraform plan | Read infrastructure and state; lock state | Azure Reader at a suitable scope; backend data-plane read and lease/write access when locking is used; verify actual operations | Apply or role assignment; state access can enable state changes and must be protected as sensitive access |
| Terraform apply | Change infrastructure | Management permissions only on the lab group/resources; matching state permissions; keep bootstrap RBAC separate | Ability to grant itself roles or unnecessary subscription access |
| GitHub build | Push images | Push access to the intended registry/repository under the ACR RBAC/ABAC mode | Kubernetes admin or infrastructure creation |
| AKS control plane | Manage infrastructure associated with the cluster | Managed identity and permissions appropriate to the actual network/cluster resources | Sharing the workload identity |
| AKS kubelet | Pull images | AcrPull with standard ACR RBAC, or Container Registry Repository Reader with ABAC, using the appropriate scope/conditions | Image push |
| Application | Read Blob data / secrets | Dedicated Workload Identity, Storage Blob Data Reader on the container, and Key Vault Secrets User on a dedicated lab vault when needed | Storage keys, Blob writes, vault administration |
| Argo CD | Read repository; manage workloads | Read-only Git access; AppProject + Kubernetes RBAC limited to required repositories, namespaces, resource types, and actions | Git writes, Azure Owner, or permanent cluster-admin for the application controller |

Argo CD may need cluster-scoped read or bootstrap permissions depending on its installation. An AppProject does not replace Kubernetes RBAC; identify and verify the installation's actual permissions and document necessary exceptions. Do not assume the installation provides complete namespace isolation.

## Network and runtime

- A lab VM with a public IP/SSH access from a personal IP is a short-term exception; record the user, reason, and removal date. For production, consider a dedicated management path such as Bastion based on need and cost.
- AKS API: prefer private access when a separate management path is available; for a lab, use a public endpoint with authorized IP ranges if supported by the feature/configuration. Account for dynamic IPs, DNS, and reviewer access. Entra authentication and Kubernetes RBAC are required; do not use admin credentials for routine work.
- Keep the frontend as the only public Ingress; use ClusterIP for backends; restrict workload traffic with network policies supported by the cluster. Set up DNS and required dependencies before denying traffic; test both allowed and blocked paths.
- Each workload needs resource requests/limits, probes, and an image with a known source; use non-root, drop capabilities, seccomp, no privileged mode, and a read-only root filesystem when the application supports it. Apply Pod Security admission to a namespace after verifying which workloads need exceptions.
- Disable anonymous Storage access and require HTTPS; use Entra identity for the data plane. Apply suitable network boundaries to Key Vault and the database; private endpoints require VNet/DNS and add cost. RBAC alone does not provide a private network.

## GitHub and environments

- Fork/untrusted PRs must not receive cloud identity or state access; run cloud-free fmt/validate checks for those PRs. Internal PRs may run plans only under an approval policy and in a trusted repository. `plan` can execute provider/code, and state can contain sensitive data.
- Restrict the OIDC subject to the exact repository plus branch or environment; protect the apply environment/branch where available. Minimize GitHub job permissions, pin actions to commit SHAs, and do not give untrusted code sensitive permissions through `pull_request_target`.
- Scan images/dependencies with available tools; retain reports and triage findings. Tag by commit and deploy by digest for an immutable reference. A scan does not guarantee an image is completely safe.
- Avoid secrets in Terraform state where possible; state may still contain secrets. Do not put plans, state, kubeconfig, Azure CLI caches, or tokens in Git or logs.

## Stop, recovery, and review

Read [Pause and Recovery](PAUSE-AND-RECOVERY.md). Keep the state backend and images separate from a temporary stack; destroy does not recover runtime data. The reviewer records PASS/FAIL/NOT CHECKED for each requirement, with evidence and timestamp. A correct role does not prove the application used that identity; Synced does not prove the service works; one read command does not prove that no excessive permissions exist.

Sources: [AKS network security](https://learn.microsoft.com/en-us/azure/aks/network-policy-best-practices), [AKS–ACR](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration), [GitHub OIDC for Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect), [Argo CD security](https://argo-cd.readthedocs.io/en/stable/operator-manual/security/), [Terraform Azure backend](https://developer.hashicorp.com/terraform/language/backend/azurerm).

## Host limitations

When the host sleeps or shuts down, GitOps and observability stop; AKS workloads keep running and may continue to incur charges. The local cluster needs a renewable route and authentication to the AKS API; port-forwarding only goes from the host to AKS and does not provide a return path for OTLP. Do not expose management/telemetry endpoints to the Internet to solve connectivity. See Labs 09 and 10.

## OTLP connectivity using Tailscale

[Lab 09B](09b-tailscale.md) designs an AKS egress proxy to send traffic to the host Collector over a tailnet, using identity/port policies and Kubernetes NetworkPolicy. The operator has separate permissions that must be reviewed; tailnet policy cannot identify Pods behind the proxy. Host Argo CD → AKS API is a separate connection and is not configured by the egress proxy.

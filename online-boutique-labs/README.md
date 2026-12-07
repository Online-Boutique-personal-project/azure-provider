# Online Boutique on Azure — Hands-on Roadmap

Use the application in the `../microservices-demo` repository while incrementally building an Azure environment and completing each lab yourself. Azure Portal is the primary path for Labs 01–03; Terraform, GitHub Actions, `kubectl`, and the CLI are used where appropriate. These are assignments with hints and references, not click-by-click solutions. You can share errors after removing sensitive information to get help.

## Roadmap

| Lab | Outcome | Prerequisites |
| --- | --- | --- |
| [00](00-preparation.md) | Check the repository, account, cost, and plan | None |
| [00A](00a-kind-helm.md) | Write a Helm chart and deploy the complete Boutique on kind | 00; Docker, kind, kubectl, Helm |
| [01](01-foundation.md) | Resource group, tags, budget, RBAC | 00 |
| [02](02-network-vm.md) | VNet, NSG, VM, cloud-init, HTTP | 01 |
| [03](03-web-storage.md) | Sample web app, Blob Storage, identity | 01 |
| [04](04-terraform-github.md) | Terraform state, PR plan, OIDC | 01; 02–03 recommended |
| [05](05-aks-acr.md) | AKS + ACR, two gRPC services | 04; complete 00A first if possible |
| [06](06-application-ingress.md) | Deploy the Boutique chart to AKS, Ingress, probes, HPA | 00A, 05; Lab 09 for GitOps handoff |
| [07](07-identity-database.md) | Workload Identity, Key Vault, database | 05; 06 is useful |
| [08](08-monitoring-troubleshooting.md) | Azure Monitor and troubleshooting | 05–06 |
| [09](09-argocd-gitops.md) | Argo CD on the host and GitOps | 05; study the GitOps section of 06 first |
| [09A](09a-observability-setup.md) | Prepare a local Collector and trace backend | Docker host |
| [09B](09b-tailscale.md) | Connect AKS to the host with Tailscale | 05, 09A; before 10 |
| [10](10-observability-otel.md) | Host-based observability and tracing | 05, 06, 09 |
| [11](11-devsecops.md) | DevSecOps, SBOM, and GitOps | 04, 05, 09 |
| [12](12-backup-recovery.md) | Back up and restore a sample database | 05, 09 |
| [13](13-dr-reliability.md) | DR, business continuity, and SLOs | 06, 09, 10, 12 |
| [14](14-cloud-security-audit.md) | Cloud security, governance, and audit | 01, 04–07 |
| [15](15-dlp-data-governance.md) | DLP with synthetic data; standalone lab | GitHub; AKS optional |
| [16](16-data-platform.md) | Database, cache, and broker; standalone lab | 05, 12 |

## Conventions

- Use only the lab resource group. `MinoShoes` is an existing resource group; do not use or delete it for this project.
- Suggested group: `rg-ob-lab` in a region supported by the subscription. Add tags `project=online-boutique`, `environment=lab`, `owner=student`. Storage, ACR, Key Vault, and web app names must be globally unique in Azure; choose an alphanumeric suffix.
- Keep non-sensitive details in personal notes: group name, region, resource names, branch name, and resource IDs as needed. Never put tokens, keys, kubeconfig, or state in Git. Do not send secrets in chat.
- For each lab, read the scenario, complete the requirements yourself, then use hints as needed. When finished, share the resource names and necessary results. The instructor checks with Azure CLI/API, `kubectl`, and GitHub when access is available, and reports PASS, FAIL, or NOT CHECKED with evidence.
- Before creating each service, check SKU, quota, region, and cost. A budget is an alert and does not automatically stop spending. Stop a VM in Portal to deallocate it when unused; disks and other resources may still incur charges. AKS, ACR, public IPs, load balancers, monitoring, and databases have separate costs.
- This project is for learning; some low-cost choices have limitations compared with production. Do not use real data. Check inherited permissions and grant only what is needed at the smallest suitable scope.

## Cleanup and cost checks

Before deleting anything, recheck the subscription, list resources, inspect Terraform state, and review dependencies. Destroy Terraform-managed resources through Terraform as described in Lab 04; delete the lab group in Portal only after confirming it contains lab resources exclusively. AKS may create a separate node resource group: verify related resources are cleaned up after deleting the cluster. Remove lab-specific role assignments, app registrations, and federated credentials outside the resource group. A subscription-level budget and state backend may also exist separately. Check Key Vault soft-delete before deciding what to do; do not automatically purge. Check Cost Management after cleanup because cost data can be delayed.

## Official documentation

- [Azure budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets), [VM cloud-init](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/using-cloud-init)
- [AKS and ACR](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration), [AKS Workload Identity](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview)
- [GitHub OIDC for Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect), [Azure Monitor for containers](https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-overview)

## Studying across multiple days

Before taking a break or rebuilding the environment, read [Pause and Recovery](PAUSE-AND-RECOVERY.md). It distinguishes stop/start from destroy/apply and lists state, images, data, cost checks, and recovery steps.

## Architecture and security

Read [Architecture and Permissions Matrix](ARCHITECTURE-AND-PERMISSIONS.md) before creating infrastructure or identities. Suggested path: 00, 00A, 01–05, 09, 06–08.

## Separate the application, Kubernetes, and cloud

- Application repository `online-boutique`: keep source code, Dockerfiles, and image build/publish workflows. You do not need to rewrite all 11 microservices to learn Kubernetes.
- `k8s` repository: keep your own Helm chart, kind/AKS/EKS values, and GitOps configuration. The chart manages Deployments, Services, and workload configuration; put cloud-specific differences in values or separate configuration only where needed.
- `terraform` repository: separate stacks/state by provider, for example `azure/` and `aws/`. Do not share state or credentials across providers.
- `labs` repository: keep assignments, learning order, and acceptance criteria; record the application and chart commit/tag used for each lab.

Keep Service names, dependencies, and smoke tests consistent across AKS and EKS so they can be compared. Ingress/load balancers, identity, storage, networking, and Terraform remain provider-specific; they do not need to be forced into one shared abstraction. Lab 00A uses kind first so you can complete the chart without cloud costs.

## Advanced tracks after AKS

After 00–05, 09, and 06, continue with 09A (local Collector), 09B (Tailscale), 10 (observability), 11 (DevSecOps), and 12–14 (backup/DR/security), as time and capacity allow. Labs 15–16 use separate sample workloads because Online Boutique does not cover DLP or database/broker topics in depth. Work on one component at a time, check resource headroom and cost before adding Pods/PVCs, use synthetic data, and clean up after each session.

Argo CD runs on the host's local Kubernetes cluster; observability backends should run locally where practical. AKS needs private connectivity back to the host to send OTLP; `kubectl port-forward` does not provide that return path. Read Labs 09–10 before installing anything.

For AKS → host Collector traces, use the [Tailscale approach in Lab 09B](09b-tailscale.md). Argo CD → AKS API is a separate flow and still needs network and permissions configured as described in Lab 09.

At each checkpoint, report resource names and completed requirements. The instructor checks with the appropriate CLI/API/Kubernetes/GitHub access and reports PASS/FAIL/NOT CHECKED with evidence. Automated grading scripts are not required.

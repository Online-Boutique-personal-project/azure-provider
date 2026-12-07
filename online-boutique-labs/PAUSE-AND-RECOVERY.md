# End a Study Session and Recover the Environment

The project may span several days. Choose how to end a session based on downtime, cost, and data you need to retain. This document is a planning procedure; verify names, subscription, status, and actual configuration before acting. It does not apply to the existing resource group `MinoShoes` or resources outside the lab.

| Option | Use when | Keep in mind |
| --- | --- | --- |
| Stop / start | You will resume soon and want to preserve state | Stopping AKS and deallocating a VM reduce compute charges; disks, ACR, IPs, logs, and other resources may still incur charges |
| Destroy / rebuild | You will pause longer or want to reduce lab resource costs | You need code, state, images, data, and a bootstrap procedure; rebuilding takes time and endpoints may change |

## Before taking a break

1. Record in your lab journal: current lab, subscription and group name, region, running resources, branch/commit, completed work, and next steps. Do not put tokens, passwords, secrets, kubeconfig, or state in Git.
2. Check prices and credits, resources in the group and related resources outside it, including the AKS node resource group, Terraform backend, ACR, DNS, and billing/budget. Azure Cost Management data is delayed; a budget alert does not stop charges automatically.
3. Identify data to retain: database, persistent volumes, blobs, secrets, and images. Use synthetic data only in the lab. If data must be retained, make an appropriate backup and verify that it can be restored before deleting anything; GitOps does not restore runtime data.
4. Choose stop/start or destroy based on actual cost, rebuild time, and resource constraints. Do not delete the resource group automatically as a quick cleanup step.

## Option A — Stop and resume the next day

### AKS

Check that the cluster supports stop/start and that no operation is in progress. Clusters using Node Autoprovisioning do not support stop/start; check the [AKS stop/start limitations](https://learn.microsoft.com/en-us/azure/aks/start-stop-cluster) for the cluster configuration. After confirming the group and cluster names:

~~~bash
az account show --query '{subscription:name,state:state}' -o table
az aks show --resource-group <lab-group> --name <lab-aks> --query '{name:name,powerState:powerState.code}' -o json
az aks stop --resource-group <lab-group> --name <lab-aks>
az aks show --resource-group <lab-group> --name <lab-aks> --query '{name:name,powerState:powerState.code}' -o json
~~~

Wait for and verify the `Stopped` state; if the stop command fails, do not assume compute has stopped. The Kubernetes API is unavailable while the cluster is stopped. Azure may still charge for disks, ACR, public IPs, load balancers, logs, or other services. AKS stop/start preserves state only within Microsoft's documented limits; it is not a backup strategy.

The next day:

~~~bash
az aks start --resource-group <lab-group> --name <lab-aks>
az aks show --resource-group <lab-group> --name <lab-aks> --query '{name:name,powerState:powerState.code}' -o json
kubectl get nodes
kubectl --context <local-context> get pods -n argocd
kubectl get pods -n online-boutique
~~~

Wait for nodes and Pods to become Ready; start local Kubernetes on the host, then check Argo CD, Git/AKS connectivity, and the endpoint. Some nodes or applications may take time to start; if kubeconfig or a namespace is missing, inspect the actual configuration. Do not assume the start operation succeeded immediately.

### VM and other services

For a VM, use Portal → VM → Stop or `az vm deallocate`, then verify **VM deallocated**; shutting down from the guest OS may leave the VM stopped/allocated and continue compute billing. Disks and some network resources may still incur charges. The next day, use Portal Start or `az vm start`; the public IP may change depending on configuration.

~~~bash
az vm get-instance-view --resource-group <lab-group> --name <lab-vm> --query "instanceView.statuses[?starts_with(code, 'PowerState/')].displayStatus" -o tsv
~~~

App Service plans, databases, Load Testing resources, Log Analytics, ACR, and Storage have separate lifecycles and billing. Stopping AKS/VM does not stop them. Check each SKU and its specific pause or deletion options before taking a break.

## Option B — Delete infrastructure and rebuild

### Prepare the design first

- Manage lab infrastructure with Terraform using clear scopes/state boundaries. Bootstrap and keep the backend separate from the stack being destroyed; protect access, state locking, and sensitive data. Do not commit state or sensitive plan files.
- Keep Terraform source, the provider lock file, non-sensitive configuration, manifests/Helm values, Argo CD Application/AppProject, and bootstrap instructions in Git. Store secrets in an appropriate system; do not commit secrets or state.
- Decide whether to **keep ACR and pay its ongoing cost**, or delete it and rebuild/push the images. Record tags/digests, build context, and required versions; do not assume images remain after ACR is deleted.
- Back up data that must be retained and test the restore. Data in databases, persistent disks, blobs, or manually created Secrets does not reappear automatically after `terraform apply` or an Argo CD sync.
- Record resources outside state such as app registrations, federated credentials, role assignments, node resource groups, and budgets; specify what is retained and what is deleted at project end.

### End the session

1. Confirm the Terraform backend and workspace/state in use, the subscription and resource group, and any required backups.
2. Review `terraform plan -destroy` and every proposed deletion, especially databases, disks, ACR, Key Vault, and shared resources. Stop if the scope is wrong or data has not been backed up.
3. Only after confirming the scope, run `terraform destroy` for the lab stack. Do not delete the backend holding state as part of the same operation.
4. Verify the Terraform result and Azure Portal/CLI, including the AKS node resource group and resources created outside Terraform. Record what remains and expected costs. Key Vault soft-delete, public IPs, log workspaces, and Storage have separate lifecycles.

### Start the next session

1. Sign in and confirm the subscription, credits, quota, and region; verify that the backend is still accessible.
2. Check out the intended commit, run `terraform init` and `terraform plan`, review the changes, and confirm the scope before `apply`. Resource names/IPs or quota may differ from the previous session.
3. If ACR was deleted, rebuild/push images following the instructions and ensure the kubelet identity has a role appropriate for the ACR RBAC/ABAC mode.
4. Retrieve AKS kubeconfig using the appropriate method; start or bootstrap Argo CD on local Kubernetes, re-register AKS if its endpoint/CA/identity changed, and reconnect Git as the project instructions describe. Enable auto-sync/prune only if you understand the design. GitOps syncs manifests/Helm; it does not restore backups or recreate Secrets kept outside Git.
5. Restore backed-up data and configure identity/secrets as required. Check Argo CD `Synced/Healthy`, Pods, Ingress, endpoint, and costs before resuming.

## Information to report to the reviewer

Provide the lab resource group/AKS/VM names, the option selected, and status after stop/destroy or start/rebuild. The reviewer uses read-only commands to verify status and list remaining resources, then reports PASS/FAIL/NOT CHECKED. A stopped state or a resource-group listing alone does not prove costs are zero.

## References

- [AKS stop/start](https://learn.microsoft.com/en-us/azure/aks/start-stop-cluster)
- [VM power states and billing](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)
- [Azure budget and data latency](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Terraform Azure Storage backend](https://developer.hashicorp.com/terraform/language/backend/azurerm)

## Rebuild readiness checkpoint for the current lab materials

The current labs provide requirements and hints, **not complete Terraform modules, pipelines, Compose files, or Argo CD bootstrap**. Do not delete the environment expecting it to be rebuilt with one command until you have created and rehearsed the artifacts below:

1. Record and review Terraform paths/commit, separate backend, `.terraform.lock.hcl`, non-sensitive variables, init/plan/apply commands, and a state backup according to policy.
2. Record the image digest or rebuild/push process if ACR is deleted; local Kubernetes bootstrap, Argo version, Git read credentials, and the **renewal mechanism for expiring AKS credentials**; verify the AKS API/CA if the cluster is recreated.
3. Keep local Prometheus/Grafana/Collector configuration, metric sources, Tailscale egress configuration and connectivity path, without committing secrets. Record volume locations and retention; verify tailnet credentials/policies after recreating the proxy.
4. Back up sample data separately from the cluster and test restoring it to a separate target (Lab 12). Record resource scopes and role assignments outside state so none are missed.
5. Rehearse in the lab environment: `plan -destroy` → delete only the selected stack → `init/plan/apply` → authenticate → Argo sync → test the app → restore/test data → metrics/trace. Record duration, cost, and failures. Mark rebuild readiness only after a successful rehearsal; until then, prefer stop/start if supported and affordable.

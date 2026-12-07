# Lab 09 — Argo CD on a Host Managing AKS

**Time:** 3–5 hours. **Prerequisites:** Labs 05, Git repository, and AKS; the host needs Docker, local Kubernetes (kind/k3d), kubectl, and Helm. Argo CD is a Kubernetes application: this lab runs its server/controller in a local cluster on the host, with AKS as the target cluster. Do not install Argo CD as a standalone process.

## Architecture and prerequisites

~~~text
Host: local Kubernetes -> Argo CD -> Git (read-only)
                              -> HTTPS Kubernetes API AKS -> namespace online-boutique
AKS: Online Boutique -> ACR (kubelet identity)
~~~

The host must be running and able to reach Git and the AKS API. When the host is off or asleep, the deployed app continues running but Argo CD cannot sync. A private AKS API requires VPN/private connectivity and DNS. For a public API, restrict authorized IP ranges to the host's actual public IP; do not open it to the Internet. Dynamic IPs may change. User `kubelogin` sessions expire; the controller environment needs a non-interactive authentication and renewal mechanism. Do not assume the host's kubeconfig will work inside a container. Choose and test a mechanism supported by your Argo CD/AKS versions, with the appropriate Entra authentication and executable in the container if using an exec plugin. Do not rely on a fixed short-lived token for long-term operation.

## Requirements

1. Check the Docker daemon and free host resources. Create a dedicated local cluster for the lab, record context `local-ob`, and confirm it differs from the AKS context. Install a supported, pinned Argo CD version in namespace `argocd` on the **local cluster**. Keep the UI ClusterIP-only and access it on localhost with `kubectl port-forward --context local-ob -n argocd svc/argocd-server 8080:443`. Do not expose the UI publicly. Protect admin credentials; never print them in chat/Git. Establish an appropriate authentication method before disabling admin.
2. Connect Git as read-only and register AKS as an external cluster. First check DNS, TLS certificate, and network reachability to AKS from the controller environment. Configure Entra and RBAC for the selected authentication method. Use a dedicated principal; do not routinely use `--admin`. If cluster registration grants cluster-admin by default, review and reduce permissions to the resource types/namespaces actually required; do not assume an `AppProject` limits Kubernetes RBAC. Test both allowed and denied permissions with an appropriate principal. If token renewal or RBAC cannot be verified, do not proceed.
3. Create an AppProject restricted to the Git repository, AKS destination, `online-boutique` namespace, and required resource kinds. The Application running on the **local cluster** should point manifests/Helm in Git to AKS. Do not use `https://kubernetes.default.svc` as the destination because that refers to the local cluster. Verify the API server, CA, and destination before syncing.
4. Manually sync `productcatalogservice` and `recommendationservice`. Check revision/digest, rollout, and gRPC in AKS. Create a PR changing an annotation, merge it, observe OutOfSync, then sync. Learn auto-sync/self-heal later. Pruning can delete resources; test it only with clearly scoped synthetic resources.
5. Build/push through GitHub Actions and update the digest with a PR; Argo CD should only read Git. Temporarily turn off the host and observe that AKS keeps running but cannot sync; turn the host back on and check the controller, credentials, and sync. Do not claim this model is HA/production-ready.

## Hints and verification

See [Argo CD cluster management](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#clusters), [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/), and [AKS identity](https://learn.microsoft.com/en-us/azure/aks/managed-azure-ad). Check `kubectl config get-contexts`, `kubectl --context local-ob get pods -n argocd`, and `kubectl --context <aks-context> get pods -n online-boutique`. Context names are examples; verify them before use. Inspect the Application destination, version, repository, direct/inherited roles, and authentication refresh evidence; test sync, gRPC, and host-offline behavior. Missing network access/credentials means NOT CHECKED; do not work around it with public tokens or broad permissions.

## End the session

Keep local-cluster configuration, Application/AppProject, and secret-free manifests in Git. Back up credentials separately using a secure method if needed. Next session, start the local cluster and verify Git/API reachability, authentication, and controller before starting/syncing the app. Recreating AKS may change its API endpoint, CA, or identity; register it again and review permissions. Delete a local cluster or cascade-delete an Application only after checking the impact on AKS. AKS/ACR may continue to incur Azure charges while the host is off.

## Two authentication checkpoints

**Checkpoint A — supervised learning, no automatic renewal:** Create a dedicated ServiceAccount in AKS namespace `online-boutique` and a Role/RoleBinding containing only verbs/resource kinds managed by the Application. Record any cluster-scope read permissions the selected Argo version actually needs; do not blindly broaden access. Use a short-lived token with appropriate expiry/audience through TokenRequest; temporarily store it as an Argo cluster credential secret in the local cluster as documented by Argo, and protect access to that secret. Do not commit, print, or use an `--admin` credential. When it expires, sync will fail; renew it through an authorized action and update the credential. If you cannot scope permissions correctly or the token does not work with the API, stop and report it. Argo may need additional discovery/read permissions; verify rather than assuming. This is a temporary lab setup.

**Checkpoint B — non-interactive authentication with automatic renewal:** Evaluate Azure `argocd-k8s-auth` / `kubelogin` Workload Identity using [Argo CD declarative cluster setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/) and [AKS kubelogin](https://learn.microsoft.com/en-us/azure/aks/kubelogin-authentication). A local kind cluster does not automatically have a public OIDC issuer trusted by Entra or the webhook available in AKS. You need a suitable issuer/token federation, TLS/DNS reachable from Entra, audience/subject and token rotation, and the required executable in the controller/server if the configuration needs it. Select this approach only after proving those conditions; do not assume local OIDC is available by default. If it is not feasible, use Checkpoint A for the exercise or mark NOT CHECKED instead of adding a long-lived client secret.

**Evidence:** After registering the cluster, verify the context/API is AKS, the role allows sync in the lab namespace, and operations outside scope are denied. Test token expiry/renewal and sync after renewal. Review logs without printing tokens. If permissions are insufficient or renewal has not been tested, mark long-term automation NOT CHECKED.

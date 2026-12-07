# Lab 00 — Preparation and Architecture Review

**Time:** 45–60 minutes. **Cost:** No Azure resources are created.

## Scenario

You are a DevOps engineer preparing to deploy Online Boutique to Azure. Before creating infrastructure, you need to understand the application, your current environment, and its cost limits.

## Requirements

1. Confirm that your Students subscription is enabled. Check its balance and expiration date at [Azure Sponsorships](https://www.microsoftazuresponsorships.com/balance). Set a maximum budget per session and for the project, and estimate how long resources will remain running.
2. In the `../microservices-demo` repository, inspect the branch and Git status. Read `README.md`, `kubernetes-manifests/productcatalogservice.yaml`, `kubernetes-manifests/recommendationservice.yaml`, `kubernetes-manifests/frontend.yaml`, and `release/kubernetes-manifests.yaml`. Do not change or stash work in progress.
3. Draw the flow from the frontend to internal services. Identify the recommendation service dependency and which services are ClusterIP or LoadBalancer. Compare image names in the source manifests and release manifest.
4. Record your planned region, VM/AKS quota, subscription type, and which tools you have: `az`, `git`, `terraform`, `kubectl`, Docker. You do not need to install everything yet; note any missing tools.

## Hints

~~~bash
cd ../microservices-demo
git status -sb
az account show --query '{name:name,state:state}' -o table
command -v az git terraform kubectl docker
~~~

`command -v` may not list every tool in every shell; check tools individually if needed. Source manifests require a build/image replacement workflow; the release manifest uses prebuilt images. Read the README and Skaffold configuration before using them. `frontend-external` in the release manifest may create a load balancer, so do not apply everything before considering the cost.

## Completion and verification

The learner can explain the dependencies, image sources, endpoints, missing tools, and budget. The reviewer can inspect the repository and account configuration; no account balance or ID is needed. Your personal budget cannot be verified unless you share it.

## Questions

- Why do two Deployments need separate Services? Why does a Running Pod not prove that the application works?
Each Services belongs to a separated deployment. It contains routing policy to that deployment. A running pod don't stand for success on app because maybe in some case, we define the wrong labels, missing selector for deployment, so the app is still alive but can not connect to right component inside k8s structure.
--> AI: Separate Services provide stable endpoints and routing rules for different groups of Pods. A Service selects Pods by labels; it does not connect directly to a Deployment. A Running Pod only shows that its containers have started. The Service selector could match no Pods, the application might not be ready, or a dependency or network path might be failing.
- If a cluster is created and forgotten, which resources may continue to incur charges?
maybe some feature, mode inside that clusters like SKU, network attached,...
--> AI: Running AKS node VMs, managed disks, load balancers, public IPs, and NAT Gateways may incur charges. Resources that remain after the cluster is stopped or deleted—such as ACR, Storage, and Log Analytics—may also continue to incur charges. The exact resources and costs depend on the cluster configuration and selected SKUs.
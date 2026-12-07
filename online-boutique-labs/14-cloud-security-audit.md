# Lab 14 — Cloud Security, Governance, and Audit Evidence

**Time:** 2–4 hours. **Prerequisites:** Labs 01 and 04–07. **Cost:** Use existing configuration/logs; Defender plans or extra log ingestion may incur charges. Do not enable them before checking pricing.

## Scenario

You need to show who can do what and detect misconfiguration within the lab resource group.

## Requirements

1. Create an asset inventory: resource, owner, data, network exposure, identity, inherited roles, and whether Terraform, Argo, or a person manages it. Include the state backend and node group; do not expose IDs/sensitive configuration in public reports.
2. Check Storage anonymous access, HTTPS, network access, and encryption configuration. Check Key Vault RBAC, network protection as designed, and runtime identity. Distinguish default encryption at rest from customer-managed keys; do not claim CMK unless configured.
3. Review AKS API, public ingress, Pod security, and excess roles against the identity matrix. Reader does not include every data-plane permission. Run negative tests only with a read-only principal and within lab scope; do not modify or test resources outside your authorization.
4. Detect one **simulated, scoped** misconfiguration, preferably by analyzing local manifests/IaC or lab resources. Record its risk, fix, and re-verification. Do not publish synthetic data unnecessarily.
5. Create a sample audit-evidence table: control, objective, owner, evidence, timestamp, scope, limitation, and result. Identify gaps relevant to ISO 27001/SOC 2; do not claim certification.

## Verification and cleanup

Compare Azure CLI/API results, direct and inherited role assignments, network configuration, commits/runs, and negative-test records. If group membership, deny assignments/conditions, or read permissions cannot be inspected, mark NOT CHECKED instead of claiming absolute least privilege. Revoke simulated permissions and clean up artifacts containing sensitive information.

# Lab 11 — DevSecOps from Pull Request to ACR and Argo CD

**Time:** 3–4 hours. **Prerequisites:** Labs 04, 05, and 09; a GitHub repository you manage. **Cost:** Check GitHub Actions minutes, registry quota, and available features before enabling paid services.

## Scenario

A service change must be reviewed, scanned, and deployed with traceability, while untrusted pull requests must not gain access to credentials or state.

## Requirements

1. Create a short threat model for pull requests, runners, OIDC, ACR, GitOps, and AKS: assets, principals, trust boundaries, and secret-exposure paths. Draw separate identity flows for build/push and runtime.
2. On pull requests, CI should run the appropriate formatter/tests for the repository and scan dependencies, synthetic secrets, IaC, and container images using suitable installed/chosen tools. Record versions, scope, limitations, and false positives. Use test strings published by the tool; never put real credentials in Git. Do not fail the entire pipeline based on untriaged results; document severity policy and time-limited exceptions.
3. Generate an SBOM for an image and store it as an artifact with appropriate retention and access. Compare the image digest in the scan/SBOM with the deployed digest. An SBOM does not prove the image has no vulnerabilities. Do not publish sensitive artifacts.
4. After merge, use a workflow with minimal GitHub permissions and Azure OIDC whose subject is correct to build/push to ACR. Create a PR updating the image digest in GitOps; Argo CD syncs after review. Pin actions by commit SHA. Do not let untrusted fork PRs run unreviewed code with cloud credentials/state or use a write-enabled `pull_request_target` workflow.
5. Prove a synthetic finding is detected, record how it is handled, and confirm the pipeline recovers. Check that logs contain no secrets. Create a permissions/scope table for each job.

## Hints and verification

Inspect the GitHub run and workflow, OIDC federated subject, ACR mode, push/pull roles, and `kubectl` image digest. Compare the scan/SBOM digest with the PR, Argo revision, and workload. If repository access is unavailable, mark the CI portion NOT CHECKED. Scanning features vary by plan; paid services are not required. See [GitHub OIDC for Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect).

## Questions and cleanup

- Why is scanning a mutable tag insufficient to prove the running image was scanned?
- Why might a PR plan need access to sensitive state?

Remove synthetic findings and samples according to repository policy; revoke lab-only credentials/roles when finished. Review GitHub Actions minutes and artifact storage.

# Lab 10 — Deploying App Service with GitHub Actions

**Time:** 90–120 minutes. **Prerequisites:** Lab 03, a GitHub repository you own, and permission to configure identities and role assignments. **Goal:** Connect a repository to Azure and inspect a CI/CD workflow.

## Scenario and requirements

The team wants GitHub Actions to deploy a new version to App Service when the application changes on the main branch.

1. Create a separate repository containing a small web app compatible with the runtime in Lab 03. The app must have a page that returns the text `Azure lab 10`.
2. Configure a GitHub Actions workflow to build and deploy on pushes to the main branch or when run manually. Use OpenID Connect with `azure/login` and a federated credential. Grant only the minimum Azure permissions required to deploy. Do not commit a client secret or publish profile.
3. Run the workflow, inspect each step in GitHub Actions, and open the web app URL to confirm the expected content. Change the displayed text, push again, and inspect the next deployment.
4. Record the repository URL, workflow name, run ID, and web app name for review. If tenant policy prevents creating an application/federated credential or granting permissions, stop and report the error; do not broaden permissions arbitrarily.

## Hints

Create a repository in GitHub, then use Settings → Secrets and variables → Actions to store the required configuration IDs; these do not grant Azure permissions. In the Azure portal, find **Microsoft Entra ID → App registrations**, create an app and a federated credential whose subject matches the repository/branch or environment. Grant a role at the web app scope if the deployment flow and tenant permissions allow it. In the workflow, configure `permissions: id-token: write` and `contents: read`; runtime, build, and deployment settings must match your app. A private repository must grant the reviewer access if you want its GitHub configuration checked.

See [Connect GitHub to Azure with OIDC](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect) and [Deploy App Service with GitHub Actions](https://learn.microsoft.com/en-us/azure/app-service/deploy-github-actions).

## Verification and questions

In Azure, `az webapp show -g <group> -n <app>` checks status and hostname; open the endpoint to confirm the content. In GitHub, inspect the workflow, trigger, OIDC permissions, and successful run ID. If the reviewer cannot access the repository, record that it was not verified. Checking the federated credential and role assignment requires Entra/RBAC read access; do not print secrets. A correct endpoint alone does not prove the workflow deployed it.

- Why does OIDC reduce the need to store long-lived credentials in GitHub?
- Why might a successful workflow not prove users are seeing the expected version?

## Cleanup

Remove role assignments, federated credentials, and app registrations only if they were created exclusively for this lab and are no longer used; check their scope first. Delete the Azure Lab 03 resources after all dependent exercises are complete. The GitHub repository and workflow are managed separately from the Azure resource group.

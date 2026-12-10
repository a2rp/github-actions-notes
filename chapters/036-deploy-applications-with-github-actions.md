# Deploy Applications with GitHub Actions

## Learning goals

Separate build and deployment responsibilities, promote the same artifact between environments, protect production, and verify a deployment.

## Build once, promote deliberately

A deployment workflow should identify what is being deployed, where it is going, and how failure is detected. A strong pattern builds and tests an artifact once, stores it, then deploys that same artifact to staging and production. Rebuilding separately for production can create a different result from the one already tested.

Do not put production credentials in a general CI job. Use a protected GitHub environment and short-lived cloud credentials through OIDC where the cloud provider supports it.

## Deployment workflow shape

The steps below show the control flow. Replace the placeholder commands with the deployment provider's official action or CLI.

~~~yaml
name: Deploy application

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Build and test
        run: |
          ./scripts/test.sh
          ./scripts/build.sh
      - name: Package deployable output
        run: tar -czf application.tgz dist/

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - name: Deploy the tested artifact
        run: echo "Download and deploy application.tgz to staging"
      - name: Smoke test
        run: echo "Check the staging health endpoint"

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy same release
        run: echo "Deploy the approved artifact to production"
      - name: Verify production
        run: echo "Run a safe production health check"
~~~

In a complete workflow, upload the artifact at the end of the build job and download it in deployment jobs. Environments can restrict branches, hold secrets, and require reviewers depending on repository configuration. The workflow YAML alone does not create every protection: configure the environment settings in the repository.

## Choose authentication and permissions

Prefer OIDC federation over a long-lived cloud access key where available. Grant the workflow `id-token: write` only to the job that requests an OIDC token, and configure the cloud trust policy to restrict repository, branch, and environment identity. Avoid printing tokens, environment dumps, or deployment credentials.

If using a provider-specific action, read its official docs and pin it to a reviewed release or commit. Keep the cloud role limited to the resources and operations required for deployment.

## Recovery plan

A deployment is not complete just because the command returned success. Add a health check, define how to detect a bad release, and document a rollback or forward-fix procedure. Make deployments repeatable and safe to retry.

## Exercises

1. Why promote the same tested artifact from staging to production?
2. What can a protected GitHub environment add to a production job?
3. Which job needs `id-token: write) when using OIDC?
4. Name one post-deployment verification step.

## Challenge

Design a workflow with build/test, staging deployment, a staging smoke check, and a protected production deployment. Ensure production waits for staging and that only the deployment job receives cloud authentication permissions.

## Answers

1. It guarantees production receives the artifact that passed earlier checks, rather than a newly built variant.
2. It can provide environment-scoped secrets, branch restrictions, and required reviewers/approvals.
3. Only the job that requests a cloud OIDC token should receive that permission.
4. Check a health endpoint, perform a read-only application request, or run a smoke test that verifies core behavior.
5. Use job dependencies (`needs`), artifact transfer, environment protection, and narrowly scoped permissions.

## Further reading

- [Deploying with GitHub Actions](https://docs.github.com/en/actions/deployment/about-deployments)
- [Using environments for deployment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)
- [OpenID Connect reference](https://docs.github.com/en/actions/concepts/security/openid-connect)


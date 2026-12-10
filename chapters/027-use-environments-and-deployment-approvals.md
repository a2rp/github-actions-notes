# Use Environments and Deployment Approvals

## Learning goals

Represent deployment targets with GitHub environments, protect production with approvals and branch rules, and scope deployment secrets correctly.

## What is an environment?

A GitHub environment represents a target such as development, staging, or production. A job that references an environment can use its variables and secrets and may be subject to protection rules. Environment deployment records show which workflow run deployed to that target.

Environments help separate deployment configuration. The staging job should not automatically receive production credentials, and test jobs usually do not need any deployment secrets.

## Reference an environment

A deployment job can name an environment:

~~~yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.example.test
    permissions:
      contents: read
      id-token: write
    steps:
      - name: Deploy after environment checks
        run: echo "Add the hosting provider's deployment command"
~~~

The deployment command is a placeholder. Configure the environment named staging in repository settings and use your hosting provider's official authentication method. Add environment-specific secrets or variables only when needed.

## Protect production

For production, configure required reviewers, allowed deployment branches or tags, and any wait timer or protection rule available to your repository. A protected environment can pause a job before it receives environment secrets until approval requirements are satisfied.

Do not depend on a human approval alone to secure a deployment. Keep token permissions narrow, validate the artifact, restrict trusted refs, and ensure the cloud role allows only the required operation.

Private repository feature availability can depend on account plan and organization policy. Check current GitHub documentation before designing a workflow around environment protection.

## Common mistakes

- Using one secret for staging and production.
- Naming an environment in YAML but never configuring its protections.
- Assuming environment secrets are available before approval.
- Allowing any branch to deploy to production.
- Rebuilding a different artifact after the one that passed tests.
- Using the environment URL as proof that the site is healthy.

## Exercises

1. What is a GitHub environment used to represent?
2. When can environment secrets become available to a job?
3. Name two protections to consider for production.
4. Why should staging and production use separate credentials?
5. What should a deployment URL prove?

## Challenge

Design two deployment jobs: staging deploys automatically after tests, while production waits for approval and can deploy only from main. State which secrets each job receives and how you verify the release.

### Sample solution

Create staging and production environments with different variables and credentials. The staging job runs after tests and references staging. The production job references production, is limited to main by environment branch rules, and requires a reviewer. It uses a previously tested artifact and runs a smoke test after deployment.

## Answers

1. A target where a workflow can deploy, such as staging or production.
2. When the job references the environment and satisfies its configured protection rules.
3. Required reviewer, deployment branch restrictions, wait timer, or custom protection.
4. A staging compromise should not grant access to production resources.
5. It identifies the target, but health must be checked separately with a smoke test or monitoring.
6. Environments organize deployments and secrets; token and cloud permissions still need least-privilege settings.

## Further reading

- [GitHub Docs: Using environments for deployment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)
- [GitHub Docs: Reviewing deployments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)
- [GitHub Docs: Managing environments](https://docs.github.com/en/actions/deployment/targeting-different-environments/managing-environments-for-deployment)

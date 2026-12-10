# Capstone: Automate Test, Release, and Deployment

## Goal

Build a small, understandable automation plan that validates a project, creates a release artifact, and deploys a reviewed version. This capstone brings together events, jobs, dependencies, artifacts, permissions, environments, and troubleshooting.

## Scenario

You maintain a small Node.js service with:

- package.json and a committed package-lock.json
- npm test and npm run build scripts
- a build output directory named dist/
- a staging deployment target and a production target
- production environment approval configured in repository settings

Use your real project commands and provider tooling when implementing the sample. The workflow below is a learning outline, not a complete cloud-provider deployment.

## Part 1: Continuous integration

Create .github/workflows/ci.yml:

~~~yaml
name: Service CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm

      - name: Install locked dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
~~~

Verify the commands locally first. Configure the CI check as required for merging only after confirming its exact check name in a pull request.

## Part 2: Create a versioned artifact

A release workflow should run from a trusted tag or a manually approved release process. It should check out the source, install locked dependencies, run tests, build, and package the output. Upload the result as an artifact or publish it to a registry using the appropriate permissions. Record the source commit and release version so the artifact can be traced back.

Do not publish production artifacts from arbitrary pull request code. Keep package write permission limited to the publishing job.

## Part 3: Deploy in sequence

A deployment workflow should follow this order:

1. Select a trusted release artifact.
2. Deploy it to staging.
3. Run a smoke test against staging.
4. Wait for the protected production environment approval.
5. Deploy the same artifact to production.
6. Run a production health check and document rollback.

Use job dependencies so production cannot start before staging succeeds. Set concurrency for the shared production target so deployments do not overlap. Give the deploy job only the environment and cloud permissions it needs. Prefer OIDC for cloud authentication rather than a long-lived access key when supported.

## Security review

Before enabling the pipeline, check:

- Pull request jobs have no deployment credentials.
- Workflow and job permissions are minimal.
- Third-party actions come from trusted sources and follow the chosen pinning policy.
- Production branch restrictions and reviewers are configured in the environment settings.
- Secrets never appear in logs, artifacts, summaries, or Docker image layers.
- Untrusted event values are not interpolated into shell source.
- A rerun or partial deployment has a safe recovery plan.

## Verification checklist

- [ ] A pull request runs tests and build without deployment.
- [ ] A failing test makes the CI check fail.
- [ ] A trusted release produces a traceable artifact.
- [ ] Staging deploy waits for the artifact and passes a smoke test.
- [ ] Production waits for staging and the configured approval.
- [ ] The same artifact is promoted to production.
- [ ] Production deployments cannot overlap.
- [ ] A health check and rollback/forward-fix procedure are documented.

## Exercises

1. Why should a pull request not deploy to production?
2. What should make the CI job fail when a test fails?
3. Why should staging and production use the same artifact?
4. What setting protects production with a reviewer approval?
5. Why serialize deployments to a shared production target?

## Final challenge

Implement the capstone in a practice repository. First add CI and verify a green pull request. Then add release artifact creation. Finally add staging and protected production deployment using the provider's official deployment documentation. Test failure cases safely, such as a deliberately failing test in a branch, and document the recovery path.

## Answers and sample design

1. Pull request code may be untrusted and should not receive production credentials or cause real production side effects.
2. The test process must return a non-zero exit status; the workflow should not swallow that failure.
3. Promoting one artifact ensures the version tested in staging is exactly the version deployed to production.
4. Configure a protected GitHub environment with required reviewers and branch restrictions, then target that environment from the production job.
5. Concurrent changes can race, overwrite one another, or leave service state inconsistent. A shared concurrency group prevents overlapping runs.
6. The example CI file is the first deliverable. The release job should package a tested revision; deployment jobs should depend on the prior successful stage, use a protected environment, and verify service health.

## Course complete

You have practiced the core GitHub Actions workflow lifecycle: authoring YAML, choosing triggers, organizing jobs, passing data, testing code, handling permissions and secrets, publishing artifacts, deploying safely, and debugging failures. Continue to verify current GitHub documentation because runner images, action releases, security guidance, and billing terms evolve.

## Further reading

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Deployments and environments](https://docs.github.com/en/actions/deployment/about-deployments)
- [Security hardening](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)


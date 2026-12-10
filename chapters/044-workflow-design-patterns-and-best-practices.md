# Workflow Design Patterns and Best Practices

## Learning goals

Choose clear workflow boundaries, apply least privilege, reduce needless duplication, and design automation that is understandable and recoverable.

## Start with the outcome

Before writing YAML, state what the workflow should accomplish, which events should start it, what files it needs, and what side effects it may perform. This prevents a workflow from accumulating unrelated responsibilities.

A useful separation is:

- **CI:** validate pull requests and default-branch commits.
- **Release:** create versioned artifacts from a trusted tag or approved release.
- **Deployment:** promote a known artifact to a protected environment.
- **Maintenance:** perform scheduled or manually requested repository upkeep.

Small repositories may use fewer files, but keep distinct trust levels and side effects clear.

## A practical design checklist

### Security

- Set explicit minimal permissions.
- Keep secrets out of untrusted pull request jobs.
- Prefer OIDC over long-lived cloud keys where supported.
- Review action publishers and pin actions according to policy.
- Treat event text and branch names as untrusted input.
- Protect production with environments and approvals.

### Reliability

- Use dependency lockfiles and explicit runtime versions.
- Add timeouts to jobs that can hang.
- Make deployment actions safe to retry where possible.
- Upload reports when they help diagnose failures.
- Cancel only work that is safe to interrupt.
- Keep a recovery or rollback plan for production changes.

### Maintainability

- Name workflows, jobs, and steps so a failure is easy to understand.
- Use reusable workflows for repeated end-to-end processes and composite actions for repeated step sequences.
- Avoid a large matrix unless every combination is supported and useful.
- Document required repository settings and environment secrets.
- Keep workflow changes in pull requests and review them like application code.

## Avoid common overengineering

Not every small workflow needs a custom action, a matrix, a cache, and multiple reusable layers. Each abstraction adds a debugging boundary. Begin with the simplest structure that meets the safety and reliability needs, then extract repeated logic when duplication becomes costly.

## Example: separate CI and deployment intent

~~~yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: ./scripts/test.sh
~~~

This workflow only validates code. A separate deployment workflow can use a protected environment, cloud authentication, and deployment-specific permissions. That separation makes it easier to reason about what untrusted code can reach.

## Exercises

1. Why should CI and production deployment responsibilities be clear?
2. Name three security controls for a workflow.
3. When should a repeated sequence become a reusable workflow or composite action?
4. Why can too many abstractions make automation harder to maintain?

## Challenge

Review a workflow repository and create a short design review. Identify its triggers, permissions, secrets, third-party actions, jobs with side effects, and recovery approach. Recommend one security improvement and one simplification.

## Answers

1. They have different trust levels and side effects; clear separation avoids giving ordinary test jobs deployment access.
2. Least-privilege permissions, secret isolation, trusted action review/pinning, OIDC, safe input handling, and protected environments.
3. Extract it when repetition is real and the shared behavior has a stable interface that saves maintenance work.
4. Each layer adds another place to inspect when a run fails and can hide behavior from maintainers.
5. A strong review ties recommendations to concrete workflow lines and explains how each change will be validated.

## Further reading

- [Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [Reusing workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
- [GitHub Actions best practices](https://docs.github.com/en/actions)


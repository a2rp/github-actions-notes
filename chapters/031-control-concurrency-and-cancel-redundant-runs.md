# Control Concurrency and Cancel Redundant Runs

## Learning goals

Limit overlapping workflow runs, cancel outdated checks when safe, serialize deployments, and avoid canceling important production work accidentally.

## What is concurrency?

Concurrency controls how many runs with a matching group may run at once. It can stop several commits from launching duplicate work or prevent two deployments from racing against each other.

A concurrency group can be defined at workflow or job level. For pull request checks, a group based on workflow and branch can cancel an older run when a newer commit arrives:

~~~yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
~~~

This may save runner time when only the newest branch result matters. It is not suitable for every workflow.

## Serialize deployments

For production deployment, use a stable group and avoid canceling an active release unless you have designed safe interruption behavior:

~~~yaml
jobs:
  deploy:
    concurrency:
      group: production-deploy
      cancel-in-progress: false
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy using a protected environment"
~~~

A concurrency group helps control simultaneous runs, but it does not replace environment approvals, deployment branch restrictions, or application-level locks. Decide what should happen to pending runs when a newer one arrives, and test the behavior.

## Choose a useful group key

If the group is too broad, unrelated branches can block each other. If it is too narrow, duplicate runs can overlap. Include the workflow and ref where that matches the purpose. For a shared production target, a stable group name can prevent two branches from deploying at the same time.

Concurrency group names should avoid collisions between workflows that should remain independent. Understand whether you define the setting at workflow or job level and which runs it affects.

## Exercises

1. What problem can concurrency solve?
2. Why might cancel-in-progress be appropriate for pull request tests?
3. Why might cancel-in-progress be dangerous for a production deployment?
4. What happens if a group key is too broad?
5. Does concurrency replace environment protection?

## Challenge

Configure pull request checks so a new commit can cancel older checks for the same branch. Configure production deployment so only one deploy runs at a time and an active deployment is not automatically canceled. Explain both group choices.

### Sample solution

Use a group containing workflow and ref for checks with cancel-in-progress enabled. Use one stable production group for deployment and disable automatic cancellation. Add a protected production environment and ensure the deploy job only runs after validation.

## Answers

1. It limits overlapping runs that could waste resources or race against a shared target.
2. Older checks are no longer useful once a newer commit exists.
3. It could interrupt a release while resources are only partly updated.
4. Unrelated work may block or cancel each other.
5. No. Concurrency controls run overlap; environment rules control deployment access and approval.
6. Choose the group based on the resource being protected and the consequences of cancellation.

## Further reading

- [GitHub Docs: Control workflow concurrency](https://docs.github.com/en/actions/using-jobs/using-concurrency)
- [GitHub Docs: Concurrency syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#concurrency)
- [GitHub Docs: Deployment environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments)

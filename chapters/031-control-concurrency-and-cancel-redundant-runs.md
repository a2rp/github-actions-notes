# Control Concurrency and Cancel Redundant Runs

## Learning goals

After this chapter, you can explain concurrency groups, cancel outdated checks safely, and serialize deployments that must not overlap.

## What concurrency controls

Each workflow run is a separate execution. When many commits arrive quickly, several runs may do the same expensive work. A concurrency group names runs that should coordinate. GitHub allows one run in that group at a time and can keep a pending run; `cancel-in-progress` tells it whether to stop the active run when a newer one arrives.

Choose the group carefully. A pull request's branch is usually a good key for CI. A production deployment may need one shared group for the production environment so that two branches cannot deploy simultaneously.

## Cancel older pull request checks

~~~yaml
name: Pull request checks

on:
  pull_request:
    branches: [main]

concurrency:
  group: \${{ github.workflow }}-\${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Run tests for this change"
~~~

If a contributor pushes another commit to the same pull request, the older check is usually no longer useful, so it can be canceled. Including the workflow name avoids unrelated workflows sharing a group. Using the pull request number keeps the group stable for that PR.

For a workflow that should never cancel an active run, set `cancel-in-progress: false`. Concurrency still prevents simultaneous runs in the group, but a newer run waits instead of interrupting the active one.

## Serialize production deployments

~~~yaml
name: Deploy production

on:
  workflow_dispatch:

concurrency:
  group: production-deploy
  cancel-in-progress: false

jobs:
  deploy:
    environment: production
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy the approved release"
~~~

The fixed group makes production deployments from this workflow wait for one another. A fixed group is appropriate when the protected resource is shared. If you include a branch name, two branches might deploy concurrently and defeat the goal.

## Scope and practical choices

- Put concurrency at workflow level when all jobs in a run should share the same policy.
- Put it on a job when only one job, such as deployment, must be serialized.
- Cancel CI runs that are safely superseded; avoid canceling database migrations or partially completed releases without a recovery plan.
- Concurrency is not a queueing system for every commit. Design workflows so the newest useful change receives attention.
- Test the group expression with pull requests and branch pushes. Similar group names coordinate runs.

## Common mistakes

1. **Canceling important work:** a deployment can be left halfway through. Use `false` for jobs that need to finish, and add safe retry/rollback behavior.
2. **Grouping all CI together:** one shared constant can cancel or block unrelated branches. Add a branch or PR identity to CI groups.
3. **Using a unique value everywhere:** if every run has a unique group, no runs coordinate.
4. **Assuming concurrency means exactly-once deployment:** retries and external failures still happen. Make deployment steps idempotent when possible.

## Exercises

1. A PR gets three commits in two minutes. Which checks should normally remain active?
2. Two workflow files deploy to the same production site. What shared group should they use?
3. Should a database migration cancel when a newer commit arrives? Explain the operational risk.
4. Why does a concurrency group containing the run ID fail to combine runs?

## Challenge

Add a concurrency policy to a PR workflow that cancels stale checks for the same PR but lets checks for different PRs run independently. Then add a separate fixed group to a production deployment job and prevent cancellation of an active deployment.

## Answers

1. Normally keep the newest commit's check; older checks for the same PR are superseded. Checks for other PRs remain independent.
2. Choose a shared name such as `production-deploy` for both workflows/jobs that target the same production resource.
3. Usually do not cancel it automatically. An interrupted migration may leave the database in an unknown intermediate state; use a controlled migration and recovery strategy.
4. Every run ID differs, so each run is placed in a different group and cannot coordinate with another run.

One possible PR configuration is:

~~~yaml
concurrency:
  group: \${{ github.workflow }}-pr-\${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
~~~

For production, use a job-level `concurrency` with `group: production-deploy` and `cancel-in-progress: false`.

## Further reading

- [Control workflow concurrency](https://docs.github.com/en/actions/using-jobs/using-concurrency)
- [Workflow syntax: concurrency](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#concurrency)

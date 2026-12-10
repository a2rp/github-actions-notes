# Trigger Workflows with Events

## Learning goals

Understand workflow triggers, choose events for common tasks, restrict when workflows run, and avoid duplicate or unsafe runs.

## What is an event?

An event is something that happens in GitHub or on a schedule that can start a workflow. The event is configured under the top-level on key. A workflow can listen for one event or several.

~~~yaml
on:
  push:
  pull_request:
  workflow_dispatch:
~~~

This example can run when a push happens, when a pull request event occurs, or when a user manually starts the workflow. In a real repository, add filters so it runs on the branches and files relevant to the task.

## Common event choices

- **push:** A commit is pushed to a branch or tag. Useful for checks after code is updated.
- **pull_request:** A pull request is opened, synchronized with new commits, or otherwise changed. Useful for reviewing proposed code.
- **workflow_dispatch:** A person starts the workflow manually. Useful for maintenance tasks or controlled deployment.
- **schedule:** GitHub starts a workflow at a scheduled time. Useful for recurring checks.
- **release:** A release event occurs. Useful for packaging or publishing a release.
- **issues:** An issue is opened or edited. Useful for triage automation.
- **workflow_run:** A different workflow completes. This can connect workflows, but needs careful security design when the first workflow processes untrusted code.

An event can have activity types. For example, a pull request workflow can limit itself to opened and synchronize actions. Specify only the event actions you need to avoid unnecessary runs.

## Avoid confusing duplicate runs

If a workflow listens to both push and pull_request, one contribution may produce multiple runs. That may be desired: one run can check the branch push and another can check the proposed merge. If it is not useful, adjust triggers or filters. Think through what should happen when a pull request is merged, because merging creates a push to the target branch.

Scheduled workflows can be delayed during high load and are not a real-time clock. Use an external scheduling or monitoring service if exact timing is critical. A workflow's default-branch and activity requirements may affect whether a scheduled run is created.

## Choose triggers by intent

For CI, use pull_request for proposed changes and push for commits on important branches. For a manually approved deployment, use a manual event plus a protected environment. For a weekly dependency audit, use schedule and a manual trigger so you can also run it on demand.

Start with the minimum triggers necessary. More triggers mean more runs, more logs, and potentially more exposure to untrusted event data.

## Exercises

1. Which event is commonly used to test proposed pull request changes?
2. Which event lets a person start a workflow on demand?
3. Why might a workflow with push and pull_request run twice for one contribution?
4. Is schedule guaranteed to start at an exact second?
5. Why should workflow_run triggers be reviewed carefully?

## Challenge

Create a CI workflow that runs for pull requests targeting main, pushes to main, and can be started manually. Write down one way this could create duplicate checks and whether you would keep both events.

### Sample solution

Use pull_request with branches containing main, push with branches containing main, and workflow_dispatch. Keep both push and pull_request if you want checks on direct changes and on proposed changes. If the same commit receives duplicate expensive jobs, refine the trigger plan.

## Answers

1. pull_request.
2. workflow_dispatch.
3. The same change may cause a branch update and a pull request update, both of which match triggers.
4. No. Scheduled workflows can be delayed.
5. A downstream workflow may receive privileges or secrets and accidentally trust data produced by an untrusted workflow.
6. Use only the triggers that serve a clear purpose, then inspect Actions runs after a test change.

## Further reading

- [GitHub Docs: Events that trigger workflows](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows)
- [GitHub Docs: Workflow syntax for events](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#on)
- [GitHub Docs: Manually running a workflow](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow)

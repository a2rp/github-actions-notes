# Schedule and Manually Run Workflows

## Learning goals

Schedule recurring work with cron syntax, start a workflow on demand, accept simple manual inputs, and understand why schedules are not exact timers.

## Schedule a recurring workflow

The schedule event uses a cron expression with five fields: minute, hour, day of month, month, and day of week. GitHub schedule times are in UTC.

~~~yaml
on:
  schedule:
    - cron: "17 6 * * 1"
  workflow_dispatch:
~~~

This example requests a scheduled run at 06:17 UTC every Monday and also allows a manual run. A cron schedule does not guarantee an exact start time. Runs can be delayed during busy periods, and high-load schedules at the start of an hour are more likely to be delayed. Pick an off-minute time when possible.

Scheduled workflows need to be present on the default branch to run. If the default branch changes, check where the workflow file lives. Do not use a schedule as a precise alarm or for time-critical safety operations.

## Read a cron expression

- The first field is the minute, from 0 to 59.
- The second is the hour, from 0 to 23 UTC.
- The third is the day of the month.
- The fourth is the month.
- The fifth is the day of the week.

Examples:

- "0 9 * * 1-5" requests 09:00 UTC on weekdays.
- "30 2 1 * *" requests 02:30 UTC on the first day of each month.
- "15 4 * * 0" requests 04:15 UTC on Sundays.

Use GitHub's cron documentation or a trusted cron explainer to validate your expression. Avoid creating schedules that run much more often than the task needs.

## Manually start a workflow

The workflow_dispatch event adds a manual run option in the Actions interface. You can also start a workflow with GitHub CLI:

~~~powershell
gh workflow list
gh workflow run maintenance.yml --ref main
~~~

The exact file name and branch must exist in the repository. A workflow can define inputs so a person selects a target, environment, or action. Validate inputs before using them, especially if they influence a shell command or deployment.

~~~yaml
on:
  workflow_dispatch:
    inputs:
      mode:
        description: "Choose a safe operation"
        required: true
        type: choice
        options:
          - preview
          - report
~~~

A manual input is a request, not proof that the value is safe. Use conditions and permissions to prevent a preview choice from accidentally deploying to production.

## Exercises

1. What timezone does schedule use?
2. What does "30 2 1 * *" request?
3. Why should scheduled automation avoid exact timing assumptions?
4. What must be true for a scheduled workflow to run?
5. Why validate a workflow_dispatch input?

## Challenge

Create a weekly maintenance workflow that runs at 06:17 UTC on Mondays and can also be started manually. Add a manual choice between preview and report, then explain why neither choice should accept arbitrary shell text.

### Sample solution

Configure a schedule cron expression of "17 6 * * 1" and a workflow_dispatch event with a choice input offering preview and report. Use explicit conditions for each safe operation and do not insert arbitrary user text into a shell command.

## Answers

1. UTC.
2. 02:30 UTC on the first day of every month.
3. Starts can be delayed by service load, so schedules are approximate rather than real-time timers.
4. It must be configured on the repository's default branch, and Actions must be enabled.
5. Inputs can be untrusted. Validation prevents invalid targets and command injection or accidental destructive behavior.
6. Use manual inputs for clear, limited choices; use a separate approval gate for production changes.

## Further reading

- [GitHub Docs: Events that trigger workflows](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#schedule)
- [GitHub Docs: Manually running a workflow](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow)
- [GitHub Docs: Workflow syntax for manual events](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#onworkflow_dispatch)

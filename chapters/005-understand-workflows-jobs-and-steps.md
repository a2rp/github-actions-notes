# Understand Workflows, Jobs, and Steps

## Learning goals

Distinguish workflows, jobs, steps, actions, and runners, then use that structure to organize a simple automation.

## Workflow: the complete automation

A workflow is the whole YAML file that describes triggers and one or more jobs. A repository may have several workflow files: one for tests, another for releases, and another for scheduled maintenance. Each workflow can start independently when its event occurs.

A workflow can contain multiple jobs. Jobs run in parallel by default, each on its own runner. Add a dependency when one job must wait for another. A job contains ordered steps that execute on the same runner and share its workspace.

## Job: a group of work

A job declares its runner and steps. Jobs provide a useful boundary for permissions, environment, timeout, and dependencies. For example, you might create one job to test code and a second job to deploy it only after tests succeed.

~~~yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Check out source
        uses: actions/checkout@v7
      - name: Run project tests
        run: npm test

  package:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Create package
        run: echo "Package after tests succeed"
~~~

The package job has needs: test, so it waits for the test job. Without needs, the jobs may run at the same time. Separate jobs use separate runners, so a file created in the test job does not automatically appear in the package job. Use artifacts or another explicit transfer mechanism when data must cross jobs.

## Step: a command or reusable action

A step either executes a shell command with run or calls an action with uses. For example, checkout is an action that prepares repository files in the workspace, while npm test is a shell command. Steps in a job run in order unless conditional behavior changes whether they run.

Use a descriptive name for every step. A log that says Run tests is easier to understand than a list of anonymous commands. Keep related commands together, but avoid making a single giant shell step that hides which part failed.

## Runner: the execution machine

The runs-on value chooses a runner environment. GitHub-hosted runners are maintained by GitHub. Self-hosted runners are machines managed by you or your organization. Runner choice affects operating system, available tools, performance, network access, and security boundaries.

A runner is temporary from a workflow's perspective. Do not rely on files from a previous job or a previous run being present. Install dependencies and create required files during the current workflow, or transfer them explicitly.

## Common vocabulary mistakes

- A workflow is not the same as a single job.
- An action is not the same as a runner; an action is a reusable step component.
- A job's steps share a workspace, but separate jobs do not share a runner by default.
- Jobs do not automatically wait for a previous job unless a dependency is declared.
- A green run means the workflow completed; it does not mean every possible test exists.

## Exercises

1. Which unit contains the complete automation definition?
2. What key makes a job wait for another job?
3. What is the difference between uses and run?
4. Do two jobs automatically share files created by the first job?
5. Which value selects the machine environment for a job?

## Challenge

Design a workflow with a test job and a report job. The report job should run only after tests pass. In the report job, print a message. Explain why the jobs do not share files automatically.

### Sample solution

Define jobs named test and report. Give report the dependency needs: test, select a runner for each job, and add a print step in report. Each job receives a separate runner, so files must be transferred with an artifact or recreated.

## Answers

1. The workflow.
2. needs.
3. uses calls a reusable action; run executes a shell command.
4. No. Each job normally runs on its own runner.
5. runs-on.
6. Steps within one job run sequentially by default, and each job's steps use that job's runner.

## Further reading

- [GitHub Docs: Workflows and jobs](https://docs.github.com/en/actions/writing-workflows/about-workflows)
- [GitHub Docs: Jobs](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobs)
- [GitHub Docs: Workflow runs](https://docs.github.com/en/actions/managing-workflow-runs)

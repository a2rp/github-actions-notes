# Build Your First Workflow

## Learning goals

Create a minimal workflow, understand when it runs, and learn how to inspect its log when something goes wrong.

## Before you begin

You need a repository where GitHub Actions is enabled and permission to push a branch. This chapter uses a harmless workflow that prints information. It will not publish packages, deploy a site, or change repository settings.

Create the file .github/workflows/first-workflow.yml. The directory must be named workflows beneath .github.

## Your first workflow

~~~yaml
name: First workflow

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

jobs:
  hello:
    name: Say hello
    runs-on: ubuntu-latest
    steps:
      - name: Show a greeting
        run: echo "Hello, GitHub Actions!"

      - name: Show the current commit
        run: echo "Commit: $GITHUB_SHA"
~~~

The workflow runs when a push reaches main or when a person starts it manually. The job runs on a GitHub-hosted Ubuntu runner. The first step prints a greeting. The second prints the commit identifier supplied by GitHub.

The permission contents: read is enough for this example because it only reads repository content. Good habits begin early: do not give a workflow write permissions unless a step needs them.

## Commit and run it

Add the workflow on a branch, commit it, and push:

~~~bash
git switch -c learn/first-workflow
git add .github/workflows/first-workflow.yml
git commit -m "Add first Actions workflow"
git push -u origin learn/first-workflow
~~~

A push to the branch shown above will not match the main-branch filter, but the manual trigger is available after the workflow file is present on the repository's default branch. For the simplest practice, make the first commit directly to your practice repository's default branch, or temporarily change the branch filter to match your learning branch. On a team project, use a pull request and choose a trigger that safely validates pull requests.

Open the Actions tab, select First workflow, and choose Run workflow if the workflow exists on the default branch. Select the branch and start it. Open the run, select the hello job, and expand each step to read its output.

## Read the result

A successful run means all job steps exited successfully. If a shell command exits with a non-zero status, GitHub normally marks that step and job as failed and stops later steps in that job unless you configure a different behavior.

If no run appears, inspect the trigger and branch filters. If the run appears but fails, inspect the first failed step and its exact command output. Fix the cause; do not hide it with continue-on-error unless the failure is intentionally non-blocking.

## Exercises

1. What two events can start the example workflow?
2. Which runner operating system does the job use?
3. What does GITHUB_SHA represent?
4. What does a red failed step tell you?
5. Why is contents: read sufficient for this example?

## Challenge

Change the workflow to use your own workflow name, add a step that prints the repository name, and make it run manually. Start it from GitHub and confirm both values appear in the job log.

### Sample solution

Use a name such as Repository greeting, keep workflow_dispatch under on, and add a run step that prints the repository context using the GitHub-provided repository variable. Push the workflow to the default branch, run it from the Actions tab, and check the expanded steps.

## Answers

1. A push to main and a manual workflow_dispatch event.
2. Ubuntu.
3. The commit SHA associated with the workflow run.
4. That the step's command returned a failure status or the action reported an error; the log gives the specific cause.
5. The workflow only prints values and does not write to the repository.
6. A manual trigger lets a person run the workflow on a selected branch when needed.

## Further reading

- [GitHub Docs: Quickstart for GitHub Actions](https://docs.github.com/en/actions/writing-workflows/quickstart)
- [GitHub Docs: Manually running a workflow](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow)
- [GitHub Docs: Workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)

# Start Here and Understand GitHub Actions

## Learning goals

After this chapter, you will be able to explain what GitHub Actions does, name common automation tasks, identify the basic parts of a workflow, and decide when automation is useful.

## What is GitHub Actions?

GitHub Actions is GitHub's automation service. You describe a task in a YAML file stored in your repository. GitHub starts that task when a chosen event happens, such as a push, a pull request, a schedule, or a manual request.

A running automation is called a **workflow run**. A workflow can build your project, run tests, check formatting, publish a package, or deploy a website. It can also automate repository housekeeping, such as adding a label when an issue is opened.

### Everyday analogy

Imagine a bakery:

- The recipe is the workflow file.
- A customer placing an order is an event.
- The kitchen station is a runner.
- A set of tasks, such as mixing and baking, is a job.
- Each individual instruction is a step.
- The finished cake is an artifact.

This analogy helps you remember the parts, but workflows can also run jobs in parallel and react to many different events.

## Why automate?

Suppose you manually run tests every time you change code. You might forget, use a different command, or discover a problem only after sharing the change. A workflow can run the same checks for every pull request.

Automation is useful when a task is:

- Repeated often.
- Easy to describe as steps.
- Important to perform consistently.
- Faster or more reliable when a computer performs it.

Automation is not automatically better for every task. A workflow with unclear steps, unnecessary permissions, or too many triggers can create noise. Start with one small task and expand when you understand it.

## The main building blocks

A workflow is a YAML document stored in the repository, usually under `.github/workflows/`.

- **Event:** What starts a workflow, for example a push or pull request.
- **Workflow:** The complete automated process described in one YAML file.
- **Job:** A group of steps that runs on a runner. Jobs can depend on each other or run in parallel.
- **Runner:** The machine that executes a job, such as a GitHub-hosted Linux machine.
- **Step:** One command or action inside a job.
- **Action:** A reusable component that performs a task, such as checking out repository files.
- **Artifact:** A file produced by a run that you may want to download or pass to another job.

## A tiny workflow example

Create `.github/workflows/hello.yml` in a repository:

~~~yaml
name: Say hello

on:
  workflow_dispatch:

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - name: Print a greeting
        run: echo "Hello from GitHub Actions!"
~~~

This workflow has a name, a manual trigger, one job called `hello`, a Linux runner, and one shell-command step. The `workflow_dispatch` event lets a person start the workflow from GitHub's Actions page. After you commit this file to GitHub, open the Actions tab, choose **Say hello**, and run it. The logs show the greeting.

YAML uses indentation to express structure. The `steps` list is indented under the job, and the `run` command is indented under its step. A spaces-versus-tabs or indentation mistake can make the file invalid.

## Examples of useful workflows

### Run tests for a pull request

A test workflow can check each proposed change before it is merged. Later chapters will explain the trigger, language setup, and test command in detail.

### Publish a static website

A workflow can build HTML, CSS, and JavaScript into a deployable folder, then publish that folder when changes reach the main branch.

### Create a release package

A workflow can build a tagged version of a project, run checks, and attach a downloadable package to a release.

### Keep security checks regular

Workflows can run selected security tools on pull requests or on a schedule. Security automation helps find issues, but people still need to understand and respond to the results.

## Where to find a workflow run

Open a repository and select **Actions**. The page lists workflows and their runs. Select a run to see its jobs, steps, logs, timing, and any uploaded artifacts. A green check usually means the workflow completed successfully; a red cross means some job failed. Always open the logs to learn what happened.

A workflow run is evidence that configured steps ran. It does not prove that every behavior is correct or that the software is secure.

## Exercises

1. In one sentence, what does GitHub Actions automate?
2. What is the difference between an event and a step?
3. Which building block describes the machine that executes a job?
4. Give two examples of repetitive tasks that could be automated.
5. Where does a workflow YAML file usually live?

## Challenge

In a practice repository, create the tiny manual workflow shown above. Start it from the Actions tab and find the step log containing the greeting. Then change the greeting, commit the edit, and run the workflow again.

### Sample solution

The file path should be `.github/workflows/hello.yml`. It should have the manual trigger `workflow_dispatch`, a job with `runs-on: ubuntu-latest`, and a step with a `run` command. After pushing the commit, start the workflow manually and verify the new text appears in the log.

## Answers

1. It runs repeatable tasks for a repository when chosen events happen.
2. An event starts or schedules the workflow; a step is one task inside a job.
3. The runner.
4. Running tests after a pull request, building a website after a push, publishing a release, or checking formatting.
5. Under `.github/workflows/` in the repository.
6. A green check means the configured jobs completed successfully; it does not guarantee that the project has no bugs.

## Further reading

- [GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/about-github-actions/understanding-github-actions)
- [GitHub Docs: Quickstart for GitHub Actions](https://docs.github.com/en/actions/writing-workflows/quickstart)
- [GitHub Docs: Workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)

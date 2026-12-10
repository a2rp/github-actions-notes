# Prepare a Repository for Automation

## Learning goals

By the end of this chapter, you will know what a repository needs before adding automation, how to create the workflow folder, how to choose a first safe task, and how to verify a workflow change.

## Start with a repository

A GitHub Actions workflow belongs to a Git repository. You can use a new practice repository or an existing project. For a first experiment, prefer a repository where a failed workflow will not block a release or affect real users.

Before editing, make sure you know:

- The repository owner and name.
- The default branch, often called main.
- How to make and push a commit.
- The language or tools the project uses, if you plan to build or test it.
- Whether Actions are enabled and whether the repository has usage restrictions.

A repository owner or organization administrator can control whether workflows run and which actions are allowed. If a workflow does not start at all, check repository settings and the Actions tab before rewriting YAML.

## Create the workflow directory and file

From the repository root, create the conventional directory structure:

~~~text
.github/
  workflows/
    hello.yml
~~~

The leading dot in .github is part of the directory name. The workflow file must use a YAML extension such as .yml or .yaml and be committed to the repository. A file elsewhere, such as workflows/hello.yml at the root, will not be discovered as a GitHub Actions workflow.

You can create the folder in your editor, file manager, or terminal. Then add the manual greeting workflow from Chapter 001. Keep one workflow per file when it makes the intent clearer; a repository can contain multiple workflow files.

## Choose a safe first automation

A good first task is small and read-only: print a message, check formatting, or run a test. Avoid beginning with a workflow that publishes packages, deletes data, or deploys to production. Those tasks need more configuration and stronger safeguards.

For example, a simple documentation check might run a spell checker or verify that required files exist. A test workflow can start with one command that you already run locally. If you cannot explain what a command does, do not put it in an automatically running workflow yet.

## Commit and test the workflow

A workflow file has no effect on GitHub until you commit and push it. A typical Git sequence is:

~~~bash
git status
git add .github/workflows/hello.yml
git commit -m "Add greeting workflow"
git push
~~~

After pushing, open the repository's Actions tab. Find the workflow name and run. If it did not start, verify the file path, branch, event trigger, YAML syntax, repository Actions settings, and whether the workflow was enabled. If it ran and failed, open the run and inspect the first failing step.

## Exercises

1. Where must a workflow file be stored for GitHub to discover it?
2. Why is a practice repository useful for your first workflow?
3. Does creating the YAML file locally start a GitHub workflow?
4. Name three reasons a workflow might not start after a push.

## Challenge

In a practice repository, create .github/workflows/hello.yml, put in the simple manual workflow, commit and push it, then find the run in the Actions tab. Write down the repository name, workflow name, run result, and one thing you learned from the logs.

### Sample solution

The workflow must be under .github/workflows and pushed to GitHub. Use git status before staging to check what will be committed. After push, start the workflow using its manual trigger, inspect the run, and record whether it succeeded.

## Answers

1. Under the repository's .github/workflows directory.
2. You can experiment without accidentally affecting production or a release process.
3. No. It must be pushed to GitHub and have a trigger that can start it.
4. Wrong path, invalid YAML, event or branch filter mismatch, Actions disabled, workflow not enabled, or permissions and organization policy.
5. A workflow with a print-only command is safer because it does not alter or publish real project data.

## Further reading

- [GitHub Docs: Quickstart for GitHub Actions](https://docs.github.com/en/actions/writing-workflows/quickstart)
- [GitHub Docs: Managing GitHub Actions settings for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)
- [GitHub Docs: Workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)

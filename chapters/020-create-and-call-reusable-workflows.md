# Create and Call Reusable Workflows

## Learning goals

Define a workflow that another workflow can call, pass inputs and secrets deliberately, and understand the difference between workflow reuse and action reuse.

## Why reuse a workflow?

Several repositories may need the same test or release process. Copying YAML everywhere makes updates easy to forget. A reusable workflow centralizes a job-level pattern, such as a standard CI check or deployment procedure.

The called workflow must declare the workflow_call trigger. A caller invokes it as a job using uses:

~~~yaml
# .github/workflows/standard-checks.yml
name: Standard checks

on:
  workflow_call:
    inputs:
      runtime:
        description: "Runtime version to test"
        required: true
        type: string

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Show the selected runtime
        env:
          RUNTIME_VERSION: ${{ inputs.runtime }}
        run: echo "Configure runtime $RUNTIME_VERSION, then install and test"
~~~

A caller workflow can reference it:

~~~yaml
jobs:
  checks:
    uses: OWNER/REPOSITORY/.github/workflows/standard-checks.yml@main
    with:
      runtime: "22"
~~~

Use the appropriate owner, repository, path, and ref. For production, prefer a reviewed immutable reference or another controlled release reference instead of trusting an arbitrary moving branch.

## Pass inputs and secrets

Declare input types and required status in the called workflow. The caller supplies values using with. Declare secrets that are truly needed, or use secrets: inherit only when you understand the full access being passed. Avoid giving a reusable workflow every secret available to the caller.

Set permissions as narrowly as possible. A called workflow cannot increase the caller's token permissions beyond what the caller grants. For a deployment, use a protected environment and cloud OIDC or a tightly scoped credential.

Reusable workflows can also define outputs for the caller. Document the output names and their meaning. Keep sensitive values out of outputs and logs.

## Reusable workflow or composite action?

Use a reusable workflow when you want to share one or more jobs, their runner choices, permissions, dependencies, or environments. Use a composite action when you want a reusable sequence of steps inside an existing job. A normal action from Marketplace may also package a focused tool or operation.

A workflow that calls a reusable workflow uses the called workflow at the job level. You cannot put steps beside uses in that job; define additional work in another job with a dependency if needed.

## Exercises

1. Which trigger makes a workflow reusable?
2. At which level does a caller use a reusable workflow?
3. What does secrets: inherit do, and why should it be used carefully?
4. Can a called workflow grant itself broader token permissions than the caller?
5. When would a composite action be a better fit?

## Challenge

Create a reusable workflow that accepts a required project-name input, runs a harmless check, and is called by a second workflow. Document the expected input and use a reviewed ref if the caller is in another repository.

### Sample solution

Define workflow_call and the required typed input in the called YAML file. Add a job to the caller with uses pointing to the workflow file and ref, and pass the input through with. Keep permissions minimal and do not pass secrets unless the called workflow actually requires them.

## Answers

1. workflow_call.
2. At the job level, using the called workflow path and reference.
3. It passes all caller-available secrets to the called workflow; use it only when every inherited secret is appropriate.
4. No. Its effective token access is limited by the caller's permissions and applicable policies.
5. When the reusable unit is a sequence of steps inside a job rather than a collection of jobs.
6. Document reusable workflow inputs, secrets, outputs, permissions, and supported reference versions.

## Further reading

- [GitHub Docs: Reusing workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
- [GitHub Docs: Workflow syntax for workflow_call](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#onworkflow_call)
- [GitHub Docs: Reusing workflows from other repositories](https://docs.github.com/en/actions/sharing-automations/reusing-workflows#calling-a-reusable-workflow)

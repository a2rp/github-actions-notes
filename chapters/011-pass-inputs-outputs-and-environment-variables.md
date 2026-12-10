# Pass Inputs, Outputs, and Environment Variables

## Learning goals

Pass configuration into steps, share a value between steps and jobs, and choose between inputs, environment variables, and outputs.

## Inputs, environment, and outputs

- An **input** is a value supplied to a reusable workflow, an action, or a manually started workflow.
- An **environment variable** is a named value available to a process or step.
- A **step output** is a value a later step can read.
- A **job output** exposes a step output to a dependent job.

Choose the narrowest scope. A value needed by one command can belong in that step's environment. A value needed by another job should be explicitly exposed as an output or transferred as an artifact.

## Set a value for a later step

GitHub provides a special file path in GITHUB_OUTPUT. Append a name-value pair to it; do not set the deprecated set-output command.

~~~yaml
steps:
  - name: Calculate a message
    id: message
    run: echo "text=Build finished" >> "$GITHUB_OUTPUT"

  - name: Use the step output
    env:
      MESSAGE: ${{ steps.message.outputs.text }}
    run: echo "$MESSAGE"
~~~

The first step has an id so its output can be referenced. The second step maps the output to an environment variable and prints it. Keep values simple; for complex multi-line data, consider an artifact or file transfer.

## Pass an output to another job

Jobs run on separate runners. Define a job output from a step output, then make another job depend on it:

~~~yaml
jobs:
  prepare:
    runs-on: ubuntu-latest
    outputs:
      greeting: ${{ steps.make.outputs.text }}
    steps:
      - id: make
        run: echo "text=Hello from prepare" >> "$GITHUB_OUTPUT"

  use-result:
    needs: prepare
    runs-on: ubuntu-latest
    steps:
      - env:
          GREETING: ${{ needs.prepare.outputs.greeting }}
        run: echo "$GREETING"
~~~

The needs dependency ensures prepare finishes first. Outputs are designed for small values, not large files or secrets. Never use outputs as a place to store credentials.

## Set an environment variable for later steps

To make a non-secret value available to later steps in the same job, write it to GITHUB_ENV:

~~~yaml
- name: Set a version label
  run: echo "VERSION_LABEL=preview" >> "$GITHUB_ENV"

- name: Use the value
  run: echo "$VERSION_LABEL"
~~~

The writing step itself does not receive the newly written variable; later steps do. Environment variables are not automatically shared across jobs.

## Handle inputs and secrets carefully

For workflow_dispatch, define named inputs in the workflow and validate them. For reusable workflows, declare inputs with types and required settings. Avoid accepting arbitrary shell commands or unvalidated deployment targets. Secrets should be stored in GitHub settings and passed only to the step that needs them; do not echo them.

Windows PowerShell uses different syntax for environment variables than Bash. When changing runner operating system, update both the command and variable syntax or choose a cross-platform script.

## Exercises

1. Which mechanism is suited to pass a small value to a later step?
2. Why does a later job need needs when it consumes an earlier job's output?
3. Are environment variables written by one job available automatically to another?
4. Why should a large build folder be an output rather than an output string?
5. Do outputs provide a safe place for passwords?

## Challenge

Create two jobs. The first job writes a short text value to GITHUB_OUTPUT and exposes it as a job output. The second job depends on the first and prints the value using an environment variable. State what happens if the first job fails.

### Sample solution

Add an id to the first job's output-producing step, write a line to GITHUB_OUTPUT, map that step output under the job's outputs, and set needs on the second job. The second job reads needs.prepare.outputs.name and passes it into an environment variable. If prepare fails, the dependent job is skipped unless you explicitly define a safe alternate condition.

## Answers

1. A step output.
2. It declares ordering and makes the producing job's outputs available through the needs context.
3. No. Jobs use separate runner environments.
4. Outputs are for small text values; files should use artifacts or another file-transfer mechanism.
5. No. Outputs can be visible in logs or metadata. Store credentials as secrets.
6. GITHUB_ENV affects subsequent steps in the same job, while GITHUB_OUTPUT publishes a step output.

## Further reading

- [GitHub Docs: Workflow commands](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/workflow-commands-for-github-actions)
- [GitHub Docs: Defining outputs for jobs](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idoutputs)
- [GitHub Docs: Workflow dispatch inputs](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#onworkflow_dispatchinputs)

# Share Data Between Steps and Jobs

## Learning goals

Understand which data is already shared inside one job, pass a small value as an output, transfer a file as an artifact, and avoid placing secrets in workflow outputs.

## Steps in one job share a workspace

Steps in the same job execute on the same runner and share the job workspace. A file created by an earlier step can normally be read by a later step:

~~~yaml
steps:
  - name: Create a report
    run: echo "All checks passed" > report.txt

  - name: Read the report
    run: cat report.txt
~~~

This sharing applies only within that job. A different job runs on another runner and does not automatically receive report.txt.

## Use outputs for small text values

A step can write a small value to GITHUB_OUTPUT. Later steps refer to the step by its id:

~~~yaml
steps:
  - id: version
    run: echo "label=preview-1" >> "$GITHUB_OUTPUT"

  - name: Display label
    env:
      BUILD_LABEL: ${{ steps.version.outputs.label }}
    run: echo "$BUILD_LABEL"
~~~

For a value that needs to cross jobs, declare a job output and use needs:

~~~yaml
jobs:
  prepare:
    runs-on: ubuntu-latest
    outputs:
      label: ${{ steps.version.outputs.label }}
    steps:
      - id: version
        run: echo "label=preview-1" >> "$GITHUB_OUTPUT"

  announce:
    needs: prepare
    runs-on: ubuntu-latest
    steps:
      - env:
          BUILD_LABEL: ${{ needs.prepare.outputs.label }}
        run: echo "$BUILD_LABEL"
~~~

Outputs are appropriate for small strings such as a version number, selected target, or generated URL. Keep multi-line or large data in a file or artifact instead. Never use outputs to transport secrets; outputs can appear in logs or workflow metadata.

## Choose the right data transfer

- Same job, next step: workspace file or GITHUB_ENV.
- Small value to a later step: GITHUB_OUTPUT.
- Small value to a dependent job: job output plus needs.
- Build folder, test report, or binary between jobs: workflow artifact.
- Persistent data outside one workflow run: an appropriate package or external storage service.

Do not rely on a cache for required outputs. A cache can be absent or evicted.

## Exercises

1. Do steps in one job normally share files?
2. Do separate jobs share the same workspace by default?
3. What kind of information belongs in a job output?
4. Which mechanism transfers a test report between jobs?
5. Why should a password never be a job output?

## Challenge

Create a prepare job that writes a build label to an output and a report job that depends on it and prints the label. Separately explain how you would pass a generated coverage report file.

### Sample solution

Give the producing step an id, append label=value to GITHUB_OUTPUT, map that step output under the prepare job's outputs, and reference needs.prepare.outputs.label in report. For the coverage file, upload it as an artifact and download it in the dependent job.

## Answers

1. Yes, their steps share the job workspace and environment mechanisms.
2. No. Jobs normally receive separate runners.
3. A small, non-secret string such as a version label or status.
4. A workflow artifact.
5. Outputs and logs may be visible to people or tools that should not receive the secret.
6. Choose a transfer mechanism based on data size, lifetime, and whether another job needs it.

## Further reading

- [GitHub Docs: Workflow commands](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/workflow-commands-for-github-actions)
- [GitHub Docs: Job outputs](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idoutputs)
- [GitHub Docs: Workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)

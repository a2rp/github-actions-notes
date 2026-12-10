# Use Workflow Commands and Job Summaries

## Learning goals

Pass values between steps, write concise job summaries, create annotations, and understand why workflow commands must not expose secrets.

## Send data to later steps

Steps in the same job share a workspace but each shell process is separate. To set an environment variable for later steps, append a line to the path stored in GITHUB_ENV:

~~~yaml
steps:
  - name: Create a value
    run: echo "BUILD_LABEL=preview" >> "$GITHUB_ENV"

  - name: Use it later
    run: echo "Label is $BUILD_LABEL"
~~~

To pass a small output from one step to another, give the first step an ID and write to GITHUB_OUTPUT:

~~~yaml
steps:
  - name: Make a label
    id: label
    run: echo "value=preview" >> "$GITHUB_OUTPUT"

  - name: Read the output
    env:
      LABEL: ${{ steps.label.outputs.value }}
    run: echo "Label is $LABEL"
~~~

Use environment variables for shell data rather than inserting untrusted text directly into a script. For larger files, use artifacts instead of writing multiline payloads to output files.

## Write a job summary

Append Markdown to GITHUB_STEP_SUMMARY to show useful results on the run summary page:

~~~yaml
- name: Summarize test result
  if: always()
  run: |
    echo "## Test run" >> "$GITHUB_STEP_SUMMARY"
    echo "- Commit: $GITHUB_SHA" >> "$GITHUB_STEP_SUMMARY"
    echo "- Job status: ${{ job.status }}" >> "$GITHUB_STEP_SUMMARY"
~~~

The always() condition permits the summary step to run after a previous step fails. Keep summaries short, useful, and free of credentials or sensitive customer data.

## Annotations, groups, and masking

GitHub supports workflow commands for warning/error annotations and grouped logs. A program can print a supported error annotation to point to a file and line. Use grouping for long logs so important information is easy to find.

If a sensitive value could accidentally appear in output, register a mask before logging could happen. Masking is a backup guard, not a reason to print secrets. The best practice is never to emit secret values at all.

Treat values written to environment/output files as data. If a value can contain newline characters, validate or encode it so it cannot add unintended commands or assignments. Follow GitHub's documented multiline-file syntax for multiline values.

## Exercises

1. Why does a value set in one shell step not automatically become a shell variable in another?
2. Which file should a step append to for a later step output?
3. What page displays content written to GITHUB_STEP_SUMMARY?
4. Is masking a secret a justification for printing it?

## Challenge

Write one step that produces a build label, a later step that reads it through a step output, and a final summary that includes the commit SHA and job result. Do not print secrets.

## Answers

1. Each step starts a separate shell process; persist values through the documented environment/output files.
2. The path in GITHUB_OUTPUT, using an ID on the producing step.
3. The workflow run's job summary.
4. No. Avoid outputting the secret; masking is only defense in depth.
5. Use an ID, append value=... to GITHUB_OUTPUT, map steps.label.outputs.value into an environment variable, and append Markdown to GITHUB_STEP_SUMMARY.

## Further reading

- [Workflow commands](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions)
- [Passing information between steps](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#setting-an-output-parameter)

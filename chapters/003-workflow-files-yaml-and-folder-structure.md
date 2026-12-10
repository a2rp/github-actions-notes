# Workflow Files, YAML, and Folder Structure

## Learning goals

Learn where workflow files live, read common YAML structures, use indentation correctly, and recognize syntax that frequently causes workflow errors.

## The required folder

GitHub discovers workflow definitions in the repository's .github/workflows directory. A repository can contain several YAML files there, each defining a different workflow:

~~~text
repository-root/
  .github/
    workflows/
      ci.yml
      deploy.yml
      scheduled-check.yaml
~~~

Use descriptive names such as ci.yml or deploy-docs.yml. The file name is for maintainers; the workflow's name field is what appears in the Actions interface.

## YAML indentation creates structure

YAML is a text format used for configuration. It uses indentation to show which values belong under which keys. Use spaces, not tabs, and keep a consistent indentation style.

~~~yaml
name: Example workflow

on:
  workflow_dispatch:

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Print a message
        run: echo "Hello"
~~~

Here, workflow_dispatch is nested under on; the greet job is nested under jobs; and the list of steps is nested under the job. If run is aligned with steps instead of the individual step, the YAML may parse differently or fail.

## Common YAML building blocks

- A mapping associates a key with a value, such as name: Example.
- A list uses a dash for each item, such as the jobs' step list.
- A string can be written as plain text or quoted text.
- A boolean value is true or false.
- A comment begins with a hash character and is ignored by the YAML parser.
- A multi-line block can use a pipe character, often for shell commands.

For example:

~~~yaml
steps:
  - name: Show two lines
    run: |
      echo "First line"
      echo "Second line"
~~~

Use quotes when punctuation could be interpreted specially or when a value could be confused with a YAML boolean or number. Keep shell code readable rather than compressing it into one long line.

## The special-looking on key

Some YAML tools have historically interpreted the word on as a boolean in YAML 1.1, which can confuse generic validators. GitHub's workflow parser understands on as the workflow trigger key. If a validator shows an unexpected result, make sure it is a GitHub Actions-aware validator and supports the syntax used by GitHub.

## Validate structure before pushing

Use editor YAML support, code review, and GitHub's workflow validation messages. A YAML syntax checker can help catch indentation mistakes, but it may not understand GitHub-specific expressions, events, or contexts. A file can be valid YAML and still be an invalid GitHub Actions workflow.

Troubleshooting approach:

1. Confirm the file extension and .github/workflows path.
2. Check indentation and list markers.
3. Look for missing colons, unmatched quotes, or incorrect nesting.
4. Confirm keys such as jobs, runs-on, and steps are in the right place.
5. Push to a practice repository and read GitHub's validation or run logs.

## Exercises

1. What makes GitHub recognize a file as a workflow?
2. In the example, which key contains the list of steps?
3. What character starts a YAML comment?
4. Why can a generic YAML validator accept a file that GitHub rejects?
5. Why should YAML indentation use spaces consistently?

## Challenge

Write a workflow file with one manual trigger, one job named inspect, and two steps: one prints the current directory and one prints a short message. Indent it so the steps are part of the job, then check the file in a GitHub-aware editor or validator.

### Sample answer

~~~yaml
name: Inspect repository

on:
  workflow_dispatch:

jobs:
  inspect:
    runs-on: ubuntu-latest
    steps:
      - name: Show location
        run: pwd
      - name: Show message
        run: echo "Workflow structure looks good"
~~~

## Answers

1. It is a committed YAML file in the repository's .github/workflows directory.
2. The steps key inside the job.
3. The hash character.
4. GitHub Actions adds its own schema, contexts, expressions, and event rules beyond basic YAML syntax.
5. Indentation determines parent-child structure; inconsistent spacing can change meaning or cause parse errors.

## Further reading

- [GitHub Docs: Workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [GitHub Docs: Workflow files](https://docs.github.com/en/actions/writing-workflows)
- [YAML official specification](https://yaml.org/spec/1.2.2/)

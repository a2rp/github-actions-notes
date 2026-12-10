# Build a Continuous Integration Workflow

## Learning goals

Build a repeatable CI workflow, understand what should happen on a pull request, and make the result visible as a required check.

## What CI does

Continuous integration (CI) automatically checks a proposed change. A typical workflow checks out the commit, installs the required tools, restores dependencies, runs tests and a build, and reports success or failure. CI gives reviewers evidence that the change works in a known environment.

Keep CI focused: it should be repeatable, reasonably fast, and safe to run on untrusted pull requests. A CI check should not deploy production or expose privileged secrets.

## A simple pull request workflow

Save this as `.github/workflows/ci.yml`. Replace the commands with the ones your project actually uses.

~~~yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  verify:
    name: Verify project
    runs-on: ubuntu-latest
    steps:
      - name: Check out source
        uses: actions/checkout@v7

      - name: Show repository state
        run: |
          git status --short
          echo "Commit: $GITHUB_SHA"

      - name: Run tests
        run: ./scripts/test.sh
~~~

The `pull_request` trigger checks proposed changes. The `push` trigger also verifies commits that land on the default branch. The read-only permission is enough for this sample because it only reads the repository and runs tests. Use the runner OS that matches your supported environment.

## Add setup and build steps

A language project usually needs explicit tool setup and dependency installation before tests:

~~~yaml
steps:
  - uses: actions/checkout@v7
  - name: Set up the language runtime
    run: echo "Install or select the project's supported runtime"
  - name: Install dependencies
    run: echo "Use the lockfile-based install command"
  - name: Test
    run: echo "Run the test suite"
  - name: Build
    run: echo "Build the production output"
~~~

Use the official setup action for your language, pin to a reviewed release or full commit SHA according to your security policy, and install from a lockfile where available. A green test command is only useful if it exits with a non-zero status when a test fails.

## Make CI a required check

In repository settings, configure branch protection or a ruleset for the target branch and require the workflow's check before merging. The exact check name can depend on the workflow and job names. Confirm it appears after a real pull request run before enforcing it for everyone.

## Design checklist

- Trigger CI for pull requests and relevant default-branch pushes.
- Give the workflow only the permissions it needs.
- Use deterministic dependency installation.
- Keep secrets away from untrusted fork code.
- Add a timeout or split very long suites when appropriate.
- Keep logs helpful, but never print credentials or sensitive data.
- Do not mark success when a command was skipped unintentionally.

## Exercises

1. Why run checks on both pull requests and pushes to the default branch?
2. What does `permissions: contents: read` allow this sample to do?
3. Where should a failed test communicate failure: log text alone or process exit code?
4. Name two ways to make CI reproducible.

## Challenge

Create a CI workflow for a small app. It should run on pull requests into `main` and pushes to `main`, have read-only repository permission, and run install, test, and build commands. Make its check required for merging after verifying the check name.

## Answers

1. Pull request runs provide pre-merge feedback; push runs confirm the merged commit still passes.
2. It can read repository contents, which is needed to check out source. It cannot write repository files or publish packages.
3. The test process must exit non-zero when it fails. A log line saying “failed” does not automatically fail a workflow.
4. Use a lockfile and a fixed runtime version; use consistent scripts and avoid relying on undeclared tools installed on a runner.
5. A solution should use `pull_request` and `push` events, set the minimal permission, then execute the project's actual install/test/build commands.

## Further reading

- [GitHub Actions quickstart](https://docs.github.com/en/actions/get-started/quickstart)
- [Workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [About status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks)


# Control Job Order and Dependencies

## Learning goals

Understand default job parallelism, sequence jobs with needs, inspect dependency results, and avoid deploying after failed validation.

## Jobs run in parallel by default

If a workflow contains several jobs with no dependency, GitHub can run them at the same time. This is useful when tasks are independent, such as testing two separate components.

When a job must wait for another, use needs:

~~~yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Run tests"

  package:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Package after tests succeed"
~~~

The package job starts only after test completes successfully. If test fails or is skipped, package is normally skipped too. This is a useful safety default for deployment and publishing.

## Depend on multiple jobs

A job can depend on multiple prerequisites:

~~~yaml
jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Unit tests"

  lint:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Lint"

  release:
    needs: [unit, lint]
    runs-on: ubuntu-latest
    steps:
      - run: echo "Release only after both checks pass"
~~~

The release job waits until both unit and lint succeed. A failed check blocks the release. Keep the dependency graph small enough that a teammate can understand it.

## Read job results and handle failure

The needs context provides results such as success, failure, skipped, or cancelled for prerequisite jobs. Conditions can change the default behavior. For example, a notification job might run after a failure:

~~~yaml
notify:
  needs: [unit, lint]
  if: failure()
  runs-on: ubuntu-latest
  steps:
    - run: echo "One or more checks failed"
~~~

Use failure() for diagnostics or notifications, not to force a deployment after tests fail. If you use always() for cleanup, ensure the cleanup itself is safe when setup was incomplete.

## Files do not flow between jobs

Even when jobs have a dependency, each job normally receives a separate runner. A file created by unit is not automatically present in release. Use workflow artifacts to pass build outputs or repeat a safe setup step. Do not assume needs means shared disk.

## Exercises

1. What is the default relationship between independent jobs?
2. What does needs: [unit, lint] mean?
3. If a prerequisite fails, what normally happens to a dependent job?
4. Does a job dependency transfer files?
5. Give a safe use of failure().

## Challenge

Create two independent jobs called check-a and check-b, then a final summary job that waits for both and prints a message only when both pass. Describe what happens when check-a fails.

### Sample solution

Set needs: [check-a, check-b] on the summary job. The job normally starts after both prerequisites complete successfully. If check-a fails, the summary job is skipped by default. Add a separate failure notification job if you need to report that result.

## Answers

1. They can run in parallel.
2. The job waits for both named jobs to complete successfully before running.
3. It is normally skipped.
4. No. Use an artifact or another explicit transfer method.
5. Send a failure notification or upload diagnostics after a check fails.
6. Use dependencies to express real prerequisites and preserve parallelism for independent work.

## Further reading

- [GitHub Docs: Using jobs in a workflow](https://docs.github.com/en/actions/writing-workflows/about-workflows#creating-dependent-jobs)
- [GitHub Docs: needs context](https://docs.github.com/en/actions/learn-github-actions/contexts#needs-context)
- [GitHub Docs: Expressions and status check functions](https://docs.github.com/en/actions/learn-github-actions/expressions#status-check-functions)

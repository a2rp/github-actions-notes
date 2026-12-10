# Run Jobs in Parallel with Matrices

## Learning goals

Use a matrix to test multiple versions or operating systems, limit parallel jobs, and handle combinations that need special treatment.

## What is a matrix?

A matrix expands one job into several job runs using combinations of values. Instead of copying a job for every operating system, declare the varying values once.

~~~yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: [20, 22]
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node }}
      - run: npm ci
      - run: npm test
~~~

The matrix creates four combinations: Ubuntu with Node 20, Ubuntu with Node 22, Windows with Node 20, and Windows with Node 22. Each combination is a separate job run with its own runner.

## Control failures and parallelism

By default, matrix jobs may run concurrently, and a failure can cause GitHub to cancel queued combinations according to fail-fast behavior. Set fail-fast: false when you want all combinations to report their result even if one fails.

Set max-parallel to limit simultaneous jobs. This can reduce pressure on external services or keep usage predictable.

~~~yaml
strategy:
  fail-fast: false
  max-parallel: 2
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
~~~

## Include and exclude combinations

Use exclude to remove a combination that does not make sense, such as a platform/version combination your project does not support. Use include to add a special value to one or more combinations.

~~~yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [20, 22]
    exclude:
      - os: windows-latest
        node: 20
~~~

Review the expanded matrix before adding many axes. Three operating systems times four runtime versions times two databases creates 24 job runs. Large matrices can consume time and cost.

## Exercises

1. How many job runs come from two operating systems and three runtime versions?
2. What does fail-fast: false change?
3. What does max-parallel limit?
4. When would you use exclude?
5. Why can a large matrix become expensive?

## Challenge

Create a test matrix for Ubuntu and Windows using two supported Node versions. Make sure every combination reports, even if one fails. Calculate how many jobs it creates.

### Sample solution

Declare os with Ubuntu and Windows and node with two versions, set fail-fast: false, then install and run tests. It produces 2 times 2, or 4 job runs.

## Answers

1. Six combinations.
2. It allows remaining matrix combinations to continue after a failure instead of stopping queued work early.
3. The number of matrix jobs that may run at the same time.
4. When a particular combination is unsupported or unnecessary.
5. Every combination is a separate run and can use runner time and external resources.
6. Estimate the product of axis sizes before adding another matrix dimension.

## Further reading

- [GitHub Docs: Running variations of jobs in a workflow](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs)
- [GitHub Docs: Matrix strategy syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstrategymatrix)
- [GitHub Docs: GitHub-hosted runner usage limits](https://docs.github.com/en/actions/learn-github-actions/usage-limits-billing-and-administration)

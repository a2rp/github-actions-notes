# Test Python and Other Language Projects

## Learning goals

Set up Python in CI, install project dependencies safely, run tests, and adapt the same pattern to other languages.

## A Python project layout

A small project might contain:

~~~text
requirements.txt
src/
tests/
~~~

Put runtime dependencies in a declared file and test dependencies in a documented development requirements file or project configuration. Do not rely on packages that happen to be preinstalled on the runner.

## Python workflow example

~~~yaml
name: Python CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Set up Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: requirements.txt

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          python -m pip install -r requirements.txt
          python -m pip install pytest

      - name: Run tests
        run: python -m pytest
~~~

Select a Python version your application supports. If tests require a package that is only used in development, list it in the project's development dependencies instead of silently installing it in several places. The cache improves repeated downloads; it does not install packages by itself.

## Test a version matrix

~~~yaml
strategy:
  matrix:
    python-version: ["3.11", "3.12", "3.13"]
steps:
  - uses: actions/checkout@v7
  - uses: actions/setup-python@v6
    with:
      python-version: ${{ matrix.python-version }}
  - run: python -m pip install -r requirements.txt
  - run: python -m pytest
~~~

Test only supported versions. When a dependency is incompatible with a version, decide whether that version remains part of the project's support promise and document the decision.

## Adapt the pattern to other languages

The general sequence remains similar: check out source, install/select a toolchain, restore dependencies, run format/lint checks, run tests, and build. Use the official setup action or documented toolchain for the language. For compiled languages, ensure the build command actually compiles the project's sources. For compiled test suites, run tests after the build and preserve useful test reports as artifacts when appropriate.

## Exercises

1. What does `cache: pip` do, and what does it not do?
2. Why should the project list its Python dependencies?
3. When is a matrix useful?
4. What should be changed if tests live in a subdirectory?

## Challenge

Write a workflow for a Python application that tests Python 3.12 on PRs and pushes to `main`, reads dependencies from `requirements.txt`, and runs pytest. Then extend it to the project's other supported versions if needed.

## Answers

1. It caches package downloads to reduce repeated network work; it does not install dependencies.
2. Declared dependencies make local and CI environments reproducible and reviewable.
3. Use a matrix when you promise compatibility with multiple runtime or toolchain versions.
4. Set a working directory for relevant commands or use explicit paths and project configuration.
5. Use the example workflow above with the project's actual dependency file and test command.

## Further reading

- [Building and testing Python](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-python)
- [actions/setup-python](https://github.com/actions/setup-python)


# Test Node.js and JavaScript Projects

## Learning goals

Set up Node.js in a workflow, install locked dependencies, run tests, and optionally build across multiple runtime versions.

## Prepare the project first

A JavaScript project should commit its package manifest and lockfile. The manifest declares scripts such as `test` and `build`; the lockfile records the resolved dependency tree. For npm, `npm ci` installs from the lockfile and fails if it is out of sync.

Example `package.json` scripts:

~~~json
{
  "scripts": {
    "test": "node --test",
    "build": "node scripts/build.js"
  }
}
~~~

The exact test and build scripts depend on your framework. Create a reliable `npm test` script locally before expecting CI to run it.

## Basic Node.js CI

~~~yaml
name: Node.js CI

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

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build --if-present
~~~

Choose a Node version supported by your app and dependencies. The `cache: npm` setting caches package-manager download data to speed up installs; it does not replace installing dependencies. Keep the lockfile committed so the cache key and install remain predictable.

## Test more than one Node version

A matrix repeats the same job with different values:

~~~yaml
strategy:
  matrix:
    node-version: [20, 22]
steps:
  - uses: actions/checkout@v7
  - uses: actions/setup-node@v7
    with:
      node-version: ${{ matrix.node-version }}
      cache: npm
  - run: npm ci
  - run: npm test
~~~

Use versions your project officially supports. A broad matrix costs more time, so add only versions that matter. If the build or integration suite is expensive, test one primary version on every PR and run the full matrix on a schedule or before release.

## Common problems

- **`npm ci` fails:** package.json and package-lock.json may not match. Run `npm install` locally and commit the updated lockfile.
- **No test script:** add one, or call the test runner explicitly.
- **Wrong working directory:** use `defaults.run.working-directory` for a project in a subfolder.
- **Native package fails on another OS:** confirm the package supports the chosen runner and runtime.
- **Tests hang:** set a timeout for the job or configure the test runner to exit after completion.

## Exercises

1. Why is `npm ci` a good CI install command when a lockfile exists?
2. Does enabling dependency caching mean dependencies are already installed?
3. Your app supports Node 20 and 22. How can one workflow test both?
4. What should you do if CI says the `test` script is missing?

## Challenge

Create a workflow for a Node project in the repository root. Run it for pull requests and pushes to `main`. Use Node 22, npm caching, `npm ci`, `npm test`, and an optional build.

## Answers

1. It installs the exact dependency versions recorded in the lockfile and detects a mismatch with the manifest.
2. No. The cache holds package-manager data; the workflow still runs `npm ci`.
3. Add a matrix such as `node-version: [20, 22]` and use `matrix.node-version` in setup-node.
4. Add and test a script in package.json, or change the workflow to call the project's real test command.
5. The example workflow above is a complete solution; adapt trigger and runtime versions to the project policy.

## Further reading

- [Building and testing Node.js](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-nodejs)
- [actions/setup-node](https://github.com/actions/setup-node)
- [npm ci](https://docs.npmjs.com/cli/commands/npm-ci)


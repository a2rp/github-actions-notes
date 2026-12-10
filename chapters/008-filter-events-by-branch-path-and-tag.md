# Filter Events by Branch, Path, and Tag

## Learning goals

Limit workflow runs to the branches, tags, and changed files that matter, and understand the effect of filters on checks.

## Branch and tag filters

A workflow can use branches to match branch pushes or pull request target branches. Use tags to match version tags. GitHub uses glob-style patterns: * matches within a path segment, while ** can match across segments.

~~~yaml
on:
  push:
    branches:
      - main
      - "release/**"
    tags:
      - "v*"
~~~

The workflow can run on pushes to main, release branches, and tags whose names start with v. Be precise: a pattern that is too broad may run expensive or privileged work for every branch.

For pull_request, the branches filter refers to the target branch of the pull request, not the source branch. A pull request from a feature branch into main matches a main target filter.

You can use a negative pattern such as !docs/** to exclude a matching branch or path, but ordering matters when patterns are combined. Read the syntax guide and test your pattern with sample names.

## Path filters

Use paths to run after changes to selected files, or paths-ignore to skip when changes are limited to specified files:

~~~yaml
on:
  pull_request:
    branches: [main]
    paths:
      - "src/**"
      - "package.json"
      - "package-lock.json"
~~~

This example runs when a pull request targets main and changes at least one listed path. Paths are relative to the repository root. A documentation-only change does not match these paths.

Path filters can help reduce unnecessary runs, but use them carefully with required status checks. When a workflow is skipped because of branch or path filtering, its check may remain pending. If branch protection requires that check, a pull request might be blocked. A common approach is to run a small always-on workflow that reports a status and make expensive jobs conditional inside it.

## Combine filters thoughtfully

A run must satisfy the event and its filters. For example, a push event with both branch and path filters must match the branch and include a matching file change. Check GitHub's event details when it is unclear which branch or files were evaluated.

For release automation, filter tags explicitly and ensure the workflow cannot accidentally publish from a normal branch push. For deployment workflows, combine event filters with a protected environment and least-privilege permissions.

## Exercises

1. In a pull_request trigger, what does branches match: the source or target branch?
2. What does paths do?
3. Why can a skipped workflow cause a required-check problem?
4. Which glob pattern can match nested paths, ** or *?
5. What should a release workflow filter to avoid publishing from every branch?

## Challenge

Create a workflow trigger for pull requests targeting main when files under app/ or the root package manifest change. Decide what check behavior you want for documentation-only changes if branch protection requires a status check.

### Sample solution

Use pull_request with branches: [main] and paths containing app/**, package.json, and package-lock.json. If branch protection requires a stable check, run an always-present lightweight workflow and conditionally skip only the expensive test job, or configure requirements so a filtered check is not left pending.

## Answers

1. The target branch of the pull request.
2. It includes changes to matching file paths as a condition for starting the workflow.
3. The expected check may never report success or failure, so the pull request can remain blocked.
4. ** matches nested directory levels.
5. Filter to the intended release tag pattern and avoid a broad push trigger that publishes from arbitrary branches.
6. Test filters with several example branch names and changed file paths before relying on them.

## Further reading

- [GitHub Docs: Workflow syntax and filters](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#onpushpull_requestpull_request_targetpathspaths-ignore)
- [GitHub Docs: Events that trigger workflows](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows)
- [GitHub Docs: Troubleshooting required status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks)

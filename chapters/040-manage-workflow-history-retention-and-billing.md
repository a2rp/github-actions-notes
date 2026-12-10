# Manage Workflow History, Retention, and Billing

## Learning goals

Understand what contributes to Actions usage, set sensible artifact/log retention, and monitor repository usage without relying on outdated price assumptions.

## Where usage comes from

Workflow minutes and storage can depend on the GitHub plan, repository visibility, runner type, region, and current product terms. These details can change. Check the current billing documentation and your account's usage page before estimating costs or changing a plan.

A workflow can consume time even if it does not publish anything. Long test suites, large matrices, repeated builds, and unnecessary triggers all increase usage. Artifacts and logs occupy storage while retained.

## Set retention deliberately

Repositories and organizations may have default retention settings. A workflow can also set a retention period for an artifact within the allowed policy:

~~~yaml
- name: Upload test report
  uses: actions/upload-artifact@v7
  with:
    name: test-report
    path: reports/
    retention-days: 7
~~~

Keep artifacts long enough for debugging, review, and release needs, but avoid retaining disposable output indefinitely. Organizational policy may cap or override the requested number of days. Logs and artifacts have distinct retention behavior; consult the current documentation for your account.

## Control unnecessary runs

- Use branch and path filters when unrelated changes do not need a workflow.
- Avoid duplicate triggers that run the same expensive CI twice.
- Cancel stale pull request checks when safe.
- Use caching to reduce repeated dependency downloads, but measure whether it helps.
- Keep matrix dimensions aligned with supported versions and platforms.
- Run scheduled full test suites at an appropriate interval rather than on every tiny change when cost is material.

Do not optimize away important coverage just to reduce usage. A fast workflow that misses relevant failures is not a good trade.

## Monitor and forecast

Review the Actions usage page and repository or organization billing views. Compare recent usage with workflow history to find long jobs, repeated retries, and large artifact storage. Use measured run durations rather than guessing. For dynamic pricing, use the current official billing page and your plan's actual terms.

## Exercises

1. Name three factors that can affect Actions billing or quota.
2. What does retention-days control for the uploaded artifact?
3. Name two ways to lower duplicate compute without removing useful tests.
4. Should you rely on a remembered per-minute price?

## Challenge

Inspect a practice repository's workflow history. Identify the most costly or repeated workflow, determine whether its triggers and matrix are necessary, and choose a retention period that meets the team's debugging needs. Check current billing terms before making a financial estimate.

## Answers

1. Plan, repository visibility, runner type, region, storage, and current product terms can affect usage.
2. It requests how many days that artifact remains available, subject to repository/organization limits.
3. Filter irrelevant paths, cancel superseded checks, remove duplicate triggers, or reduce unsupported matrix values.
4. No. Pricing and quotas can change; verify the official current terms and account usage.
5. A sound plan uses observed run/storage data, preserves needed coverage, and sets a retention window aligned with team workflow.

## Further reading

- [GitHub Actions billing](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions)
- [Configuring artifact and log retention](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manage-workflow-runs#configuring-the-retention-period-for-github-actions-artifacts-and-logs)
- [Artifact upload action](https://github.com/actions/upload-artifact)

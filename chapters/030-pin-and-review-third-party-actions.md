# Pin and Review Third-Party Actions

## Learning goals

Choose a stable action reference, review third-party code, understand pinning trade-offs, and keep actions updated safely.

## Why action references matter

A workflow that uses a public action downloads and runs code from its repository. The ref after the at sign selects which revision to use. If that reference moves to different code, a future workflow run can execute code that was not present when you first reviewed the file.

A human-readable major version is convenient:

~~~yaml
- uses: actions/checkout@v7
~~~

A full commit SHA identifies an immutable revision:

~~~yaml
- uses: owner/action@FULL_COMMIT_SHA # v1.2.3
~~~

The second example uses a placeholder, not a real SHA. For a real workflow, replace it with the verified full commit hash from the action's official repository. Confirm the commit corresponds to the release you reviewed.

## Review before adopting

Before adding an action, inspect its publisher, source, release history, inputs, outputs, network behavior, token permissions, and maintenance status. Prefer official actions or actions from a trusted project that you need. Avoid an action just because it is popular or appears near the top of search results.

Give the action only the permissions and secrets it needs. A compromised action in a privileged job may read files, access the token, use secrets passed to the job, or send data out. Do not expose production secrets to a convenience action in a test job.

## Keep pinned actions current

Pinning makes a reference immutable; it does not make the code permanently safe. The project must still update the SHA to receive bug fixes and security updates. Use a regular review process and automation that can propose action version updates. Review those updates like other dependency changes.

If you choose a version tag instead, understand that it can move and consider whether your organization requires immutable references. Balance readability with supply-chain controls.

## Exercises

1. What is the difference between a major version tag and a full commit SHA?
2. Does a SHA pin mean an action never needs updating?
3. What should you inspect before trusting an action?
4. Why should a test action not receive production secrets?
5. Why is a random SHA copied from an unofficial blog not sufficient?

## Challenge

Review the actions in a sample workflow. For each one, record its official source, current versioning approach, required inputs, permissions, and how you would update it. Replace one movable reference with a verified SHA and add a readable release comment.

### Sample solution

Check the action's official repository and release notes, identify its inputs and permissions, locate the commit for the selected release, and pin to that full SHA. Add a comment with the release tag and configure a recurring reviewed update process.

## Answers

1. A tag is readable and may move; a commit SHA identifies one immutable commit.
2. No. The pinned code can become outdated or contain a vulnerability found later.
3. Publisher, source code, maintenance, release history, permissions, inputs, and network behavior.
4. A compromised action could expose credentials and affect production resources.
5. You must verify the SHA in the official source and ensure it represents the intended reviewed release.
6. Pinning provides repeatability; maintenance provides security updates. Both matter.

## Further reading

- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
- [GitHub Docs: Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [GitHub Docs: Finding and customizing actions](https://docs.github.com/en/actions/learn-github-actions/finding-and-customizing-actions)

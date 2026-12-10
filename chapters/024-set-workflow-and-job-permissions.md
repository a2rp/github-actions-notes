# Set Workflow and Job Permissions

## Learning goals

Understand the GITHUB_TOKEN, grant only the repository permissions a job needs, and avoid giving write access to every workflow.

## What is GITHUB_TOKEN?

GitHub creates a token for each workflow run so workflow steps can interact with the repository or GitHub APIs. Its permissions determine what the job can read or change. It is scoped to the repository and run, but it is still a credential and should be treated carefully.

If you do not specify permissions, effective defaults depend on repository and organization settings. Set them explicitly so the workflow intent is visible and can be reviewed.

## Start with read-only access

A test workflow usually needs to read repository content but does not need to change it:

~~~yaml
permissions:
  contents: read
~~~

When you set permissions explicitly, unspecified permissions are set to none. Add only what is needed. For example, a job that comments on pull requests may need pull-requests: write, while a deploy job that obtains a cloud identity token may need id-token: write.

~~~yaml
jobs:
  test:
    permissions:
      contents: read
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm test

  comment:
    permissions:
      pull-requests: write
    runs-on: ubuntu-latest
    steps:
      - run: echo "Use a reviewed step to add a pull request comment"
~~~

This example shows permissions, not a complete commenting action. The job should only receive write access if it truly posts a comment.

## Scope permissions to the right level

Workflow-level permissions apply by default to jobs. A job-level permissions block can narrow or adjust the token for that job. Keep privileged operations in a separate job so test steps do not inherit write access unnecessarily.

Some events from forks have restricted token permissions and do not receive secrets. Do not design a workflow that assumes a fork pull request can use a secret or write to the repository. Follow GitHub's current event permission rules.

## Review and troubleshoot

If an API call returns 403, inspect the required permission for the endpoint and compare it with the workflow's token permissions. Also check organization policy and repository settings. Do not solve an access error by granting write-all without understanding the endpoint.

## Exercises

1. What does GITHUB_TOKEN allow a workflow to do?
2. Which permissions should a basic test job usually have?
3. What happens to unlisted permissions when a workflow explicitly defines permissions?
4. Why split a deploy job from a test job?
5. What else can cause a 403 besides a missing token permission?

## Challenge

A workflow tests a pull request and then comments on it. Give the test job read-only content access and grant the comment job only the required write permission. Explain why the test job should not receive that write access.

### Sample solution

Set workflow permissions to contents: read. Give the commenting job pull-requests: write only if the chosen action needs it. Keep tests in a separate job with contents: read so untrusted code executed during tests cannot use comment-write permission.

## Answers

1. It gives workflow steps repository/API access limited by the token's permissions.
2. Usually contents: read.
3. They are set to none.
4. It limits which steps can use privileged permissions or deployment credentials.
5. Organization policy, repository settings, resource visibility, rate limits, or endpoint-specific authorization.
6. Grant permissions at the narrowest level and review them whenever a workflow changes.

## Further reading

- [GitHub Docs: Automatic token authentication](https://docs.github.com/en/actions/how-tos/security-for-github-actions/security-guides/automatic-token-authentication)
- [GitHub Docs: GITHUB_TOKEN permissions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication#permissions-for-the-github_token)
- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)

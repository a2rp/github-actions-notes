# Use GitHub CLI and API with Actions

## Learning goals

Call GitHub APIs from a workflow with the GitHub CLI, pass the workflow token safely, and grant only the API permissions the job needs.

## The GitHub CLI in workflows

The GitHub CLI command gh is available on GitHub-hosted runners. To authenticate, pass a token through the GH_TOKEN environment variable. Use the built-in token when it has the required permissions:

~~~yaml
permissions:
  contents: read
  issues: read

jobs:
  report:
    runs-on: ubuntu-latest
    steps:
      - name: List open issues
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh issue list --limit 10
~~~

The exact permissions depend on the endpoint. Start with no permissions or read-only permissions and add only what the API call requires. Some endpoints also depend on repository settings or organization policy.

## Call the REST API

The CLI can make REST requests:

~~~yaml
- name: Read repository metadata
  env:
    GH_TOKEN: ${{ github.token }}
  run: gh api repos/"$GITHUB_REPOSITORY"
~~~

For custom values, quote shell variables and validate them. Do not concatenate untrusted pull request text into a shell script or API path. Prefer passing values through environment variables and using the CLI's structured arguments. If you need to write comments, labels, or releases, give the job only the corresponding narrow write permission and consider whether the event's code is trusted.

## Understand token scope

The GITHUB_TOKEN is created for a workflow run and is limited to the repository and permissions configured for that run. It is different from a personal access token. Avoid storing a personal token when the built-in token and required permission are sufficient. Never echo the token, include it in a URL, or save it into an artifact.

A workflow that runs code from a forked pull request generally has restricted write permissions. Do not try to bypass that safety model by exposing a privileged secret to untrusted code.

## Exercises

1. Which environment variable authenticates gh in a workflow?
2. Why specify the token under env rather than write it directly into a command?
3. What permission is appropriate for listing issues only?
4. What should you do before allowing a workflow to create or edit issues?

## Challenge

Write a workflow step that lists open issues using the built-in token and read-only issue permission. Then propose the smallest permission change needed for a separate job that adds a label.

## Answers

1. GH_TOKEN.
2. It keeps the credential out of the command text and avoids accidental exposure in logs or process arguments.
3. issues: read, along with any other permission required by the workflow.
4. Grant only the required write permission, validate inputs, and confirm untrusted event code cannot use it.
5. The sample is the read-only solution. A label-writing job needs issues: write and should be isolated from jobs that run untrusted code.

## Further reading

- [Using the GITHUB_TOKEN](https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication)
- [GitHub CLI in GitHub Actions](https://docs.github.com/en/actions/using-workflows/using-github-cli-in-workflows)
- [REST API permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens)


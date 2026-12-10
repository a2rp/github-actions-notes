# Secure Workflows Against Untrusted Inputs

## Learning goals

Recognize user-controlled workflow data, prevent script injection, understand the risk of privileged pull request triggers, and separate untrusted tests from trusted deployment jobs.

## What is untrusted input?

Issue titles, comments, pull request descriptions, branch names, commit messages, and workflow inputs may be controlled by someone outside your team. Treat them as data, not commands.

This pattern is risky because GitHub inserts the title into shell source before the runner executes it:

~~~yaml
- name: Inspect pull request title
  run: echo "${{ github.event.pull_request.title }}"
~~~

If the title contains shell syntax, it may change what the shell runs. A safer pattern passes the value through an environment variable and quotes it:

~~~yaml
- name: Print title as data
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: printf '%s\n' "$PR_TITLE"
~~~

Passing data through an environment variable prevents it from being inserted directly into the script text. Still validate values and avoid sending sensitive input to a command that interprets it as code.

## Be careful with pull_request_target

The pull_request_target event runs in the base repository context and may have access to repository secrets and a more privileged token than an ordinary pull_request workflow. Never check out and execute untrusted pull request code in that privileged context. A malicious contribution could use the permissions and secrets available to the workflow.

Use pull_request for ordinary tests whenever possible. If you need a privileged workflow to label or comment on a pull request, keep it separate, do not execute contributed code, validate event data, and grant only the permission required.

## Separate trust boundaries

- Run tests on untrusted contributions without deployment secrets.
- Give write permissions only to trusted jobs that need them.
- Use protected environments for release and production actions.
- Do not let a low-trust workflow write data that a high-trust workflow later executes.
- Treat artifacts and caches from untrusted runs as untrusted input.
- Validate manual inputs before selecting targets or invoking commands.

A workflow_run trigger can be risky if a privileged downstream workflow downloads and executes artifacts from an untrusted upstream run. If you use it, carefully verify the run, repository, branch, and artifact provenance, and avoid executing untrusted code with secrets.

## Exercises

1. Give three examples of untrusted event data.
2. Why can direct interpolation into run be dangerous?
3. What is the main security concern with pull_request_target?
4. Should test jobs for public pull requests receive production secrets?
5. Why should a privileged workflow avoid running code from a pull request?

## Challenge

Review a workflow that uses pull_request_target, checks out the contributor's head branch, runs a script, and has a deployment secret. Explain the risk and redesign it with a test workflow and a separate notification job.

### Sample solution

Run tests on pull_request without secrets and with read-only permissions. If the project needs a comment or label, use a separate workflow that does not check out or execute pull request code, validates the event, and has only the required pull-requests write permission. Keep deployment secrets in a protected environment used only by a trusted deployment job.

## Answers

1. Pull request title, issue comment, branch name, commit message, or manual workflow input.
2. Shell metacharacters in the value could become executable syntax.
3. It runs with base-repository context and can expose privileged token permissions or secrets to unsafe workflow logic.
4. No.
5. The code can run arbitrary commands and try to read credentials or use the token.
6. Treat external text as data, isolate jobs by trust, and minimize permissions and secrets.

## Further reading

- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
- [GitHub Docs: Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [GitHub Docs: Events that trigger workflows](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows)

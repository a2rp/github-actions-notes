# Debug Failed Workflow Runs

## Learning goals

Find the exact failing step, distinguish workflow configuration errors from command failures, and collect useful diagnostics without exposing credentials.

## A repeatable debugging process

1. Open the workflow run and identify the first failed job and step.
2. Read the complete error, including earlier setup output.
3. Reproduce the command locally with the same runtime and project directory.
4. Check the event payload, branch/ref, permissions, and environment used by the run.
5. Make one focused change, rerun the workflow, and confirm the original failure is gone.
6. Record any environment-specific fix so the issue does not recur.

The first red step is not always the root cause. A later step may fail because an earlier install or setup step produced incomplete state.

## Add diagnostics safely

Print non-sensitive facts such as tool versions, current directory, and expected files:

~~~yaml
- name: Show useful diagnostics
  run: |
    pwd
    git status --short
    node --version
    npm --version
    ls -la
~~~

Use language-appropriate commands; do not dump the entire environment because it may contain tokens. Avoid shell tracing around commands that handle credentials. A step summary can report a short diagnosis without copying a large log.

For deeper runner diagnostics, GitHub supports runner and step debug logging. Enable it only when needed, understand that logs become more verbose, and disable it after investigating. Never ask a workflow to print a secret to confirm it exists.

## Common categories

- **Workflow not triggered:** check the event, branch/path filters, default branch, and YAML location.
- **Workflow syntax failure:** inspect YAML indentation, key names, and expression syntax.
- **Command not found:** install/setup the toolchain before using it.
- **Permission denied:** inspect workflow/job permissions and repository or organization policy.
- **Dependency failure:** validate the lockfile and supported runtime.
- **Artifact not found:** compare upload/download names and paths and verify job dependencies.
- **Flaky test:** identify shared external state, timing assumptions, and retries.
- **Works locally only:** compare OS, tool versions, case-sensitive paths, and environment assumptions.

## Re-run carefully

Re-running a workflow repeats its side effects. Before rerunning a deployment or publishing workflow, check whether the first attempt partially changed a service or released an artifact. Prefer idempotent operations and understand whether reruns use the original commit and event.

## Exercises

1. What is the first place to look when a run fails?
2. Why is printing all environment variables risky?
3. What should you check before rerunning a deployment?
4. Name two differences between a developer laptop and a hosted Linux runner.

## Challenge

Take a failed run (real or practice), write down the failed step, likely cause, evidence, and smallest safe fix. Add one diagnostic command that helps future maintainers without exposing secrets.

## Answers

1. Find the first failed step and read the surrounding logs in that job.
2. Environment variables can contain access tokens, passwords, and other secrets.
3. Check whether it partially deployed or published, then determine whether rerunning is safe and idempotent.
4. Operating system, installed tools, filesystem case sensitivity, network access, and environment variables may differ.
5. A good diagnosis links concrete log evidence to one focused fix and confirms success in a rerun.

## Further reading

- [Viewing workflow run logs](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/viewing-workflow-run-logs)
- [Enabling debug logging](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/enabling-debug-logging)

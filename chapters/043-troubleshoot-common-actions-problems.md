# Troubleshoot Common GitHub Actions Problems

## Learning goals

Diagnose common trigger, YAML, permission, dependency, runner, cache, and artifact problems using a consistent checklist.

## Workflow did not start

Check that the YAML file is under .github/workflows and that the event actually occurred. Confirm branch and path filters match the changed files. Some events use the default branch's workflow definition, so ensure the workflow exists on that branch. Check repository and organization Actions policies as well.

## Workflow syntax or expression error

YAML indentation matters. Keep list items aligned and quote strings that YAML could parse unexpectedly. Expressions use the documented expression syntax and context names. Read the workflow validation message and narrow the problem to the indicated line or key.

## Permission or authentication failure

Inspect the job's effective permissions, repository Actions settings, environment protections, and the API endpoint's required permissions. A token may be valid but lack the needed scope. Add the smallest permission that solves the issue and keep it at job level when only one job needs it.

Do not print tokens to debug authentication. Confirm a secret is configured by checking whether it is present without displaying its value, or use a safe provider authentication check.

## Tool, dependency, or path failure

- Set up the runtime before invoking its package manager.
- Install from the committed lockfile.
- Verify the command works from the configured working directory.
- Check capitalization; Linux file paths are case-sensitive.
- Compare local and runner tool versions.
- Confirm files are included in the checkout and not ignored or generated elsewhere.

## Cache and artifact problems

A cache miss is usually a performance issue, not a correctness failure. Confirm the key includes the lockfile and that restore keys are appropriate. For artifacts, make the upload step run on success or failure as needed, confirm the name matches, and ensure download job depends on the producer.

Artifacts transfer files between jobs; caches accelerate repeated work. They solve different problems.

## Quick checklist

- Did the event match?
- Is the workflow file on the expected branch and path?
- Did the first setup command succeed?
- Is the runner OS/toolchain what the project expects?
- Does the token have only the required effective permissions?
- Is the referenced artifact/cache key correct?
- Did a previous step create the file or output this step expects?
- Is rerunning safe for this workflow's side effects?

## Exercises

1. CI runs for pushes but not pull requests. What should you inspect?
2. A command works on Windows locally but fails on Ubuntu. Name two likely causes.
3. Tests pass but the artifact download job says no artifact exists. Name two checks.
4. Should a cache miss normally be treated as a correctness failure?

## Challenge

Choose a simulated error: permission denied, missing artifact, or workflow not triggered. Write a diagnosis using the checklist: evidence, likely cause, smallest safe correction, and verification step.

## Answers

1. Inspect the pull_request trigger, branch filters, repository policy, and workflow presence on the default branch.
2. Path case sensitivity, shell differences, unavailable tools, line endings, or environment differences.
3. Confirm the upload succeeded, names match, correct path was uploaded, and the consumer job depends on the producer.
4. No. A cache is generally an optimization; the workflow should still install dependencies correctly after a miss.
5. A good answer ties one concrete clue to the smallest correction and reruns the affected workflow safely.

## Further reading

- [Troubleshooting workflows](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows)
- [Workflow syntax reference](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [Dependency caching](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows)


# Choose Runners and Operating Systems

## Learning goals

Choose a runner for a job, understand the difference between hosted and self-hosted machines, and make builds reproducible across operating systems.

## What is a runner?

A runner is the machine that executes a job. The runs-on field selects its environment. GitHub-hosted runners are managed by GitHub; self-hosted runners are managed by you or your organization.

~~~yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running on Linux"
~~~

Common hosted labels include ubuntu-latest, windows-latest, and macos-latest. The exact machine image, tools, and supported labels can change. Check current GitHub-hosted runner documentation before relying on a particular installed tool or hardware size.

## Hosted or self-hosted?

Hosted runners are convenient for typical CI. They start clean and are maintained by GitHub. Self-hosted runners can access special hardware or private networks, but they require updates, monitoring, cleanup, and careful isolation.

A self-hosted machine can retain files between jobs or be reachable from internal systems. Do not run untrusted pull request code on a persistent self-hosted runner that also has sensitive access. Use ephemeral machines or isolated runner groups when possible.

## Make the environment predictable

A job should declare its runtime and install the tools it needs instead of relying on incidental preinstalled software. Use lockfiles, explicit runtime versions, and reproducible setup steps. If your project supports several operating systems, run the same tests on each with a matrix, as described in the next chapter.

Paths, shell syntax, file permissions, and case sensitivity vary between systems. For example, a script that works on Windows may use PowerShell syntax that is not valid in a Linux Bash step. Test the systems you claim to support.

## Examples

Use Ubuntu for a typical Linux-based Node build:

~~~yaml
runs-on: ubuntu-latest
~~~

Use Windows if you must verify Windows-specific behavior:

~~~yaml
runs-on: windows-latest
~~~

Use macOS when the product depends on Apple platform tools:

~~~yaml
runs-on: macos-latest
~~~

These labels track images that GitHub updates over time. For strict reproducibility, review image updates and pin project tool versions even when the runner label is current.

## Exercises

1. What does runs-on choose?
2. Who maintains a GitHub-hosted runner?
3. Name two extra responsibilities that come with self-hosted runners.
4. Why might a test pass on Linux and fail on Windows?
5. Should an untrusted pull request run on a persistent machine with private network access?

## Challenge

Choose runner environments for a web app that supports Linux and Windows users, and a separate task that packages an iOS app. Explain what each job needs and why.

### Sample solution

Run the cross-platform tests on Ubuntu and Windows, ideally using a matrix. Use macOS for the iOS packaging task because it requires Apple platform tooling. Install project dependencies explicitly and keep any signing credentials limited to the release job.

## Answers

1. The machine environment that executes the job.
2. GitHub manages the hosted runner image and service.
3. Patch and update the machine, manage credentials and network access, isolate jobs, and clean up persistent state.
4. Shells, path separators, installed tools, and case sensitivity differ.
5. No. It could expose internal services or persistent credentials to untrusted code.
6. Choose a runner based on project requirements, security, and supported tools—not simply because a label sounds familiar.

## Further reading

- [GitHub Docs: GitHub-hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners)
- [GitHub Docs: Self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/about-self-hosted-runners)
- [GitHub Docs: Workflow syntax for runs-on](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idruns-on)

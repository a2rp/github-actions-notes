# Use Self-Hosted Runners Safely

## Learning goals

Understand when self-hosted runners are useful, recognize their security responsibilities, and isolate untrusted jobs from sensitive machines.

## When use a self-hosted runner?

A self-hosted runner is a machine that you or your organization registers to execute GitHub Actions jobs. It may be useful for specialized hardware, private network access, custom operating systems, or workloads that need a controlled environment.

You are responsible for patching the operating system, runner software, installed tools, disk space, logs, network access, and credential hygiene. A runner that is offline or outdated can block workflows or create security risk.

## Treat runner access as sensitive

A workflow step can execute code on the runner. If the runner has access to internal services, files, or credentials, code in that workflow may be able to access them too. Therefore:

- Do not run untrusted pull request code on a persistent self-hosted machine with sensitive network access.
- Prefer ephemeral runners that are destroyed after a job.
- Separate runner groups by project and trust level.
- Restrict which repositories and workflows can use each group.
- Do not store long-lived secrets on the machine.
- Keep runner software and operating system security updates current.
- Monitor and rotate credentials, and remove compromised runners quickly.

Public repositories need special care because outside contributors can propose changes. A workflow that checks out and executes pull request code must not share a persistent machine with privileged release jobs.

## Labels and groups

Labels describe capabilities such as an operating system or required hardware. Runner groups restrict which repositories can use a set of runners. Use meaningful labels and access rules; do not rely on a secret label as a security boundary.

A job can select a self-hosted runner with labels. Review the allowed repository and workflow configuration before adding sensitive labels or network access.

## Maintenance checklist

Check runner availability, capacity, updates, and unexpected files regularly. If a runner is compromised, remove it from service, revoke credentials it could access, investigate logs, and rebuild it from a trusted image. Do not simply restart a potentially compromised host and assume it is safe.

## Exercises

1. Name two situations where a self-hosted runner may be useful.
2. Who patches and monitors a self-hosted runner?
3. Why is a persistent runner risky for untrusted pull request code?
4. What security purpose do runner groups serve?
5. What should you do if a runner may be compromised?

## Challenge

Design runner isolation for an organization with a public project that tests pull requests and a private deployment workflow that can reach an internal network. Decide which jobs may use hosted or self-hosted runners and how you will separate trust.

### Sample solution

Run public pull request tests on GitHub-hosted runners. Put private deployment jobs on an isolated, preferably ephemeral self-hosted runner group that only the deployment repository can use. Keep cloud credentials short-lived, avoid sharing machines across trust boundaries, and patch and monitor runner infrastructure.

## Answers

1. Special hardware, private network access, custom environments, or controlled machine images.
2. The person or organization operating the runner.
3. The code can execute arbitrary commands and may inspect persistent state or access internal systems.
4. They control which repositories can access the runner machines.
5. Take it offline, revoke accessible credentials, investigate, and rebuild from a known-good image.
6. A runner label selects capabilities; it does not replace access control and isolation.

## Further reading

- [GitHub Docs: About self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/about-self-hosted-runners)
- [GitHub Docs: Secure use of self-hosted runners](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions#hardening-for-self-hosted-runners)
- [GitHub Docs: Managing runner groups](https://docs.github.com/en/actions/hosting-your-own-runners/managing-access-to-self-hosted-runners-using-groups)

# Understand Actions and the Marketplace

## Learning goals

Understand what an action is, find reusable actions, read their inputs and permissions, and choose a trustworthy version reference.

## What is an action?

An action is a reusable unit of work used as a workflow step. It can be stored in a repository as a JavaScript action, a Docker container action, or a composite action made from workflow steps. An action has metadata that describes how to run it and which inputs it accepts.

A workflow step can call an action with uses or run a shell command. For example, checkout uses an action to fetch repository files, while npm test runs a command in the runner shell.

## Find and inspect an action

The GitHub Marketplace is a directory of actions. Before using an action, inspect:

- Who maintains it and whether the publisher is the expected project.
- The source code and documentation.
- The inputs, outputs, and permissions it needs.
- Recent maintenance, release notes, and issue activity.
- Whether an official GitHub action or a small shell command already solves the task.
- The exact version reference you plan to use.

An action runs code in your job. Depending on permissions and passed secrets, it could read files, use the token, access environment values, or send network requests. Use only actions you trust and need.

## Action reference styles

A workflow may reference a public action using an owner, repository, and ref:

~~~yaml
- uses: actions/checkout@v7
~~~

A major version tag is readable and maintained by the action publisher, but it may move to later compatible releases. A full commit SHA is immutable and gives stronger pinning, but needs an update process. Avoid an unreviewed branch reference such as main for a production workflow.

Use the version recommended by the action's current official documentation. Do not assume a version in an old blog post remains supported.

## Pass an input

Action inputs are usually declared beneath with:

~~~yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0
~~~

This requests full Git history rather than a shallow default checkout. Read the action documentation before adding inputs; copying an unknown input may silently do nothing or make the workflow fail.

## Common mistakes

- Treating marketplace popularity as a security review.
- Passing secrets to an action that does not need them.
- Referencing a tag or branch without understanding its update behavior.
- Forgetting that actions may change independently of your project.
- Adding many actions for tasks a short reviewed script can perform.
- Assuming every action works on every runner or GitHub Enterprise Server version.

## Exercises

1. What does uses do in a workflow step?
2. Name three things to inspect before adopting a Marketplace action.
3. What is the benefit and trade-off of pinning to a full commit SHA?
4. Why is a branch reference less predictable than a commit SHA?
5. Why should secrets not be passed to every action?

## Challenge

Choose an action to upload an artifact or check out source. Read its README and metadata, list the input you need, the permissions it may use, its current versioning guidance, and one reason you trust or reject it.

### Sample solution

For checkout, use the official actions/checkout repository, read the current README, and provide only the needed inputs. Review its release and maintenance information, use the version format recommended by the docs, and keep the token permission read-only when no write operation is required.

## Answers

1. It calls a reusable action.
2. Publisher identity, source code, maintenance, inputs, permissions, supported platforms, and versioning.
3. A SHA is immutable and reproducible, but humans need a process to update it for fixes and new releases.
4. A branch can move to different code over time; a commit SHA identifies one specific revision.
5. Every component that receives a secret becomes another possible exposure path.
6. An action has its own code and supply-chain risk, so treat it as a dependency.

## Further reading

- [GitHub Docs: Finding and customizing actions](https://docs.github.com/en/actions/learn-github-actions/finding-and-customizing-actions)
- [GitHub Docs: Metadata syntax for actions](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions)
- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)

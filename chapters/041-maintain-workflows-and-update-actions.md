# Maintain Workflows and Update Actions

## Learning goals

Keep workflows understandable, update actions safely, detect deprecated behavior, and treat automation as maintained software.

## Workflows need maintenance

Actions, runtimes, operating systems, and APIs evolve. An old workflow may keep passing while depending on an action release that stops receiving fixes or a runtime that becomes unsupported. Schedule small maintenance reviews rather than waiting for a surprise failure.

## Review an action update

Before changing an action reference:

1. Confirm the repository and publisher are the intended source.
2. Read release notes and compatibility notes.
3. Review permission requirements and changed inputs/outputs.
4. Check whether the release is a major version with breaking changes.
5. Update one action or a small related group at a time.
6. Run the workflow on a branch and inspect logs and resulting artifacts.
7. Record how immutable commit pins will be updated if your policy requires them.

A major-version tag is convenient but can move to a new patch release. A full commit SHA is immutable but requires a process to keep it updated. Choose a policy that balances supply-chain control and maintenance capacity.

## Keep the workflow maintainable

- Use clear workflow, job, and step names.
- Keep repeated setup in a composite action or reusable workflow when it genuinely reduces duplication.
- Remove obsolete triggers, unused secrets, stale matrices, and dead steps.
- Add a CODEOWNERS entry for sensitive workflow files when appropriate.
- Use minimal permissions and pin third-party actions according to policy.
- Keep the build and deployment behavior documented.
- Avoid clever YAML that maintainers cannot debug.

## Test changes safely

Use a pull request to validate workflow updates. Be careful when testing changes to release or deployment workflows: a branch test should not accidentally publish a real release. Use a staging environment, test package name, or manual approval. Never disable security checks merely to make a maintenance update pass.

## Exercises

1. What information should you review before upgrading an action's major version?
2. What is the maintenance tradeoff between a version tag and full commit SHA?
3. Why test deployment changes in staging?
4. Name two stale workflow components worth removing during a review.

## Challenge

Review one workflow. Create a checklist of its actions, permissions, triggers, secrets, runtime versions, and deployment side effects. Propose one safe update and one simplification, then test both in a pull request.

## Answers

1. Release notes, breaking changes, inputs/outputs, permission needs, publisher/source, and compatibility.
2. Tags are easier to read and update but may move; a full SHA is immutable but needs deliberate updating.
3. It validates behavior without risking a production change or real release.
4. Unused secrets, obsolete triggers, unsupported matrix versions, and dead steps are examples.
5. A good result documents what changed, validates it in a PR, and confirms sensitive effects cannot accidentally run.

## Further reading

- [About GitHub Actions](https://docs.github.com/en/actions/about-github-actions)
- [Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [Using workflow files](https://docs.github.com/en/actions/how-tos/write-workflows)


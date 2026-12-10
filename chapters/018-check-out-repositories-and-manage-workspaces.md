# Check Out Repositories and Manage Workspaces

## Learning goals

Use checkout to make source available, understand which commit is checked out, choose fetch depth, and avoid accidentally exposing the checkout token.

## Why checkout is needed

A job runner begins without your project files in its workspace. The checkout action downloads repository content so later steps can build or test it. Without checkout, a command such as npm test usually fails because the package files are absent.

~~~yaml
steps:
  - name: Check out source
    uses: actions/checkout@v7
  - name: List files
    run: ls -la
~~~

The checked-out ref depends on the event. On a push, it is generally the pushed commit. For a pull request, GitHub's default checkout behavior may use a merge ref representing the proposed merge. This is usually useful for testing the combined result. If you need the contributor branch itself, consult the current checkout documentation and specify the ref deliberately.

## Control history and workspace path

Many workflows need only the latest commit, which is efficient. A shallow checkout uses limited history. Set fetch-depth: 0 when a task needs full history, such as a versioning tool that reads tags or a changelog generator.

~~~yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0
    path: project
~~~

The path input checks files out into a subdirectory named project instead of the default workspace root. Update later step paths when you change this setting.

Submodules and Git LFS may need explicit configuration. Do not turn on extra checkout features without understanding the repositories and credentials involved.

## Token and other repositories

Checkout uses a token to access the current repository. That token is normally persisted in Git configuration so later Git commands can authenticate. If the job does not need authenticated Git commands after checkout, consider disabling credential persistence using the action's supported input.

To check out a second private repository, the default token may not have access. Use a narrowly scoped credential with permission to the second repository, store it securely, and pass it only to that checkout step. Never place a token in the repository URL or echo it.

## Workspace behavior

Steps in one job share the checked-out workspace, so a build step can use files produced by an earlier step. A new job gets a different runner and workspace. Transfer build output with an artifact or rebuild it.

Do not assume a runner's workspace begins with no files if you use a self-hosted runner. Treat untrusted files on persistent machines as a security risk and clean or replace the runner appropriately.

## Exercises

1. Why is checkout commonly the first workflow action?
2. What does fetch-depth: 0 request?
3. Do two jobs share the same workspace?
4. Why might a private secondary repository require another credential?
5. What does disabling credential persistence help prevent?

## Challenge

Create a workflow that checks out the source with full history, prints the top-level file list, and runs a project check. Explain why full history is needed only if the check depends on older commits or tags.

### Sample solution

Use checkout with fetch-depth: 0, then list the root files and run the project's documented check. If the task does not use Git history, omit full history to reduce checkout time and data.

## Answers

1. Most build or test commands need the source files in the runner workspace.
2. It fetches all Git history and tags rather than only a limited recent history.
3. No. Each job normally has its own runner and workspace.
4. The default token may be limited to the current repository.
5. It prevents later steps from automatically using the checkout credential if they do not need it.
6. Use the event's intended ref deliberately and inspect the action's current documentation.

## Further reading

- [actions/checkout official README](https://github.com/actions/checkout)
- [GitHub Docs: Workflow syntax for checkout and actions](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsuses)
- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)

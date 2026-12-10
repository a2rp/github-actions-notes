# Store and Use Secrets Safely

## Learning goals

Create a secret in GitHub settings, expose it only to the step that needs it, prevent accidental logging, and respond correctly if a credential leaks.

## What belongs in a secret?

A secret is sensitive data that grants access or should not be published. Examples include API tokens, cloud credentials, database passwords, signing keys, and webhook secrets. Do not commit them in source code, workflow YAML, screenshots, logs, or artifacts.

Choose the secret scope based on who needs it:

- Repository secrets are available to workflows in one repository.
- Organization secrets can be shared with selected repositories.
- Environment secrets are available to jobs that target that environment, after any required protections are satisfied.

Use the narrowest appropriate scope and remove secrets that are no longer used.

## Create and reference a secret

Add a secret in the repository or environment settings, then reference it by name. Pass it through an environment variable only for the step that needs it:

~~~yaml
- name: Call the service
  env:
    SERVICE_TOKEN: ${{ secrets.SERVICE_TOKEN }}
  run: |
    ./scripts/call-service.sh
~~~

The script can read SERVICE_TOKEN from its environment. Never print it, use shell tracing around it, add it to a URL, or upload a file that contains it. Do not pass every repository secret to every action.

A secret is not automatically available in all event contexts. For example, workflows triggered from forks generally do not receive repository secrets. Check the trigger rules and do not weaken protections just to make a secret available to untrusted code.

## Masking is not a safety guarantee

GitHub tries to redact known secret values in logs. Redaction can fail if a value is encoded, transformed, split, or embedded in another string. Avoid writing secret data to logs in the first place. If a workflow prints a secret, assume it may have been exposed even if the logs display a mask.

For cloud deployment, consider OIDC short-lived credentials instead of a long-lived cloud key. Use environment protection for production and restrict which branch or tag can deploy.

## Respond to a leak

If a secret was committed or printed:

1. Revoke or rotate it immediately at the service that issued it.
2. Check audit logs and determine what the credential could access.
3. Remove it from current files and workflow output.
4. Clean Git history if needed, coordinating any force push with collaborators.
5. Update the secret store and test with the replacement credential.
6. Record the incident and prevention changes.

Deleting the latest copy does not invalidate the credential or remove it from old Git commits.

## Exercises

1. Name three examples of data that belongs in secrets.
2. Why should a secret be passed only to one step?
3. Does log masking make it safe to print a token?
4. What is the first action after a live credential is exposed?
5. Why might a pull request from a fork not receive a secret?

## Challenge

Create a workflow that calls a test service using a repository secret. Keep the secret limited to one step, do not print it, and describe how you would rotate it if it appeared in a log.

### Sample solution

Store a test credential in repository settings and map it to a step-level environment variable. Run a script that reads the value without echoing it. If exposed, revoke it immediately, review provider logs, replace the stored value, and remove the leaked value from the repository history if necessary.

## Answers

1. Passwords, API tokens, cloud keys, signing keys, and webhook secrets.
2. It limits the number of steps and actions that could expose it.
3. No. Masking can fail and does not make output safe.
4. Revoke or rotate the credential.
5. Fork workflows are restricted to protect the base repository from untrusted code.
6. Secrets are credentials; non-sensitive settings such as a deployment region belong in variables.

## Further reading

- [GitHub Docs: Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
- [GitHub Docs: Encrypted secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions#creating-secrets-for-a-repository)
- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)

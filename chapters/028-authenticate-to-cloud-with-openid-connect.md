# Authenticate to Cloud with OpenID Connect

## Learning goals

Understand how a workflow can request temporary cloud credentials, configure a narrow trust relationship, and avoid long-lived cloud keys.

## Why use OIDC?

A common deployment design stores a cloud access key as a GitHub secret. The key can be copied, forgotten, or exposed by a workflow mistake. OpenID Connect (OIDC) lets a workflow prove its identity to a cloud provider, which can then issue temporary credentials for a limited role.

GitHub provides a signed identity token. The cloud provider verifies the token and checks claims such as repository, branch, environment, and workflow identity against a trust policy. If the claims match, the provider returns credentials for the role. GitHub does not itself grant cloud resource permissions; the cloud role does that.

## Request an identity token

A job needs id-token: write to request an OIDC token. This permission allows token issuance; it does not give the job permission to modify cloud resources.

~~~yaml
permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v7
      - name: Authenticate with the cloud provider
        run: echo "Add the provider's official OIDC login action here"
      - name: Deploy
        run: echo "Deploy only after authentication and validation"
~~~

This is a skeleton, not a complete cloud login. Each provider has an official configuration and action. Follow those instructions and do not print the token or temporary credentials in logs.

## Restrict the trust policy

A safe trust policy should identify the exact repository and deployment context that may assume a role. For production, require a protected production environment and, where appropriate, the main branch. Avoid a rule that trusts every repository or every branch.

Use different roles for test, preview, and production jobs. A test job normally needs no cloud identity. A preview role should have access only to preview resources; a production role should be separately scoped to the resources and operations needed for deployment.

## Troubleshooting

- Verify the job has id-token: write.
- Check the exact repository, ref, environment, and workflow identity expected by the provider.
- Confirm the cloud role trusts the GitHub issuer and the intended audience.
- Review the role's resource permissions independently from the trust policy.
- Test with a low-privilege role before using production access.

## Exercises

1. What does GitHub issue to identify the workflow to a cloud provider?
2. Does id-token: write alone grant permission to modify a cloud bucket?
3. Name three claims that a trust policy can restrict.
4. Why separate preview and production roles?
5. Why avoid printing an identity token?

## Challenge

Plan a production deployment that only the production environment in one repository can run. Name the GitHub permissions, trust-policy restrictions, cloud permissions, and approval protection you would use.

### Sample solution

Grant contents: read and id-token: write only to the deploy job. Require the exact repository and production environment in the cloud trust policy, and restrict the production environment to reviewed main-branch deployments. Give the role access only to the target deployment resources and require a reviewer before the job starts.

## Answers

1. A signed OIDC identity token.
2. No. The cloud provider must trust the identity and the assumed role must grant that resource permission.
3. Repository, branch or ref, environment, workflow identity, organization, or token audience.
4. A compromised preview workflow should not gain production access.
5. Anyone with access to the logs might obtain the token while it is valid.
6. Trust policy decides who may assume the role; the role policy decides what the role may do.

## Further reading

- [GitHub Docs: OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect)
- [GitHub Docs: Configuring OIDC in cloud providers](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-cloud-providers)
- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)

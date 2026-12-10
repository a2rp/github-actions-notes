# Use Repository, Organization, and Environment Variables

## Learning goals

Distinguish variables from secrets, choose the right scope, use variables in workflow configuration, and avoid putting sensitive values in plain-text settings.

## Variables and secrets are different

A variable stores non-sensitive configuration such as a deployment region, feature name, or service URL. A secret stores sensitive credentials such as a password or API token. Variables are not encrypted and should be treated as visible to workflow users and logs.

GitHub supports configuration variables at organization, repository, and environment scopes. Environment variables set with env in a workflow are available to the process at the specified workflow, job, or step scope. These are related ideas but use different syntax and purpose.

## Use a configuration variable

A GitHub configuration variable is accessed through the vars context:

~~~yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Show deployment region
        env:
          DEPLOY_REGION: ${{ vars.DEPLOY_REGION }}
        run: echo "Deploying to $DEPLOY_REGION"
~~~

Create DEPLOY_REGION in the appropriate repository or environment settings first. If the variable is not configured, the expression may be empty. Add validation when an empty value could deploy to the wrong place.

## Scope an environment variable

An env declaration creates a process environment variable:

~~~yaml
env:
  APP_MODE: test

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Run checks
        env:
          CHECK_LEVEL: basic
        run: echo "$APP_MODE and $CHECK_LEVEL"
~~~

Workflow-level values apply broadly; job- and step-level values can set narrower values. Avoid setting the same name at multiple levels unless you intentionally need an override. Use clear uppercase names for environment variables, and remember the shell syntax varies by operating system.

## Choose the scope

- Organization variables can be shared with selected repositories.
- Repository variables belong to one repository.
- Environment variables belong to a deployment environment such as staging or production.
- Workflow env values apply across that workflow.
- Job env values apply to one job.
- Step env values apply to one step.

Prefer the narrowest scope that serves the task. Do not store a secret in a variable just because the value is convenient to access.

## Exercises

1. Should an API password be a variable or a secret?
2. Which context reads a GitHub configuration variable?
3. What is the advantage of a step-level env value over a workflow-level value?
4. What might happen if a deployment region variable is empty?
5. Are GitHub variables encrypted like secrets?

## Challenge

Add a non-sensitive variable named DEPLOY_REGION for a staging environment and use it in one deployment step. Add a validation step that fails clearly if the value is missing. Keep any cloud credential in a secret or use OIDC.

### Sample solution

Create the variable under the staging environment, map vars.DEPLOY_REGION into the step environment, and test that it is non-empty before invoking the provider CLI. Keep cloud authentication separate and scoped to the deployment job.

## Answers

1. A secret.
2. The vars context.
3. The value is exposed only to the step that needs it.
4. The deployment may target a default or invalid location, so validate before deploying.
5. No. Variables are for non-sensitive configuration; secrets are designed for sensitive values.
6. Use environment scope for configuration that differs by deployment target.

## Further reading

- [GitHub Docs: Variables](https://docs.github.com/en/actions/learn-github-actions/variables)
- [GitHub Docs: Store information in variables](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/store-information-in-variables)
- [GitHub Docs: Using environments for deployment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)

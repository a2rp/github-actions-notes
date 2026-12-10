# Use Expressions and Contexts

## Learning goals

Read event and job information with contexts, use expressions to choose whether a step runs, and avoid confusing shell variables with GitHub expressions.

## What is a context?

A context is a set of values provided to a workflow. Examples include github for repository and event information, runner for machine details, job for job status, and steps for step outputs. A context expression is written with dollar sign and double braces, such as ${{ github.repository }}.

~~~yaml
steps:
  - name: Show run information
    run: |
      echo "Repository: ${{ github.repository }}"
      echo "Triggered by: ${{ github.event_name }}"
      echo "Branch or tag: ${{ github.ref }}"
~~~

GitHub evaluates those expressions before the runner executes the step. By contrast, $HOME or $GITHUB_SHA in a Bash command is a shell environment variable expanded by the shell. The similar-looking syntax has different owners and evaluation times.

## Use an if condition

A step can run only when an expression is true:

~~~yaml
- name: Deploy from main only
  if: github.ref == 'refs/heads/main'
  run: echo "This branch is eligible for deployment"
~~~

You can use conditions on jobs too. GitHub normally runs later steps only after earlier success. Functions such as always(), success(), failure(), and cancelled() can change that behavior. Use always() thoughtfully: cleanup may need to run after failure, but a deployment should not accidentally proceed after a failed test.

Common expression helpers include contains(), startsWith(), endsWith(), format(), and toJSON(). Use the official expression reference for exact types and behavior. When a condition has multiple parts, use parentheses and explain the intent in a comment or step name.

## Avoid unsafe expression use

Contexts may contain text controlled by users, such as a pull request title or issue body. Inserting this text directly into a run command can let special shell characters become executable syntax. Pass the value as an environment variable and quote it, or use a safe parser that treats it as data. Review untrusted context values especially carefully in workflows with write permissions or secrets.

Do not put secrets in job names or logs. GitHub may redact known values in logs, but masking can fail when a value is transformed or split.

## Exercises

1. What is a context?
2. When is a GitHub expression evaluated compared with the run command?
3. What context gives the repository name?
4. Why is an issue title unsafe to paste into a shell script?
5. What is the purpose of failure()?

## Challenge

Write a step that prints the repository name and event name, then add a condition so a message step runs only on main. Explain which part is evaluated by GitHub and which part is run by Bash.

### Sample solution

Use github.repository and github.event_name expressions in the step, and an if expression that checks github.ref equals refs/heads/main. GitHub fills in context expressions before the runner starts the command; Bash then executes the run block.

## Answers

1. A named collection of workflow data, such as repository, event, runner, or step information.
2. GitHub evaluates the expression before the runner executes the command.
3. github.repository.
4. It is untrusted input and shell punctuation could be interpreted as commands.
5. It returns true when a previous step or job failed, often useful for reporting or cleanup.
6. Shell variables such as $HOME are expanded by the runner's shell, while GitHub expressions use the dollar-brace syntax.

## Further reading

- [GitHub Docs: Contexts](https://docs.github.com/en/actions/learn-github-actions/contexts)
- [GitHub Docs: Expressions](https://docs.github.com/en/actions/learn-github-actions/expressions)
- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)

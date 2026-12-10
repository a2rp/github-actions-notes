# Use Shell Commands and Scripts in Workflows

## Learning goals

Run commands inside workflow steps, understand working directories and shells, use project scripts, and handle untrusted input safely.

## A run step

A step with run executes a shell command on the job's runner. The runner includes some tools, but do not assume every program or version is installed. Choose a runner that matches your project and install what the workflow needs.

~~~yaml
steps:
  - name: Show runner information
    run: |
      echo "Operating system:"
      uname -a
      echo "Current directory:"
      pwd
~~~

The pipe after run creates a multi-line command block. The commands execute from the repository workspace after checkout, unless you set a different working-directory. A working-directory value applies to that step:

~~~yaml
- name: Run tests in the app folder
  working-directory: ./app
  run: npm test
~~~

If the directory does not exist, the step fails. Verify paths from the repository root and remember that Linux paths are case-sensitive.

## Reuse local scripts

For commands that are longer than a few lines, keep the script in the repository and call it:

~~~yaml
- name: Run project check
  shell: bash
  run: bash ./scripts/check.sh
~~~

The script can be tested locally and reviewed like normal source. On Windows, use PowerShell or ensure Bash is available. The default shell differs by runner and can affect quoting, environment variables, and path syntax. Set shell explicitly when portability matters.

## Pass values safely

Never paste a secret into a command string or print it. Use the secrets context only in the step that requires it, pass values through environment variables, and quote shell variables.

Be especially cautious with data from issue titles, branch names, pull request descriptions, or user-controlled inputs. Do not interpolate untrusted text directly into a shell program because special characters may become commands. Validate it or pass it as data.

~~~yaml
- name: Print a fixed example value
  env:
    INPUT_TEXT: hello
  run: |
    printf '%s\n' "$INPUT_TEXT"
~~~

Here the value is placed in the step environment and read as data by the shell. In a real workflow, map a trusted or validated workflow input to the environment field using the correct GitHub context. The exact context depends on the trigger. Use a shell with syntax appropriate to the runner.

## Exit codes and failure

A command normally communicates success with exit code 0 and failure with a nonzero code. If a command fails, GitHub marks the step failed. A script that accidentally hides the failure by always returning 0 can make the workflow appear successful even when checks did not pass.

Use strict shell settings for complex Bash scripts when appropriate, and explicitly handle expected failures. Do not use continue-on-error merely to get a green check; document why a failure is allowed and make the result clear.

## Exercises

1. What does working-directory change?
2. Why might the same command behave differently on Linux and Windows?
3. Why should an issue title not be inserted directly into a shell command?
4. What does a nonzero exit code usually mean?
5. When should a longer shell script live in a separate file?

## Challenge

Add a workflow step that runs a checked-in script from the scripts directory, prints the repository path, and fails if the script exits unsuccessfully. Identify which shell syntax your runner uses.

### Sample solution

Use an explicit shell, such as bash, set working-directory to the repository root or scripts folder as intended, then run the script by its relative path. The job fails if the script returns nonzero. Test the same script locally with the chosen shell before relying on the workflow.

## Answers

1. It chooses the directory from which the step's commands run.
2. Shells, path separators, installed tools, and case sensitivity differ by operating system.
3. Shell metacharacters in user-controlled text could be interpreted as commands.
4. The command failed or detected an error.
5. When it has multiple steps, deserves local testing, or is reused by developers and automation.

## Further reading

- [GitHub Docs: Workflow commands](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/setting-a-default-shell-and-working-directory)
- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
- [GitHub Docs: Running scripts](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does)

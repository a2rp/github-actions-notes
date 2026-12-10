# Use Composite Actions

## Learning goals

Understand composite actions, package repeated steps, declare inputs and outputs, and use a local composite action in a workflow.

## What is a composite action?

A composite action combines multiple workflow steps into one reusable action. It is useful when several workflows in the same repository repeat the same sequence, such as installing a tool and running a project check.

Create .github/actions/greet/action.yml:

~~~yaml
name: "Personalized greeting"
description: "Print a greeting for a supplied name"
inputs:
  name:
    description: "Name to greet"
    required: true
runs:
  using: "composite"
  steps:
    - name: Print greeting
      shell: bash
      env:
        GREETING_NAME: ${{ inputs.name }}
      run: echo "Hello, $GREETING_NAME!"
~~~

The metadata file defines the action's inputs and the steps it runs. A composite action step must declare a shell for run commands. Keep inputs documented and validate or safely quote values when they are used in shell commands. For untrusted values, pass them through an environment variable instead of interpolating directly into the script.

## Call the local action

In a workflow in the same repository:

~~~yaml
steps:
  - uses: actions/checkout@v7
  - name: Greet a learner
    uses: ./.github/actions/greet
    with:
      name: Alex
~~~

The repository must be checked out before a local action can be used. The directory path points to the folder containing action.yml. If you change the action file, the workflow uses that version from the checked-out commit.

## When should you extract a composite action?

Extract repeated steps when it improves clarity or consistency. Avoid creating an action for a one-line command that is easier to read inline. A composite action is not the same as a reusable workflow: a composite action is called as a step within a job; a reusable workflow is called at the job level and can define jobs, permissions, runners, and environments.

## Maintain the action

Document inputs, expected environment, and failure behavior. Test the action in a small workflow before using it across a project. If it is shared across repositories, consider publishing it from a dedicated repository and using a reviewed version reference. Keep backward compatibility in mind when changing required inputs.

## Exercises

1. What problem does a composite action solve?
2. Where does a composite action declare its input?
3. Why is checkout needed before calling a local action?
4. How does a composite action differ from a reusable workflow?
5. Why should a user-provided name be handled safely in a shell command?

## Challenge

Create a local composite action with a required project-directory input. Make it print the directory and run a harmless check there. Call it from a workflow and verify that changing the input changes the output.

### Sample solution

Add an input in action.yml, use a shell step that safely reads the input from an environment variable, set working-directory to the requested path if appropriate, then call the action with with. Ensure the target directory exists and test with a harmless command before adding destructive operations.

## Answers

1. It packages a repeated set of steps for reuse.
2. In the action metadata file action.yml.
3. The local action's files must be present in the runner workspace.
4. A composite action is one reusable step; a reusable workflow is a workflow called at the job level and can contain multiple jobs.
5. Shell punctuation in user-controlled input can become executable syntax if inserted into a command string.
6. Use composites for step reuse and reusable workflows for job-level process reuse.

## Further reading

- [GitHub Docs: Creating a composite action](https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action)
- [GitHub Docs: Metadata syntax for actions](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions)
- [GitHub Docs: Reusing workflow configurations](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)

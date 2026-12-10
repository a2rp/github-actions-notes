# GitHub Actions Notes

A beginner-friendly, hands-on course for learning GitHub Actions: from your first workflow to secure CI, reusable automation, and deployment.

## Who these notes are for

These notes are for developers and learners who want to automate repository tasks, test code, and deploy projects with GitHub Actions. Basic Git and command-line familiarity is helpful, but the early chapters introduce the workflow concepts step by step.

## What you will learn

- Create workflows with YAML, events, jobs, steps, and runner environments.
- Pass data between steps and jobs, use artifacts and caches, and reuse automation.
- Build CI workflows for common languages and publish packages or container images.
- Deploy applications and static sites using protected environments.
- Handle secrets, permissions, OIDC, untrusted inputs, and third-party actions safely.
- Debug failures, control cost and concurrency, and maintain workflows over time.

## Prerequisites

You need a GitHub account and a repository where you can run workflows. Git, a code editor, and a small practice project are recommended. Some GitHub-hosted runner minutes or features may depend on account type and repository visibility. Never commit credentials or private keys.

## How to use this course

1. Study the chapters in order; build a small practice workflow as you go.
2. Read each example, then adapt it to a test repository before using it on important projects.
3. Complete each chapter exercise and challenge, then compare your work with its answers.
4. Check current GitHub documentation when configuring permissions, action versions, or billing-sensitive features.

All 45 chapters are written for beginners and include explanations, practical examples, exercises, a challenge, answers, and links to official documentation. They are organized from first workflow concepts through security, CI, deployment, troubleshooting, and a capstone project.

## Chapter index

- [Start Here and Understand GitHub Actions](chapters/001-start-here-and-understand-github-actions.md)
- [Prepare a Repository for Automation](chapters/002-prepare-a-repository-for-automation.md)
- [Workflow Files, YAML, and Folder Structure](chapters/003-workflow-files-yaml-and-folder-structure.md)
- [Build Your First Workflow](chapters/004-build-your-first-workflow.md)
- [Understand Workflows, Jobs, and Steps](chapters/005-understand-workflows-jobs-and-steps.md)
- [Use Shell Commands and Scripts in Workflows](chapters/006-use-shell-commands-and-scripts-in-workflows.md)
- [Trigger Workflows with Events](chapters/007-trigger-workflows-with-events.md)
- [Filter Events by Branch, Path, and Tag](chapters/008-filter-events-by-branch-path-and-tag.md)
- [Schedule and Manually Run Workflows](chapters/009-schedule-and-manually-run-workflows.md)
- [Use Expressions and Contexts](chapters/010-use-expressions-and-contexts.md)
- [Pass Inputs, Outputs, and Environment Variables](chapters/011-pass-inputs-outputs-and-environment-variables.md)
- [Choose Runners and Operating Systems](chapters/012-choose-runners-and-operating-systems.md)
- [Control Job Order and Dependencies](chapters/013-control-job-order-and-dependencies.md)
- [Run Jobs in Parallel with Matrices](chapters/014-run-jobs-in-parallel-with-matrices.md)
- [Use Containers and Service Containers](chapters/015-use-containers-and-service-containers.md)
- [Use Self-Hosted Runners Safely](chapters/016-use-self-hosted-runners-safely.md)
- [Understand Actions and the Marketplace](chapters/017-understand-actions-and-the-marketplace.md)
- [Check Out Repositories and Manage Workspaces](chapters/018-check-out-repositories-and-manage-workspaces.md)
- [Use Composite Actions](chapters/019-use-composite-actions.md)
- [Create and Call Reusable Workflows](chapters/020-create-and-call-reusable-workflows.md)
- [Share Data Between Steps and Jobs](chapters/021-share-data-between-steps-and-jobs.md)
- [Upload and Download Workflow Artifacts](chapters/022-upload-and-download-workflow-artifacts.md)
- [Cache Dependencies and Build Outputs](chapters/023-cache-dependencies-and-build-outputs.md)
- [Set Workflow and Job Permissions](chapters/024-set-workflow-and-job-permissions.md)
- [Use Repository, Organization, and Environment Variables](chapters/025-use-repository-organization-and-environment-variables.md)
- [Store and Use Secrets Safely](chapters/026-store-and-use-secrets-safely.md)
- [Use Environments and Deployment Approvals](chapters/027-use-environments-and-deployment-approvals.md)
- [Authenticate to Cloud with OpenID Connect](chapters/028-authenticate-to-cloud-with-openid-connect.md)
- [Secure Workflows Against Untrusted Inputs](chapters/029-secure-workflows-against-untrusted-inputs.md)
- [Pin and Review Third-Party Actions](chapters/030-pin-and-review-third-party-actions.md)
- [Control Concurrency and Cancel Redundant Runs](chapters/031-control-concurrency-and-cancel-redundant-runs.md)
- [Build a Continuous Integration Workflow](chapters/032-build-a-continuous-integration-workflow.md)
- [Test Node.js and JavaScript Projects](chapters/033-test-nodejs-and-javascript-projects.md)
- [Test Python and Other Language Projects](chapters/034-test-python-and-other-language-projects.md)
- [Build and Publish Container Images](chapters/035-build-and-publish-container-images.md)
- [Deploy Applications with GitHub Actions](chapters/036-deploy-applications-with-github-actions.md)
- [Deploy a Static Site with GitHub Pages](chapters/037-deploy-a-static-site-with-github-pages.md)
- [Use Workflow Commands and Job Summaries](chapters/038-use-workflow-commands-and-job-summaries.md)
- [Debug Failed Workflow Runs](chapters/039-debug-failed-workflow-runs.md)
- [Manage Workflow History, Retention, and Billing](chapters/040-manage-workflow-history-retention-and-billing.md)
- [Maintain Workflows and Update Actions](chapters/041-maintain-workflows-and-update-actions.md)
- [Use GitHub CLI and API with Actions](chapters/042-use-github-cli-and-api-with-actions.md)
- [Troubleshoot Common Actions Problems](chapters/043-troubleshoot-common-actions-problems.md)
- [Workflow Design Patterns and Best Practices](chapters/044-workflow-design-patterns-and-best-practices.md)
- [Capstone: Automate Test, Release, and Deployment](chapters/045-capstone-automate-test-release-and-deployment.md)

## License

These notes are provided under the MIT License. See [LICENSE](LICENSE).


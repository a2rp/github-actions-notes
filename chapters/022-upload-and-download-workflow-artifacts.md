# Upload and Download Workflow Artifacts

## Learning goals

Upload files made by a workflow, download them in a later job, choose useful retention, and distinguish artifacts from caches.

## What is an artifact?

An artifact is a file or group of files produced by a workflow run. Examples include a compiled website, test results, screenshots, logs, or a release bundle. Artifacts can be downloaded from a run or transferred between jobs in the same workflow.

Upload only files created for a useful purpose. Avoid uploading the entire workspace, secrets, private data, or dependency folders that should be cached instead.

## Upload a build directory

~~~yaml
- name: Build site
  run: npm run build

- name: Upload site output
  uses: actions/upload-artifact@v7
  with:
    name: site-build
    path: dist/
    if-no-files-found: error
    retention-days: 7
~~~

The name identifies the artifact in the run. The path is relative to the workspace. The error option helps catch a missing output directory rather than silently saving nothing. Retention can be set within the limits allowed by repository settings and product policy.

## Download in a dependent job

~~~yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci && npm run build
      - uses: actions/upload-artifact@v7
        with:
          name: site-build
          path: dist/
          if-no-files-found: error

  inspect:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: site-build
          path: ./site
      - run: ls -la ./site
~~~

The consumer job waits for build and downloads the named artifact into its own workspace. If the artifact name or path is wrong, check the producer logs and workflow run summary.

Artifact action versions and platform support can change. Check the official action documentation, especially if using GitHub Enterprise Server or relying on features such as hidden files or permission preservation.

## Security and lifecycle

Treat artifacts as data that may be downloaded or consumed by another job. Do not include credentials. Validate files before publishing or executing them. Use a limited retention period for temporary build output. Artifacts are associated with workflow runs and can be removed when runs or artifacts are deleted; they are not permanent backups or a substitute for a release.

If files need executable permissions preserved, package them in a tar archive before upload and extract after download, following the action's current documentation.

## Exercises

1. What is an artifact useful for?
2. Why add if-no-files-found: error?
3. How does a job download a file from an earlier job?
4. Should a release artifact be treated as a secret store?
5. Name one reason to choose a short retention period.

## Challenge

Build a folder named dist, upload it as site-build, and download it in a second job. Add a verification command to show that index.html arrived. Describe what should happen if the build forgot to create dist.

### Sample solution

Run the build, upload path dist/ with a clear name and error behavior, then make the consumer job depend on the build and download that name into a local directory. Verify index.html exists and fail if the artifact is missing.

## Answers

1. To preserve or share outputs such as build files, reports, logs, and screenshots.
2. It catches a wrong path or failed build instead of producing a misleading successful upload step.
3. Upload it from the producer job, declare a dependency, and download the named artifact.
4. No. Artifact files can be downloaded by permitted users and should not contain credentials.
5. Temporary files need not consume storage after reviewers or downstream jobs have used them.
6. An artifact preserves a run output; a cache speeds up later runs by reusing inputs.

## Further reading

- [GitHub Docs: Workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)
- [actions/upload-artifact official documentation](https://github.com/actions/upload-artifact)
- [actions/download-artifact official documentation](https://github.com/actions/download-artifact)

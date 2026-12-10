# Deploy a Static Site with GitHub Pages

## Learning goals

Prepare a static site artifact, allow a workflow to deploy it to GitHub Pages, and troubleshoot common Pages deployment issues.

## How Pages deployment works

A static site generator transforms source files into HTML, CSS, JavaScript, and assets. The workflow builds those files into a directory, uploads the directory as a Pages artifact, and deploys that artifact. The repository's Pages settings must be configured to use GitHub Actions.

The generated output folder depends on your tool: it might be `dist`, `build`, or `public`. Confirm it exists and contains an `index.html) file before upload.

## Typical workflow stages

The official Pages actions and their current versions can change. Use the official GitHub Pages deployment guide for the supported starter workflow and keep the deploy and upload actions in compatible versions.

~~~yaml
name: Build and deploy Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Set up site toolchain
        run: echo "Install the static-site generator used by this project"
      - name: Build site
        run: echo "Run the project's production build command"
      - name: Verify output
        run: test -f dist/index.html
      - name: Upload Pages artifact
        run: echo "Use the official Pages artifact upload action for dist"

  deploy:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy Pages artifact
        id: deployment
        run: echo "Use the official Pages deployment action"
~~~

This outline teaches the build/deploy separation; use the official starter workflow rather than copying placeholder `echo` commands into a real deployment. The build job generally needs read access to source. The deploy job needs Pages deployment and OIDC permissions.

## Configure the repository

1. Open the repository's Pages settings.
2. Select GitHub Actions as the build and deployment source.
3. Add or adapt the official workflow for your static site generator.
4. Confirm the generated artifact is the expected directory.
5. Push to the configured branch or run the workflow manually.
6. Check the Actions run and Pages deployment URL.

If the project is published under a repository path, configure the site generator's base path. A site that assumes it lives at the domain root can have broken asset URLs when hosted under a project subpath.

## Common problems

- **Missing artifact:** build output path does not match the upload path.
- **Blank page:** check browser console and generated asset paths/base URL.
- **404 on refresh:** configure client-side routing fallback if the hosting model requires it.
- **Deployment permission denied:** use the official Pages starter workflow permissions and repository settings.
- **Old content appears:** verify the latest deployment completed and check browser/CDN cache.

## Exercises

1. What is the deployable artifact for a static site?
2. Why should the workflow verify `dist/index.html` (or the correct equivalent)?
3. Which repository setting selects Actions as the source?
4. Why might assets break when a site is published below a repository path?

## Challenge

Take a static site that builds into `dist`. Adapt GitHub's official Pages workflow, run a production build, verify the output, deploy it, and record the resulting Pages URL. Do not use the placeholder commands from the outline as a final deployment.

## Answers

1. The generated static output directory containing the site's HTML, styles, scripts, and assets.
2. It catches a wrong output directory or failed build before deployment.
3. In the repository's Pages settings, set the build and deployment source to GitHub Actions.
4. Root-relative paths may point to the domain root instead of the repository's subpath; configure the generator's base URL/path.
5. The official Pages starter workflow plus the repository's correct build command and output path is the appropriate solution.

## Further reading

- [GitHub Pages: using custom workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)


# Build and Publish Container Images

## Learning goals

Build a container image in CI, authenticate safely to GitHub Container Registry (GHCR), publish only from trusted events, and tag images usefully.

## Image build versus image publish

A pull request can build an image to catch Dockerfile errors without publishing it. Publishing is a separate action that writes a package to a registry and therefore needs additional permission. Keep that permission out of jobs that only run tests.

Before publishing, review the Dockerfile, base image, copied files, build arguments, and included secrets. Never pass a private credential as a Docker build argument because it may be stored in image history or layers. Use a dedicated build secret mechanism when a build truly needs a secret.

## Safe publishing workflow outline

The example uses the official Docker-maintained actions. Check their official repositories for current release versions and pinning guidance before adopting or updating them.

~~~yaml
name: Container image

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Build image for validation
        run: docker build --tag local/app:test .

  publish:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v7

      - name: Sign in to GHCR
        run: echo "$GH_TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and tag
        run: |
          docker build             --tag ghcr.io/OWNER/IMAGE:latest             --tag ghcr.io/OWNER/IMAGE:$GITHUB_SHA             .

      - name: Push tags
        run: |
          docker push ghcr.io/OWNER/IMAGE:latest
          docker push ghcr.io/OWNER/IMAGE:$GITHUB_SHA
~~~

Replace `OWNER` and `IMAGE` with lowercase registry path values appropriate for your package. The built-in token is short-lived and avoids storing a personal access token for this common same-repository publishing flow. The publish job receives `packages: write`; the validation job does not.

For production use, consider official Docker build/push actions for build caching, multi-platform output, metadata generation, and build attestations. Pin each third-party action to a reviewed immutable commit if that is your repository policy. Verify package visibility and package-to-repository linkage in GitHub.

## Tags and releases

- A commit SHA tag identifies an exact source revision.
- A release version tag can identify a published version.
- A mutable tag such as `latest` is convenient but can point to a different image later.
- Deployments should generally use an immutable digest or version rather than assuming `latest` never changes.

## Exercises

1. Why should a pull request build not automatically get package write permission?
2. What is the purpose of `packages: write`?
3. Why is a commit SHA tag useful?
4. Why should secrets not be passed as Docker build arguments?

## Challenge

Create separate image validation and publication jobs. Validate on pull requests without registry credentials. Publish only on a push to `main`, and give only that job `packages: write`. Include both a revision-specific tag and a human-friendly tag.

## Answers

1. Pull request code can be controlled by contributors and should not receive unnecessary write access to publish or overwrite packages.
2. It grants permission to publish or update packages in the registry for the job token.
3. It links an image back to the exact source revision and avoids ambiguity when a mutable tag moves.
4. Build arguments or layers may be retained in image metadata/history; use a supported secret-mount mechanism and avoid exposing credentials in logs.
5. The workflow above demonstrates the split; replace placeholders and consider a digest for deployment.

## Further reading

- [Publishing Docker images](https://docs.github.com/en/actions/publishing-packages/publishing-docker-images)
- [GitHub Packages permissions](https://docs.github.com/en/packages/learn-github-packages/about-permissions-for-github-packages)
- [Docker build documentation](https://docs.docker.com/build/)


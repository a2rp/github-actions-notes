# Cache Dependencies and Build Outputs

## Learning goals

Use a dependency cache to speed up workflows, make cache keys reflect dependency changes, handle cache misses, and avoid unsafe cache contents.

## What should be cached?

Cache files that are expensive to recreate and safe to reuse, such as package-manager download caches. A cache is an optimization: if the cache misses or is evicted, the workflow must still be able to install dependencies and succeed.

A cache is not an artifact. Artifacts preserve outputs from a run; caches accelerate later runs by reusing files. Do not treat a cache as a backup or the only copy of a build.

## Use setup-node caching

For npm, the setup-node action can configure npm's download cache:

~~~yaml
steps:
  - uses: actions/checkout@v7
  - uses: actions/setup-node@v7
    with:
      node-version: 22
      cache: npm
  - run: npm ci
  - run: npm test
~~~

The lockfile helps determine whether the cache should be reused. The cache holds downloaded package data, not a guarantee that dependencies are installed correctly. npm ci still installs from the lockfile.

## Configure a cache key manually

A manual cache needs a path, key, and optional restore keys:

~~~yaml
- uses: actions/cache@v6
  with:
    path: ~/.npm
    key: npm-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      npm-${{ runner.os }}-
~~~

The key combines operating system and a hash of the lockfile. If the lockfile changes, the key changes. Restore keys can find a useful older cache, but the package manager should still verify and install the exact dependencies it needs.

Choose a path that belongs to your package manager. Caching node_modules directly can be fragile because it may depend on operating system, runtime, native modules, and exact install behavior.

## Cache security

Do not store secrets, private keys, or sensitive data in caches. A workflow that can restore a cache may read its contents. Treat restored files as inputs, especially when workflows process pull requests from forks. A cache written by an untrusted run can be dangerous if a privileged workflow later restores it and executes cached content.

Avoid write access to caches for low-trust workflows unless you understand the risk and have a specific safe design. Use the current GitHub cache access controls and action documentation.

## Exercises

1. What is a cache miss?
2. Why should a workflow still succeed without a cache?
3. What happens to the key when package-lock.json changes in the example?
4. Why is caching node_modules sometimes fragile?
5. Should credentials be stored in a cache?

## Challenge

Add npm caching to a Node test workflow, then change one dependency in the lockfile. Explain what key changes and why npm ci is still run after a cache hit.

### Sample solution

Use setup-node with cache: npm and run npm ci. The cache key is derived from the lockfile, so a changed lockfile yields a new cache entry. npm ci ensures the correct dependency tree is installed from the lockfile; the cache only reduces downloads.

## Answers

1. No entry matches the requested key, so the workflow downloads or recreates the files.
2. Cache entries can be missing, evicted, or inaccessible; the build must remain reproducible.
3. Its hash changes and produces a new cache key.
4. It may contain platform-specific or runtime-specific installed files and can become inconsistent.
5. No. Caches are not designed to protect secrets.
6. Use a cache for reusable dependencies and an artifact for a build result intended for review or transfer.

## Further reading

- [GitHub Docs: Dependency caching](https://docs.github.com/en/actions/concepts/workflows-and-actions/dependency-caching)
- [GitHub Docs: Dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)
- [actions/cache official documentation](https://github.com/actions/cache)

# Use Containers and Service Containers

## Learning goals

Run a job inside a container, start a supporting service such as a database, connect to that service, and understand when containers help.

## Job containers

A job-level container runs the job's steps inside a container image. This can make a Linux environment more consistent across runner machines:

~~~yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: node:22-bookworm
    steps:
      - uses: actions/checkout@v7
      - run: node --version
      - run: npm ci
      - run: npm test
~~~

The host runner still allocates the job, but the steps execute in the selected container. Ensure the image contains required tools and that its version is appropriate for your project. Use maintained, trusted images and avoid using an unpinned latest tag where reproducibility matters.

## Service containers

A service container runs a supporting program beside your job, such as PostgreSQL, Redis, or MySQL. Tests can connect to it while the job runs.

~~~yaml
jobs:
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test-password
          POSTGRES_DB: app_test
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v7
      - name: Run integration tests
        env:
          DATABASE_URL: postgres://postgres:test-password@localhost:5432/app_test
        run: npm test
~~~

This is a disposable test database. Never use production credentials or point tests at a real production database. The sample password is only for a temporary isolated test service and must not be reused anywhere.

When the job itself runs in a container, service hostnames can differ; services are often reachable using their label as the hostname. When steps run directly on the runner host, the mapped port is normally reached through localhost. Check the current networking documentation for your runner arrangement.

## Make integration tests reliable

Wait until the service is ready before running tests. Some images provide health checks, or your test setup can poll a readiness endpoint with a timeout. A short fixed sleep is less reliable because startup time varies.

Use an ephemeral database, create test data, and clean it up. Keep migrations and schema setup in the workflow or application test harness. When troubleshooting, inspect service logs and confirm the port, username, database name, and environment variables match.

## Exercises

1. What is the difference between a job container and a service container?
2. Why is the sample database password not suitable for production?
3. What does port mapping provide?
4. Why is polling for readiness often better than an arbitrary sleep?

## Challenge

Add a disposable database service to a practice integration-test workflow. Use test-only credentials, wait for readiness, run a small database-backed test, and verify that no production endpoint is used.

### Sample solution

Declare a service image under services, configure a test database and port, then pass its connection string to the test step through an environment variable. Use a readiness check and fail with service logs if the database does not become ready.

## Answers

1. A job container is where job steps execute; a service container is a supporting service those steps connect to.
2. It is an intentionally simple test value. A production credential would expose real data and should never be committed.
3. It maps a port so the runner or job container can reach the service.
4. Service startup time varies. Polling checks actual readiness and can fail with a clear timeout.
5. A database-backed CI test should use isolated, disposable test data.
6. Prefer trusted images and explicitly chosen versions for repeatable builds.

## Further reading

- [GitHub Docs: Running jobs in a container](https://docs.github.com/en/actions/using-jobs/running-jobs-in-a-container)
- [GitHub Docs: Service containers](https://docs.github.com/en/actions/using-containerized-services/about-service-containers)
- [GitHub Docs: Workflow syntax for containers](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idservices)

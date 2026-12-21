# Automating tests

We use the CI system to automate running tests we defined in the [Testing your app](./test) section (API and client) .

## API (or backend) tests

These tests are directly run by the `run_tests` **CI job** (defined in the [CI workflow](https://github.com/kalisio/skeleton/blob/master/.github/workflows/main.yaml)). They run on the CI system after each push to the repo. The basically run the tests you defined in the [API tests](./test#api) section.

![Run tests steps](./../../.vitepress/public/images/run-tests-steps.svg)

There's also an `additional_tests` **CI job** whose purpose is to run the same set of API tests, but using different combinations of `Node.js` and `MongoDB` versions. This job must be explicitely triggered to run (either via the GitHub `Run workflow` button, either via a commit message containing the `additional tests` string).

## Client (or frontend) tests

These tests are not run by the CI system. They can be run locally on a developer workstation (see the [Client tests](./test#client) section).

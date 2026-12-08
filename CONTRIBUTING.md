# Contributing to StockFlow

## Development principles

-   Read the relevant requirement and business rule before changing
    behaviour.
-   Keep changes focused and reviewable.
-   Add or update tests for behaviour changes.
-   Add a Flyway migration for schema changes; do not rewrite migrations
    already applied in shared environments.
-   Preserve inventory invariants.
-   Do not commit credentials, tokens, production data, or local
    environment files.
-   Update documentation when behaviour, API contracts, or architecture
    decisions change.

## Suggested workflow

1.  Create a focused branch.
2.  Describe the problem and expected behaviour.
3.  Add or update tests.
4.  Implement the smallest complete change.
5.  Run the test suite.
6.  Update documentation.
7.  Open a pull request with a concise summary and test evidence.

## Commit messages

Prefer clear imperative messages, for example:

-   `Add product catalogue persistence`
-   `Prevent duplicate stock reservation`
-   `Document goods receipt workflow`

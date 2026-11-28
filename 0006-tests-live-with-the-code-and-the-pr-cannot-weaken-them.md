# ADR-0006: Tests live with the code, and a pull request cannot weaken them

- **Status:** Proposed
- **Date:** 2026-11-28
- **Deciders:** Vesper (DevEx)
- **Related:** HLD v6 §3.5

## Context and problem statement

The set of tests will grow with the toolchain code, and the tests must change together with it. At the same time, a pull request that could change which tests are required could also remove the test that would catch its own mistake.

Where should tests and their selection rules live, and who decides which tests a pull request must pass?

## Decision drivers

- Writing and updating tests is easy for the team
- Tests stay in step with the code they test
- A change cannot choose its own tests

## Considered options

1. A separate test repository
2. Tests and selection rules in the catalog, all taken from the pull request
3. Tests in the catalog; the mandatory tests and selection rules are always taken from the main branch, and the pull request may add tests

## Decision outcome

**Chosen option: 3.** Tests live in `thunder-catalog` next to the code they test. Each test declares where it runs, when it runs, its regions and its expected outcome. For every run, the mandatory tests and selection rules come from the main branch, and the pull request can add its own new tests. If the impact of a change is unclear, a broader set of tests is selected, and a run is never empty. Changes to the rules themselves take effect only after review and merge.

### Consequences

- **Good:** tests are written in the same pull request as the code they test.
- **Good:** a pull request can never remove or weaken its own required tests.
- **Good:** new code can arrive with new tests that run immediately.
- **Bad:** changing a mandatory test or rule takes two steps: merge the rule, then it applies to later pull requests.

## Pros and cons of the options

**Separate repository.** Isolated, but tests drift from the code, and every change needs work in two repositories.

**Everything from the pull request.** Simplest, but a pull request could remove its own required tests.

**Catalog, with rules from main.** Easy to author and safe against self-weakening. Rule changes take effect only after merge.

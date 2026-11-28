# ADR-0002: Workshop is the only component that accesses AWS

- **Status:** Proposed
- **Date:** 2026-11-28
- **Deciders:** Vesper (DevEx)
- **Consulted:** Cloud Security, Thunder
- **Related:** HLD v6 §3.4, §5.1

## Context and problem statement

The toolchain code and its tests live in `thunder-catalog`. AWS trusts deployments only from Workshop (`terragrunt-deployments`), which already owns the deployment process, configuration and deployment order for every account. Anyone opening a catalog pull request can also edit the catalog's workflow files in that same pull request.

Where should the work that touches AWS run, so that a pull request cannot take control of it?

## Decision drivers

- A pull request must not be able to change the code that holds AWS access
- Reuse the existing, trusted deployment path; do not build a second one
- Keep AWS access in as few places as possible

## Considered options

1. Run the AWS stages in the catalog's own workflows
2. Build a new orchestration service or dedicated test pipeline
3. The catalog runs static checks and hands the run over to Workshop, which does all AWS work from its protected main branch

## Decision outcome

**Chosen option: 3.** The catalog runs only static checks. When they pass, it hands the run over to Workshop, passing the pull request number and commit. Workshop verifies the request and performs every AWS action: deploying, running and collecting tests, storing evidence, resetting and reporting. It does this from its main branch, which a catalog pull request cannot modify. Workshop then reports the result back to the pull request as a required check.

### Consequences

- **Good:** a pull request cannot rewrite the code that holds AWS access.
- **Good:** the existing deployment process is reused, with no duplicate deployment logic.
- **Good:** AWS access stays in one place that is already reviewed and trusted.
- **Bad:** two repositories have to coordinate through a hand-off and a reported check, which needs a dedicated, minimal integration identity.
- **Bad:** the testing workflow is maintained in Workshop, not next to the tests.

## Pros and cons of the options

**Catalog workflows.** Simple, but AWS does not trust the catalog, and a pull request could edit its own workflow to do anything with AWS access.

**New orchestration service.** Isolated, but it is new infrastructure to build and operate, and it duplicates Workshop.

**Hand-off to Workshop.** Uses the trusted path that already exists. Costs a cross-repository integration.

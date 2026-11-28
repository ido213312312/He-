# ADR-0001: Test every change as an upgrade on a persistent test project

- **Status:** Proposed
- **Date:** 2026-11-28
- **Deciders:** Vesper (DevEx)
- **Consulted:** Thunder, Workshop maintainers
- **Related:** HLD v6 §3.8, ADR-0004

## Context and problem statement

Customers do not install the toolchain from scratch. They upgrade in place from the version they already run. Most past regressions appeared during these upgrades: resources that were renamed and replaced, and secrets that could not be recreated. Deleting a toolchain is also unreliable today. Buckets are protected from deletion, encryption keys have a deletion waiting period, and secrets have a recovery window.

How should the test environment be managed, so that each run tests what customers actually experience and the environment stays usable from one run to the next?

## Decision drivers

- Test the path customers actually take: an upgrade from the current release
- Keep every run starting from the same known state
- Do not depend on deleting the toolchain, which is unreliable today
- Keep the cost and duration of each run reasonable

## Considered options

1. Deploy a fresh toolchain for every run and destroy it afterwards
2. Keep one environment running permanently and never reset it
3. Keep the current release deployed permanently; each run upgrades it, tests it and returns it to the current release

## Decision outcome

**Chosen option: 3.** Each test project always runs the current release. A run upgrades it to the new version from the pull request, tests it, and then re-applies the current release. If returning to the current release fails, the test project is quarantined: it stays locked, its owner is alerted, and no further run starts until it has been recovered. Only one run uses a test project at a time, and every run checks that the project is ready before using it.

### Consequences

- **Good:** the upgrade path is tested on every change, which is where customers break.
- **Good:** no reliance on deleting a toolchain.
- **Good:** runs are faster than building a full toolchain from nothing.
- **Bad:** a fresh installation is not tested on every run. This is accepted, because new installations are rare and use the same code.
- **Bad:** returning to the current release can fail, for example after a provider upgrade. Quarantine and a recovery procedure cover this, and the pilot measures how often it happens.
- **Bad:** runs are serialized, so pull requests may wait for the test project.

## Pros and cons of the options

**Fresh deploy and destroy.** Clean every time, but does not test upgrades. Deletion often fails today, which would leave a broken environment.

**Permanent, never reset.** Cheapest, but every run leaves changes behind, so later runs test a mix of versions.

**Persistent current release with upgrade and reset.** Tests the customer path. Needs a reliable reset and a quarantine procedure.

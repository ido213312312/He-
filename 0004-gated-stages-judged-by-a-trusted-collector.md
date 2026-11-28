# ADR-0004: Every stage is a gate, and a trusted collector decides the result

- **Status:** Proposed
- **Date:** 2026-11-28
- **Deciders:** Vesper (DevEx)
- **Consulted:** Cloud Security
- **Related:** HLD v6 §3.3, ADR-0005

## Context and problem statement

A validation run has several stages: static checks, plan, apply, integration tests, and the end-to-end test. A pipeline or build that reports "succeeded" does not prove that every required test ran and passed. Tests can be skipped, can crash before reporting, or can belong to a different run. Running later stages after an earlier failure wastes time and produces misleading results.

How do we make sure a passing result can be trusted?

## Decision drivers

- A green result must mean that every required test ran and passed
- Stop as early as possible after a failure
- Show every failure within a stage in one run
- The component that judges results must not be influenced by the code being tested

## Considered options

1. Trust each pipeline's own status, and run stages in parallel
2. Sequential stages, judged by pipeline status
3. Sequential gated stages, judged by a trusted collector against the list of expected tests

## Decision outcome

**Chosen option: 3.**

- **Gates.** A stage starts only if the previous stage passed. Integration tests must pass before the end-to-end test starts; static checks must pass before anything is deployed.
- **Within a stage, all tests run to completion,** so every problem in that stage is shown in one run.
- **The collector judges.** A Workshop step that never runs pull request code compares the results against the list of tests that were selected for the run. A missing result, an unknown state or a timeout counts as a failure.
- **Always.** Collecting results, reporting and resetting the test project always run, even after a failure.

### Consequences

- **Good:** a passing result is trustworthy. It cannot be produced by a skipped or missing test.
- **Good:** failures stop the run early, which saves time and cost.
- **Good:** the verdict cannot be influenced by the code under test.
- **Bad:** a run takes longer than parallel stages would.
- **Bad:** a failure in an early stage hides problems that only later stages would find, until the next run.

## Pros and cons of the options

**Pipeline status, in parallel.** Fastest, but a green status can hide missing tests, and failures do not stop later work.

**Sequential, pipeline status.** Stops early, but still trusts a status that may not reflect all tests.

**Gated, with a trusted collector.** Trustworthy and stops early. Slower, and requires the collector.

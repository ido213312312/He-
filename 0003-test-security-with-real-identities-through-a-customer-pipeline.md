# ADR-0003: Test security behavior with the real identities, through a real customer pipeline

- **Status:** Proposed
- **Date:** 2026-11-28
- **Deciders:** Vesper (DevEx)
- **Consulted:** Cloud Security
- **Related:** HLD v6 §3.6

## Context and problem statement

The toolchain's most important behavior is who is allowed to do what. Each pipeline stage runs as the runner role of its account. Dev is untrusted and must not reach Prod. A test that runs with an administrator identity, or with a role it assumed, proves only that identity's permissions and network path, not the real runner's. Starting runner builds directly with replaced build instructions is the same mechanism as an open privilege-escalation path in the toolchain.

How should tests run so that their results reflect what the real runners can and cannot do?

## Decision drivers

- The real identity, network and trust settings of each runner
- No extra permissions added for the sake of testing
- No dependency on an open security weakness
- Tests that can be selected and run independently of the end-to-end test

## Considered options

1. A central executor that assumes the runner roles
2. Start the real runner builds directly, with replaced build instructions
3. Dedicated test projects in each account that mirror the runners
4. A customer-like client test repository whose real pipeline runs the tests in each stage

## Decision outcome

**Chosen option: 4.** A client test repository is registered in the test project like any customer repository, so the toolchain creates its real pipeline and runners. The repository's main branch holds only the stage instructions that run the selected tests. The tests themselves come from the pull request. In Israel the pipeline is triggered by an S3 upload, and in Frankfurt by a commit through CodeConnection; everything after the trigger is identical. Tests about access state the reason they expect to be denied for, and each is paired with a positive control. Central tests from Workshop are used only for state checks and never as proof of permissions.

### Consequences

- **Good:** results reflect the real runner identity, network and invocation path that customers have.
- **Good:** no permissions are added for testing.
- **Good:** the escalation path can be fixed without breaking the tests.
- **Bad:** slower than calling runners directly. The stages run in order, and approval stages must be passed automatically.
- **Bad:** in Frankfurt, each run adds a commit to the client test repository.

## Pros and cons of the options

**Central executor with assumed roles.** Simple and fast, but it is not the real runner, so it can produce false confidence.

**Direct builds with replaced instructions.** Real identity and fast, but it relies on the same mechanism as the escalation path.

**Dedicated test projects.** Real accounts, but they drift from the real runners and need extra roles.

**Client test repository pipeline.** Real identity and the real path. Costs speed.

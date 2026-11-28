# Terragrunt Toolchain Automated Testing: High-Level Design

| | |
|---|---|
| **Version** | 6.0 |
| **Status** | Draft for architecture review |
| **Owner** | Vesper (DevEx) |
| **Replaces** | HLD v5.0 |
| **Scope** | Automated validation of changes to the Terragrunt CI/CD toolchain before release |

---

**Terms used in this document**

| Term | Meaning |
|---|---|
| New version | The toolchain code in the pull request being tested |
| Current release | The latest released toolchain version that customers use |
| Test project | A customer-like set of AWS accounts (toolchain, Dev, Prod) used only for testing |
| Client test repository | A customer-like repository whose pipeline runs the integration tests |
| Golden Path | A customer-like repository with a small application, used for the end-to-end test |
| Runner | The CodeBuild project that runs a pipeline stage in an account, with that account's role |
| Gate | A stage that must pass before the next stage starts |
| Collector | The Workshop step that gathers all results and logs of a run and decides the final result |
| Evidence store | Permanent storage of each run's results and logs |
| Quarantine | The test project is locked after a failed reset and is not used until someone fixes it |

---

## 1. Problem

The DevEx team maintains a generic CI/CD toolchain that every customer project uses to build and deploy through AWS CodePipeline and CodeBuild across a toolchain account and its Dev, Staging and Prod accounts. The toolchain code lives in `thunder-catalog`, and Workshop (`terragrunt-deployments`) deploys it to customer projects in Israel (il-central-1) and Frankfurt (eu-central-1).

Today a toolchain change is released without being deployed or tested anywhere first. Pull requests to the catalog receive a security scan and an AI review, but no formatting, validation, policy or deployment checks. Problems surface only when a customer project upgrades, at apply time or in the customer's own pipeline.

A review of recent toolchain history found more than twenty regressions, and none of them was caught before release. They fall into recurring patterns:

- **Permission failures at runtime.** Missing or misdirected permissions stopped builds from pushing images, reading artifacts or replicating files between environments.
- **Upgrade breakage.** Renamed resources were replaced during upgrades, and a renamed secret blocked deployments for days.
- **Region-specific breakage.** A change in shared code worked in Israel and broke the orchestrator in Frankfurt.
- **Security regressions.** Overly broad roles allowed paths the trust model was meant to prevent, including an open privilege-escalation path from the developer runner to the admin runner.

Three further conditions make the problem harder:

- Customers upgrade in place from several different versions, so the upgrade path matters more than a fresh install.
- A release tag does not fully pin the code it deploys, because most module references point to branches and the AWS provider version is not locked.
- No environment exists today where a new version of the toolchain can be deployed and tested safely.

The result is customer-facing outages, security exposure and manual firefighting after each release.

## 2. Goals and non-goals

### Goals

- Every change to the toolchain is tested before it can be released, the same way customers receive it: as an upgrade from the current release.
- Security boundaries between environments are verified with the real identities the toolchain uses, not with simulated or privileged substitutes.
- Each testing stage acts as a gate. A failure stops the process and blocks the pull request.
- A developer can understand what failed and why directly from the pull request, with a link to the full logs when more detail is needed.
- Every test run leaves a permanent record of its results and logs.
- Adding a test requires only writing the test and declaring when it runs. No changes to the CI/CD system are needed.
- What is released is exactly what was tested.
- Both regions the toolchain runs in, Israel and Frankfurt, are covered.

### Non-goals

The goal of this project is to test the toolchain. The following are out of scope:

- Changes to Workshop, Runtime, or the organization's SCPs and RCPs.
- Fixing existing organizational security issues. These are owned by the Security team; this design does not make them worse.
- Building the governance setup of the test environment. This is a prerequisite owned by the Thunder team.
- Scheduled or nightly test runs.
- Support for Azure or GCP. The design leaves room for other platforms, but nothing is built for them.

## 3. Solution

### 3.1 Design principles

- **Test the new version the way customers get it.** The exact code from the pull request is installed as an upgrade over the current release, and that same code is tested and recorded.
- **Every stage is a gate.** A stage starts only if the previous stage passed.
- **The catalog asks, Workshop acts.** Only Workshop holds access to AWS. The catalog runs static checks and hands the run over.
- **Real identities for behavior.** Any test about who is allowed to do what runs as the real toolchain role, through the real pipeline.
- **No result means fail.** A missing result, an unknown state or a timeout counts as a failure, never as a pass.
- **The pull request cannot weaken its own gate.** It can add tests, but the mandatory tests and rules come from the main branch.
- **Keep evidence independent of the environment.** Results and logs survive the reset of the test environment.
- **Reuse before building.** The existing deployment workflow, roles and pipelines are reused. No new orchestration service or log platform is introduced.

### 3.2 Architecture overview

The system has three parts:

- **Where the work is controlled:** two GitHub repositories. The change is made in `thunder-catalog`, and Workshop runs the validation.
- **Where the toolchain is tested:** a test project in the dev/test AWS organization, set up the same way as a real customer project.
- **Where the results are kept:** the pull request, and a permanent evidence store.

**The big picture.** This diagram shows who talks to whom during one validation run. The numbers follow the order of events. The integration tests and the end-to-end test never run at the same time: the end-to-end test starts only after the integration tests have passed.

```mermaid
flowchart LR
    DEV(["Developer"]) -->|"1. opens a pull request"| CAT["thunder-catalog<br/>(the change and its tests)"]
    CAT -->|"2. hands over the run"| WS["Workshop<br/>(runs the validation)"]
    WS -->|"3. upgrades to the new version"| TP["Test project"]
    WS -->|"4. starts the integration tests"| CLI["Client test repository"]
    CLI -->|"5. its pipeline runs the tests in"| TP
    WS -->|"6. only if step 5 passed:<br/>starts the end-to-end test"| GP["Golden Path repository"]
    GP -->|"7. its pipeline deploys the app in"| TP
    WS -->|"8. collects results and logs"| TP
    WS -->|"9. saves the run"| EV[("Evidence store")]
    WS -->|"10. reports the result"| CAT
```

1. A developer opens a pull request in `thunder-catalog`. It changes the toolchain and, if needed, its tests.
2. The catalog runs its static checks. If they pass, it hands the run over to Workshop. From this point Workshop does all the work, because it is the only component allowed to access AWS.
3. Workshop upgrades the test project from the current release to the version in the pull request, using its normal deployment process.
4. Workshop starts the integration tests by triggering the pipeline of the client test repository. This repository is registered in the test project in the same way as a real customer.
5. The pipeline runs the integration tests inside the test project, with the toolchain's real roles and network settings. Workshop waits until it has finished.
6. **Only if every integration test passed,** Workshop starts the end-to-end test by triggering the pipeline of the Golden Path repository. If any integration test failed, the end-to-end test does not run and Workshop goes straight to step 8.
7. The Golden Path pipeline deploys a small application to the test project, exactly as a customer would.
8. Workshop collects the results and logs from every account in the test project.
9. Workshop saves everything about the run in the evidence store, so it is still available after the test project is reset.
10. Workshop reports the final result on the pull request and returns the test project to the current release.

Steps 8 to 10 always run, even when an earlier step failed.

**The two customer-like repositories.** When a repository is registered in a project, the toolchain automatically creates a pipeline for it, in the same way it does for every real customer. That pipeline has the standard stages: Build in the toolchain account, then Plan, Approve and Deploy in the Dev account, then the same in the Prod account. Each stage runs the instructions found in the repository. The testing system uses two such repositories, each with a different purpose:

| | Client test repository | Golden Path repository |
|---|---|---|
| **Purpose** | Runs the integration tests | Runs the end-to-end test |
| **What it contains** | Only stage instructions that say "run the selected tests for this stage". The tests themselves come from the pull request | A small, self-contained sample application with normal stage instructions (build, plan, deploy) |
| **What its pipeline does** | Each stage runs the tests meant for that account, as that account's runner role. Example: the Dev stage checks that the Dev runner cannot write to Prod | Builds the application and deploys it to Dev and then Prod, exactly as a customer would |
| **What a pass means** | The toolchain's permissions, network access and cross-account wiring behave as designed | A real customer can build and deploy through the new version of the toolchain |
| **When it runs** | Step 4, after the upgrade | Step 6, only if the integration tests passed |

**Inside the test project.** The test project is built like a real customer project: three accounts with the same trust boundaries customers have.

```mermaid
flowchart LR
    subgraph TP["Test project"]
        direction LR
        TA["Toolchain account<br/>CodePipeline<br/>build runner"]
        DA["Dev account<br/>Dev runners<br/>(untrusted)"]
        PA["Prod account<br/>Prod runners<br/>(trusted)"]
        TA -->|"pipeline stage runs<br/>as the Dev runner role"| DA
        TA -->|"pipeline stage runs<br/>as the Prod runner role"| PA
    end
```

- **The toolchain account** holds each repository's pipeline and the build runner. Every pipeline starts here.
- **The Dev account** represents the customer's untrusted development environment. Its runners must not reach Prod resources.
- **The Prod account** represents a trusted production environment. It is a test account and never real production.

When a pipeline reaches a Dev or Prod stage, that stage runs in the matching account under that account's runner role. A test that runs in the Dev stage therefore runs as the real Dev runner, which is what makes the security tests meaningful.

The same setup is repeated in every region the toolchain supports. How regions are handled is described in section 3.8.

**Components and responsibilities:**

| Component | Responsibility |
|---|---|
| **thunder-catalog** | Toolchain code, the tests and the rules for selecting them. Runs static checks on every pull request and hands the run over to Workshop |
| **Workshop** | The only component with AWS access. Selects the tests, installs the new version, runs and collects the tests, saves the evidence, reports the result, resets the test project |
| **Client test repository** | A customer-like repository registered in each test project. The toolchain creates a real pipeline and real runners for it. It contains only the instructions that run tests in each pipeline stage |
| **Golden Path repository** | A customer-like repository with a small, self-contained application, used for end-to-end testing |
| **Test project** | A customer-like project in the dev/test AWS organization: a toolchain account, a Dev account and a Prod account. The latest release is always deployed |
| **Evidence store** | Permanent storage for the results and logs of every run, outside the toolchain deployment so a reset never removes it |

### 3.3 The validation flow

A run is a sequence of gated stages. Each stage starts only if the previous one passed. Reporting, log collection and resetting the environment always run, including after a failure, because they are not test stages: they explain the result and leave the environment ready for the next run.

```mermaid
flowchart TD
    PR["Pull request to thunder-catalog"] --> S1
    S1["1 · Static checks<br/>(catalog, no AWS)"] -->|pass| S2
    S2["2 · Select tests and lock the environment<br/>(Workshop)"] -->|pass| S3
    S3["3 · Plan the upgrade<br/>(both regions)"] -->|pass| S4
    S4["4 · Apply the upgrade<br/>(selected regions)"] -->|pass| S5
    S5["5 · Integration tests<br/>(central and runner)"] -->|pass| S6
    S6["6 · End-to-end test<br/>(Golden Path)"] -->|pass| OK["✅ Validated"]
    S1 -->|fail| STOP["❌ Stop: later stages do not run"]
    S2 -->|fail| STOP
    S3 -->|fail| STOP
    S4 -->|fail| STOP
    S5 -->|fail| STOP
    S6 -->|fail| STOP
    OK --> ALWAYS
    STOP --> ALWAYS
    ALWAYS["Always: collect results and logs → store evidence → report on the PR → reset and unlock"]
```

Gate rules:

- **Between stages,** one failed test or check stops the next stage.
- **Within a stage,** all tests run to completion, so a single run shows every problem in that stage.
- **Per region,** each selected region passes through its own gates. The pull request passes only if every selected region passed every stage.
- **A failure in static checks stops the run before anything is deployed.** Nothing touches AWS.
- **A failed reset** places the environment in quarantine and is reported in addition to the original result, never instead of it.

| Stage | Where it runs | What it proves | On failure |
|---|---|---|---|
| 1. Static checks | Catalog pull request | The code is well-formed and meets the guardrails that can be checked without AWS | Nothing deployed |
| 2. Selection and lock | Workshop | The required tests are known, and the environment is free and healthy | Nothing deployed |
| 3. Plan | Workshop, both regions | Upgrading to the new version produces a valid plan that meets the plan-time guardrails | Nothing applied |
| 4. Apply | Workshop, selected regions | The upgrade can actually be applied in the documented deployment order | No tests run; reset |
| 5. Integration | Workshop and the client test pipeline | The deployed toolchain behaves correctly: access works where it should and is denied where it should be | No E2E; reset |
| 6. End-to-end | Golden Path pipeline | A customer-like application deploys successfully through the toolchain | Reset |

### 3.4 How a run is started

The catalog has no AWS access, and its workflows can be edited in a pull request. All AWS work therefore runs in Workshop, from Workshop's main branch, which a catalog pull request cannot change.

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer
    participant Cat as thunder-catalog
    participant WS as Workshop (main branch)
    participant AWS as Test projects
    Dev->>Cat: opens or updates a pull request
    Cat->>Cat: static checks
    Cat->>WS: hands over the run (PR number and commit)
    WS->>Cat: verification check "in progress"
    WS->>WS: verifies the request, selects tests, locks the environment
    WS->>AWS: plans and applies the upgrade
    WS->>AWS: runs the integration tests and waits for them to finish
    alt all integration tests passed
        WS->>AWS: runs the end-to-end test and waits for it to finish
    else an integration test failed
        WS->>WS: skips the end-to-end test
    end
    WS->>AWS: collects results and logs, resets
    WS->>Cat: final verification check (pass / fail, with details)
```

- The AWS stages run only when the pull request changes toolchain code and is marked ready for validation. Changes to other parts of the catalog are not affected.
- The final verification check is a required check on the catalog. If it is missing or failed, the pull request cannot be merged.

### 3.5 Tests and how they are selected

Tests live in `thunder-catalog`, next to the code they test, and change together with it. Each test declares:

- a unique name
- where it runs: centrally from Workshop, or in a specific toolchain runner (toolchain build, Dev, Prod)
- when it runs: always (mandatory), or when specific parts of the toolchain change
- which regions it applies to
- its expected outcome, including expected denials

The selection for each run combines:

- the mandatory tests and selection rules, taken from the catalog's **main branch**, so a pull request cannot remove or weaken them
- tests matched by the files the pull request changes
- new tests added by the pull request, so new code can arrive with its own tests

If the impact of a change is unclear, a broader set of tests is selected. The selection never results in an empty run. The selection is recorded as the run's list of expected results, and every test on that list must report a result.

### 3.6 How integration tests execute

There are two kinds of integration test.

**Central tests** run inside Workshop with administrative access to the test accounts. They check the deployed state through AWS APIs, for example that the pipeline has the expected stages or that a resource has the expected configuration. They never count as proof of permissions, because an administrator can do anything.

**Runner tests** check what the toolchain's own roles can and cannot do. They must run as those roles, so they run through a real customer pipeline. A client test repository is registered in each test project like any customer repository. The toolchain therefore creates its pipeline and runners, each stage of which runs in a different account under that account's runner role. The repository's build instructions run the selected tests instead of building an application.

```mermaid
sequenceDiagram
    autonumber
    participant WS as Workshop
    participant SRC as Pipeline source
    participant B as Build stage<br/>(toolchain account,<br/>build role)
    participant D as Dev stage<br/>(Dev account,<br/>Dev runner role)
    participant P as Prod stage<br/>(Prod account,<br/>Prod runner role)
    WS->>WS: packages the PR's tests with the client repository's instructions and the list of selected tests
    alt Israel (S3 source)
        WS->>SRC: uploads the package to the pipeline's source bucket
    else Frankfurt (CodeConnection source)
        WS->>SRC: commits the tests to the client repository
    end
    SRC->>B: pipeline starts, build-stage tests run
    B->>D: Dev-stage tests run as the Dev runner role
    WS->>D: approves the stage
    D->>P: Prod-stage tests run as the Prod runner role
    WS->>WS: follows this pipeline execution until it ends
```

Key rules:

- **The instructions come from the client repository's main branch;** the pull request contributes only the tests. A pull request cannot change how its tests are executed or judged.
- **No permissions are added for testing.** The tests run with exactly the permissions customers' builds have.
- **A failed test does not stop the pipeline.** Each stage records its results and the next stage still runs, so the run shows all failures. A failure of the test tooling itself, such as an install error, does stop the pipeline, and the missing results are reported as failures.
- **Only the trigger differs by region.** In Israel the pipeline starts from an S3 upload; in Frankfurt it starts from a commit through CodeConnection. Everything after the trigger is the same.

**Negative tests** (for example, "the Dev runner cannot write to Prod artifacts") pass only when access is denied for the expected reason. Each one is paired with a positive control that proves the same action succeeds for the identity that should be allowed. This distinguishes a real security boundary from a typo, a missing resource or a network problem.

### 3.7 End-to-end test (Golden Path)

The end-to-end test starts only after all integration tests have finished and passed. It never runs at the same time as them. The Golden Path repository then runs through its pipeline as a real customer would. It contains a small, self-contained application that deploys inexpensive resources to the Dev and Prod accounts. Workshop approves the manual approval stages automatically.

The test does not trust "pipeline succeeded" on its own. The application writes the run's identifier into what it deploys, and the test verifies that this value is present in the expected accounts. The application's resources are removed during reset.

### 3.8 Test environment lifecycle

Each region has one test project that always runs the latest released toolchain. A run upgrades it to the new version from the pull request, tests it, and then returns it to the latest release.

```mermaid
stateDiagram-v2
    [*] --> Ready: latest release deployed
    Ready --> InUse: run takes the lock
    InUse --> Resetting: run finished (pass or fail)
    Resetting --> Ready: latest release re-applied
    Resetting --> Quarantined: reset failed
    Quarantined --> Ready: manual recovery by owner
    InUse --> Resetting: run interrupted (next run detects it)
```

- **One run per environment at a time.** A run takes the environment's lock and holds it until the reset is complete.
- **Check before use.** Every run first confirms the environment is ready. If a previous run was interrupted, the environment is reset before the new run starts.
- **Quarantine.** If the reset fails, the environment stays locked, the owner is alerted, and no further runs start until it has been recovered.
- **Why not deploy fresh and destroy each time.** Customers upgrade; they rarely install from scratch. Deleting a toolchain today is also unreliable (protected buckets, key deletion windows, secret recovery windows), so destroying it every run would leave the environment broken.

**Regions:**
- Every run plans the upgrade in both regions. Plans are fast and catch code that does not work in the other region.
- Apply and tests run in the region whose specific code changed, or in both regions when shared code changed.
- Frankfurt has its own test project, because a toolchain occupies an account exclusively.

### 3.9 Guardrails

Guardrails are the rules the toolchain code and the testing system must follow. There are three kinds.

**Code guardrails** prevent unsafe or broken toolchain code from merging. They are checked at two points:

- **Static checks** on the pull request, without AWS: formatting, validation, linting, naming rules, policy files with high-risk wildcards, and unpinned dependencies.
- **Plan-time checks** in Workshop, on the resolved plan. Many important values only exist after Workshop's configuration is applied, such as the final tags, the merged policies, the real resource names and which resources would be replaced.

| Guardrail | Static | Plan-time |
|---|---|---|
| Format, validation and lint pass | ✓ | |
| No high-risk IAM wildcards (role passing, role assumption, full build or secrets access on all resources) | ✓ | ✓ |
| Service roles trust only the intended service and source | | ✓ |
| Resource tags are compatible with the organization's access controls | | ✓ |
| Encryption on, no public access, no forced deletion of data | | ✓ |
| Names follow the rules, and every referenced resource exists | ✓ | ✓ |
| Modules, providers and actions are pinned to fixed versions | ✓ | |
| Build logs are configured with a retention period | | ✓ |
| Destructive changes (deletions or replacements of critical resources) are reported | | ✓ |

**Behavior guardrails** are proven by the integration and end-to-end tests:
- environments are isolated from each other (Dev cannot reach Prod, and developer runners cannot escalate to admin)
- required access works
- the pipeline wiring works
- a customer-like workflow succeeds

**System guardrails** keep the testing system itself safe:

- Runs can deploy only to the approved test projects. No path leads to production accounts.
- Code that runs with AWS access comes from protected main branches. The pull request supplies only toolchain code and tests.
- The component that judges results never runs pull request code.
- Missing results, unknown states, timeouts and failed resets never produce a pass.
- Runs have time limits, and the test accounts have budget alerts.
- No secrets are stored in logs or evidence. Pull requests show excerpts; full logs are kept in the evidence store.

**Exceptions.**
- Existing code already breaks some code guardrails. To avoid blocking every pull request from the first day, existing violations are recorded in a reviewed exceptions list, each with an owner, a reason and an expiry date. New violations are blocked, and existing ones are reduced over time.
- A destructive change can proceed only when it is explicitly acknowledged on the pull request and recorded in the release notes.
- System guardrails have no exceptions. A run that breaks one does not count as validation.

### 3.10 Reporting and logs

A developer needs answers to three questions. Each has one place to look.

| Question | Where to look |
|---|---|
| Did my pull request pass? | The verification check on the pull request |
| What failed, and why? | The same check: each failure shows the test, the region, the identity it ran as, the expected and actual result, the error message, and the last lines of the log |
| What exactly happened? | The full log (one click from the check) and the run's permanent record |

```mermaid
flowchart LR
    subgraph RUN["During the run: logs stay where the tests ran"]
        GHL["Workshop job logs<br/>static, plan, apply, central tests"]
        CWD["Dev account<br/>CloudWatch logs + test report"]
        CWP["Prod account<br/>CloudWatch logs + test report"]
        CWT["Toolchain account<br/>CloudWatch logs + test report"]
    end
    COL["Collector (Workshop)<br/>gathers results and logs of this run<br/>checks every expected test has a result"]
    GHL --> COL
    CWD --> COL
    CWP --> COL
    CWT --> COL
    COL --> CHK["Pull request check<br/>pass/fail, failure details,<br/>log links"]
    COL --> EVS[("Evidence store<br/>one record per run:<br/>static results, plans, test results, logs")]
    CHK -.->|"full log"| CWD
    CHK -.->|"full record"| EVS
```

- **During the run, logs stay where the tests ran.** Build logs and test reports are kept in CloudWatch and CodeBuild in each test account. Workshop's own steps are in its job logs.
- **At the end of the run,** the collector gathers everything belonging to that run and checks it against the list of expected tests. It publishes the result on the pull request and writes one permanent record of the run to the evidence store.
- **The collector is the only writer of the evidence store and the only source of the final result.** Test environments never write to it, which keeps untrusted accounts away from trusted storage.
- **Results use a standard, cloud-neutral format** (JUnit). Another platform can be added later by adding a way to collect from it; the report and the evidence store stay the same.
- **The permanent record** contains the selected tests, the static check results, the plans, the test results and the logs from every account. It remains available after the test environment is reset and after the native logs expire.
- **Proposed retention, pending Security approval:** native build logs for 30 days, full logs in the evidence store for 6 months, results and plans for 2 years.

### 3.11 Release integrity

A tested pull request is only useful if the released version contains the same code. Because module references and provider versions can change independently of the catalog, the release process compares a fingerprint of the deployable inputs at test time with the same fingerprint at release time:

- the toolchain code
- the resolved module versions
- the Terraform, Terragrunt and provider versions

A release is valid only if the two match. Pinning modules and providers to fixed versions makes this check stable and is a dependency of this design.

### 3.12 Assumptions

- **Governance parity.** The test organization applies the same SCPs and RCPs as production, including project-level policies, so behavior tests reflect what customers experience. Parity is a prerequisite owned by Thunder. Until it is confirmed, results that depend on organization-level controls are treated as provisional.
- **Isolation.** The test organization has no trust relationship or network path to production accounts.
- **Location.** The test projects for both regions are in the dev/test AWS organization.
- **Test integrity.** Tests are written and reviewed in good faith by the team.

## 4. Alternatives

| Decision | Alternative | Why it was not chosen |
|---|---|---|
| Environment lifecycle | Deploy a fresh toolchain and destroy it on every run | Does not test upgrades, which is how customers receive changes, and deleting a toolchain is unreliable today |
| Environment lifecycle | A permanently running environment that is never reset | Each run would leave changes behind, so later runs would test a mix of versions |
| Where AWS work runs | Inside the catalog's own workflows | The catalog is not trusted by AWS, and a pull request can edit its own workflows |
| Where AWS work runs | A new orchestration service or test pipeline | Additional infrastructure to build and operate, duplicating what Workshop already does |
| Runner tests | A central executor that assumes the runner roles | Proves the behavior of the assumed role, not the real runner with its network and trust settings |
| Runner tests | Starting runner builds directly with replaced build instructions | The same mechanism is an open privilege-escalation path; relying on it would block fixing it |
| Runner tests | Dedicated test projects in each account | They drift from the real runners and require extra roles and maintenance |
| Test location | A separate test repository | Tests would drift from the code they test and require coordinated changes across repositories |
| Reporting | An external SaaS test and log platform | Data would leave the company; approval is unlikely |
| Reporting | A self-hosted log platform (for example Grafana Loki, OpenSearch, ReportPortal) | A permanent service for a small team to run, patch and scale |
| Reporting | GitHub only | Limited retention, and no access to logs produced inside AWS |
| Serialization | A merge queue | Not enabled in the organization, not supported by the required security workflows, and it would delay pull requests from the infrastructure team that share the repository |
| Release integrity | Trusting the pull request check alone | Code can change between test and release through modules or merges |
| Regions | Testing only in Israel | Shared changes can break only in Frankfurt |
| Regions | Full deployment and tests in both regions on every run | Doubles cost and time for changes that cannot affect the other region |

## 5. Security, cost and operations

### 5.1 Security and IAM

- **Only Workshop has AWS access.** It uses the existing GitHub-to-AWS deployment path in the test organization. The catalog has no AWS credentials.
- **Trusted code only.** Workflows and scripts that hold AWS access, and the instructions that run tests in the pipeline, come from protected main branches. Pull request content runs only in the test organization.
- **Separation of judging and testing.** The collector reads results and never executes code from the pull request.
- **Real identities without new permissions.** Runner tests use the toolchain's own roles exactly as customers' builds do.
- **Minimal integration permissions.** A dedicated GitHub App hands runs from the catalog to Workshop, reports results back, and, in Frankfurt only, pushes tests to the client test repository.
- **Restricted targets.** Runs may deploy only to the approved test projects.
- **Evidence.** It is encrypted, write access is limited to the collector, and read access to the team. Secrets are never stored.
- **Existing issues.** Broad deployment trust and review bypass in the organization are recorded and owned by Security. This design does not extend them.

### 5.2 Cost

- **Drivers:** two persistent test projects, run duration (pipeline and build minutes, GitHub runner time), log ingestion, and evidence storage.
- **Controls:** one run per environment at a time, only selected tests, plans instead of full deployments in regions a change cannot affect, time limits, storage lifecycle rules, and budget alerts on the test accounts.
- **Estimates:** none exist yet. The pilot measures cost per run and the monthly cost of the persistent environments.

### 5.3 Observability

The testing system itself is monitored for:

- run duration per stage, and waiting time for the environment lock
- pass and failure rates per test, and tests that fail intermittently
- reset failures and quarantine events, which alert the owner
- spend against budget per test account

Test results and logs are covered in section 3.10.

### 5.4 Dependencies

| Dependency | Owner | Needed for |
|---|---|---|
| Test projects in Israel and Frankfurt in the dev/test organization (accounts, networking, Frankfurt region and CodeConnection) | Thunder | Before the pilot |
| Governance parity between the test and production organizations | Thunder | Before security results are relied on |
| Workshop support for installing the pull request's version in the test projects | Vesper with Workshop maintainers | Before the pilot |
| Client test repositories and the Golden Path repository registered in the test projects | Vesper | Before the pilot |
| GitHub App and repository rules for the integration | GitHub organization admins, Security | Before the pilot |
| Approval of the retention baseline and the guardrail exceptions owner | Security | Before enforcement |
| Pinning module references and provider versions | Module owners | Before the release check is enforced |

## 6. Risks: pre-mortem

*Six months from now the project has failed. The most likely reasons:*

| What went wrong | Likelihood | Impact | Prevention |
|---|---|---|---|
| The test environments were never fully built | High | Nothing can run | Agree on an owner and date before approval; start with Israel only |
| Runs were too slow, so people bypassed the check | Medium | The gate is ignored | Run-time target in the pilot; AWS stages only for toolchain changes; review of bypass usage |
| Intermittent test failures made the gate untrustworthy | Medium | The gate is ignored | Track and isolate unstable tests; positive controls for every negative test |
| Resets failed often and the environment was stuck in quarantine | Medium | No throughput | Measure in the pilot; documented recovery procedure; abort criterion |
| Isolation tests passed, but production behaved differently | Medium | False confidence in security | Confirm governance parity before relying on security results, and re-check it periodically |
| Guardrails blocked every pull request on the first day | High if unplanned | The team disables them | Exceptions list for existing violations; enforce only on new code |
| A tested change merged after the main branch moved, and the merged result differed | Medium | Untested combination released | The release check compares the released inputs with the tested ones |
| Modules changed after testing | High until pinned | Untested code released | Release input check; pinning as a dependency |
| Frankfurt automation was blocked by repository rules | Medium | No Frankfurt coverage | Early approval of the integration; Frankfurt plan-only until resolved |
| Nobody owned the tests after the pilot | Medium | The suite decays | Each test has an owner; Vesper owns the testing platform |

## 7. Rollout sketch

### 7.1 Pilot

- **Pilot project:** the Israel test project (p666), with its client test repository and the Golden Path repository.
- **Second step:** the Frankfurt test project once it exists.
- **Participants:** during the pilot, only toolchain pull requests from the Vesper team go through the new validation.

### 7.2 Abort criteria

Decided before the pilot starts. If any of these occurs, the rollout stops until the cause is fixed. The thresholds are proposed and confirmed at pilot kick-off.

- A run installs or tests a different version from the one in the pull request.
- Any action from a test run reaches an account outside the approved test projects.
- The check reports a pass while a required test failed or did not report.
- Resetting the environment fails in more than one run in ten after tuning.
- The median run time exceeds 60 minutes after tuning.
- More than 5% of runs fail because of unstable tests rather than real defects.
- Security results cannot be relied on because governance parity is not confirmed.

### 7.3 Waves

| Wave | What happens | Effect on pull requests |
|---|---|---|
| 0. Readiness | Test projects, governance parity, GitHub App, evidence store | None |
| 1. Thin slice | p666: one isolation test from the pull request to the report | Advisory |
| 2. Full pilot | p666: all selected integration tests and the Golden Path, on every toolchain pull request | Advisory (results shown, merge not blocked) |
| 3. Enforcement in Israel | The verification check becomes required | Blocking |
| 4. Frankfurt | Full validation in the Frankfurt test project | Blocking |
| 5. First client | Validated releases are rolled out to the first client project: Dev, then Staging, then Prod | Blocking; release check enforced |
| 6. All clients | All client projects receive only validated releases | Blocking |

**Acceptance before moving to the next wave:**
- **Functional:** the pull request's version is the one installed, tests are selected for recorded reasons, and failures block the pull request.
- **Security:** runner tests run as the real roles, and nothing reaches outside the test projects.
- **Operational:** log links work, the evidence is complete, and reset works after both passing and failing runs.
- **Cost:** measured cost and run time are within the agreed limits.

## 8. Decisions

The following Architecture Decision Records (ADRs) are created with this design. Each ADR is a separate document that records the context of one decision, the options considered, the decision taken, and its consequences.

| ADR | Decision | Status |
|---|---|---|
| ADR-0001 | Test every change as an upgrade on a persistent test project, and return it to the current release after each run | Proposed |
| ADR-0002 | Workshop is the only component that accesses AWS. The catalog runs static checks and hands the run over | Proposed |
| ADR-0003 | Test security behavior with the real identities, through a real customer pipeline (the client test repository) | Proposed |
| ADR-0004 | Every stage is a gate, and a trusted collector decides the result. No result means fail | Proposed |
| ADR-0005 | Report on the pull request, keep a permanent record of each run in a central evidence store, and leave raw logs in each cloud | Proposed |
| ADR-0006 | Tests live with the code, and a pull request cannot weaken its own tests | Proposed |

## 9. Approvals

| Area | Approver | Status |
|---|---|---|
| Overall design and scope | Vesper (DevEx) lead | Pending |
| Test environments, governance parity, Workshop changes | Thunder lead | Pending |
| IAM, GitHub App, guardrail exceptions, retention | Cloud Security | Pending |
| GitHub App and repository rules | GitHub organization admins | Pending |
| Budget and rollout waves | Platform leadership | Pending |

---

*Implementation detail is intentionally left to the low-level design: workflow structure, build instructions, tracking and collection mechanics, the evidence record format, the lock mechanism, the test registry format, exact policy rules and tools, and the test inventory.*

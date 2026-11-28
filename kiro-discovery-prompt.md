# Discovery Prompt for Kiro (Opus) — Toolchain Automated Testing HLD

> Paste everything below the line into Kiro inside the company environment, with the relevant repos open (thunder-catalog, Workshop, Runtime, Toolchain Terraform module repos, Golden Path if it exists).
> Bring the answers back **redacted** (see "Output rules").

---

## Role and task

You are helping me gather facts about our existing platform so I can finalize a High-Level Design (HLD) for **automated testing of our Terragrunt-based AWS CI/CD Toolchain**. I need **facts verified from the code and configuration**, not design proposals. Where you can't verify something from code, say so explicitly and tell me who or what would know.

**Rules:**
- Read-only. Do not modify files, open PRs, or run any `apply`, `destroy`, deploy, or AWS-mutating command.
- For every answer, cite evidence: repo, file path, and line range, or workflow name and job.
- Tag every answer with a confidence level: `VERIFIED` (seen in code), `INFERRED` (reasoned from code), or `UNKNOWN` (not in code; name who would know).
- Don't guess. "Unknown" is a valid and useful answer.

## Project context (short)

- **Catalog** (`thunder-catalog`) holds the Toolchain Terragrunt stacks/units. Terraform modules may live in other repos. Releases are cut with release-please (tags like `toolchain-vX.Y.Z`).
- **Workshop** deploys Toolchain versions via GitHub Actions (`deploy-new-toolchain.yml`, `stacks-pipeline.yml`), with hierarchies `AWS/org-test` and `AWS/org-prod`, and `catalog_version` in `account.hcl` / `_shared.hcl`.
- **Runtime** consumes released versions.
- The Toolchain spans 4 accounts: Toolchain (CodePipeline, central), Dev (untrusted runners), Staging and Prod (trusted runners).
- Planned: a 4-account AWS Test org, a "Golden Path" customer-like repo, and testing of Catalog PRs before release.
- Current design direction (for context only, don't evaluate it):
  - Keep the **latest released Toolchain persistently deployed** in the Test org.
  - On a candidate change, **upgrade** it to the candidate, diff the two versions for destructive changes, run integration tests (some on the **real CodeBuild runners**, to preserve their IAM/VPC identity), run E2E, then reset.
  - GitHub Actions orchestrates.

## Questions

### A. Repositories, ownership, and change flow

- **A1.** List every repo involved in building, releasing, deploying, and consuming the Toolchain. For each one give: purpose, owning team, default branch protection or rulesets, required status checks, CODEOWNERS, merge method (squash/merge/rebase), and the workflows that run on PRs and on `main`.
- **A2.** `thunder-catalog` structure: give the directory tree down to stacks and units. **Which paths are owned by the DevEx Toolchain team and which by the infra team (or others)?** Do both teams' changes share one release stream and one version tag, or are they released separately? Show the release-please config (`release-please-config.json`, manifest, packages, tag format).
- **A3.** What CI runs today on a Catalog PR? Linting, validate, tflint, checkov, trivy, conftest, `terraform test`, terratest, pre-commit? Give exact tools, versions, and where they're pinned.
- **A4.** Is GitHub **merge queue** enabled or available? Which GitHub product and version are we on (GitHub Enterprise Cloud or GHES, and which version)? Are repository or organization **rulesets** used?
- **A5.** How does a merged Catalog change reach (a) Workshop org-test, (b) Workshop org-prod, and (c) Runtime / customer deployments? Describe the chain step by step.

### B. Workshop deployment mechanism

- **B1.** Quote or describe the logic in `account.hcl` and `_shared.hcl` that turns `catalog_version` into a Terragrunt `source` reference. Is there already any way to point at a branch or commit SHA instead of a tag? What would be the natural injection point for a test-only SHA override in `AWS/org-test`?
- **B2.** For `deploy-new-toolchain.yml` and `stacks-pipeline.yml`, give: triggers, inputs and outputs, jobs and their order, which stacks/units each job deploys, and how failures propagate.
- **B3.** AWS authentication chain: the OIDC provider location, the role assumed by GitHub, the next roles assumed (for example a platform-deployment account role, then target-account admin roles), and the trust policy **conditions** on each one (`sub` patterns, `aud`, environment, repo, branch). Is the GitHub OIDC `sub` claim customized at the org or repo level? Are GitHub **Environments** with required reviewers used?
- **B4.** Exact deployment order of a new Toolchain installation: the step 1 bootstrap (`network_lookup`, `runner_role`, `admins_role`), step 2 orchestrator, and step 3 environment executors. List the units in each step and the `dependency` blocks between them. Are `mock_outputs` used, and for which commands?
- **B5.** **Terraform state:**
  - backend type and configuration
  - which account holds the state bucket
  - key structure (one state per unit?)
  - locking mechanism: DynamoDB table or S3 native lockfile (`use_lockfile`)
  - KMS on state
  - who can read and write it
  - whether `terraform plan` in our setup needs write permissions (state lock acquisition, DynamoDB/S3 writes, `run_cmd` or hooks, external data sources, generated files)

  This decides whether a read-only plan role is even feasible.
- **B6.** Terragrunt, Terraform, and AWS provider versions, and where they're pinned.
- **B7.** **Upgrades today:** when an existing customer moves from one `catalog_version` to the next, how is it done (Workshop, Runtime, manual)? Is it an in-place `apply`? Are there known past upgrades that **replaced or destroyed** resources (S3 buckets, KMS keys, IAM roles, CodeConnections, pipelines, CodeBuild projects)? Any documented breaking changes or migration steps (`moved` blocks, state mv, manual steps)?
- **B8.** **Destroy:** is there a destroy workflow? Has a full Toolchain destroy ever been run? List known blockers: non-empty or versioned buckets, KMS deletion windows, CodeConnections handshake, ENIs in VPCs, retained log groups, anything with `prevent_destroy`.
- **B9.** Does `AWS/org-test` exist today? What does it contain, which accounts does it target, and is a Toolchain currently deployed there? Do org-test and org-prod share anything: state bucket, OIDC role, CodeConnections, network (TGW/hub), KMS keys, artifact buckets?

### C. Toolchain runtime architecture (most important)

- **C1.** **CodePipeline** in the Toolchain account: stages and actions, source provider per region or config (CodeConnections, S3, EventBridge), artifact store bucket(s) and their account, KMS key(s), and the cross-account action roles used per stage and account.
- **C2.** For **each CodeBuild runner project** (Dev, Staging, Prod, and any central ones), give:
  - source type (`CODEPIPELINE`, `S3`, `NO_SOURCE`, ...)
  - where the buildspec comes from (repo path, inline, artifact)
  - service role name and its **trust policy including conditions** (`aws:SourceArn`, `aws:SourceAccount`)
  - attached policies and the permissions boundary
  - VPC, subnets, and security groups
  - environment variables, image, compute type, privileged mode
  - logs configuration (log group name, and whether Terraform creates it or CodeBuild auto-creates it, which matters for destroy)
  - report group configuration
- **C3.** **Invocation outside the pipeline:** today, who or what has `codebuild:StartBuild` on the runner projects? Do any SCPs, permission boundaries, or resource policies deny or restrict `StartBuild` or its overrides (buildspec, source, service role, image, privileged mode)? Are CodeBuild condition keys used anywhere? Based on the project configuration, would a `StartBuild` with `sourceTypeOverride` and `buildspecOverride` on a `CODEPIPELINE`-source project succeed, and what would it need? Mark this INFERRED unless it's documented.
- **C4.** **Runner permissions inventory:** what can each runner role read and write? Cover artifact bucket prefixes, KMS keys (encrypt/decrypt), CodeArtifact, SSM and Secrets Manager, cross-account `sts:AssumeRole` targets, and deploy roles in its own account. **What write actions do customer builds normally perform** (for example deploying customer infrastructure, and under which role)?
- **C5.** **Trusted vs untrusted enforcement:** list every control that makes Dev "untrusted" and Staging/Prod "trusted". Name the SCPs (from LZA?), permission boundaries, resource policies (bucket and KMS policies), network separation, and pipeline gating. Which of these controls does **the Toolchain (Catalog) own** and which does **LZA/Thunder own**?
- **C6.** What does the customer integration contract look like: required files, buildspec names and paths, which pipeline stage uses which buildspec in which account, and manual approval stages?

### D. Logging, observability, and evidence

- **D1.** Where do CodeBuild and CodePipeline logs go today? Give log group naming, retention, and the account. Does LZA (or anything else) **centralize logs** into a log-archive account? Is there any other log platform in use (OpenSearch, Splunk, Datadog, Elastic, Grafana/Loki)?
- **D2.** Is there an organization CloudTrail trail, and where can engineers query it (Athena, CloudTrail Lake, a SIEM)? Can a developer today look up why a specific `AccessDenied` happened, and how?
- **D3.** Who has read access to logs in Dev, Staging, and Prod accounts today (human SSO roles)? Is cross-account log access allowed by policy?
- **D4.** Any existing org standards for evidence or log retention, encryption, or audit storage (for example "logs must be kept N months in bucket X")?

### E. Security constraints

- **E1.** Are there Security-team rules about GitHub workflows assuming AWS roles from pull requests (forks, `pull_request` vs `pull_request_target`, environments, approvals)?
- **E2.** Is there any trust relationship, network path, or shared resource between the (planned or existing) Test org and the real production org or accounts?
- **E3.** Are Test-org SCPs and LZA configuration identical to Prod-org, or different? If different, list the differences relevant to CodeBuild, IAM, S3, and KMS.

### F. Testing reality and history

- **F1.** List known **regressions or incidents** in Toolchain releases: what broke, how it was detected, and which layer would have caught it (lint, plan, apply, runtime/permissions, customer pipeline). This drives our test inventory, so be as concrete as possible.
- **F2.** Based on the code, list the **runtime behaviors most likely to break** when the Toolchain changes. For each one give: the behavior, which identity it runs as (for example "Dev runner role"), whether verifying it needs **read or write** actions, and whether it's already exercised by a normal customer pipeline run.
- **F3.** Do the Toolchain module repos have their own tests (`terraform test`, terratest, examples)?

### G. Golden Path (brief)

- **G1.** Does a Golden Path or reference customer repo exist? If yes, give its structure, buildspecs, how its pipeline is triggered, and what its Deploy stage actually creates. If no, which existing internal project is the closest representative customer?

### H. Release and consumption

- **H1.** What exactly does a release-please Release PR change (files)? Does anything in the release change deployable content, such as an embedded version in HCL or generated files?
- **H2.** How does Runtime choose which version to deploy, and is there any enforcement that only released tags are used?

## Output rules

1. **Redact before output:** AWS account IDs (replace with `<TOOLCHAIN_ACCT>`, `<DEV_ACCT>`, and so on), full ARNs containing account IDs (keep the role or resource *name*), internal hostnames and URLs, IP ranges, secrets, tokens, and people's names (use team names).
2. Structure the answer by the same IDs (A1, A2, ...). For each: **Answer**, **Evidence**, **Confidence**.
3. End with:
   - **Mermaid diagram 1:** GitHub → AWS role assumption chain for deployment.
   - **Mermaid diagram 2:** a customer pipeline run, showing which stage runs in which account, under which role, reading and writing which artifacts.
   - **"Things I didn't ask but should know"**: anything in the code that affects testing, upgrades, destroy, or security.
   - **Open items needing a human**: the question, and which team would know.

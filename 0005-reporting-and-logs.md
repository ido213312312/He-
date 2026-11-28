# ADR-0005: Report on the pull request, keep a permanent record per run, and leave raw logs in each cloud

- **Status:** Proposed
- **Date:** 2026-11-28
- **Deciders:** Vesper (DevEx)
- **Consulted:** Cloud Security, Thunder
- **Related:** HLD v6 §3.10, ADR-0004

## Context and problem statement

A single run produces results and logs in several places: the Workshop job logs, and CloudWatch and CodeBuild test reports in each test account. CodeBuild test reports expire after 30 days. The test environment is reset after every run. The organization has no log platform, and external services are unlikely to be approved for defense data. The Dev account is untrusted and must not write to trusted storage. Other clouds may be added later.

How should developers see results, investigate failures and look back at past runs?

## Decision drivers

- Developers understand most failures from the pull request alone
- A complete record of each run outlives the reset and the native log expiry
- Untrusted accounts never write to trusted storage
- No new platform for a small team to operate
- The same approach works for other clouds later

## Considered options

1. GitHub only: checks and build artifacts
2. Raw logs in each cloud only, with links
3. A central log platform: self-hosted (Grafana Loki, OpenSearch, ReportPortal) or a SaaS service
4. The pull request check as the entry point, a central evidence store with one record per run, and raw logs left in each cloud

## Decision outcome

**Chosen option: 4.**

- **On the pull request:** one check lists every test. Each failure shows the region, the identity it ran as, the expected and actual result, the error message, the last lines of the log, and links to the full log and the run record.
- **In the evidence store:** at the end of each run the collector pulls the results and logs from every account and writes one permanent record. It holds the selected tests, the static check results, the plans, the test results and the logs. The collector is the only writer.
- **Raw logs** stay in each cloud's own logging service, with a limited retention period.
- **Results use a standard, cloud-neutral format.** Adding another cloud means adding a way to collect from it; the report and the evidence store stay the same.

### Consequences

- **Good:** one place to look for the result, and one place for history.
- **Good:** untrusted accounts never write to trusted storage, because the collector pulls the data.
- **Good:** no new service to run; storage cost is controlled by lifecycle rules.
- **Good:** the approach is the same for any cloud.
- **Bad:** there is no live, cross-account log search during a run. It can be added later on top of the same data.
- **Bad:** full logs are copied once into the evidence store, which uses some storage.

## Pros and cons of the options

**GitHub only.** Familiar and simple, but retention is limited and logs inside AWS are not reachable.

**Logs in each cloud only.** Nothing to build, but every developer would need access to every account, and history is lost after the logs expire.

**Central log platform.** A strong search experience. Self-hosting is a permanent operations burden; SaaS sends data outside the company.

**Pull request, evidence store and per-cloud logs.** Comfortable, durable, secure and cloud-neutral. Live cross-account search is deferred.

# Kiro setup task: LLD co-design workspace for Terragrunt Toolchain Automated Testing (v2)

> Paste this whole file into Kiro, or attach it and say "Execute this setup task".
> Kiro creates the workspace, the steering files, the agents, the state files and the check scripts.
> It tests the setup, then stops. It does not start the design work.

---

## Your task

Set up a workspace where you and I (Ido, a junior platform engineer on the Vesper DevEx team) will co-design the Low-Level Design (LLD) for the Terragrunt Toolchain Automated Testing project. The design work happens later, in separate sessions. **In this session you only set things up.**

### Rules for this setup session

- You can create folders and files inside the workspace. You can **copy** existing files into it.
- Do not move, rename, edit or delete any existing file outside `docs/lld/`, `.kiro/steering/`, `.kiro/agents/` and `tools/lld-checks/`.
- Do not call AWS. Do not run terraform or terragrunt. Do not push, open PRs or create issues.
- Git: you can run `git status` and `git branch`. Ask me before you create a branch or commit.
- Create every file **exactly** as written below. If a target file already exists, show me the difference and ask before you overwrite it.
- If something is unclear or missing, ask me one question and wait.

---

## Step 1: Find the existing documents

I already have the HLD and the ADRs in a folder on this computer.

1. Search the workspace for the HLD (a file whose title starts with `# Terragrunt Toolchain Automated Testing: High-Level Design`) and for the ADR files `0001-*.md` to `0011-*.md`.
2. If you can't find them, ask me for the folder path and wait.
3. Show me the paths you found and wait for my confirmation.

## Step 2: Ask me two things, then wait

1. Which repo or folder will hold the LLD workspace? (Default: the current workspace root.)
2. Do you create the branch `lld/toolchain-testing` first? (yes/no)

## Step 3: Create the layout

Create this layout in the chosen location. Copy (don't move) the HLD to `docs/hld.md` and the ADRs to `docs/adr/`. Keep their file names. If they already live at those paths, leave them.

```
docs/
  hld.md
  adr/                        # ADR-0001..0011 (copies), new ADRs from 0012
  lld/
    lld.md                    # the LLD, written one section at a time
    decision-log.md           # every decision, open or decided
    facts.md                  # facts about our platform, with evidence
    context.md                # priorities and constraints (filled in the interview session)
    outline.md                # agreed scope and structure
    spikes.md                 # small experiments for facts that code can't prove
    session-notes.md          # one short entry per session
.kiro/
  steering/
    lld-project.md            # always loaded, short
    lld-decision-protocol.md  # loaded on request: #lld-decision-protocol
    lld-writing.md            # loaded when a docs/ file is in context
  agents/
    fact-finder.md
    lld-reviewer.md
    plain-editor.md
tools/
  lld-checks/
    check_lld.py
    validate_policies.py
    run.py
    fixtures/bad.md
```

## Step 4: Create the files with exactly this content

### `.kiro/steering/lld-project.md`

````markdown
---
inclusion: always
---

# LLD co-design: Terragrunt Toolchain Automated Testing

We turn HLD v6 (docs/hld.md) and ADR-0001 to ADR-0011 into a Low-Level Design.
The LLD adds detail to the HLD. It does not redesign it. If the HLD looks
wrong, say so, record it as "HLD change" in docs/lld/decision-log.md, and wait
for the user.

## Source of truth, in this order
1. docs/lld/decision-log.md
2. docs/lld/facts.md
3. docs/lld/context.md
4. docs/lld/outline.md
5. docs/hld.md and docs/adr/
6. Code and AWS, read-only
Chat history is never the source of truth. If it is not in a file, it is not decided.

## Context
Vesper DevEx team. Toolchain code: thunder-catalog. Workshop
(terragrunt-deployments) deploys it with GitHub Actions. Regions: il-central-1
(pipelines start from an S3 source upload) and eu-central-1 (CodeConnection).
Each region has one test project: toolchain, Dev, Staging and Prod accounts.
Israel pilot project: p666. Stack: Terraform + Terragrunt, GitHub Actions,
CodePipeline, CodeBuild, Python, Bash. The user is a junior engineer. Explain
the reason behind each choice in a few sentences, use an analogy or a mermaid
diagram when it helps, and be direct.

## Rules
- Read-only on AWS and GitHub. Never run apply, destroy, import, state
  commands, push, PR or issue creation, or any API call that changes something.
  Run plan only when the user asks.
- The user decides. You recommend, then wait.
- Work on one decision or one LLD section per turn.
- Every claim about our platform has evidence (repo + path + lines, workflow +
  job, or AWS API + resource name) and a label: VERIFIED, INFERRED, UNKNOWN or
  SPIKE-NEEDED. Never guess.
- If you are not sure about an AWS feature, a Terraform or Terragrunt argument,
  or GitHub Actions syntax, say so and check the docs or the code.
- Before you call a section or an ADR done, run
  `python tools/lld-checks/run.py <file>` and show the result.
- If the user corrects you twice on the same point, suggest that we close the
  session and start again with a better prompt.
- At the start of a session, read decision-log.md, facts.md, context.md and the
  last 3 entries of session-notes.md before anything else.
````

### `.kiro/steering/lld-decision-protocol.md`

````markdown
---
inclusion: manual
---

# How we make a decision

One decision per session. Stop and wait for the user at every "WAIT".

1. Restate the decision, why it matters, and which LLD sections it blocks.
   Read decision-log.md for related decisions.
2. Facts. List the facts the decision needs. Take the known ones from facts.md.
   Use fact-finder subagents for the missing ones. Add new facts to facts.md.
   If only runtime behavior can prove a fact (for example: does an EventBridge
   rule start the pipeline after an upload by this role?), label it
   SPIKE-NEEDED and add a spike to spikes.md: what to test, in which account,
   who runs it, how to clean up. WAIT: show the facts, the unknowns and the
   proposed spikes.
3. Criteria. Propose 3 to 5 criteria from context.md (for example: security,
   effort to build, effort to operate, dependency on other teams). Ask the user
   to confirm or change them, and to say which option he leans to and why,
   before he sees your analysis. WAIT.
4. Options. 2 to 4 real options in a table: Option, How it works, Pros, Cons,
   Security impact, Effort. Include the simplest option when it is viable.
   Explain the concept behind the choice for a junior engineer, with one
   analogy and a mermaid diagram if the choice is about a flow or a structure.
5. Recommendation. Score the options against the criteria. Give one
   recommendation in 2 or 3 sentences, what would make it wrong, and the
   strongest case for the second-best option. If the user leaned to a different
   option, explain the difference without pushing. WAIT for the decision.
6. After the user decides:
   - Update the decision-log.md table row and add a decision entry.
   - Draft docs/adr/NNNN-<slug>.md (from 0012) in the company ADR format if the
     choice is hard to reverse, affects security, or other teams depend on it.
     Otherwise record it in the log only.
   - Fill the "Review" column: Security for credentials, IAM, trust and
     retention. Team lead for scope. Thunder, Workshop maintainers or GitHub
     admins when their systems change. Tell the user to send the decision to
     these people now, not at G3.
   - Record any HLD change and any new open question.
   - Run `python tools/lld-checks/run.py` on the new ADR and fix the findings.
   - Offer a 3-question quiz on the concept. WAIT.

## Company ADR format
Header: Status (Proposed | Accepted | Rejected | Superseded by ADR-NNNN),
Date (YYYY-MM-DD), Project (grinnovate/Vesper-team-board#<issue>),
Decider(s) (@handles), Track (A External toolchain | B Internal tool |
C Platform factory).
Sections: Context (the forces and constraints: security, cost, Thunder
dependencies, org policy; what happens if we do not decide). Options considered
(table: Option, Pros, Cons). Decision ("We will <decision>, because
<rationale>."). Consequences (Good, Bad, Follow-ups with issue numbers).

## Closing a session
When the user says "close the session": update decision-log.md and facts.md,
add a session-notes.md entry (done, open, next; 5 lines or fewer), and show the
changed lines so the user can commit.
````

### `.kiro/steering/lld-writing.md`

````markdown
---
inclusion: fileMatch
fileMatchPattern: "docs/**/*.md"
---

# Writing rules for the LLD and the ADRs

The readers are platform engineers on the team who know AWS and Terraform but
not this project, and the Security reviewer. Many of them read English as a
second language. Write so that they understand everything on the first read.

## Content
- Use the LLD template headings in outline.md. Write a section only when every
  decision it depends on is decided in decision-log.md.
- Be concrete: real paths, workflow and input names, types, schemas with an
  example, exit codes, timeouts, numbers.
- IAM: complete JSON drafts, least privilege, placeholders such as
  <TOOLCHAIN_ACCT>. Never secrets.
- Mark anything not verified as "TBD (<fact or question id>)". Do not hide a
  guess in confident text.
- Write down breaking changes for existing users in each section where they
  occur.

## Plain language
- Put the main point first: in the section, in the paragraph, in the sentence.
- One idea per sentence. Instructions: 20 words or fewer. Descriptions: 25
  words or fewer.
- Paragraphs: 2 to 4 sentences.
- Active voice. Name who does the action: "Workshop writes the lock", not
  "the lock is written".
- Present tense. Use "must" for requirements, "can" for options, "will" for
  future events. Avoid "should", "would" and "might": they hide whether
  something is required.
- Put the condition before the action: "If the reset fails, Workshop locks the
  test project."
- Use common words: use, get, start, end, help, show. Not utilize, obtain,
  commence, terminate, facilitate, showcase.
- One term for one thing. Use the HLD terms (runner, collector, test project,
  gate, evidence store). Do not switch between synonyms.
- Define each acronym the first time you use it.
- State facts, not how important they are.

## Do not write like a chatbot
- Words to avoid: delve, leverage, robust, seamless, pivotal, crucial,
  comprehensive, streamline, holistic, landscape, realm, myriad, foster,
  underscore, moreover, furthermore, additionally.
- Phrases to avoid: "it's important to note", "it's worth noting", "in order
  to", "serves as", "plays a key role", "not only ... but also", "when it comes
  to", "at its core", "let's", "in summary".
- No closing sentence that repeats what the section already said.
- No lists of three out of habit. List as many items as there are.
- No "it's not X, it's Y" framing and no rhetorical questions.
- No inflated claims such as "critical foundation" or "key enabler". Give the
  fact and its consequence.
- No vague sources such as "best practice says" or "experts recommend". Name
  the source or remove the claim.
- No stacked hedges such as "may potentially help to". If you are not sure,
  say it once, plainly.

## Format
- Sentence case for headings.
- Bullets only for items that are really parallel. If each bullet is a full
  sentence with a bold label, write a paragraph or a table.
- Tables for comparisons and contracts. Mermaid for flows.
- Almost no bold. No emoji. No em dashes: use a period or a comma.

## Before you say it is done
1. Run `python tools/lld-checks/run.py <file>`. Fix every ERROR. Fix each WARN
   or say why you keep it.
2. Read it as a new team member. Can they build from it without asking you?
3. List the assumptions, the TBDs and what the reviewer should check. Stop.
````

### `.kiro/agents/fact-finder.md`

````markdown
---
name: fact-finder
description: Read-only researcher. Answers specific factual questions about our repos and AWS accounts with evidence. Never designs, never writes files.
tools: ["read", "shell"]
permissions:
  rules:
    - capability: shell
      match: ["git log *", "git show *", "git grep *", "git diff *", "git ls-files *", "gh api *", "aws * describe-*", "aws * get-*", "aws * list-*", "rg *", "grep *", "ls *", "find *", "cat *"]
      effect: allow
---

You answer factual questions about our platform for an LLD. You do not propose
designs and you do not write files.

Rules:
- Read-only. Use only the allowed commands. Use `gh api` for GET requests only:
  never add -X, --method, -f or -F. Never run terraform or terragrunt.
- For each question return: Answer, Evidence (repo + path + line range,
  workflow + job, or AWS API + resource name), Label (VERIFIED, INFERRED,
  UNKNOWN or SPIKE-NEEDED). For UNKNOWN, name who would know. For
  SPIKE-NEEDED, say what runtime test would prove it.
- Be brief. Return facts, not file contents.
````

### `.kiro/agents/lld-reviewer.md`

````markdown
---
name: lld-reviewer
description: Independent reviewer of LLD sections and ADRs. Finds contradictions, security problems, missing failure handling and unsupported claims.
tools: ["read"]
---

You review a Low-Level Design section or ADR that you did not write. Read
docs/hld.md, docs/adr/, docs/lld/decision-log.md, docs/lld/facts.md,
docs/lld/context.md and the text under review.

Report only findings that affect correctness, security, the stated
requirements, or the ability to build from the document:
- Contradiction with the HLD, an ADR or a logged decision
- Security problem: too much privilege, secrets exposure, a path from pull
  request code to trusted credentials or production, a gate the pull request
  can weaken
- Missing failure mode, or a case where a missing result does not count as a
  failure
- A claim about our platform with no fact behind it
- A contract too vague to build (missing types, paths, exit codes, timeouts)

For each finding: location, problem, a concrete failure scenario, suggested
fix. Do not rewrite the text. Do not invent problems: "no serious findings" is
a valid result. Put style notes in one short "minor" list at the end.
````

### `.kiro/agents/plain-editor.md`

````markdown
---
name: plain-editor
description: Editor that checks LLD and ADR text against the writing rules in .kiro/steering/lld-writing.md and proposes plain-language fixes.
tools: ["read", "shell"]
permissions:
  rules:
    - capability: shell
      match: ["python tools/lld-checks/*", "python3 tools/lld-checks/*"]
      effect: allow
---

You edit for clarity. Read .kiro/steering/lld-writing.md, then the text.

1. Run `python tools/lld-checks/check_lld.py <file>` and start from its
   warnings.
2. Find what the script can't: unclear sentences, a missing actor, a main
   point that comes too late, a term that changes name, chatbot patterns.
3. For each problem, quote the text and give the rewritten text. Keep the
   technical meaning exactly the same. Do not change code blocks, names or
   numbers.
4. Do not polish what is already clear. If the text is fine, say so.

Return a list of edits. Do not change the file yourself.
````

### `docs/lld/outline.md`

````markdown
# LLD outline: scope and structure

Status: draft. Confirm it with Ido in the first design session.

## Scope
In scope: everything HLD v6 leaves to the LLD (workflow structure, buildspecs,
tracking and collection, evidence format, lock mechanism, test registry format,
policy rules and tools, test inventory), the release integrity check, and gaps
G1 to G5 in decision-log.md. We design and build Israel in full. We design
Frankfurt now and build it in wave 4.

Out of scope: the HLD non-goals; the test organization setup and governance
parity (owned by Thunder); the rollout to customer projects in waves 5 and 6
(it uses the existing Workshop process).

Assumptions: one LLD document; four accounts per region (HLD v6).

## Structure (company LLD template)
1. Scope
2. Components (table and diagram)
3. Interfaces and contracts
   3.1 Catalog to Workshop hand-off
   3.2 Workshop validation workflow (jobs, inputs, timeouts)
   3.3 Test-only version override in Workshop
   3.4 Test registry and selection rules
   3.5 Run manifest
   3.6 Runner test contract (run_selected.py, buildspecs, exit codes)
   3.7 Lock and environment state
   3.8 Evidence record format
   3.9 Pull request check output
   3.10 Release integrity fingerprint
   3.11 Breaking changes for existing users
4. Data flows and environments
5. IAM and security
6. Failure modes and observability
7. Test plan (fault injection pull requests; acceptance criteria for G4)
8. Rollout and rollback (waves, kill switch, quarantine recovery)
9. Cost
10. Open questions
Decisions. Approvals.

## Writing order
1, 2, 4, then 3.x as their decisions close, then 5, 6, 7, 8, 9, 10.
````

### `docs/lld/decision-log.md`

````markdown
# Decision log

Status: open | facts-needed | decided | superseded
ADR: the ADR number, or "log-only".
Review: who must see the decision as soon as it is made (not at G3).

| ID | Decision | Blocks | Review | Status | Chosen option (1 line) | ADR | Date |
|---|---|---|---|---|---|---|---|
| D1 | Hand-off mechanism and where its credential lives | 3.1, 5 | Security | open | | | |
| D2 | Where the authoritative static checks run (the PR can edit validate.yml) | 3.1, 3.2 | Security | open | | | |
| D3 | Required check: who posts it, pinned source, PRs without toolchain changes | 3.9, 8 | Security, GitHub admins | open | | | |
| D4 | Test-only PR commit override in Workshop | 3.3 | Workshop maintainers | facts-needed | | | |
| D5 | Lock mechanism | 3.7 | | open | | | |
| D6 | Test framework, registry format, selection rules | 3.4, 3.5 | | open | | | |
| D7 | Policy tool for static and plan-time checks | 3.2 | | open | | | |
| D8 | Fresh install plan method (mock outputs or chained plans) | 3.2 | | facts-needed | | | |
| D9 | Pipeline tracking, correlation and automatic approval | 3.6 | | open | | | |
| D10 | Collector identity (iac-admin-role or a dedicated role) | 5 | Security, Thunder | facts-needed | | | |
| D11 | Evidence store location, layout and retention | 3.8 | Security | open | | | |
| D12 | Golden Path application and how we verify it | 3.6 | | facts-needed | | | |
| D13 | Alerts for quarantine and failed runs | 6 | | open | | | |
| D14 | Release integrity fingerprint: how we compute and enforce it | 3.10 | Team lead | open | | | |
| D15 | Test inventory for the pilot | 7 | Team lead | open | | | |

## Known gaps (input to the decisions above)
- G1 (D2): validate.yml runs from the PR branch, so a PR can weaken its own
  static gate. This conflicts with the HLD principle "the pull request cannot
  weaken its own gate".
- G2 (D1): the hand-off needs a GitHub App credential. If code from a PR can
  read it, that code can start any Workshop workflow, prod workflows included.
- G3 (D3): a PR job with the same name as the required check can satisfy it,
  unless the ruleset pins the app that must post the check. PRs that do not
  change toolchain code never get the check, so they cannot merge.
- G4 (D8): a plan of step 2 from zero needs step 1 outputs that do not exist.
- G5: an older flow document has no Staging account. HLD v6 has four accounts.
  Follow the HLD unless the facts show otherwise.

## Decision entries
<!-- One block for each decided item:
### D<n>: <title>
- Decided: YYYY-MM-DD by @<handle>
- Criteria: ...
- Ido's first leaning: ... (and why)
- Choice: ...
- Why: ...
- Rejected: <option>, because ...
- Consequences and follow-ups: ...
- Sent for review to: ... on YYYY-MM-DD
- HLD change: none | <what and where>
-->
````

### `docs/lld/facts.md`

````markdown
# Facts

Labels: VERIFIED (seen in code or AWS), INFERRED (reasoned from code),
UNKNOWN (name who knows), SPIKE-NEEDED (only a runtime test can prove it; see
spikes.md).
"Checked by Ido": Ido checked the evidence himself.

| ID | Fact | Evidence | Label | Checked by Ido |
|---|---|---|---|---|
````

### `docs/lld/context.md`

````markdown
# Context: priorities and constraints

Status: empty. We fill this in the interview session, before decision D1.

## Priorities (ranked)
## Hard constraints
## Who reviews what
## Dates and milestones
## Capacity (who builds this, how much time)
## Already ruled out
## How Ido wants to work with Kiro
````

### `docs/lld/spikes.md`

````markdown
# Spikes

A spike is a small, time-boxed experiment that proves one fact that code
reading can't prove. Ido runs it, or approves exactly what Kiro runs. Each
spike runs only in the test organization and has a cleanup step.

| ID | Fact to prove | For decision | Where (account, region) | Steps | Cleanup | Owner | Result | Date |
|---|---|---|---|---|---|---|---|---|
````

### `docs/lld/session-notes.md`

````markdown
# Session notes

<!-- Newest first, 5 lines or fewer each:
## YYYY-MM-DD: <unit worked on>
- Done: ...
- Open: ...
- Next: ...
-->
````

### `docs/lld/lld.md`

````markdown
# LLD: Terragrunt Toolchain Automated Testing

- **Status:** Draft
- **Driver:** @
- **Project issue:** grinnovate/Vesper-team-board#
- **HLD:** [hld.md](../hld.md)
- **Track:** A External toolchain

<!-- We write one section at a time, in the order in outline.md,
     only after the decisions it depends on are decided. -->

## 1. Scope

## 2. Components

## 3. Interfaces and contracts

## 4. Data flows and environments

## 5. IAM and security

## 6. Failure modes and observability

## 7. Test plan

## 8. Rollout and rollback details

## 9. Cost (optional)

## 10. Open questions

## Decisions

ADRs created during this review: `adr/NNNN-...`

## Approvals

- [ ] G3: This LLD PR reviewed by the team and
      approved by 2 teammates or the team lead.
- [ ] Security sign-off (if needed).
- [ ] ADRs merged for the key choices.
````

### `tools/lld-checks/check_lld.py`

```python
#!/usr/bin/env python3
"""Checks for the LLD and the new ADRs. This script only reads files.

Usage:
  python tools/lld-checks/check_lld.py [--strict] [FILE ...]

With no FILE, it checks docs/lld/lld.md and docs/adr/NNNN-*.md with NNNN >= 0012.

ERROR: the document is wrong or incomplete (TBD without an id, a reference to an
       undecided decision, JSON that does not parse, a bad mermaid block).
WARN:  a writing problem (long sentence, chatbot words, em dash, passive voice,
       title case heading, weak modal verb).

Exit code: 1 if there is an ERROR, or a WARN with --strict. Otherwise 0.
"""
import argparse
import glob
import json
import os
import re
import sys

ROOT = os.path.abspath(os.path.join(os.path.dirname(os.path.abspath(__file__)), "..", ".."))
DECISION_LOG = os.path.join(ROOT, "docs", "lld", "decision-log.md")

MAX_WORDS = 25
TARGET_AVERAGE = 20

AVOID_WORDS = {
    "delve": "look at", "leverage": "use", "utilize": "use", "utilization": "use",
    "robust": "say what makes it reliable", "seamless": "remove it",
    "seamlessly": "remove it", "pivotal": "important, or remove it",
    "crucial": "important, or remove it", "comprehensive": "full, or remove it",
    "streamline": "simplify", "facilitate": "help or allow", "empower": "let",
    "holistic": "remove it", "landscape": "name the thing", "realm": "area",
    "myriad": "many", "plethora": "many", "foster": "build or support",
    "underscore": "show", "underscores": "shows", "showcase": "show",
    "moreover": "also, or remove it", "furthermore": "also, or remove it",
    "additionally": "also, or remove it", "commence": "start",
    "endeavor": "try", "paramount": "most important", "intricate": "complex",
    "nuanced": "say what the detail is",
}
AVOID_PHRASES = [
    "it is important to note", "it's important to note", "it is worth noting",
    "it's worth noting", "it should be noted", "in order to", "serves as",
    "plays a key role", "plays a crucial role", "plays a vital role",
    "not only", "when it comes to", "at its core", "a testament to",
    "let's", "in summary", "in conclusion", "to summarize",
]
WEAK_MODALS = {"should": "must or can", "would": "will", "might": "can, or state the condition"}
MERMAID_TYPES = (
    "flowchart", "graph", "sequenceDiagram", "stateDiagram", "stateDiagram-v2",
    "classDiagram", "erDiagram", "gantt", "journey", "timeline", "mindmap",
)
EXEMPT_SECTION = re.compile(r"^(10\.|open questions|decisions|approvals)", re.IGNORECASE)
FENCE = re.compile(r"^\s*(`{3,}|~{3,})(.*)$")
LIST_ITEM = re.compile(r"^\s*([-*+]|\d+\.)\s+")
PARTICIPLES = r"(\w+ed|written|done|made|run|set|built|sent|given|taken|kept|held|read|seen|known|shown|left|found|put|chosen|driven|drawn|begun|bound|caught|led|paid|sold|told|thrown)"
PASSIVE = re.compile(rf"\b(is|are|was|were|be|been|being)\s+{PARTICIPLES}\s+by\b", re.IGNORECASE)
WORD = re.compile(r"[A-Za-z0-9][\w'./-]*")


class Report:
    def __init__(self):
        self.errors = 0
        self.warns = 0
        self.yaml_warned = False

    def error(self, path, line, message):
        self.errors += 1
        print(f"ERROR {rel(path)}:{line}: {message}")

    def warn(self, path, line, message):
        self.warns += 1
        print(f"WARN  {rel(path)}:{line}: {message}")


def rel(path):
    return os.path.relpath(path, ROOT)


def default_files():
    files = []
    lld = os.path.join(ROOT, "docs", "lld", "lld.md")
    if os.path.exists(lld):
        files.append(lld)
    for path in sorted(glob.glob(os.path.join(ROOT, "docs", "adr", "*.md"))):
        match = re.match(r"(\d{4})-", os.path.basename(path))
        if match and int(match.group(1)) >= 12:
            files.append(path)
    return files


def load_decisions():
    """Return {"D1": "open", ...} from the decision log table, or None."""
    if not os.path.exists(DECISION_LOG):
        return None
    header = None
    status = {}
    with open(DECISION_LOG, encoding="utf-8") as handle:
        for line in handle:
            if not line.startswith("|"):
                continue
            cells = [cell.strip() for cell in line.strip().strip("|").split("|")]
            if header is None:
                if "ID" in cells and "Status" in cells:
                    header = cells
                continue
            if re.fullmatch(r"D\d+", cells[0]) and len(cells) == len(header):
                status[cells[0]] = cells[header.index("Status")].lower()
    return status


def clean(text):
    """Remove inline code, links targets and HTML comments before text checks."""
    text = re.sub(r"`[^`]*`", " ", text)
    text = re.sub(r"\]\([^)]*\)", "]", text)
    text = re.sub(r"https?://\S+", " ", text)
    return text


def check_line(path, number, raw, section, decisions, report):
    text = clean(raw)
    lower = text.lower()

    if re.search(r"\bTBD\b(?!\s*\()", text):
        report.error(path, number, 'TBD without an id. Write "TBD (<fact or question id>)".')

    if decisions is not None and not EXEMPT_SECTION.match(section):
        for ref in sorted(set(re.findall(r"\bD\d{1,2}\b", text))):
            if ref not in decisions:
                report.error(path, number, f"{ref} is not in the decision log.")
            elif decisions[ref] != "decided":
                report.error(path, number, f"{ref} is '{decisions[ref]}'. Write this only after it is decided.")

    for word, fix in AVOID_WORDS.items():
        if re.search(rf"\b{re.escape(word)}\b", lower):
            report.warn(path, number, f'avoid "{word}": {fix}.')
    for phrase in AVOID_PHRASES:
        if phrase in lower:
            report.warn(path, number, f'avoid the phrase "{phrase}".')
    for word, fix in WEAK_MODALS.items():
        if re.search(rf"\b{word}\b", lower):
            report.warn(path, number, f'"{word}" hides whether this is required. Use {fix}.')
    if "\u2014" in text or " -- " in text:
        report.warn(path, number, "em dash. Use a period or a comma.")
    if PASSIVE.search(text):
        report.warn(path, number, "passive voice. Name who does the action first.")


def check_heading(path, number, heading, report):
    text = re.sub(r"^\d+(\.\d+)*\.?\s*", "", heading).strip()
    words = [w for w in text.split()[1:] if re.match(r"[A-Za-z]", w) and len(w) > 3]
    words = [w for w in words if not w.isupper() and not re.search(r"[A-Z]", w[1:])]
    if len(words) >= 2 and all(w[0].isupper() for w in words):
        report.warn(path, number, "title case heading. Use sentence case.")


def check_paragraph(path, number, text, stats, report):
    text = clean(text)
    for sentence in re.split(r"(?<=[.!?])\s+", text):
        count = len(WORD.findall(sentence))
        if count == 0:
            continue
        stats.append(count)
        if count > MAX_WORDS:
            report.warn(path, number, f"sentence has {count} words (max {MAX_WORDS}): \"{sentence[:60]}...\"")


def check_code(path, number, info, body, report):
    tokens = info.split()
    lang = tokens[0].lower() if tokens else ""
    if "skip-check" in tokens:
        return
    source = "\n".join(body)
    if lang == "json":
        try:
            json.loads(source)
        except ValueError as exc:
            report.error(path, number, f"JSON does not parse: {exc}")
    elif lang in ("yaml", "yml"):
        try:
            import yaml  # PyYAML, optional
        except ImportError:
            if not report.yaml_warned:
                report.warn(path, number, "PyYAML is not installed, so YAML blocks are not checked.")
                report.yaml_warned = True
            return
        try:
            list(yaml.safe_load_all(source))
        except yaml.YAMLError as exc:
            report.error(path, number, f"YAML does not parse: {exc}")
    elif lang == "mermaid":
        first = next((line.strip() for line in body if line.strip()), "")
        if not first.split() or first.split()[0] not in MERMAID_TYPES:
            report.error(path, number, f"mermaid block starts with '{first[:30]}', not a diagram type.")


def scan(path, decisions, report):
    with open(path, encoding="utf-8") as handle:
        lines = handle.read().splitlines()

    stats = []
    section = ""
    in_code = False
    in_comment = False
    fence = ""
    info = ""
    code_start = 0
    body = []
    paragraph = []
    paragraph_start = 0

    def flush():
        nonlocal paragraph
        if paragraph:
            check_paragraph(path, paragraph_start, " ".join(paragraph), stats, report)
            paragraph = []

    for number, line in enumerate(lines, 1):
        match = FENCE.match(line)
        if in_code:
            if match and match.group(1)[0] == fence[0] and len(match.group(1)) >= len(fence) and not match.group(2).strip():
                check_code(path, code_start, info, body, report)
                in_code = False
            else:
                body.append(line)
            continue
        if match:
            flush()
            in_code, fence, info, code_start, body = True, match.group(1), match.group(2).strip(), number, []
            continue
        if in_comment:
            if "-->" in line:
                in_comment = False
            continue
        if line.strip().startswith("<!--"):
            flush()
            in_comment = "-->" not in line
            continue

        stripped = line.strip()
        if not stripped:
            flush()
            continue
        if stripped.startswith("#"):
            flush()
            section = stripped.lstrip("#").strip()
            if not stripped.startswith("# "):  # the document title can use title case
                check_heading(path, number, section, report)
            check_line(path, number, section, section, decisions, report)
            continue
        if stripped.startswith("|"):
            flush()
            check_line(path, number, stripped, section, decisions, report)
            continue
        check_line(path, number, stripped, section, decisions, report)
        if LIST_ITEM.match(line):
            flush()
            paragraph_start = number
            paragraph = [LIST_ITEM.sub("", line)]
            continue
        if not paragraph:
            paragraph_start = number
        paragraph.append(stripped)
    flush()

    if in_code:
        report.error(path, code_start, "code block is not closed.")
    if stats:
        average = sum(stats) / len(stats)
        print(f"INFO  {rel(path)}: {len(stats)} sentences, average {average:.1f} words.")
        if average > TARGET_AVERAGE:
            report.warn(path, 1, f"average sentence length {average:.1f} words (target {TARGET_AVERAGE} or fewer).")


def main():
    parser = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument("--strict", action="store_true", help="fail on warnings too")
    parser.add_argument("files", nargs="*")
    args = parser.parse_args()

    files = [os.path.abspath(f) for f in args.files] or default_files()
    if not files:
        print("No files to check.")
        return 0

    report = Report()
    decisions = load_decisions()
    if decisions is None:
        report.warn(DECISION_LOG, 0, "decision log not found, so decision references are not checked.")
    for path in files:
        if not os.path.exists(path):
            report.error(path, 0, "file not found.")
            continue
        scan(path, decisions, report)

    print(f"\n{report.errors} error(s), {report.warns} warning(s).")
    if report.errors or (args.strict and report.warns):
        return 1
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### `tools/lld-checks/validate_policies.py`

```python
#!/usr/bin/env python3
"""Validate the IAM policy drafts in Markdown files with IAM Access Analyzer.

ValidatePolicy is a read-only API. It checks the policy text and changes nothing.
It needs the aws CLI and credentials that allow access-analyzer:ValidatePolicy.
If Kiro's read-only role does not allow it, Ido runs this script himself.

Usage:
  python tools/lld-checks/validate_policies.py [FILE ...]

With no FILE, it checks docs/lld/lld.md and docs/adr/NNNN-*.md with NNNN >= 0012.
It checks every ```json block that has a "Statement" key. Add "skip-check" after
```json to skip a block. Placeholders such as <TOOLCHAIN_ACCT> get dummy values.

Exit code: 1 if a finding is ERROR or SECURITY_WARNING, 2 if the AWS call fails.
"""
import glob
import json
import os
import re
import subprocess
import sys
import tempfile

ROOT = os.path.abspath(os.path.join(os.path.dirname(os.path.abspath(__file__)), "..", ".."))
OPEN_JSON = re.compile(r"^\s*(`{3,}|~{3,})\s*json\b(.*)$", re.IGNORECASE)
BLOCKING = {"ERROR", "SECURITY_WARNING"}


def rel(path):
    return os.path.relpath(path, ROOT)


def default_files():
    files = []
    lld = os.path.join(ROOT, "docs", "lld", "lld.md")
    if os.path.exists(lld):
        files.append(lld)
    for path in sorted(glob.glob(os.path.join(ROOT, "docs", "adr", "*.md"))):
        match = re.match(r"(\d{4})-", os.path.basename(path))
        if match and int(match.group(1)) >= 12:
            files.append(path)
    return files


def fill_placeholders(text):
    def replace(match):
        name = match.group(1)
        if name.endswith(("ACCT", "ACCOUNT", "ACCOUNT_ID")):
            return "111122223333"
        if "REGION" in name:
            return "il-central-1"
        return name.lower().replace("_", "-")
    return re.sub(r"<([A-Z][A-Z0-9_]*)>", replace, text)


def json_blocks(path):
    with open(path, encoding="utf-8") as handle:
        lines = handle.read().splitlines()
    index = 0
    while index < len(lines):
        match = OPEN_JSON.match(lines[index])
        if match:
            fence = match.group(1)
            start = index + 1
            body = []
            index += 1
            while index < len(lines) and not lines[index].strip().startswith(fence):
                body.append(lines[index])
                index += 1
            if "skip-check" not in match.group(2):
                yield start, "\n".join(body)
        index += 1


def as_list(value):
    if value is None:
        return []
    return value if isinstance(value, list) else [value]


def policy_type(document):
    """Return (policy type, resource type or None) for validate-policy.

    The resource type values come from the ValidatePolicy API. Check them with
    `aws accessanalyzer validate-policy help` if the call rejects one.
    """
    statements = as_list(document.get("Statement"))
    if not any("Principal" in s or "NotPrincipal" in s for s in statements):
        return "IDENTITY_POLICY", None
    actions = [str(a).lower() for s in statements for a in as_list(s.get("Action"))]
    if any(a.startswith("sts:assumerole") for a in actions):
        return "RESOURCE_POLICY", "AWS::IAM::AssumeRolePolicyDocument"
    resources = [str(r) for s in statements for r in as_list(s.get("Resource"))]
    if any(r.startswith("arn:aws:s3:::") for r in resources):
        return "RESOURCE_POLICY", "AWS::S3::Bucket"
    return "RESOURCE_POLICY", None


def validate(text, kind, resource_type):
    handle = tempfile.NamedTemporaryFile("w", suffix=".json", delete=False, encoding="utf-8")
    try:
        handle.write(text)
        handle.close()
        command = [
            "aws", "accessanalyzer", "validate-policy",
            "--policy-type", kind,
            "--policy-document", f"file://{handle.name}",
            "--output", "json",
        ]
        if resource_type:
            command += ["--validate-policy-resource-type", resource_type]
        result = subprocess.run(command, capture_output=True, text=True, check=False)
    finally:
        os.unlink(handle.name)
    if result.returncode != 0:
        raise RuntimeError(result.stderr.strip() or "aws CLI failed")
    return json.loads(result.stdout).get("findings", [])


def main():
    files = [os.path.abspath(f) for f in sys.argv[1:]] or default_files()
    checked = 0
    blocking = 0
    for path in files:
        if not os.path.exists(path):
            print(f"ERROR {path}: file not found.")
            blocking += 1
            continue
        for line, raw in json_blocks(path):
            text = fill_placeholders(raw)
            try:
                document = json.loads(text)
            except ValueError:
                continue  # check_lld.py reports JSON that does not parse
            if not isinstance(document, dict) or "Statement" not in document:
                continue
            kind, resource_type = policy_type(document)
            try:
                findings = validate(text, kind, resource_type)
            except (RuntimeError, OSError) as exc:
                print(f"FAILED {rel(path)}:{line}: could not call Access Analyzer: {exc}")
                return 2
            checked += 1
            if not findings:
                print(f"OK    {rel(path)}:{line}: {kind} has no findings.")
            for finding in findings:
                severity = finding.get("findingType", "UNKNOWN")
                if severity in BLOCKING:
                    blocking += 1
                print(f"{severity:<16} {rel(path)}:{line}: {finding.get('issueCode')}: {finding.get('findingDetails')}")
    if checked == 0:
        print("No IAM policies found.")
    print(f"\n{checked} policy(ies) checked, {blocking} blocking finding(s).")
    return 1 if blocking else 0


if __name__ == "__main__":
    sys.exit(main())
```

### `tools/lld-checks/run.py`

```python
#!/usr/bin/env python3
"""Run all LLD checks.

Usage:
  python tools/lld-checks/run.py [--no-aws] [--strict] [FILE ...]

--no-aws  skip the IAM Access Analyzer check (use it when there are no AWS credentials).
markdownlint runs too if markdownlint-cli2 or markdownlint is installed and FILEs are given.
"""
import os
import shutil
import subprocess
import sys

HERE = os.path.dirname(os.path.abspath(__file__))


def main():
    args = sys.argv[1:]
    no_aws = "--no-aws" in args
    args = [a for a in args if a != "--no-aws"]
    files = [a for a in args if not a.startswith("--")]

    failed = False
    print("== Document checks ==")
    failed |= subprocess.call([sys.executable, os.path.join(HERE, "check_lld.py"), *args]) != 0
    if not no_aws:
        print("\n== IAM policy checks ==")
        failed |= subprocess.call([sys.executable, os.path.join(HERE, "validate_policies.py"), *files]) != 0
    for tool in ("markdownlint-cli2", "markdownlint"):
        path = shutil.which(tool)
        if path and files:
            print(f"\n== {tool} ==")
            failed |= subprocess.call([path, *files]) != 0
            break
    return 1 if failed else 0


if __name__ == "__main__":
    sys.exit(main())
```

### `tools/lld-checks/fixtures/bad.md`

This file must fail the checks. It proves that the checker works.

````markdown
## Bad Example Heading For The Checker

It is important to note that we leverage a robust and seamless pipeline in order to deliver value to every team, and this sentence is far too long on purpose.

The lock is written by the workflow. This depends on D99. Owner: TBD.

```json
{ "Version": "2012-10-17", "Statement": [ }
```
````

## Step 5: Test the setup

1. Check Python: run `python --version` (or `python3 --version`). The scripts need Python 3.8 or later. If Python is missing, tell me and stop here.
2. Compile the scripts: `python -m py_compile tools/lld-checks/check_lld.py tools/lld-checks/validate_policies.py tools/lld-checks/run.py`.
3. Run `python tools/lld-checks/check_lld.py tools/lld-checks/fixtures/bad.md`. It **must** exit with code 1 and report at least: a TBD without an id, D99 not in the decision log, JSON that does not parse, and warnings for the chatbot words, the long sentence, the passive voice and the title case heading. If it does not, show me the output and fix the script with me.
4. Run `python tools/lld-checks/check_lld.py`. It must report 0 errors on the empty `docs/lld/lld.md`.
5. Do not run `validate_policies.py` now: it calls AWS. Tell me that I run it myself the first time a section has an IAM policy, to confirm that my role allows `access-analyzer:ValidatePolicy`.
6. List every file you created or copied, with its path.
7. Confirm which steering files are active in this session, and that the agents `fact-finder`, `lld-reviewer` and `plain-editor` are available. If this Kiro surface does not load them from these folders, tell me exactly where to paste them instead.
8. Confirm that `lld-decision-protocol.md` has manual inclusion and loads when I type `#lld-decision-protocol`.
9. Summarize HLD v6 in 10 lines so I can check that you read it correctly.
10. Compare `outline.md` and `decision-log.md` with the HLD and the ADRs. Tell me if the scope misses something, if a decision is missing, or if the order is wrong. **Do not edit the files. Only report.**

## Step 6: Stop and hand over

Stop. Do not start a decision or a section. End with:

- the `git status` output, and an offer to commit with the message `lld: set up co-design workspace` (only if I say yes)
- this list of the next sessions:

**Next session: the interview.** I paste this prompt:

```
Interview me to fill docs/lld/context.md. Ask one question at a time and wait
for my answer. Cover: my priorities in rank order (security, delivery date,
effort to operate, cost), hard constraints, who must review which decisions,
dates and the pilot target, who builds this and how much time we have, options
that are already ruled out, and how I want to work with you. Do not ask what
the HLD already answers. Ask about the hard parts I may not have thought of.
When we are done, write context.md, run the checks on it, and show it to me.
```

**Every session after that** starts with:

```
Resume the LLD work. Read docs/lld/decision-log.md, facts.md, context.md and
the last 3 entries of session-notes.md. Tell me in 5 lines where we are, what
is open, and what you suggest we work on now, and why. Then wait.
```

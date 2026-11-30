# How to work with Kiro on the LLD (v2)

This guide is for you, not for Kiro. Kiro gets its files from `kiro-lld-setup-prompt.md`. This guide explains how to run the process and how to get good results.

## 1. The idea

Kiro is your co-designer, not your author. It finds facts in the real repos and in AWS, lays out options and recommends one. It also drafts text. You set the criteria, make every decision and approve every section.

Progress lives in files in the repo, not in the chat. Each session works on one decision or one section, then updates the files. The next session starts by reading them. This is how a design that takes weeks survives context limits and restarts.

Mental model: Kiro is a strong engineer who joined the team yesterday. It is fast and knows AWS and Terraform well, but it has never seen your platform. Make it read the code before it gives opinions, ask it for evidence, and keep the decisions yourself.

## 2. Setup

1. Paste `kiro-lld-setup-prompt.md` into Kiro. It creates the workspace, tests the check scripts and stops.
2. Give Kiro read-only access only:
   - AWS: an SSO profile with a read-only role. Never `iac-admin-role`. A `plan` with an admin role can take state locks and run hooks.
   - GitHub: `gh` with a token that can read the repos. No write scopes.
   - Supervised mode: you approve each command until you trust the allow-lists.
3. Model: choose the strongest Claude model in the model picker, with high reasoning effort. If Kiro lets you set a different model for `lld-reviewer`, do it. A second model finds mistakes that the first model repeats.
4. In Crew, if you have it: add `docs/` to Knowledge and keep Memory on. The files in the repo stay the source of truth.

## 3. The phases

| Phase | What happens | Your job |
|---|---|---|
| 0. Setup | Kiro runs the setup prompt | Check its HLD summary carefully. If it misread the HLD, every decision after that is wrong |
| 1. Interview | Kiro asks you questions and writes `context.md` (priorities, constraints, reviewers, dates) | Answer honestly. "I don't know" is a valid answer and becomes an open question |
| 2. Discovery | `fact-finder` subagents fill `facts.md` from code and AWS | Check 5 to 10 facts yourself and mark them "Checked by Ido" |
| 3. Outline | Kiro checks `outline.md` against the HLD and facts | Approve or change the scope and structure |
| 4. Decisions | D1 to D15 and new gaps, one per session | Set the criteria, give your leaning, decide |
| 5. Spikes | Small tests for facts that only runtime can prove | Run them yourself in the test org, or approve exactly what Kiro runs |
| 6. Sections | Kiro writes a section once its decisions are closed | Edit the draft in the file, then ask Kiro to review your edit |
| 7. Review | `lld-reviewer` and `plain-editor` read the whole LLD in fresh sessions | Sort the findings into fix, ignore, or new decision |
| 8. G3 | You open the LLD PR | Get 2 approvals or the team lead's |

Phases 4, 5 and 6 overlap. When D1 to D3 are decided, you can write section 3.1 while D4 is still open.

## 4. One session, step by step

1. Start a new chat with the resume prompt (section 6).
2. Work on one unit: one decision or one section.
3. For a decision, type `#lld-decision-protocol` so Kiro loads the protocol. It stops at each step: facts, criteria and your leaning, options, recommendation, write-up.
4. End with "close the session". Kiro updates the state files and shows the changes.
5. Commit, one commit for each decision or section: `lld: decide D5 lock mechanism`, `lld: write section 3.7`.

Keep sessions short. If Kiro starts to forget earlier points or repeat itself, close the session and start again. You lose nothing, because the state is in the files.

## 5. How to get good results

**State your leaning before you see Kiro's answer.** The protocol asks for it. This stops you from simply agreeing with the first answer you read. It is also the fastest way to learn: you find out where your thinking differs from the analysis and why.

**Ask for evidence.** Every claim about your platform needs a file path, a workflow name or an AWS API result. INFERRED is acceptable, but you decide if it is enough for the decision.

**Make Kiro argue against itself.** Ask: "What is the strongest case for the option you did not pick?" and "What would make this decision wrong in 6 months?"

**Prove the important unknowns.** Some facts come only from runtime: does the EventBridge rule start the pipeline, can the App push through the rulesets, do report groups work from the env runners? Reading code gives you INFERRED at best. Run a spike.

**Send security decisions early.** When D1, D2, D3, D10 or D11 is decided, send it to Security that week. The "Review" column in the decision log tells you who must see each decision. A redesign found at G3 costs weeks.

**Let the checks do the boring part.** `python tools/lld-checks/run.py <file>` finds a TBD without an id, a reference to an undecided decision, JSON that does not parse and broken mermaid. It also flags chatbot words, long sentences and passive voice. `validate_policies.py` sends every IAM draft to IAM Access Analyzer, which is a read-only API. Run it yourself the first time to check that your role allows it.

**Edit the files yourself.** When a draft is 80% right, fix it in the file. Then ask Kiro to review your edit (prompt 6.5). This is faster than explaining the fix, and Kiro learns your style for the next sections.

**Restart after two corrections.** If you correct Kiro twice on the same point, the chat is full of failed attempts. Close the session and start again with a clearer prompt.

**Watch for drift.** If Kiro starts to redesign the HLD instead of adding detail, stop it. An HLD change is allowed only when a decision proves the HLD wrong. Then it goes into the decision log as "HLD change", and you update the HLD and the ADR on purpose.

## 6. What not to do

- Don't let Kiro decide. "Just pick the best one" gives you a document you can't defend at G3.
- Don't let it write the whole LLD in one go. A long draft looks complete and hides guesses.
- Don't give any session write access to AWS or GitHub, not even "to test one thing". Spikes run with your approval only.
- Don't trust VERIFIED until you have checked a sample of the facts yourself.
- Don't paste account IDs, ARNs or internal URLs into a tool outside the company. Remove them first.
- Don't take every reviewer finding. A reviewer asked to find problems always finds some. Fix the ones that affect correctness, security or the requirements.

## 7. Prompts

### 7.1 Interview (once, after setup)

The setup prompt gives you this prompt at the end.

### 7.2 Resume (start of every session)

```
Resume the LLD work. Read docs/lld/decision-log.md, facts.md, context.md and
the last 3 entries of session-notes.md. Tell me in 5 lines where we are, what
is open, and what you suggest we work on now, and why. Then wait.
```

### 7.3 Work on a decision

```
#lld-decision-protocol
Let's work on D<n>: <title>. Start with steps 1 and 2. Use fact-finder
subagents for missing facts. Stop after you show the facts.
```

Follow-ups during the decision:

- `My criteria are ... My leaning is <option> because ...`
- `Show the options.`
- `What is the strongest case for <other option>? What would make your recommendation wrong?`
- `Decision: <option>, with <change>. Update the log, draft the ADR if it qualifies, then quiz me.`

### 7.4 Write a section

```
Write section <x.y> of docs/lld/lld.md. First check that every decision it
depends on is decided. If one is not, list the blockers and stop. Follow the
writing rules, run the checks, then list the assumptions, the TBDs and what a
reviewer should check. Stop.
```

### 7.5 After you edit a draft

```
I edited section <x.y>. Compare it with your draft. Tell me what I changed and
what that says about how I want sections written, and apply it to the next
sections. Tell me if my edit broke anything. Don't rewrite unless I ask.
```

### 7.6 Review in a fresh session

```
Run the lld-reviewer subagent on section <x.y>. Then run the plain-editor
subagent on the same section. Show me both results. For each finding, say
whether you agree, disagree, or think it needs a decision.
```

### 7.7 Close a session

```
Close the session.
```

### 7.8 Before G3

```
Final pass before the G3 PR:
1. Run lld-reviewer and plain-editor on the whole LLD.
2. Run python tools/lld-checks/run.py --strict on the LLD and all new ADRs.
3. Check that every TBD has an owner in section 10.
4. List the new ADRs with their status, and every HLD change in the log, so I
   can update the HLD and the ADRs in the same PR.
5. Draft the PR description.
```

# Build order: Task assistant on Crew scheduled jobs (Path 2, no bot)

> **For Ido:** paste this into the same Kiro Crew session that ran the setup so far. Before pasting, replace `<WORKSPACE>` with the real folder path, e.g. `C:\Users\<you>\work\task-assistant`.

---

## 1. Decision (final, don't reopen)

Ido's org blocks Crew's built-in MCP servers too. The ones that failed in this setup are **`kirocrew-cron`, `kirocrew-core` and `kirocrew-mate`** (exact names may differ slightly; treat every `kirocrew-*` server as blocked). Only these are allowed:

- the official GitHub MCP server (`github-taskbot`), and official AWS MCP servers;
- your built-in file and shell tools.

So we go with **Path 2 from `<WORKSPACE>\taskbot-runbook-v2-github-mcp-only.md`: Crew scheduled jobs, no bot.** Ido creates the jobs by hand on Crew's **Schedule** page. Each job runs one skill from the workspace. The goal is unchanged: Ido never reports his work; the assistant reads his sessions, local repos and GitHub, keeps his issues true by acting, and briefs him daily, token-efficiently.

## 2. Hard rules

1. **Never call any `kirocrew-*` tool or any MCP server other than `github-taskbot`**, in this chat and in every job you design. That includes scheduling, memory, lessons, sub-agents and bots. If a call is blocked, don't work around it (no shell, `gh` or `curl` substitute). Stop and tell Ido.
2. **All state lives in workspace files.** No Crew memory. Skills, cursors, digests, briefs and the action log are files under `<WORKSPACE>`.
3. **Every job prompt starts with `[TASKBOT]`**, so the extractor can skip the assistant's own sessions.
4. Everything else in the v2 runbook still applies: autonomy tiers (C.5), issue standard (C.6), estimation (C.7), brief format (C.8), extractor spec (C.4), secrets handling, verify gates, stop-on-failure.

## 3. Step 1: Inventory and clean-up plan (read-only)

List everything created so far in this setup: files, scripts, skills, bots, schedules, MCP config, settings changes. For each, mark one of: **keep**, **adapt**, or **remove** (anything that depends on a `kirocrew-*` tool, e.g. a bot). For removals, say how to undo each one. **Ask Ido before removing anything.** If a bot was created, Ido pauses it from its Profile card; you don't touch it.

## 4. Step 2: Check what Path 2 needs (read-only, report each result)

| # | Check | Pass when |
| --- | --- | --- |
| 2.1 | Extractor and digests from earlier phases work (or build them now per runbook C.4 and Phase 5) | Second run extracts nothing; Ido confirms one digest is accurate |
| 2.2 | `github-taskbot` works in this chat: `get_me`, `issue_read` on a private org issue, `projects_get` on Vesper | All three succeed |
| 2.3 | **Ido checks** the Schedule page form (left sidebar → **Schedule** → **Add**): does it have a **Model** field, a **Runs as** (custom agent) field, a time zone field, **Fresh**/persistent session, **Minimal context**, **Auto-pause after N failures**, **Run now**? | Ido tells you which fields exist; you adapt step 4 to them |
| 2.4 | **Ido checks** Settings → **Security** → tool approval level | It's **Automatic** (calls that pass the deny rules run without a prompt). If it isn't, ask Ido whether he's allowed to change it; scheduled runs have no one to approve prompts |
| 2.5 | A scheduled run can see `github-taskbot` (it's configured globally under Customize → MCP Servers) | Confirmed in the test in step 5 |

## 5. Step 3: Write the skills as plain files

Write one file per skill under `<WORKSPACE>\skills\<name>\SKILL.md`, each self-contained (a scheduled run starts with no memory of this chat):

- `extract-and-digest`: run `scripts\extract_deltas.py`, then digest pending deltas into `digests\` per C.4; collect GitHub activity since the cursor into `state\activity.md`. **No GitHub writes.**
- `issue-sync`: read changed digest State sections + `state\activity.md`; act on issues per C.5; log every change with previous values to `logs\actions.md`.
- `morning-brief`: if `briefs\<today>.md` exists, stop. Otherwise run `issue-sync`, then write the brief per C.8.
- `end-of-day`: run `issue-sync`; write today's brief first if it's missing; add at most 2 questions for tomorrow if something important is unclear.
- `weekly-review`: per C.8.
- `undo`: restore a logged change from `logs\actions.md` on request.

Each skill starts by reading `<WORKSPACE>\BOOTSTRAP.md` sections C.5–C.8 only if it needs them, so the rules survive without a bot. `<today>` = the laptop's local date.

## 6. Step 4: Give Ido the exact jobs to create

Token tiering comes from **one model per job**: the cheap job digests, the strong jobs decide and act. Produce a table like this, adapted to the fields Ido found in 2.3 (time zone `Asia/Jerusalem`, fresh session per run, auto-pause 0, minimal context where it still loads the skill file):

| Job name | Cron | Model | Prompt |
| --- | --- | --- | --- |
| taskbot-digest | `40 8,12,16 * * 0-4` | Cheaper model (Sonnet-class or the cheapest that digests accurately) | `[TASKBOT] Follow <WORKSPACE>\skills\extract-and-digest\SKILL.md exactly. Workspace: <WORKSPACE>.` |
| taskbot-morning | `0 9,10,11 * * 0-4` | Strongest Claude model | `[TASKBOT] Follow <WORKSPACE>\skills\morning-brief\SKILL.md exactly. If today's brief already exists, stop immediately.` |
| taskbot-sync | `0 13 * * 0-4` | Strongest Claude model | `[TASKBOT] Follow <WORKSPACE>\skills\issue-sync\SKILL.md. If today's brief is missing, run morning-brief first.` |
| taskbot-eod | `0 17 * * 0-4` | Strongest Claude model | `[TASKBOT] Follow <WORKSPACE>\skills\end-of-day\SKILL.md exactly.` |
| taskbot-weekly | `0 14 * * 4` | Strongest Claude model | `[TASKBOT] Follow <WORKSPACE>\skills\weekly-review\SKILL.md exactly.` |

If the form has no Model field but has **Runs as**: write two custom agent files (`taskbot-digest` with the cheaper `model`, `taskbot` with the strong one, each allowing only file/shell tools and `github-taskbot`), and have Ido pick them in **Runs as**. If neither exists, say so: all jobs then run on the default model, and you minimise cost by keeping the strong jobs' input to digests only.

Explain to Ido, in one line each, why each job and time exists. Cron day 0 is Sunday.

## 7. Step 5: Prove it works before going live

1. Ido presses **Run now** on `taskbot-digest`. Verify: digests updated, no GitHub writes, no approval prompt, no `kirocrew-*` call.
2. Ido presses **Run now** on `taskbot-sync` with a **dry-run** flag in the prompt (`DRY RUN: log what you would do, write nothing to GitHub`). Show Ido the would-be actions.
3. One real reversible write from a scheduled run: a comment on a test issue of Ido's. It must finish **without a pending approval**. If it stalls, stop and report: unattended actions won't work, and the fallback is Path 3 (Kiro CLI + Windows Task Scheduler) from the v2 runbook.
4. On Ido's OK, remove the dry-run flag. Go live.

## 8. How Ido uses it day to day (tell him this at the end)

- Open Crew, sign in. The brief arrives by itself within the hour: the **bell** (dashboard notifications) shows the job result, and the full brief is in `<WORKSPACE>\briefs\<today>.md`.
- Brief now: Schedule page → `taskbot-morning` → **Run now**.
- Questions, corrections, undo: open a normal Crew chat in `<WORKSPACE>` and say e.g. `[TASKBOT] undo the change to #123` or `answer: yes to question 2`. That chat follows the same skill files.
- Cost: each job result shows its credits; the weekly review totals them.

## 9. Report back

When done, update `logs\setup.md` and show Ido: what you kept, changed and removed; the job table; every check result; what's still unverified; and the estimated credits per day.

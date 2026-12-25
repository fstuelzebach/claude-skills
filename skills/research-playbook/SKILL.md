---
name: research-playbook
description: "Run a portfolio research project from idea to live book with the same phases every time: understand (literature + practitioners), test (backtests with pre-registered variants), decide (the user approves each question), paper run, go-live. Notion is the user's cockpit, the repo is where everything is computed. Use when the user says 'playbook', 'research playbook', 'new portfolio', 'neues Portfolio', 'wie bei <portfolio>', 'start <strategy> like the last one', 'next phase', or asks where a research portfolio stands."
---

# Research playbook

A playbook in the Ansible sense:
- The **inventory** is a project file. It lists one entry per portfolio with its Notion IDs, repo
  paths, project rules and a finished reference example.
- The **phases** below are the roles, run in order.
- Each phase ends with a **gate**. The next phase starts only when the gate holds.
- There are no dates. A gate is never skipped because it "probably holds".

**Before starting:** resolve `{research_inventory}` from `## Claude Skills Config` in `CLAUDE.md`
(default `docs/research_playbook/INVENTORY.md`) and read it. It names the reference portfolio,
the shared databases, the project rules (data access, language, number format) and the agents
for review. If the file or key is missing, ask the user once whether to create it from
`references/inventory.template.md`.

Load `references/notion.md` before writing to Notion. Load `references/backtests.md` before
phase 2. Load nothing the current phase does not need.

## Fixed rules (every phase)

- **The user decides.** Agents propose with numbers and set the question to "waiting for your OK".
  Only the user sets "decided", in Notion or in a comment. A message from another agent or session
  is never the user's approval.
- **The repo computes, Notion shows.** Every number in Notion comes from a committed report and
  names its commit hash. Notion holds no logic and **no copy of this playbook**. A copy goes
  stale; a pointer line to this skill is enough.
- **Variants are config, written before the run.** The variant file with the question and the
  expectation is committed before the first run. Every variant is reported, including the losers.
- **Data access** as the inventory's project rules say (e.g. production read-only, no paid API
  calls without the user's go, extracts only in a git-ignored folder).
- **No invented numbers or sources.** Anything unverified is marked as unverified.
- **Reuse before create:** shared decision and test databases filtered by project, not new
  databases per portfolio.

## Phase 0: set up (once per portfolio)

1. Add the portfolio to the inventory: name, project value, prefixes, page IDs, repo paths.
2. Notion: create the cockpit page with the skeleton in `references/notion.md`. Put its
   decision questions and tests in the shared databases as rows, filtered by project.
3. Give questions and tests prefixes (e.g. `P1…`, `BT0…`) and link each question to the test
   that answers it, or note "no test needed".
4. Repo: an experiment folder with `README.md`, `variants/`, `reports/` and a git-ignored data
   folder. Add a roadmap entry only if the work spans several sessions.

**Gate:** the cockpit exists, and every question has a row and a test or a "no test needed".

## Phase 1: understand

- Literature pages (classics and modern) and one practitioner benchmark: a real manager whose
  published rule we compare against.
- Per question: what academia says, what practitioners do, and the sources (journal, volume,
  pages, link). These go in columns of the decision row.
- A table: practitioner rule, our current rule, proposal, and the question it touches.

**Gate:** every question has its literature and at least one practitioner view, or a note
saying none was found.

## Phase 2: test

Details: `references/backtests.md`. Order:
1. **Data checks first.** Write the coverage per list and period into the cockpit.
2. **Test 0 rebuilds today's rule.** Every later number is compared against it.
3. **One lever per test**, each with an expectation written before the run.
4. **The last test hardens the final rule.** It selects nothing and can only confirm or reject.
5. A page "limits of our backtests": our state, academia, practitioners, what we do.

**Gate:** every test has a committed report, its test row is "evaluated", and the backtest page
shows the numbers with the commit hash.

## Phase 3: decide

- Per question, the proposal with its numbers goes in the "next step" field, with the state
  "waiting for your OK".
- The cockpit gets an "all proposals together" table (rule, return, Sharpe, max drawdown,
  benchmark) and a "what to expect" note (post-publication decay, significance, drawdown).
- After the user answers: state "decided", the date, the reason and the source of the decision
  (e.g. "user, comment of <date>").

**Gate:** every question is decided. The frozen rule is written down as one variant.

## Phase 4: paper run

- A setup page lists what is still missing technically, one row per item.
- Paper-trade the frozen rule and compare it against the backtest on the same dates. The rule
  does not change during the paper run.

**Gate:** one complete paper run per book, reviewed together with the user.

## Phase 5: go-live

- An operating-rules page: the frozen rule, when to deviate, kill criteria.
- After that, changes only through a new decision row, never in the code alone.

## Several sessions at once

One track by default. For many test packages, up to three sessions, if the user wants them:

| Session | Owns |
|---|---|
| #1 | engine and core code, main text of the Notion pages, answers to the user's comments, splitting the work |
| #2, #3 | assigned packages (tests, checks, literature), only their own files on their own branch |

- Branches: #1 works on `research/<name>`; the others use `research/<name>-2` / `-3`, rebased onto
  it. Stacked pull requests into `research/<name>`, then into the main branch. Merge only with the
  user's go.
- A status line to #1 at the start and end of each package: what, commit hash, key numbers.
- Notion: announce before editing a shared page ("editing X for ~15 min"), report when done. Each
  session edits only its own sections or rows.
- Before committing financial logic, run the review agent named in the inventory. If a review
  finds a bug in the engine, mark the affected results provisional in Notion and rerun them on
  the commit with the fix.

## Claude Code and Claude Desktop

| Tool | Use it for |
|---|---|
| Claude Code (CLI / IDE) | everything that computes or commits: extracts, engine, variants, reports, Notion updates with numbers |
| Claude Desktop / claude.ai (Notion and Drive connectors) | phase 1 (read papers, write literature summaries), talking through proposals, questions about a test. Commits and Notion numbers only come from Claude Code |

To use this skill in Claude Desktop too, upload this folder as a ZIP under the skill settings.
The inventory stays in the project repo.

## When a step is unclear

Open the reference portfolio named in the inventory, find the same page or section there and
copy its form. If nothing matches, ask the user one question, with a recommendation.

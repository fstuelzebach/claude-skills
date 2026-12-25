# Notion forms

Fetch the reference portfolio's pages (inventory) before writing, and copy their form.
These are the skeletons. Labels in the language the inventory sets.

## Cockpit page (one per portfolio)

1. **Goal:** one sentence: which books (e.g. one managed by hand, one automatic). Add: "No dates.
   A step starts when the one before is properly finished."
2. **1: Status:** a table `Step | State | Missing | Possible next` with the five phases
   (understand, test, decide, paper run, go-live). The current row in bold, with "👉 we are here".
3. **2: Decisions:**
   - an inline view of the shared decision database, filtered by project
   - an "all proposals together" table
   - the practitioner comparison table (`Point | Practitioner | Us today | Proposal | Question`)
4. **3: Data** (toggle): coverage per list and period, the most important weaknesses, links.
5. **4: Tasks:** a view of the task database. Done is ticked in one place only.
6. **5: Where is what** (toggle): `I want … | Page`.
7. Toggles: **"What to expect"** and **"Resources, repo, history"**. The history gets one line
   per day with a change.
8. Page property for a one-line status ("As of <date>: …").
9. First line of the page: a pointer to this playbook (skill `research-playbook`, phases 0–5).

## Backtest page (one per portfolio)

- **Progress table:**
  - columns: `Package | State | Window | Rule today | Best variant | Return | Sharpe | Max drawdown | Benchmark`
  - the State column reads "✅ #n (commit)" or "🔄 running"
- **Each test in detail:** one toggle per test, titled `<No> · <Title>`, with three parts:
  1. A `| Parameter | Value |` table: what changes, variants, window, data, costs, reliability.
  2. "**Result** (engine <hash>, report `reports/<x>.md`, after costs, Sharpe without the
     risk-free rate)". Then one table with one row per variant, plus comparison rows: the
     segment, everything equal-weighted, the benchmark.
  3. "**What it means:**" at most 4 short bullets, each with a number.
- **How we measure and when a variant wins:** the acceptance rules, see backtests.md.
- **Subpage "limits of our backtests":** `Limit | Our state | Academia | Practitioners | What we do`,
  then a numbered list of sources.

## Database rows

- **Decisions:**
  - Fields: question `<Prefix><n> · …?`; state (open / waiting for backtest / waiting for your OK
    / decided); next step (the proposal with numbers); reason and source (of the decision only).
  - Research fields: academia, practitioners, literature sources.
- **Tests:**
  - Fields: what is compared; the expectation, written before the run; the result; state
    (to build → … → evaluated); literature and practice.
  - Relation: the decision the test answers.

## Writing

- Plain language. No long sentences in table cells.
- At most 4 words for a variant name in summary tables.
- Number format as the inventory sets it (e.g. German "11,9 %", "−39 %").

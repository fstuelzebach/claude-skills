# Backtest method

## Setup

- **The engine** lives in the experiment folder:
  - loading and cleaning
  - a point-in-time panel whose cache key covers the data-check files
  - `run(panel, variant)` → returns, holdings, diagnostics
  - a runner: variant file → `reports/<test>.md`
- **Helpers worth keeping:** mixed books (fixed weights of two legs), random books (rule 3b), and a
  robustness script (3b, 3c, factors).
- **The variant file** `variants/<test>.toml`:
  - `[meta]` holds the question and the expectation, then `[panel]`, `[defaults]`, `[[variant]]`
  - committed **before** the run
  - variants run one after another; the data folder comes from an environment variable
- **A synthetic test for every new statistic.** Examples: OLS with Newey-West errors at 0 lags
  against White errors; the bootstrap's rejection rate under H0 near 5 %.

## Windows and coverage

- **Main window:** where the data holds up (e.g. at least 80 % of the universe covered per date).
- **Clean window:** where almost everything is covered.
- **Earlier periods:** a control only.
- Every report shows both windows.

## Acceptance rules: a variant wins only if all hold

| Rule | Check |
|---|---|
| 1 | Three by three phases: in each split, at least 2 of 3 phases beat the comparison set |
| 2 | The maximum drawdown is not much worse than the comparison set's |
| 3a | Neighbouring settings (e.g. 2.5 and 3.5 instead of 3.0) do not break down |
| 3b | It beats 95 % of 1,000 random books on return and on Sharpe. Same dates, number of names and costs. If the rule takes "every name that passes the filters", draw from the set before the filters and flag it |
| 3c | Block bootstrap (12-month blocks) of the monthly difference to today's rule and to the benchmark. Count the variants tried across all tests and give a Bonferroni/Holm note |

## Hardening: the last test

It runs on the frozen rule:
- a ladder that adds one lever at a time
- the neighbours
- three by three phases
- with and without January
- walk-forward
- stress cases: higher costs, delisting at −100 %, a different data basis
- random books and the bootstrap
- a factor regression on Ken French FF5 plus momentum, Newey-West with 6 lags, and SPY as a check
  that the method works

Put the factor files in the data folder and record their vintage in the report.

## Data quality before the first test

Deliver these as CSVs in the data-check folder, so the panel's cache key covers them:
- symbol and exit checks, with an exit reason for each departed name
- an FX table
- price flags: jump, crash, split signature, stale, zero price
- corporate actions, such as rebasing after spin-offs

## Non-equity strategies (e.g. trend following)

- **Prices instead of financial statements** (ETFs, futures). Phase 2 starts more simply: no
  publication lag, no restatements.
- Check instead:
  - history before an ETF launched (proxy indices)
  - dividends in the adjusted prices
  - FX
- **Test 0** is the simplest rule from the literature against holding the same instruments.
- **Rule 3b** uses random entry and exit dates with the same exposure instead of random stocks.
- **Extra checks:** behaviour in crises, and as an addition to the existing books.

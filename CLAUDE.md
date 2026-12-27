# CLAUDE.md — Who Profits If Humanoids Scale?

Public Streamlit app and short research note:
1. Which public companies supply the key parts of humanoid robots?
2. Do their stocks move abnormally around major humanoid announcements?

**A null result is a valid result. Never tune the analysis to get a significant one.**
Deadline: working version live by 15 Jan 2027. If behind, cut features, never correctness.

## Working style
- Claude writes the code. After each change, walk Camilia through what it does and why, step by step,
  then have Camilia explain it back. Correct gaps before moving on.
- Development happens on macOS with VS Code, Python 3.14 and GitHub.

## How to work
- Small changes. Run the code before saying it works, and show the actual output.
- Comment on *why*, not just what. Use R comparisons when they help.
- Suggest a Git commit at each working milestone.
- Log key choices in DECISIONS.md (choice, alternatives, reason, date).
- Push back on anything statistically weak, misleading or out of scope.
- Suggest a tech change only if it makes the project simpler or more reliable.
- Phases: 0 Plan → 1 Data → 2 Analysis → 3 App → 4 Launch → 5 Agent (after launch only).
  **Stop for approval after each phase.** Then explain in plain English what was built and why,
  ask 3 interview-style questions and correct the answers.

## Stack
Python, pandas, statsmodels, Plotly, Streamlit, pytest. CSVs in `data/` are the database.
yfinance only inside `src/prices.py`; cache prices locally, handle missing data and throttling.
The deployed app reads committed `results/` files and does not call Yahoo.
GitHub + Streamlit Community Cloud. Claude API and GitHub Actions in Phase 5 only.

## Out of scope
Buy/sell signals, price predictions, portfolio advice, user accounts, intraday data, paid data.

## Data integrity (non-negotiable)
- Never invent a company relationship, event, date, ticker, number or URL.
- Every link and event needs a source you actually opened. If you can't open one, leave the field blank and flag it.
- Source preference: filings and press releases > news > blogs.
- Keep "confirmed humanoid supplier" separate from "makes a part humanoids could use" and from "speculative".
- Camilia approves every row. New rows enter as `status=pending`. Nothing unapproved enters the analysis.
- Public information only. If Camilia shares something that sounds confidential (especially about Hexagon), stop and give a warning.

## Scope decisions (27 Dec)
- Markets: include non-US suppliers (Japan, China/HK, Korea, Europe). Drop any company whose price or benchmark data fails the coverage check.
- Events: industry-wide humanoid announcements only (launches, major demos, funding). No supplier-specific news.
- v1 data updates are manual: run the analysis locally, review, commit. Streamlit redeploys on push.

## Event study rules
- Event selection rules are written in METHODS.md **before** looking at any price data, and are not changed after.
- Adjusted daily closes; market model against a suitable local benchmark.
- Estimation window: trading days −120 to −21. Main window: −1 to +1. Robustness: −3 to +3.
- Day 0 = first trading day the exchange could react. Handle time zones, after-hours news and holidays explicitly, with tests.
- Report AAR and CAR, confidence intervals and sample sizes.
- Flag earnings and other overlapping news. Show results with and without them.
- Address cross-correlation (several companies, one event), overlapping windows and multiple testing.
- Placebo test on random non-event dates. Synthetic test with a known answer.
- Discuss small sample, selection bias, and why this does not prove causation.

## Design
Clean, editorial, understandable by a non-expert in 30 seconds. One accent color, accessible contrast, works on a phone.
Every chart title states its takeaway and shows source and date.
Propose 2 visual directions and let Camilia choose before building pages.

Required on the app:
- "Educational research, not investment advice."
- "The author previously interned at Hexagon, a company covered in this project."

## Secrets
API keys live in environment variables only, never in Git. `.gitignore` is set up before anything else is committed.

## Definition of done
Public link works on a phone · every link and approved event has a working source ·
tests pass · a stranger can run it from the README · Camilia can explain the method, limits and result without notes.

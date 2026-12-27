# Decisions log

Each entry records what we chose, what else we considered and why. Newest entries go at the bottom.

## 1. The live app never calls Yahoo (27 Dec 2026)
- **Choice:** download prices on a laptop, run the analysis there, and commit only the small `results/` files that the app reads.
- **Alternative:** fetch prices live inside the app, with caching.
- **Why:** Yahoo throttles heavy users, and a shared cloud server is more likely to be blocked than a laptop. This also keeps raw Yahoo prices out of a public repo.
- **Cost:** updating the results is a manual step (run, check, commit).

## 2. Include non-US suppliers (27 Dec 2026)
- **Choice:** cover Japan, China/Hong Kong, Korea and Europe as well as the US. Drop any company whose price or benchmark data fails the coverage check.
- **Alternative:** US-listed companies only.
- **Why:** many makers of robot parts are listed outside the US.
- **Cost:** time zones and holidays need careful handling when we set day 0.

## 3. Industry-wide events only (27 Dec 2026)
- **Choice:** count humanoid product launches, major demos and funding rounds.
- **Alternative:** also count supplier news, such as contract wins.
- **Why:** supplier news mixes the humanoid effect with news about that one company.
- **Cost:** fewer candidate events.

## 4. Python 3.14 (27 Dec 2026)
- **Choice:** Python 3.14, with exact package versions in `requirements.txt`.
- **Alternative:** Python 3.12, as first planned.
- **Why:** python.org's last macOS installer for 3.12 dates from April 2025. 3.14 still gets regular installers, and all our packages install and run on it.

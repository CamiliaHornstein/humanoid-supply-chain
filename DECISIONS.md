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

## 5. "Major" means two of four named outlets covered it (27 Dec 2026)
- **Choice:** an event counts only if at least two of Bloomberg, CNBC, TechCrunch and SCMP ran their own article within 3 days. Articles mainly about share prices don't count.
- **Alternative:** decide case by case which announcements feel important.
- **Why:** anyone can repeat the check, and it doesn't depend on whether stocks moved.
- **Cost:** it misses events that only local-language media covered.

## 6. Use the official announcement date and flag leaks (27 Dec 2026)
- **Choice:** day 0 comes from the official announcement. Events reported earlier by the press are flagged, and results are shown with and without them.
- **Alternative:** use the date of the first press report.
- **Why:** the official date is clear and has a source. The first rumour is hard to find reliably.
- **Cost:** for leaked events, part of the price reaction may come before our window.

## 7. Leave a company out of events that name it (27 Dec 2026)
- **Choice:** the announcer, investors and named suppliers or partners are left out of that event's average. The average with them included is also reported.
- **Alternative:** include every company in every event.
- **Why:** for a named company this is news about that company, which is what decision 3 keeps out.
- **Cost:** some events have fewer companies, and any effect on named suppliers is outside the main test.

## 8. Private funding rounds only, not stock market listings (27 Dec 2026)
- **Choice:** private rounds of at least US$100 million count. Listings of humanoid makers don't.
- **Alternative:** count listings too.
- **Why:** a listing has many news dates (filing, approval, pricing, first trading day), so there is no single clear day 0.
- **Cost:** we leave out some of the sector's biggest financial news.

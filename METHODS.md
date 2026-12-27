# Methods

**Status: draft, waiting for Camilia's approval. The rules are frozen on the day they are merged into `main`.**

This part covers how events are chosen and dated. It is written before anyone downloads a price,
so the events can't be picked because the stocks moved. The rest of the method (market model,
tests, placebo) is added in Phase 2.

## 1. Event selection rules

### 1.1 What counts as an event

An event is an announcement about **humanoid robots themselves**. A humanoid here is a general-purpose
robot with an upper body and two arms that its maker calls a humanoid. Legs or wheels are both fine.

| `event_type` | Counts | Does not count |
|---|---|---|
| `launch` | The first public showing (photos, video or in person) of a real robot that is a new model or a new numbered generation | Concept art, teasers, price changes, colours, software updates |
| `demo` | Humanoids performing in front of an in-person audience, at an event run by a maker or by someone else | Demos that exist only as an online video |
| `funding` | A private funding round of at least US$100 million for a company whose main product is humanoid robots | Rumoured rounds, debt, grants, acquisitions, stock market listings |

These never count, even if they are big news:
- supplier news, such as contract wins, orders or capacity plans
- production targets, forecasts and interviews
- anything first disclosed in a company's quarterly results
- general AI or robotics news where humanoids are not the main subject

### 1.2 Dates covered

Announcements from **1 January 2022 to 30 November 2026**.
- The start means that even the first event's estimation window (about six months) falls after the 2020 COVID crash.
- The end leaves enough trading days after the last event to fill the longest window (+3 days).

### 1.3 What counts as "major"

At least **two of these four outlets** ran their own article on it within 3 calendar days of the announcement:
**Bloomberg, CNBC, TechCrunch, South China Morning Post (SCMP).**

- The headline has to be about the humanoid, its maker or the event.
- Two copies of the same agency story count once.
- **An article mainly about share prices does not count.** Otherwise we would be choosing events because stocks moved.

We chose these four because they cover business and technology in the US and China, and our search tool can
search each one. Reuters and AP would be on the list, but our tool can't search them, so we couldn't check
every candidate the same way.

### 1.4 How we search

The same steps for every year, so no period gets special attention:
1. For each year from 2022 to 2026, search each of the four outlets, plus The Robot Report and IEEE Spectrum, for
   `humanoid robot unveiled`, `humanoid robot live demonstration` and `humanoid robot funding round`, adding the year.
   Read the first 10 results of each search.
2. For every humanoid maker found in step 1, search its name plus `humanoid` in the four outlets, and check its newsroom.
3. Never put words about shares, stocks or markets in a search.
4. Record every candidate that fits 1.1 and 1.2 in `data/events.csv`. Candidates that fail a later rule stay in the
   file as `rejected`, with the reason in `notes`, so anyone can check what was left out.

The Robot Report and IEEE Spectrum help us find events. They don't count towards "major", because they cover almost
every robot.

### 1.5 From candidates to the final list

Apply in this order:
1. **Same story, one event.** Several announcements at one show or on one day become one event.
2. **Spacing.** Go through the events by date. Keep an event only if it is at least 4 weekdays after the last one
   kept (weekend announcements count as the Monday). This stops two events from sharing a −1 to +1 window. The earlier event always
   wins, even if the later one is bigger, so nobody has to judge which matters more.
3. **At most 30 events.** If more remain, keep those covered by the most of the four outlets. If there is a tie for the
   last places, draw at random with seed 2027 from the tied events sorted by date.
4. **Camilia approves or rejects each event.** A rejection must name the rule the event breaks.

If fewer than 30 qualify, we use what we have and report that number. **We do not loosen a rule to reach 30.**
Collection closes on 4 January 2027.

### 1.6 Sources

- Every event needs a source we actually opened. The order of preference is the maker's or organiser's own
  announcement, then news. If none can be opened, the event stays out.
- `source_url` holds the main source. The links to the outlet articles that make it "major" go in `notes`.

## 2. Dating the event

### 2.1 Announcement time

- Use the time of the **official announcement**. For a live demo, use its start time. For an event lasting several days, use the first day.
- Fill in `time_if_known` only if a source states the time.
- If the time is unknown, assume 09:00 local time where the announcement was made, and flag it `time_unknown`.
  Press releases usually come out in the morning. The −1 to +1 window absorbs an error of one trading day.

### 2.2 Day 0 on each exchange

Day 0 is the first trading day whose **closing price** could reflect the news:
1. Convert the announcement time to the exchange's local time.
2. If that is a trading day and the time is before the official close, day 0 is that day.
3. Otherwise, day 0 is the exchange's next trading day.

So one event can have different day 0 dates in different countries. These examples only show the date rule.
They have not been screened as events yet.

| Announcement | Exchange | Local time there | Day 0 |
|---|---|---|---|
| [Hexagon launches AEON](https://hexagon.com/company/newsroom/press-releases/2025/hexagon-launches-aeon-a-humanoid-built-for-industry), Tue 17 Jun 2025, 17:00 Stockholm | Stockholm ([closes 17:30](https://www.nasdaq.com/european-market-activity/trading-hours)) | Tue 17:00 | Tue 17 Jun |
| | Tokyo | Wed 00:00 | Wed 18 Jun |
| [Beijing humanoid half-marathon](https://english.beijing.gov.cn/latest/news/202504/t20250421_4070140.html), Sat 19 Apr 2025 | Tokyo | Saturday | Mon 21 Apr |
| | Frankfurt ([closed on Easter Monday](https://www.cashmarket.deutsche-boerse.com/resource/blob/4064968/4079a2d5a9fec324905942b807b398ed/data/xetra-trading-calendar-2025.pdf)) | Saturday | Tue 22 Apr |

### 2.3 If the news was already out

Sometimes the press reports the news before the official announcement. For example, Figure confirmed its $675 million round on
29 February 2024, and [the article about it](https://www.therobotreport.com/figure-ai-raises-675m-to-commercialize-humanoids/)
says reports had leaked the week before. Prices may then have moved early.

We keep the official date and flag the event `leaked` if one of the four outlets reported the main facts at least one
trading day earlier. Results are shown with and without leaked events.

## 3. Companies and other news inside an event

- **Companies named in the announcement.** If a company in our sample made the announcement, invested in the round, or is
  named in it as a supplier or partner, it is left out of that event's average. For that company the news is company news,
  not industry news. Its own return is still shown, clearly marked, and we also report the average with it included.
- **Earnings.** If a company reports earnings from day −1 to day +1, that company and event pair is flagged `earnings`. We check every
  pair, not just the ones with large moves. Results are shown with and without flagged pairs.
- **Mixed news.** If the same announcement also contains other major news (for example, a new car), the event is flagged
  `mixed_news`. Results are shown with and without these events.
- **Overlap that remains.** Holidays can still push two events onto nearby trading days on one exchange. If two −1 to +1
  windows overlap for a company, that company is dropped from the later event. Overlaps in the wider −3 to +3 check are flagged.

## 4. The one main test

Decided now, so it can't be chosen after seeing the results:

> For each event, average the cumulative abnormal return from day −1 to day +1 across our companies, with equal weights.
> Is the mean of those event averages different from zero?

Every event counts once, however many companies are in it, because companies reacting to the same news are not
independent observations ([Kolari and Pynnönen, 2010](https://ideas.repec.org/a/oup/rfinst/v23y2010i11p3996-4025.html)).
Every other result is labelled exploratory.

## 5. Limits of these rules

- **We did not choose events blind.** Claude drafted the rules and will search for events. Its training data may include news about how
  some stocks reacted, and humanoid news is easier to recognise as "major" in hindsight. Fixed rules reduce this problem but don't remove it.
- **What we had seen when writing this.** No price data was downloaded. One search result headline, about Tesla's
  October 2024 event, said that Tesla's own stock opened lower.
- **Coverage bias.** Four English-language outlets will miss some events, especially in Japan and Korea. Media interest also
  grew over time, so later years will probably have more events.
- **Round numbers.** The US$100 million, two-outlet and 30-event cut-offs are judgement calls. They are fixed so they can't be adjusted later.

## 6. Changing a rule after the freeze

We only change a rule if it can't be applied as written. The change, the date, the reason and whether prices had
been seen by then go in `DECISIONS.md`, and the results page says so.

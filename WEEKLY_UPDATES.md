# Weekly updates

A short brief every Monday on what a month as a Turkish student in Italy costs in euros and in lira, written
from that week's data refresh. Newest first.

**How it is made.** After the weekly data refresh, a Claude Code routine writes the brief from a fact sheet that
is generated from the dbt marts ([`src/brief_facts.py`](src/brief_facts.py)), following
[`docs/weekly_brief.md`](docs/weekly_brief.md). Before anything is published,
[`src/guardrail.py`](src/guardrail.py) checks that every number in the text exists in the fact sheet (rounding
only) and is cited with the fact it comes from; a draft that fails is not published. Each entry links to the
exact fact sheet and the structured brief it was checked against. Descriptive only, not financial advice.

| Week of | Headline |
|---|---|
| [2026-12-14](#2026-12-14) | Euro edges up against the lira; student month holds at 860 euros |
| [2026-12-07](#2026-12-07) | Euro slips against the lira; a student month stays 860 euros |
| [2026-11-30](#2026-11-30) | Euro edges up against the lira; student month still 860 euros |
| [2026-11-23](#2026-11-23) | New October prices put a student month in Italy at 860 euros |
| [2026-11-16](#2026-11-16) | Euro eases to 55.67 lira; Italian student month stays 854 euros |
| [2026-11-09](#2026-11-09) | Euro reaches 56 lira; a month in Italy still 854 euros |
| [2026-11-02](#2026-11-02) | Euro edges up to 55.8 lira; a month in Italy: 854 euros |
| [2026-10-26](#2026-10-26) | Euro steady near 55.7 lira; a month in Italy costs 854 euros |
| [2026-10-22](#2026-10-22) | A month in Italy: 854 euros, or 47,834 lira |

---

<a id="2026-12-14"></a>
## 2026-12-14: Euro edges up against the lira; student month holds at 860 euros

*Consumer prices up to October 2026, exchange rate up to 11 December 2026.*

October 2026 is still the latest month with consumer prices, so the budget has not moved. A student month in Italy costs 860 euros, 3.5 % more than in October 2025: 470 euros for rent, 284 for food and 106 for other spending, with local transport free in Piedmont for students under 26. Converted at October's average of 55.42 lira per euro, that is 47,663 lira, 17.8 % more over a year.

The euro gained a little ground this week. The ECB reference rate on 11 December 2026 was 55.41 lira per euro, up 0.59 % from 55.08 a week earlier. Over 30 days the rate is down 0.86 %, and over 365 days it is up 10.99 %. At the latest rate, 1,000 lira buys 18.05 euros.

For families earning in lira, the real picture is unchanged. Turkish consumer prices rose 29.7 % over a year against 5.6 % in Italy. Adjusted for Turkish inflation, the month is worth 33,859 lira at 2025 prices, down 9.2 % from 37,290 a year earlier. The real EUR/TRY index is 93.4, below its 2025 level of 100, meaning Italy is cheaper for lira earners than in 2025.

<sub>33 numbers checked against the fact sheet: [`2026-12-14.facts.json`](reports/briefs/2026-12-14.facts.json) · structured brief: [`2026-12-14.brief.json`](reports/briefs/2026-12-14.brief.json)</sub>

---

<a id="2026-12-07"></a>
## 2026-12-07: Euro slips against the lira; a student month stays 860 euros

*Consumer prices up to October 2026, exchange rate up to 4 December 2026.*

Consumer prices still end in October 2026, so the budget is unchanged. A month as a student in Italy costs 860 euros, 3.5 % more than in October 2025. Rent takes 470 euros, food 284 and other spending 106; local transport is free in Piedmont for students under 26. At October's average of 55.42 lira per euro, the month costs 47,663 lira, up 17.8 % over a year.

The euro slipped against the lira this week. The ECB reference rate on 4 December 2026 was 55.08 lira per euro, 1.02 % below 55.65 a week earlier. Over 30 days the rate fell 2.27 %, while over 365 days it is up 11.23 %. At the latest rate, 1,000 lira buys 18.15 euros.

In real terms the picture holds. Turkish consumer prices are up 29.7 % over a year, Italian ones 5.6 %. Adjusted for Turkish inflation, the budget is worth 33,859 lira at 2025 prices, 9.2 % less than the 37,290 of a year before. The real EUR/TRY index stands at 93.4 against a 2025 base of 100, so Italy is cheaper for lira earners than in 2025.

<sub>33 numbers checked against the fact sheet: [`2026-12-07.facts.json`](reports/briefs/2026-12-07.facts.json) · structured brief: [`2026-12-07.brief.json`](reports/briefs/2026-12-07.brief.json)</sub>

---

<a id="2026-11-30"></a>
## 2026-11-30: Euro edges up against the lira; student month still 860 euros

*Consumer prices up to October 2026, exchange rate up to 27 November 2026.*

No new consumer prices arrived this week, so the budget still rests on October 2026 data. A month as a student in Italy costs 860 euros, up 3.5 % on October 2025. Rent takes 470 euros, food 284 and other spending 106; local transport is free in Piedmont for students under 26. At October's average of 55.42 lira per euro, the month costs 47,663 lira, 17.8 % more than a year earlier.

The euro edged up against the lira. The ECB reference rate on 27 November 2026 was 55.65 lira per euro, 0.12 % above 55.58 a week before. Over 30 days the rate rose 0.29 %, and over 365 days 13.2 %. At the latest rate, 1,000 lira buys 17.97 euros.

In real terms the picture is unchanged. Turkish consumer prices are up 29.7 % over a year, Italian ones 5.6 %. Deflated by Turkish inflation, the budget equals 33,859 lira at 2025 prices, down 9.2 % from 37,290 a year before. The real EUR/TRY index stands at 93.4 against a 2025 base of 100, so Italy is cheaper for lira earners than in 2025.

<sub>33 numbers checked against the fact sheet: [`2026-11-30.facts.json`](reports/briefs/2026-11-30.facts.json) · structured brief: [`2026-11-30.brief.json`](reports/briefs/2026-11-30.brief.json)</sub>

---

<a id="2026-11-23"></a>
## 2026-11-23: New October prices put a student month in Italy at 860 euros

*Consumer prices up to October 2026, exchange rate up to 20 November 2026.*

October 2026 prices are now in. A student month in Italy costs 860 euros, 3.5 % more than in October 2025: 470 euros of rent, 284 of food and 106 of other spending, with local transport free for students under 26 in Piedmont. At October's average rate of 55.42 lira per euro, that is 47,663 lira, a rise of 17.8 % over a year.

The exchange rate barely moved this week. The ECB reference rate was 55.58 lira per euro on 20 November 2026, down 0.16 % from 55.67 a week earlier. It is down 0.26 % over 30 days and up 13.9 % over 365 days. At the latest rate, 1,000 lira buys 17.99 euros.

Italian consumer prices rose 5.6 % over a year and Turkish ones 29.7 %. Adjusted for Turkish inflation, the budget is 33,859 lira in 2025 prices, against 37,290 a year earlier, a fall of 9.2 %. The real EUR/TRY index is 93.4, below its 2025 base of 100: relative to prices in both countries, Italy is cheaper for lira earners than in 2025.

<sub>33 numbers checked against the fact sheet: [`2026-11-23.facts.json`](reports/briefs/2026-11-23.facts.json) · structured brief: [`2026-11-23.brief.json`](reports/briefs/2026-11-23.brief.json)</sub>

---

<a id="2026-11-16"></a>
## 2026-11-16: Euro eases to 55.67 lira; Italian student month stays 854 euros

*Consumer prices up to September 2026, exchange rate up to 13 November 2026.*

Italian price data again end in September 2026, so the budget itself has not moved. A student month in Turin costs 854 euros, 2.9 % above September 2025, made up of 468 euros of rent, 281 of food and 105 of other spending; local transport is free for students under 26 in Piedmont. Converted at September's average rate of 56.01 lira per euro, the month costs 47,834 lira, a rise of 18.9 % over a year.

The exchange rate moved the other way this week. The ECB reference rate was 55.67 lira per euro on 13 November 2026, down 0.59 % from 56 a week earlier. Over 30 days the euro is still up 0.68 %, and over 365 days 13.4 %. At the latest rate, 1,000 lira buys 17.96 euros.

Turkish consumer prices rose 29.7 % over a year, Italian ones 4.2 %. Measured in 2025 lira, after adjusting for Turkish inflation, the budget is 34,854 lira against 38,035 a year earlier, a fall of 8.4 %. The real EUR/TRY index stands at 95.6, under its 2025 base of 100: in real terms, Italy costs lira earners less than it did in 2025.

<sub>34 numbers checked against the fact sheet: [`2026-11-16.facts.json`](reports/briefs/2026-11-16.facts.json) · structured brief: [`2026-11-16.brief.json`](reports/briefs/2026-11-16.brief.json)</sub>

---

<a id="2026-11-09"></a>
## 2026-11-09: Euro reaches 56 lira; a month in Italy still 854 euros

*Consumer prices up to September 2026, exchange rate up to 6 November 2026.*

With Italian price data still ending in September 2026, the monthly budget is unchanged from last week. A student month in Turin comes to 854 euros, up 2.9 % on September 2025: 468 euros for rent, 281 for food and 105 for other spending, with local transport free for students under 26 in Piedmont. At September's average of 56.01 lira per euro, that is 47,834 lira, 18.9 % more over a year.

On 6 November 2026 the ECB reference rate stood at 56 lira per euro, against 55.8 a week before. The euro gained 0.35 % over the week, 1.84 % over 30 days and 15.3 % over 365 days. At this rate, 1,000 lira buys 17.86 euros.

Prices in Turkey rose 29.7 % over a year, compared with 4.2 % in Italy. Adjusted for Turkish inflation and expressed in 2025 lira, the budget dropped 8.4 %, to 34,854 from 38,035. The real EUR/TRY index is 95.6, below its 2025 level of 100, so for families earning in lira Italy is cheaper in real terms than in 2025.

<sub>34 numbers checked against the fact sheet: [`2026-11-09.facts.json`](reports/briefs/2026-11-09.facts.json) · structured brief: [`2026-11-09.brief.json`](reports/briefs/2026-11-09.brief.json)</sub>

---

<a id="2026-11-02"></a>
## 2026-11-02: Euro edges up to 55.8 lira; a month in Italy: 854 euros

*Consumer prices up to September 2026, exchange rate up to 30 October 2026.*

Italian consumer prices are still published only up to September 2026, so the budget has not moved since last week. A month as a student in Turin costs 854 euros, 2.9 % more than in September 2025. Rent takes 468 euros and food 281 euros, while local transport is free for students under 26 in Piedmont. Converted at September's average rate of 56.01 lira per euro, the budget is 47,834 lira, 18.9 % more over a year.

The latest ECB reference rate, for 30 October 2026, was 55.8 lira per euro, up from 55.67 a week earlier. That is a rise of 0.23 % over the week and 0.25 % over 30 days; over 365 days the euro has gained 15.1 % against the lira. At the latest rate, 1,000 lira buys 17.92 euros.

Turkish consumer prices rose 29.7 % over a year, against 4.2 % in Italy. Measured in 2025 lira, the budget fell 8.4 %, from 38,035 to 34,854. The real EUR/TRY index stands at 95.6, under its 2025 level of 100, so in real terms Italy is cheaper for lira earners than in 2025.

<sub>33 numbers checked against the fact sheet: [`2026-11-02.facts.json`](reports/briefs/2026-11-02.facts.json) · structured brief: [`2026-11-02.brief.json`](reports/briefs/2026-11-02.brief.json)</sub>

---

<a id="2026-10-26"></a>
## 2026-10-26: Euro steady near 55.7 lira; a month in Italy costs 854 euros

*Consumer prices up to September 2026, exchange rate up to 23 October 2026.*

Italian price data still end in September 2026, so the budget is the same as last week. A month as a student in Turin costs 854 euros, 2.9 % more than a year earlier, with rent at 468 euros and food at 281 euros. At September's average of 56.01 lira per euro that comes to 47,834 lira, up 18.9 % over a year.

The latest ECB rate, for 23 October 2026, was 55.67 lira per euro, against 55.73 a week before. That is a dip of 0.1 % over the week and 0.1 % over 30 days, while over 365 days the euro is up 14.1 %. At the latest rate, 1,000 lira buys 17.96 euros.

Turkish consumer prices rose 29.7 % over a year, faster than the euro. Measured in 2025 lira, the budget fell 8.4 %, from 38,035 to 34,854. The real EUR/TRY index is 95.6, below its 2025 level of 100.

<sub>29 numbers checked against the fact sheet: [`2026-10-26.facts.json`](reports/briefs/2026-10-26.facts.json) · structured brief: [`2026-10-26.brief.json`](reports/briefs/2026-10-26.brief.json)</sub>

---

<a id="2026-10-22"></a>
## 2026-10-22: A month in Italy: 854 euros, or 47,834 lira

*Consumer prices up to September 2026, exchange rate up to 21 October 2026.*

In September 2026 the reference student budget in Turin came to 854 euros a month, 2.9 % more than a year earlier. At that month's average rate of 56.01 lira per euro it cost 47,834 lira, up 18.9 % from 40,237 lira in September 2025. Rent is the largest item at 468 euros, while local transport is free for students under 26.

The euro moved little against the lira this week. The latest ECB rate, on 21 October 2026, was 55.72 lira: 0.8 % above a week earlier and 0.6 % below its level 30 days ago. Over 365 days the euro has gained 14.4 %.

For a family whose income keeps pace with Turkish prices, the picture is better than the nominal figures suggest. Turkish consumer prices rose 29.7 % over a year, faster than the euro, so measured in 2025 lira the budget fell from 38,035 to 34,854, a drop of 8.4 %. The real EUR/TRY index stands at 95.6, below its 2025 level of 100.

<sub>28 numbers checked against the fact sheet: [`2026-10-22.facts.json`](reports/briefs/2026-10-22.facts.json) · structured brief: [`2026-10-22.brief.json`](reports/briefs/2026-10-22.brief.json)</sub>

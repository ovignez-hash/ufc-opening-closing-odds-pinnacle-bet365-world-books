# UFC Opening & Closing Odds — Pinnacle, bet365 & 6 World Books (free sample)

**20 fights from 2021–2026**, cut from the full file: the same 103 columns, the rows copied byte for byte, and the Pinnacle props of the same fights. Only the number of fights differs.

| File | Content |
|---|---|
| `UFC_World_Opening_Closing_Odds_2021-2026_SAMPLE.csv` | 20 fights, 103 columns, semicolon-separated, UTF-8 with BOM |
| `UFC_World_Props_Opening_Closing_2025-2026_SAMPLE.csv` | 236 prop rows of the same fights, 13 columns |

832 prices in this sample, each with the time it was recorded. Prices are decimal odds.

## The 20 fights

| Date | Fight | Why it is here | Result | Books, closing / opening ML | Prop rows |
|---|---|---|---|---:|---:|
| 16 Jan 2021 | Jacob Kilburn vs Austin Lingo | first fight of the file, 16 January 2021 | Austin Lingo, U-DEC R3 | 1 / 1 | 0 |
| 10 Jul 2021 | Dustin Poirier vs Conor McGregor | UFC 264 McGregor trilogy, doctor's stoppage in round 1 | Dustin Poirier, TKO (doctor) R1 | 1 / 1 | 0 |
| 2 Jul 2022 | Alexander Volkanovski vs Max Holloway | UFC 276 featherweight title | Alexander Volkanovski, U-DEC R5 | 1 / 1 | 0 |
| 12 Nov 2022 | Israel Adesanya vs Alex Pereira | UFC 281 middleweight title, KO/TKO in round 5 | Alex Pereira, KO/TKO R5 | 1 / 1 | 0 |
| 8 Apr 2023 | Alex Pereira vs Israel Adesanya | UFC 287 main event, first event with bet365 (April 2023) | Israel Adesanya, KO/TKO R2 | 2 / 1 | 0 |
| 21 Oct 2023 | Islam Makhachev vs Alexander Volkanovski | UFC 294 lightweight title, KO/TKO in round 1 | Islam Makhachev, KO/TKO R1 | 2 / 2 | 0 |
| 1 Jun 2024 | Islam Makhachev vs Dustin Poirier | UFC 302 lightweight title | Islam Makhachev, SUB R5 | 2 / 2 | 0 |
| 26 Oct 2024 | Ilia Topuria vs Max Holloway | UFC 308 featherweight title | Ilia Topuria, KO/TKO R3 | 2 / 2 | 0 |
| 28 Jun 2025 | Ilia Topuria vs Charles Oliveira | UFC 317 lightweight title | Ilia Topuria, KO/TKO R1 | 2 / 2 | 0 |
| 27 Sep 2025 | Carlos Ulberg vs Dominick Reyes | first event with Pinnacle's yes/no props, September 2025 | Carlos Ulberg, KO/TKO R1 | 2 / 2 | 22 |
| 15 Nov 2025 | Jack Della Maddalena vs Islam Makhachev | UFC 322 welterweight title | Islam Makhachev, U-DEC R5 | 2 / 2 | 0 |
| 11 Jul 2026 | Conor McGregor vs Max Holloway | UFC 329, Pinnacle only | Max Holloway, KO/TKO R1 | 1 / 1 | 26 |
| 18 Jul 2026 | Dricus Du Plessis vs Kamaru Usman | first event with SBOBET, July 2026 | Dricus Du Plessis, U-DEC R5 | 3 / 3 | 26 |
| 19 Sep 2026 | Gable Steveson vs Sean Sharaf | first 1xBet closing price, September 2026 | Sean Sharaf, KO/TKO R1 | 4 / 6 | 18 |
| 19 Sep 2026 | Joshua Van vs Alexandre Pantoja | UFC 331 flyweight title, first event with Betway and Betfair Exchange | Joshua Van, U-DEC R5 | 5 / 6 | 26 |
| 26 Sep 2026 | John Castaneda vs Alatengheili | first William Hill closing price, September 2026 | Alatengheili, S-DEC R3 | 5 / 5 | 22 |
| 17 Oct 2026 | Melissa Croden vs Chelsea Chandler | first bwin closing price, October 2026 | Chelsea Chandler, SUB R1 | 4 / 7 | 22 |
| 24 Oct 2026 | Petr Yan vs Merab Dvalishvili | UFC 333 bantamweight title, 7 books | Petr Yan, U-DEC R5 | 7 / 7 | 26 |
| 14 Nov 2026 | Uroš Medić vs Kevin Holland | a draw, 8 books at the close | Draw | 8 / 6 | 22 |
| 21 Nov 2026 | Jiří Procházka vs Navajo Stirling | last fight of the file, 21 November 2026 | Navajo Stirling, KO/TKO R2 | 1 / 1 | 26 |

*Books*: out of 8, the books with a closing / opening moneyline on that fight.

## Licence

Sample: free to explore and evaluate.
Full product: single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**This public sample is free. If you are evaluating a purchase, a short tailored sample is also free once we have agreed on the scope and the price: up to 25 fights, from a list of your choice or picked at random by me within the scope you describe.**

Questions: contact@oliviersportsdata.com

---

# README of the full product


One row per fight. 3,096 UFC fights of 253 events, from 2021-01-16 to 2026-11-21: every fight that took place in that period. Prices are decimal odds.

For every book and every market, the opening price and the closing price where they exist, each with the time it was recorded. A second table holds Pinnacle's yes/no props from September 2025.

| | |
|---|---|
| Fights | 3,096 |
| Events | 253 |
| Period | 2021-01-16 to 2026-11-21 |
| Books | Pinnacle · bet365 · William Hill · bwin · Betway · Betfair Exchange · SBOBET · 1xBet |
| Markets | Moneyline (all books) · Total rounds (Pinnacle, bet365, Betway, 1xBet) |
| Props | Pinnacle yes/no props on the method, the distance and the rounds, from September 2025 |
| Prices | 55,056 |
| Files | `UFC_World_Opening_Closing_Odds_2021-2026.csv` / `.xlsx` (103 columns) and `UFC_World_Props_Opening_Closing_2025-2026.csv` / `.xlsx` (10,110 rows) |

`fight_id`, `fighter_1_id` and `fighter_2_id` are the same keys as in our UFC Stats & Game Info file: join the two on `fight_id` for the full fight statistics. The Pinnacle prices are the same as in our UFC US books file, where they are written as American odds.

```python
import pandas as pd
odds = pd.read_csv("UFC_World_Opening_Closing_Odds_2021-2026.csv", sep=";")
props = pd.read_csv("UFC_World_Props_Opening_Closing_2025-2026.csv", sep=";")
```

## Fights

| Year | Events | Fights |
|---|---:|---:|
| 2021 | 43 | 509 |
| 2022 | 42 | 511 |
| 2023 | 43 | 520 |
| 2024 | 42 | 517 |
| 2025 | 42 | 520 |
| 2026 | 41 | 519 |

No Dana White's Contender Series and no Road to UFC tournament nights; cancelled bouts are not in the file.

## Columns

**Fight — 23 columns**

`fight_id`, `event_id`, `event_name`, `event_date`, `bout_order`, `card_segment`, `card_segment_start_utc`, `main_event`, `weight_class`, `gender`, `title_fight`, `title_type`, `scheduled_rounds`, `fighter_1_id`, `fighter_1`, `fighter_2_id`, `fighter_2`, `result_1`, `result_2`, `winner`, `method`, `end_round`, `end_time`

`fighter_1` / `fighter_2`: the same order in all our UFC files. `result_1`, `result_2`: W, L, D (draw) or NC (no contest). `card_segment_start_utc` is the start of that part of the card (Early Prelims, Prelims, Main Card), not the start of the fight.

**Odds — for each book, the moneyline (6 columns), then the total rounds (8 columns) for the books that price it**, opening first, then closing:

```
{book}_ml_f1_open        {book}_ml_f1_close
{book}_ml_f2_open        {book}_ml_f2_close
{book}_ml_open_time      {book}_ml_close_time
{book}_total_line_open   {book}_total_line_close
{book}_total_over_open   {book}_total_over_close
{book}_total_under_open  {book}_total_under_close
{book}_total_open_time   {book}_total_close_time
```

| Book | Markets | Columns |
|---|---|---:|
| Pinnacle | Moneyline · Total rounds | 14 |
| bet365 | Moneyline · Total rounds | 14 |
| William Hill | Moneyline | 6 |
| bwin | Moneyline | 6 |
| Betway | Moneyline · Total rounds | 14 |
| Betfair Exchange | Moneyline | 6 |
| SBOBET | Moneyline | 6 |
| 1xBet | Moneyline · Total rounds | 14 |

`{book}` is `pinnacle`, `bet365`, `williamhill`, `bwin`, `betway`, `betfair_exchange`, `sbobet` or `1xbet`.

**Props — one row per fight, market and selection:** `fight_id, event_date, event_name, fighter_1, fighter_2, book, market, selection, fighter_side, open_price, open_time, close_price, close_time`. `fighter_side` is 1 or 2 when the selection belongs to a fighter.

### How to read it

**Prices are decimal odds**, up to 4 decimals: `1.91`, `2.375`. A stake of 1 returns the price, stake included.

**The total line is in rounds**: `2.5` is over or under two and a half rounds, the same line for over and under.

**The opening price is the first price recorded for the fight**, **the closing price the last price recorded before it.** When a book recorded a single price for the fight, it appears once, as the closing price (669 moneylines and 109 totals, almost all of them bet365).

**bet365 comes from two independent sources.** On the 54 fights where both have a closing moneyline, they give the same prices (median difference 0.000 in no-vig implied probability, 0.022 at most). For each fight, the earliest opening and the latest closing of the two were kept.

**One time per book, market and phase.** The `_time` columns are ISO 8601 in UTC: the moment the price was recorded. A price is recorded when it changes, so a line the book did not move in its last hours carries an older time. The table compares each book's moneyline times with the start of the fight as announced:

| Book | Median closing time | Closing stamped more than 15 min before the fight | Median age of the opening |
|---|---:|---:|---:|
| Pinnacle | 1 min before | 107 of 3,095 | 12.6 days |
| bet365 | 13 min before | 783 of 1,748 | 7.4 days |
| William Hill | 46 min before | 43 of 49 | 4.0 days |
| bwin | 56 min before | 36 of 38 | 4.7 days |
| Betway | 48 min before | 43 of 50 | 3.4 days |
| Betfair Exchange | 30 min before | 58 of 69 | 3.1 days |
| SBOBET | 56 min before | 86 of 96 | 4.0 days |
| 1xBet | 39.4 h before | 16 of 16 | – |

**Closing prices were checked against the market at the start of the fight.** Each closing moneyline was compared with Pinnacle's closing moneyline on the same fight (or, without one, with the median of the other books) and left out when it was more than 0.05 away in no-vig implied probability: 68 prices (bet365 37, SBOBET 16, Betway 7, William Hill 5, 1xBet 2, Betfair Exchange 1). Pinnacle itself was checked against the other books for gross errors only: none was found. 1 closing price recorded more than 30 minutes after the announced start of the fight was not used.

**Openings that cannot be the opening of the fight were left out:** 5 bet365 openings with the same price on both fighters, and 4 Pinnacle openings more than 0.25 away from Pinnacle's closing price and more than 0.15 away from the other books' openings on the fight, in no-vig implied probability (the same 4 are left out of our UFC US books file).

**Prices that cannot exist were not used:** a pair of prices (both fighters, or over and under) whose margin is below 1% or above 12% (Betfair Exchange: below 0% or above 6%), 3 pairs; and 2 Pinnacle opening totals whose line cannot exist in the UFC (rounds are always x.5, from 0.5 to 4.5), left empty, never corrected.

**Betfair Exchange is an exchange.** Its two prices carry almost no margin: 0.5% at the close (median), against 3.4% for Pinnacle.

## Coverage

Share of fights with a closing moneyline, in %, rounded down (– means none):

| Year | Pinnacle | bet365 | William Hill | bwin | Betway | Betfair Exchange | SBOBET | 1xBet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 2021 | 100 | – | – | – | – | – | – | – |
| 2022 | 100 | – | – | – | – | – | – | – |
| 2023 | 100 | 64 | – | – | – | – | – | – |
| 2024 | 100 | 91 | – | – | – | – | – | – |
| 2025 | 100 | 95 | – | – | – | – | – | – |
| 2026 | 99 | 85 | 9 | 7 | 9 | 13 | 18 | 3 |

Share of fights with an opening moneyline, in %, rounded down:

| Year | Pinnacle | bet365 | William Hill | bwin | Betway | Betfair Exchange | SBOBET | 1xBet |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 2021 | 100 | – | – | – | – | – | – | – |
| 2022 | 100 | – | – | – | – | – | – | – |
| 2023 | 100 | 16 | – | – | – | – | – | – |
| 2024 | 100 | 38 | – | – | – | – | – | – |
| 2025 | 99 | 74 | – | – | – | – | – | – |
| 2026 | 99 | 88 | 17 | 8 | 17 | 15 | 31 | – |

Share of fights with a closing total, in %, rounded down:

| Year | Pinnacle | bet365 | Betway | 1xBet |
|---|---:|---:|---:|---:|
| 2021 | 100 | – | – | – |
| 2022 | 100 | – | – | – |
| 2023 | 100 | 3 | – | – |
| 2024 | 100 | 14 | – | – |
| 2025 | 100 | 30 | – | – |
| 2026 | 99 | 86 | 8 | 11 |

Fights with a closing moneyline, first and last: Pinnacle 3,095 (2021-01-16 to 2026-11-21); bet365 1,748 (2023-04-08 to 2026-11-14); William Hill 49 (2026-09-26 to 2026-11-14); bwin 38 (2026-10-17 to 2026-11-14); Betway 50 (2026-09-19 to 2026-11-14); Betfair Exchange 69 (2026-09-19 to 2026-11-14); SBOBET 96 (2026-07-18 to 2026-11-14); 1xBet 16 (2026-09-19 to 2026-11-14).

## Props

Pinnacle, from 2025-09-27 to 2026-11-21: 10,110 rows on 467 fights.

| Market | Fights |
|---|---:|
| Fight goes to decision | 464 |
| Fight starts round 2 | 440 |
| Fight starts round 3 | 439 |
| Fight starts round 4 | 43 |
| Fight starts round 5 | 43 |
| Fighter 1 to win by KO/TKO | 464 |
| Fighter 1 to win by decision | 463 |
| Fighter 1 to win by submission | 434 |
| Fighter 1 to win in round 1 | 1 |
| Fighter 1 to win inside the distance | 465 |
| Fighter 2 to win by KO/TKO | 465 |
| Fighter 2 to win by decision | 460 |
| Fighter 2 to win by submission | 407 |
| Fighter 2 to win in round 3 | 1 |
| Fighter 2 to win inside the distance | 466 |

`Fighter N to win by KO/TKO`, `by submission`, `by decision`, `inside the distance`: will fighter 1 (or 2) win that way. `Fight goes to decision`: does the fight go the distance. `Fight starts round N`: does the fight reach round N. Each market has a `Yes` and a `No` row.

A `Yes`/`No` pair whose margin is below 1% or above 12% cannot exist and was not used (4 pairs). When Pinnacle recorded a single price for a selection, it appears once, as the closing price (390 selections).

## Known limitations

- Pinnacle covers almost every fight from January 2021; the other books start later.
- bet365 starts in April 2023, and its totals are thin before 2026.
- William Hill, bwin, Betway, Betfair Exchange, SBOBET and 1xBet start between July and October 2026: together, they price 173 fights.
- The last event, on 2026-11-21, carries Pinnacle only: the other books stop on 2026-11-14.
- 1xBet has no opening moneyline. William Hill, bwin, Betfair Exchange and SBOBET price the moneyline only.

## Formats and loading

EXCEL: open the `.xlsx` files (numbers stored as numbers, text as text: no date conversion).
CODE: the CSV files, separator `;`, UTF-8 with BOM, `.` decimals.

## Licence

Single-user commercial licence: use the data, analyse it, build and sell models on it. Do not resell or redistribute the files themselves.

# 🥊 UFC Opening & Closing Odds — Pinnacle, bet365 & 6 World Books

**20 fights from 2021 to 2026**, cut from the full file: the same 106 columns, the rows copied byte for byte, and the Pinnacle props of the same fights.

The full dataset puts **the opening and the closing odds of Pinnacle, bet365 and 6 world books side by side, fight by fight**: William Hill, bwin, Betway, Betfair Exchange, SBOBET and 1xBet. The moneyline for every book and the total rounds for four of them, **each price with the time it was recorded**, decimal odds, Pinnacle's yes/no props (method of victory, goes the distance, rounds) and the official results.

🥊 **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/ufc-opening-closing-odds-pinnacle-bet365-6-world-books/?utm_source=github&utm_medium=dataset&utm_campaign=ufc_world&utm_content=hero)** — 3,096 fights, January 2021 to November 21, 2026 · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/muwouk?utm_source=github&utm_medium=dataset&utm_campaign=ufc_world&utm_content=gumroad_hero)

Folder `sample/`: the two sample files and their README, followed by the README of the full product. `UFC_World_Verify_Before_You_Buy.ipynb`: the notebook run on the full file, results shown.

---

## One fight, every book

UFC 334 — Uroš Medić vs Kevin Holland, 14 November 2026, a draw after three rounds. Each book's closing prices, as written in the file:

| Book | Medić | Holland | Total rounds | Over | Under |
|---|---:|---:|---:|---:|---:|
| Pinnacle | 1.645 | 2.38 | 1.5 | 2.18 | 1.724 |
| bet365 | 1.625 | 2.35 | – | – | – |
| William Hill | 1.6173 | 2.3 | – | – | – |
| bwin | 1.5882 | 2.4 | – | – | – |
| Betway | 1.6135 | 2.3 | – | – | – |
| Betfair Exchange | 1.6579 | 2.48 | – | – | – |
| SBOBET | 1.4902 | 2.63 | – | – | – |
| 1xBet | 1.5917 | 2.37 | – | – | – |

Decimal odds. Betfair Exchange is an exchange: its two prices carry almost no margin.

---

## What's in this sample

| | |
|---|---|
| Fights | 20, from 2021 to 2026 |
| Prices | 814, each with the time it was recorded |
| Books | Pinnacle, bet365, William Hill, bwin, Betway, Betfair Exchange, SBOBET, 1xBet |
| Files | `UFC_World_Opening_Closing_Odds_2021-2026_SAMPLE.csv` (106 columns) and `UFC_World_Props_Opening_Closing_2025-2026_SAMPLE.csv` (236 prop rows), semicolon-separated, UTF-8 with BOM |

| Date | Fight | Why it is here | Result | Books, closing / opening ML | Prop rows |
|---|---|---|---|---:|---:|
| 16 Jan 2021 | Jacob Kilburn vs Austin Lingo | first fight of the file, 16 January 2021 | Austin Lingo, U-DEC R3 | 1 / 1 | 0 |
| 10 Jul 2021 | Dustin Poirier vs Conor McGregor | UFC 264 McGregor trilogy, doctor's stoppage in round 1 | Dustin Poirier, TKO (doctor) R1 | 1 / 1 | 0 |
| 2 Jul 2022 | Alexander Volkanovski vs Max Holloway | UFC 276 featherweight title | Alexander Volkanovski, U-DEC R5 | 1 / 1 | 0 |
| 12 Nov 2022 | Israel Adesanya vs Alex Pereira | UFC 281 middleweight title, KO/TKO in round 5 | Alex Pereira, KO/TKO R5 | 1 / 1 | 0 |
| 8 Apr 2023 | Alex Pereira vs Israel Adesanya | UFC 287 main event, first event with bet365 (April 2023): its last price before the fight | Israel Adesanya, KO/TKO R2 | 1 / 1 | 0 |
| 21 Oct 2023 | Islam Makhachev vs Alexander Volkanovski | UFC 294 lightweight title, KO/TKO in round 1 | Islam Makhachev, KO/TKO R1 | 1 / 1 | 0 |
| 1 Jun 2024 | Islam Makhachev vs Dustin Poirier | UFC 302 lightweight title | Islam Makhachev, SUB R5 | 1 / 1 | 0 |
| 26 Oct 2024 | Ilia Topuria vs Max Holloway | UFC 308 featherweight title | Ilia Topuria, KO/TKO R3 | 2 / 2 | 0 |
| 28 Jun 2025 | Ilia Topuria vs Charles Oliveira | UFC 317 lightweight title | Ilia Topuria, KO/TKO R1 | 1 / 1 | 0 |
| 27 Sep 2025 | Carlos Ulberg vs Dominick Reyes | first event with Pinnacle's yes/no props, September 2025 | Carlos Ulberg, KO/TKO R1 | 1 / 2 | 22 |
| 15 Nov 2025 | Jack Della Maddalena vs Islam Makhachev | UFC 322 welterweight title | Islam Makhachev, U-DEC R5 | 1 / 2 | 0 |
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

---

## Who is in the full file, and from when

| Book | First closing price | Fights with a closing moneyline |
|---|---|---:|
| Pinnacle | January 16, 2021 | 3,081 |
| bet365 | April 8, 2023 | 631 |
| SBOBET | July 18, 2026 | 93 |
| Betfair Exchange | September 19, 2026 | 68 |
| Betway | September 19, 2026 | 41 |
| 1xBet | September 19, 2026 | 8 |
| William Hill | September 26, 2026 | 42 |
| bwin | October 17, 2026 | 33 |

Year-by-year coverage of every book, opening and closing, is in the README.

---

## Said plainly

- **Pinnacle prices almost every fight from January 2021.** It opens a median 12.8 days before its close and closes a median 1 minute before the fight.
- **bet365 starts in April 2023**, and its pre-match coverage has gaps: a pre-match opening on 5% of the 2023 fights, 18% in 2024, 31% in 2025 and 88% in 2026, and a pre-match closing on 2%, 11%, 27% and 79%; its totals are thin before 2026 (2% in 2023, 10% in 2024, 22% in 2025, then 66%). The last price of its in-play market before the fight has its own columns (1,158 fights, mostly from 2023 to 2025).
- **William Hill, bwin, Betway, Betfair Exchange, SBOBET and 1xBet start between July and October 2026**: together they price 173 fights (124 with a closing price).
- **1xBet has no opening moneyline** (its totals have one), and its closing moneylines are stamped a median 95 minutes before the fight. William Hill, bwin, Betfair Exchange and SBOBET price the moneyline only.
- **The last event, 21 November 2026, carries Pinnacle only**: the other books stop on 14 November.
- **1 fight carries no price at all**: a late change of opponent in 2026.
- **No Contender Series, no Road to UFC tournament nights, no cancelled bouts, no odds recorded during a fight.** One opening and one closing price per book and market.

---

## Verify before you buy

The notebook **[UFC World Books Odds — Verify Before You Buy](https://www.kaggle.com/code/oliviersportsdata/ufc-world-books-odds-verify-before-you-buy)** runs on the full file and recomputes the figures of the listing and of its README, each printed PASS or FAIL. It is also on [GitHub](https://github.com/ovignez-hash/ufc-opening-closing-odds-pinnacle-bet365-world-books/blob/main/UFC_World_Verify_Before_You_Buy.ipynb), with the results shown.

---

## Licence

Sample: free to explore and evaluate.
Full product: single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**Custom samples are free for everyone: up to 25 fights, from your own list or picked at random by me.** No strings attached: it is your request and your custom file, and the sample is simply what you asked me to build for you. Just curious? Save yourself the wait: the public sample on this page is free too, and ready to download. Larger or multi-season custom extracts are paid services.

A question or a custom sample: contact@oliviersportsdata.com

---

👉 🥊 **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/ufc-opening-closing-odds-pinnacle-bet365-6-world-books/?utm_source=github&utm_medium=dataset&utm_campaign=ufc_world&utm_content=bottom)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/muwouk?utm_source=github&utm_medium=dataset&utm_campaign=ufc_world&utm_content=gumroad_bottom) 👈

---

*Olivier Sports Data — From Chicken Area 🐔*

# Event Horizon: a synthetic premium game sales dataset

A full-scale synthetic dataset for **Event Horizon**, a fictional premium (buy-to-play) action game released on PS5, Xbox Series X|S, Steam and Nintendo Switch 2. It covers two years of sales, from the opening of pre-orders on 11 March 2025 to a snapshot on 11 May 2027:

- about **7 million players**, each with one base-game purchase
- **7.8 million purchases**, base game and DLC together
- **120 million achievement unlocks**
- **696,000 reviews**

Every number comes from one Python notebook with a fixed random seed. The behaviour is built to look like a real premium launch: a launch spike with a long tail, a delayed Switch 2 port, seasonal discounts, regional pricing, platform-specific refund rules, a paid DLC with Complete edition, an achievement funnel, and reviews biased toward unhappy and delighted players.

I built it as the foundation for a game sales analytics project. Because the rules behind the data are known, every insight found later can be checked against the truth.

---

## Contents

- [The game and its timeline](#the-game-and-its-timeline)
- [Tables](#tables)
- [Key assumptions](#key-assumptions)
- [How the data is generated](#how-the-data-is-generated)
- [Planted data-quality case](#planted-data-quality-case)
- [Validation](#validation)
- [Repository structure](#repository-structure)
- [Reproduce the full dataset](#reproduce-the-full-dataset)
- [Query it with DuckDB](#query-it-with-duckdb)
- [Limitations](#limitations)
- [AI Use Disclaimer](#ai-use-disclaimer)

---

## The game and its timeline

| Date | Event | Effect in the data |
|---|---|---|
| 11 Mar 2025 | Pre-orders open | Small opening rush, then a build-up to launch (35% of launch-week copies) |
| 11 May 2025 | Launch on PS5, Xbox, Steam | ~2,000,000 copies in launch week, then a power-law decay |
| 26 Jun to 10 Jul 2025 | Summer sales | Game is too new to discount (0% off) |
| 18 Sep 2025 | Switch 2 port | A second, smaller launch spike (~120,000 copies in its first week) |
| 17 Nov 2025 | Award nominations | +15% demand until the ceremony |
| 24 Nov to 1 Dec 2025 | Black Friday | 20% off |
| 11 Dec 2025 | Award ceremony, DLC revealed | x1.8 demand on the day, halving every 7 days |
| 18 Dec 2025 to 5 Jan 2026 | Holiday sales | 25% off |
| 22 to 28 Jan 2026 | Pre-DLC sale | 25% off, last week the Deluxe edition is sold |
| 29 Jan 2026 | DLC + Complete edition release | DLC sales begin; base game gets a x1.5 lift (half-life 10 days) |
| Jun 2026 to Mar 2027 | Four more sales | Base game 33% to 60% off, DLC 20% to 60% off |
| 11 May 2027 | Snapshot date | End of the data; playtime measured here |

## Tables

All tables join on `player_id` (and `purchase_id` within purchases). Each column is documented in [`data/data_dictionary.csv`](data/data_dictionary.csv).

| Table | One row per | Rows | Description |
|---|---|---:|---|
| `players` | Player (one copy on one platform) | 6,965,926 | Country, region, platform, store |
| `purchases` | Purchase | 7,774,158 | Base game (standard / deluxe / complete) and DLC: price, discount, refund |
| `player_stats` | Player | 6,965,926 | Total playtime at the snapshot date |
| `achievements` | Achievement unlocked | 119,893,419 | Who unlocked which achievement, and when |
| `achievement_list` | Achievement | 40 | 10 story chapters + 30 side achievements (the last one = 100%) |
| `reviews` | Review | 696,107 | Steam thumbs up/down or PS5/Xbox 1 to 5 stars |
| `pricing` | Country x store x product | 128 | Local list prices and USD equivalents |
| `sales_calendar` | Sale x product | 20 | Every discount event |
| `daily_summary` | Date x platform x region x country x product | 123,219 | Pre-aggregated units, refunds and revenue for dashboards |

## Key assumptions

All assumptions live in a single config cell at the top of the notebook, so they can be changed and the dataset regenerated.

**Platforms.** Before the Switch 2 port, sales split PS5 45%, Steam 40%, Xbox 15% (PS5 : Xbox = 3 : 1). The port adds about 8% of lifetime copies.

**Editions.**
- Standard: $70.
- Deluxe: $80, adds a digital art book and cosmetics but not the DLC. It takes 45% of sales at launch, falling to 20% by January 2026.
- Complete: $80, base game + DLC + Deluxe extras. It replaces Deluxe on DLC release and takes ~60% of sales from then on.
- DLC: $20 on its own.

**Regional pricing.** Each store sets a local price per country, using real-world price endings. Western markets pay the same as the US or more. Consoles are often pricier than Steam in Europe, the UK, Australia and Latin America, and Steam is noticeably cheaper in Brazil and India. Each currency converts to USD at one fixed rate. Standard edition examples:

| Country | Currency | Steam | Console |
|---|---|---:|---:|
| United States | USD | 69.99 | 69.99 |
| United Kingdom | GBP | 59.99 | 69.99 |
| Germany | EUR | 69.99 | 79.99 |
| Japan | JPY | 8,980 | 8,980 |
| Brazil | BRL | 249.90 | 349.90 |
| India | INR | 3,499 | 4,999 |
| Jordan | USD | 69.99 | 69.99 |

**Discounts.** The same schedule runs on every store, getting deeper as the game ages. On sale days demand is multiplied by `1 + 5 x discount`, so 40% off triples sales.

**Refunds.**
- Steam: 6% of buyers, only within 14 days and under 2 hours played.
- Xbox: 2%. PS5: 1%. Switch 2: none.

**Playtime and completion.** Playtime follows a lognormal distribution with a median of ~15 h, limited by how long the player has owned the game and capped at 400 h. About 35% beat the ~30 h story and 6% reach 100% (~50 h).

**Achievements.** The story funnel falls from 90% finishing chapter 1 to 35% finishing chapter 10. Side achievements range from common (~84%) to rare (~10%). The 100% achievement is always the rarest one, since it requires every other achievement.

**Reviews.** About 10% of players review; Switch 2 has no ratings. Refunders are 3x and story finishers 1.5x more likely to write one. Steam ends up 82% positive, and PS5/Xbox average 4.19 stars.

**DLC.** The attach rate reaches 25% of kept base-game owners by the snapshot, counting Complete edition buyers as owners. Story finishers are 4x more likely to buy, and sales spike during DLC discounts.

## How the data is generated

The notebook runs top to bottom in 13 cells. A few techniques worth pointing out:

- **Daily demand curve.** A power-law decay (`t^-0.85`) multiplied by event boosts that fade by half-life, weekend bumps and sale lifts. The curve is then rescaled so the first week hits the launch target exactly.
- **Poisson draws.** Expected copies per day turn into whole copies with realistic day-to-day noise, then `np.repeat` expands them into one row per purchase.
- **Rank-based funnels.** Instead of fixed hour thresholds, players are ranked by playtime and the most-played reach the furthest chapters. This hits the target story funnel exactly while keeping each player's achievements consistent with their hours.
- **Quantile calibration.** Each reviewer gets a hidden "mood" score driven by refunds, completion and playtime. Quantile cut-offs turn mood into ratings, so the overall share of each rating matches the target while the individual player's experience still decides the rating.
- **Inverse-CDF sampling.** DLC purchase dates are drawn from the cumulative DLC demand curve, starting from the later of the DLC release and the player's own purchase. Nobody can buy the DLC before they could.
- **Memory management.** The full run fits in a free Google Colab runtime (~12.7 GB RAM). IDs are stored as `int32`, text as categories and timestamps in milliseconds, and helper tables are freed before saving. The peak is ~8 GB.

## Planted data-quality case

Two DLC purchases belong to player IDs that do not exist in `players`: DLC bought with no base game. They are planted on purpose, as a realistic referential-integrity problem to find during analysis. They show up as `Unknown` in `daily_summary`, and with an anti-join:

```sql
SELECT p.*
FROM purchases p
LEFT JOIN players pl USING (player_id)
WHERE pl.player_id IS NULL;   -- returns exactly 2 rows
```

## Validation

The last cell queries the saved Parquet files with DuckDB and checks the spec's rules. Each rule check counts violations, so 0 means pass. Results from the run that produced this data:

| Check | Target | Result |
|---|---|---:|
| Launch-week units (pre-orders + 11 to 17 May 2025) | ~2,000,000 | 1,999,594 |
| PS5 : Xbox base units | 3.0 | 3.0 |
| Steam refunds with more than 2 h played | 0 | 0 |
| Refunds later than 14 days after purchase or release | 0 | 0 |
| Achievements dated before the base purchase | 0 | 0 |
| Reviews dated before the base purchase | 0 | 0 |
| DLC bought before 29 Jan 2026 | 0 | 0 |
| DLC bought before owning the base game (excl. orphans) | 0 | 0 |
| DLC purchases with no player (planted) | 2 | 2 |
| Summary units minus purchase rows | 0 | 0 |
| Summary revenue minus purchase revenue (USD) | ~0 | 0.0 |

Headline totals: 225,195 refunds, $513.1M net revenue. Breakdowns: North America $192.9M, Europe $177.8M, Asia $57.1M, Latin America $47.4M, Middle East $20.9M, Oceania $16.9M.

## Repository structure

```
event-horizon-dataset/
├── notebooks/
│   └── Event_Horizon_Dataset_Generator.ipynb   # the generator, with outputs from the run
├── data/
│   ├── data_dictionary.csv                     # every column of every table, its type and meaning
│   ├── reference/                              # small lookup tables
│   │   ├── pricing.csv
│   │   ├── sales_calendar.csv
│   │   └── achievement_list.csv
│   ├── summary/                                # dashboard-ready daily aggregate
│   │   ├── daily_summary.parquet
│   │   └── daily_summary.csv
│   └── sample/
│       └── reviews.parquet                     # full reviews table (small enough to include)
├── LICENSE
└── README.md
```

The four large tables are **not stored in this repository** because of GitHub's file-size limits: `players` (30 MB), `player_stats` (32 MB), `purchases` (88 MB) and `achievements` (953 MB, all Parquet). Because the generator is seeded, running the notebook recreates them exactly.

## Reproduce the full dataset

1. Open [`notebooks/Event_Horizon_Dataset_Generator.ipynb`](notebooks/Event_Horizon_Dataset_Generator.ipynb) in Google Colab (File, Upload notebook).
2. Run all cells (Runtime, Run all). The first cell mounts Google Drive and writes everything to `MyDrive/event-horizon-dataset/`. To save elsewhere, change `OUT` in that cell.
3. A full run takes about 10 minutes on the free tier and peaks at ~8 GB of RAM.

It was built with Python 3, numpy 2.4, pandas 2.2 and DuckDB 1.3. With `SEED = 42` every run produces the same tables.

## Query it with DuckDB

DuckDB runs SQL directly on Parquet files, with no database server and no loading step:

```python
import duckdb

con = duckdb.connect()
con.sql("""
    SELECT platform,
           SUM(net_units)                        AS net_units,
           ROUND(SUM(net_revenue_usd) / 1e6, 1)  AS net_revenue_musd
    FROM 'data/summary/daily_summary.parquet'
    GROUP BY platform
    ORDER BY net_revenue_musd DESC
""").show()
```

## Limitations

- **Synthetic data.** Every value is generated. Patterns reflect my assumptions about premium game launches, not a real title.
- **Approximate prices.** Regional prices and exchange rates are realistic approximations, and FX is fixed for the whole period.
- **One platform per player.** Cross-buys, gifting and re-purchases on a second platform aren't modelled.
- **Simplified sales.** All stores share one discount calendar, and there are no subscription services (Game Pass, PS Plus) or physical copies.
- **Playtime is a snapshot.** It's measured once on the snapshot date rather than as daily sessions, so engagement over time is approximated through achievement and review timestamps.

## License

[MIT](LICENSE)

## AI Use Disclaimer

The game concept, the business assumptions (editions, pricing, discount schedule, launch and DLC timeline) and the design of the dataset are my own, informed by my experience as a player and my knowledge of the games industry. I used Claude (Anthropic) as a coding assistant to help write and debug the Python generator and to sanity-check the design for realism. I ran, reviewed and validated every step of the notebook myself.

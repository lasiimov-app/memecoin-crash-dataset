# Memecoin crash dataset

The worst 24-hour falls of Solana memecoins, logged every day since December 8, 2026. Up to 40 coins a day, taken from the public lists of DexScreener.

This copy: 703 rows, 647 different tokens, December 8 to 25, 2026. The live file is updated every day: **https://lasiimov.com/rugs/data.csv** (charts and totals: https://lasiimov.com/rugs/stats).

## What the data shows

- Median fall in 24 hours: about 94%.
- Median age of the coin when it was logged: about 2 hours.
- Median money left in the pool: about $1,500.
- Only 7 of the 703 rows are coins that were 48 hours old or more.

## Columns

| Column | Meaning |
|---|---|
| `day` | Day of the record |
| `symbol`, `name`, `address` | Token, as shown by DexScreener |
| `change_24h_pct` | Price change in 24 hours, in % |
| `volume_24h_usd` | Traded volume in 24 hours |
| `liquidity_usd` | Money in the pool when it was logged |
| `age_hours` | Age of the trading pair, in hours |
| `dex` | Where it traded |

## Quick start

```python
import pandas as pd
df = pd.read_csv("https://lasiimov.com/rugs/data.csv")
print(df.change_24h_pct.median(), df.age_hours.median())
```

## Limits, please read

- It is the worst of each day, not a count of every crash, so do not use it to estimate how many memecoins fail.
- A coin can appear on more than one day.
- A large fall is not proof of a scam. Whether the pool was locked or burned is not recorded.
- Names and symbols are chosen by whoever made the token and are copied as they are.

Free to download and use. A link to https://lasiimov.com/rugs/stats as the source is appreciated.

## Who makes this

[LASIIMOV](https://lasiimov.com). We also run a [free rug check with an open API](https://github.com/lasiimov-app/memecoin-rug-check) and a site where adults can short or long memecoins with USDC. A short gains if the coin falls and loses if it rises. High risk, no profit promised, 18+. Coins as young as most of the ones in this file cannot be traded there: a coin needs at least 48 hours of trading first.

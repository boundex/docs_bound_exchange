# Mining

400,000,000 BEX (40% of the supply) is mined by trading Boundaries. Trades count from October 23, 2026.

You mine BEX two ways:

* **Profit:** BEX for every $1 of profit on a trade.
* **Volume:** BEX for every $1 of position you open. You mine 1/10 of the profit rate.

## Mining schedule

The rate drops as more BEX is mined. It is set by how much BEX has been mined in total, not by date.

![BEX mined per $1 of profit](../.gitbook/assets/bex-mining-schedule.svg)

| Stage | BEX in stage | BEX per $1 of profit | BEX per $1 of volume |
| --- | --- | --- | --- |
| Stage 1 (bonus) | First 12.5M | 12 | 1.2 |
| Stage 2 (bonus) | Next 12.5M | 9 | 0.9 |
| Stage 3 | Next 100M | 6, stepping down to 4 | 0.6, stepping down to 0.4 |
| Stage 4 | Final 275M | 4 | 0.4 |

Mining ends when all 400M BEX is mined.

## How to mine

1. Trade Boundaries.
2. **Profit:** when a trade closes in profit, you mine BEX on that profit. Profit is what you're paid minus your stake, fees included.
3. **Volume:** when a trade settles as a win or a loss, its size counts toward that day's volume. Volume BEX is credited daily at 00:00 UTC.
4. Claim your BEX on the Mining page.

Early close: profit mines, volume doesn't.

### Daily volume cap

Up to $2M of volume mines BEX each day, shared by all traders. If total volume is over $2M, each trader gets their share of the $2M.

For example, if traders open $4M in one day, each trader mines volume BEX on half of their volume.

## Locked until mining ends

Mined BEX is locked. It can't be moved or sold until all 400M BEX is mined. Transfers open 10 days after that.

## Referrals

Referral BEX comes from a separate pool, not from the 400M. The traders you refer keep everything they mine.

## Worked example

You open a $100 position during Stage 1. It wins and pays $180.

| Step | BEX |
| --- | --- |
| Profit BEX ($80 profit × 12) | 960 |
| Volume BEX ($100 × 1.2) | 120 |
| **Total** | **1,080** |

If traders opened $4M that day, the cap halves your volume BEX to 60, for a total of 1,020.

If you close the same trade early with $50 profit, you mine 600 BEX (50 × 12) and no volume BEX.

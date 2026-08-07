# Trade Log — TEMPLATE

**Setup:** copy to `trade-log.md` (gitignored) and record your real fills there.
```
cp trade-log.template.md trade-log.md
```
Your actual trades, prices, P&L, and balances go in the gitignored `trade-log.md` —
never in this committed template.

Starting capital: **$<your base capital>**

| # | Date | Symbol | Side | Qty | Avg price | Notional | Realized P&L | Thesis / notes |
|---|------|--------|------|-----|-----------|----------|--------------|----------------|
| 1 | YYYY-MM-DD | TICK | BUY | 0.000 | $0.00 | $0.00 | — | entry thesis + stop + target |
| 1 | YYYY-MM-DD | TICK | SELL | 0.000 | $0.00 | $0.00 | **+$0.00** | exit reason (stop / target / thesis-break / EOD flatten) |

## Running summary
- Realized to date: **$0.00**
- Open position: **none — FLAT**
- Account value: **$0.00**
- Trade record: **0 round-trips, 0 wins, 0 losses**

## Notes
- Cash-account T+1 settlement: sale proceeds unsettled until the next session; don't redeploy unsettled proceeds (good-faith violation risk).
- Fractional / dollar orders are market-only, regular-hours-only — there is no resting broker stop. Exits are enforced by the session guardian cron + EOD-flatten crons.

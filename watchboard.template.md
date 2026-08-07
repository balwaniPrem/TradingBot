# Watchboard — live conviction leaderboard (TEMPLATE)

**Setup:** copy to `watchboard.md` (gitignored) and use it as your live journal.
```
cp watchboard.template.md watchboard.md
```
This template holds only the METHODOLOGY (rules + universe). Your dated snapshots,
holdings, and P&L go in the gitignored `watchboard.md` and never reach the repo.

Purpose: always hold the BEST setup, not just the first one. Every guardian cycle, refresh the held position + a **top-5 challenger** list from the basket, score conviction, and **rotate only if a challenger is CLEARLY + DURABLY higher conviction** than what we hold (a rotation is a discretionary exit → must clear the L1/L1a high-conviction bar; don't churn a held name into a higher-%-but-more-extended/volatile spike). The top 5 change daily with that day's momentum/conviction.

**Conviction = momentum (trend + acceleration) × leadership/relative-strength × thesis durability × entry quality (not chasing extension).** Rate 1–10.

## Rotation rules
- **Rotate** held → challenger ONLY if challenger conviction exceeds held by a clear margin (≈ +1.5 pts) AND held isn't mid-constructive-pullback in an intact thesis. A higher day-% alone is NOT sufficient.
- **Never** rotate by selling a winner into a dip to chase an extended name (L1a churn trap).
- Log every rotation decision (taken or declined) with the reason, for the performance journal.

## Scan universe v2 (widened — see trading-lessons.md L2c)
An 18-name mega-cap basket structurally misses most of the day's top movers. Scan this WIDER universe (in batches of ≤20), rank ALL of it cross-sectionally, blind to what you currently hold:
- **Mega-cap core:** NVDA AMD MU TSLA MSTR AVGO MRVL TSM AAPL MSFT GOOGL AMZN META PLTR ARM QCOM COIN SMCI
- **AI/semis hardware & infra:** ASML AMAT LRCX KLAC ANET VRT DELL CRDO ALAB NBIS CRWV
- **High-beta software/momentum:** ORCL NOW SNOW NET MDB CRWD PANW DDOG APP SHOP
- **Fintech / crypto-beta:** HOOD SOFI AFRM RIOT MARA CLSK
- **Social / consumer momentum:** RDDT NFLX UBER
- **Power / nuclear (AI-adjacent):** GEV CEG OKLO
- Tape proxies: QQQ SMH (add IGV for software, IWM optional)

## RED IS NOT DISQUALIFYING — capitulation-reversal rule
A name being red on the day does NOT exclude it. What matters is the TECHNICAL TURN: a VOLUME SPIKE (elevated RVOL) and/or POSITIVE MOMENTUM CURLING UP (intraday higher-low + reclaim of VWAP/opening-range). A deeply-red name that capitulates then curls up on a volume surge is a valid reversal-buy EVEN WHILE RED. Proactively volume-check ANY name showing an intraday curl — not just green leaders. Guardrails: a red name needs BOTH a price curl AND elevated RVOL (high volume while still making new lows = distribution/selling, NOT a buy — that's a falling knife). Don't chase a vertical spike (L2a). Cash is fine when nothing clears high conviction.

## Scan methodology v2 (rank order, applied BLIND to current holdings)
1. **Relative strength / momentum** — day-% AND intraday acceleration (trend of trend), vs the tape (QQQ/SMH).
2. **Entry quality (extension guard)** — how much of the move is LEFT: distance above VWAP/opening-range, % of ATR used, position in day's range. Penalize already-extended names (don't buy +3–4% leaders late). Prefer fresh breakouts/early-move.
3. **Beta/range adequacy** — for a small account, favor enough daily range that a correct call is worth it (low-beta mega-caps net pennies even when right).
4. **Volume / RVOL** — confirmation. Prefer the broker's intraday historicals (volume per bar) or WebFetch `finance.yahoo.com/quote/TICKER`. Compute **pace-adjusted RVOL = (volume so far ÷ fraction of session elapsed) ÷ avg daily volume**. (Session = 9:30–16:00 ET = 6.5h.) **>1.5x = elevated/confirming, ~1x = unconfirmed (price moving on light volume = SUSPECT), >2.5x = strong.** Don't fetch all names — narrow to the top ~5 on price/momentum first, then RVOL-confirm those.
5. **Thesis/narrative** — ONLY to confirm or break ties, never to override a higher-ranked name.
Then conviction = blend of the above. Pick top 5. Never anchor on the last name traded.

## Partial-allocation experiment (test which setups perform)
- Goal: once capital allows, split funds across 2–3 high-conviction names and track which conviction signals actually pay off → feed back into future sizing.
- **Capital gate:** cash-account T+1 settlement — sale proceeds are unsettled until the next session. Don't redeploy unsettled proceeds (good-faith violation risk).

---

## Snapshots (live journal — populated in your gitignored `watchboard.md`)

<!-- Append each cycle's snapshot below in your local watchboard.md. Newest first. Example shape:

## Snapshot — YYYY-MM-DD ~HH:MM ET — <one-line tape read + decision>
**FLAT/HOLDING, $<value>.** Guards passed (fresh, non-holiday).
**Tape:** QQQ <%> / SMH <%> / SPY <%>.
| Rank (blind) | Name | Last | Day% | Structure | Note |
| ... |
**Decision:** <deploy/cash + reason, referencing the lesson numbers>. Crons: <ids>.
-->

---
name: agentic-trading-mandate
description: "Standing authorization and rules for autonomously trading a Robinhood agentic-enabled account"
metadata:
  node_type: memory
  type: project
---

The account owner authorized autonomous, high-conviction trading of their Robinhood **agentic-enabled cash account** (`{{AGENTIC_ACCOUNT}}`, resolved from `./config.local.md` — the ONLY `agentic_allowed` account; every other account is locked out of the MCP). Goal: grow the account, very-high-conviction trades only, each with a predefined target AND stop, targeting net-positive. Primarily tech equities, opportunistic elsewhere. Cash account: long-only, no margin/shorting/options. Fractional positions can only be market orders in regular hours (no resting broker stop/limit) — exits are enforced by a session guardian cron, not a broker bracket.

**Pre-authorized WITHOUT per-trade confirmation:**
- Buy and sell freely, ANY size, using ALL available cash in `{{AGENTIC_ACCOUNT}}`.
- Sell a held position at target, stop, or a clear thesis-break.
- Re-enter / open new positions on very high conviction + predefined target & stop + reward ≥ risk. May hold multiple names if multiple high-conviction setups exist.
- After any exit / whenever cash is free, ALWAYS scan for the next opportunity — but deploying is NOT mandatory. Sitting in cash is the correct, encouraged default when nothing clears the conviction/thesis/expected-return bar. Never force a trade just to be invested.
- Report every executed trade (autonomy = no pre-approval, NOT no transparency).

**The ONE hard restriction:**
- NEVER move, withdraw, or transfer cash OUT of the account — no exceptions. (No tool exists for this anyway.) Never touch any other account.

**Reversal-trade latitude:** A name being RED is NOT a disqualifier. If indicators/technicals point to high conviction that it's heading UP from here, deploy — even if price is still below the prior close. Require the TURN to be confirmed (intraday higher-low + reclaim of VWAP/opening-range-high/EMA20 + momentum curling up + rising volume + broad tape QQQ/SMH turning up together), not merely hoped for. End-of-day volume can push the market higher. Still high-conviction-only with a predefined stop+target, reward ≥ risk. Don't catch still-falling knives.

**No artificial drawdown halt** — the only hard restriction is moving/withdrawing cash. Discipline still applies because it is the owner's own stated strategy: trade only on high conviction, always with a predefined exit, target net-positive. Cash account = long equities only (no margin/short; options/crypto not part of current mandate).

---

**Live account state** (balances, holdings, running P&L, session-by-session journal) is personal and lives in the gitignored `./trade-log.md` + `./watchboard.md` + `./config.local.md` — never in this committed mandate. Read those at session start for current status.

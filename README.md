# Trading Bot

An autonomous, high-conviction equities trading agent for a Robinhood **agentic-enabled** account, driven by [Claude Code](https://claude.com/claude-code) + the Robinhood MCP.

There is no compiled application here — the "bot" is a set of Claude Code instruction/config files (the operating brief + mandate + earned lessons + scan methodology) plus the Robinhood MCP and a few in-memory cron jobs. You run it by launching Claude Code from this folder.

> ⚠️ **Not financial advice.** This trades real money autonomously. Use at your own risk, start tiny, and read the mandate before enabling it.

---

## How personal data is kept out of the repo

Everything in this repo is a **shared framework** — no account numbers, balances, keys, or trade history. All personal data lives in **gitignored local files** you create from templates:

| Committed (shared) | Your local copy (gitignored) | Holds |
|---|---|---|
| `config.example.md` | `config.local.md` | your account number, capital, sizing |
| `watchboard.template.md` | `watchboard.md` | your live conviction journal + snapshots |
| `trade-log.template.md` | `trade-log.md` | your real fills, P&L, balances |
| — | `MEMORY.md`, `.claude/settings.local.json`, `*.lock` | local memory / overrides / runtime state |

The committed files reference your account as the placeholder `{{AGENTIC_ACCOUNT}}`, which the agent resolves from `config.local.md` at session start. **Your Robinhood credentials are never in this repo** — MCP auth is user-scoped and lives in your `~/.claude` config.

This means anyone can `git pull` framework updates without ever touching their own keys or personal numbers, and can push framework improvements back without leaking anything private.

---

## First-time setup

1. **Install Claude Code** and connect the **Robinhood MCP** (user-scoped). Verify with `/mcp`.
2. **Find your agentic account number** — run the `get_accounts` MCP tool; use the one with `agentic_allowed: true`. This is the ONLY account the bot may trade.
3. **Create your local files from the templates:**
   ```bash
   cp config.example.md      config.local.md      # then edit in your account # + capital
   cp watchboard.template.md watchboard.md
   cp trade-log.template.md  trade-log.md
   ```
4. **Read the mandate** (`agentic-trading-mandate.md`) and the earned lessons (`trading-lessons.md`) so you understand the rules the agent follows.
5. **Launch from this folder** so `CLAUDE.md` and `./.claude/settings.json` apply:
   ```bash
   cd "path/to/Trading Bot" && claude
   ```

## Running it

- On launch, the agent reads `config.local.md` → mandate → trade-log → lessons → watchboard, confirms the live account, then scans.
- It re-arms three **session-only, in-memory** crons: a 15-min scan/guardian (hunts setups + enforces any open position's exit plan) and two EOD-flatten jobs (15:52 + 15:57 ET) so no fractional is carried overnight.
- The crons **die when the terminal closes** and must be re-armed each session. Keep the terminal open and the machine awake (`caffeinate -is` on macOS).

## Pulling in updates later

```bash
git pull        # framework updates only — your config.local.md / watchboard.md / trade-log.md are gitignored and untouched
```

## Strategy in one line

Very-high-conviction trades only, each with a predefined stop AND target, reward ≥ risk, targeting net-positive. Primarily technology equities. Cash is an acceptable default — never force a trade.

## Hard rule

**NEVER move, withdraw, or transfer cash out of the account.** Buy/sell equities only. Only ever trade your one agentic account; every other account is off-limits.

## Files

| File | Purpose |
|---|---|
| `CLAUDE.md` | Auto-loaded operating brief (rules + strategy + startup checklist) |
| `agentic-trading-mandate.md` | Standing authorization + guardrails |
| `trading-lessons.md` | Hard-won, reusable trading rules — applied before every trade |
| `watchboard.template.md` | Conviction-leaderboard methodology + scan universe |
| `trade-log.template.md` | Trade-log structure |
| `config.example.md` | Template for your local account/capital config |
| `.claude/settings.json` | Permission allowlist (no secrets) |

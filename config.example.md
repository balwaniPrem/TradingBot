# Local Config — TEMPLATE (safe to commit)

**Setup:** copy this file to `config.local.md` and fill in your own values.
`config.local.md` is gitignored, so your personal data never reaches the repo.

```
cp config.example.md config.local.md
```

Then edit `config.local.md`. The agent reads it at the start of every session/cron
to resolve `{{AGENTIC_ACCOUNT}}` and your personal parameters.

---

## Account
- **AGENTIC_ACCOUNT:** `<your Robinhood agentic-enabled account number>`
  - This is the ONLY account the bot may trade. Find it via the `get_accounts`
    MCP tool — it is the one with `agentic_allowed: true`.
  - The bot must NEVER touch any other account.

## Capital / sizing
- **Base capital:** `<e.g. $200>`
- **Default full size:** `<e.g. ~$200>`
- **Default partial size:** `<e.g. ~$100>` (reversal / first-tranche entries)

## Broker connection (NOT stored here)
- Robinhood MCP auth is **per-user** and lives in your user-global Claude config
  (`~/.claude/…`), never in this repo. Nothing secret goes in this folder.
- Confirm the MCP is connected with `/mcp` on launch; re-authenticate if prompted.

## Notes
- Anything personal (real balances, holdings, running P&L) belongs in your
  gitignored `trade-log.md` / `watchboard.md`, not here and not in any committed file.

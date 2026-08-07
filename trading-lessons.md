# Trading Lessons — Robinhood agentic account {{AGENTIC_ACCOUNT}}

A growing log of hard-won, reusable lessons. **Read this on every session start** (it's in the startup checklist) and apply before placing or exiting any trade. Each lesson is a rule we earned by paying for it — not theory.

---

## Lesson 1 — Exits need the SAME high-conviction bar as entries (don't be twitchy)
**Earned:** 2026-06-04, GOOGL.

**What happened:** Bought GOOGL @ $367.98 (~10:23 ET) on a strong thesis (Berkshire $10B + AI capex + rotation into mega-cap software, PT $493). It ran to ~$371. At 12:52 ET I sold @ $371.01 on a *soft, discretionary* read — "mega-cap software looks like it's rolling over, META faded, bank the win." **That read was wrong.** It was a normal pullback/consolidation, not a thesis-break: the uptrend was intact, META recovered, and GOOGL kept making new highs into the $373–374 target zone. ~20 min later I had to **re-buy at $373.00 — our own target price — paying ~$2/sh MORE than I sold for** (~$0.53 round-trip regret on this size, plus we'd have hit the target holding straight through).

**Root cause:** I applied a *mechanical / low-conviction* trail-off ("don't get greedy when momentum decelerates") to what was actually just noise, and mistook a single peer fading + minor stall for a confirmed trend reversal. The exit did not clear a high-conviction bar — but the entry had. Asymmetric rigor: tough to get in, too easy to bail.

**The rule going forward:**
1. **An exit decision must clear the same high-conviction bar as an entry.** Only SELL on one of:
   - (a) **Hard stop hit** — sacred, never negotiate this; or
   - (b) **Target reached** — take it (or trail if momentum is *strongly* accelerating on rising volume); or
   - (c) a **CONFIRMED, high-conviction thesis-break.**
2. **Define "confirmed thesis-break" strictly** — it is NOT a single red candle, one peer fading, or "feels toppy." It requires BOTH: **structure breaks** (loses VWAP *and* prints a lower-low on rising volume) **AND** the macro driver actually reverses with follow-through (e.g. the rotation genuinely flips back, sector leadership changes and *holds*). Until both are true, a pullback in an intact uptrend is **noise — give it room.**
3. **If conviction says a dip is short-term and the thesis is intact, HOLD and let it confirm.** Wait for the downtrend to actually prove itself OR for price to resume toward target. Don't pre-empt the trade's own playbook out of twitchiness.
4. **Anti-chase tripwire:** if I exit a name and then want to re-buy it *higher* in the same session, that is direct evidence the exit was a mistake. Log it, and let it tighten rule #1 next time. (Don't *forbid* re-entry — the re-entry can still be the best setup on the board — but treat the urge as a signal the exit bar was too low.)

**Caveat — this is NOT "hope and hold":** the hard stop stays sacred and we never let a green trade close red by freezing. The lesson narrows only the *discretionary / proactive* exit: raise its conviction bar so we stop selling good trades into normal pullbacks.

### Lesson 1a — Judge exits/re-entries on TOTAL P&L, and bias profit-protecting exits toward HOLDING
**Earned:** same GOOGL 2026-06-04 episode (refinement).

The GOOGL exit was a **profit-protecting** exit — it sold *above* a trailed-up stop and banked **+$0.81**. That changes the evaluation in two ways:

1. **Evaluate the whole sequence on net P&L, not the local "sold low / bought high" optics.** Sell @ $371 then re-buy @ $373 *feels* like a $2 mistake, but the correct frame is total realized + unrealized. Reality: holding straight through = **+$1.32**; what we did = **~+$0.78**. The churn cost **~$0.54 of *potential* profit — it was a SMALLER NET PROFIT, not a net loss.** Before reacting to (or regretting) any exit, compute: *is this actually a net loss, or just a smaller net win?* Calibrate the response to that — a smaller win is suboptimal, not a disaster; don't overcorrect, but do tighten the exit bar.

2. **A profit-protecting exit deserves a HIGHER bar to fire / more willingness to hold through a wobble than a loss-stop.** Its purpose is to lock a gain we already own — not to call the top. When we're green and the trailed stop sits *above breakeven*, a pullback that's likely short-term should lean toward HOLD: the downside is only giving back part of an existing profit, while the upside (thesis resuming to target) is intact. Don't trade a live winner like it's at risk of a loss when it isn't. (Distinct from a stop *below* entry, which protects against a real loss and stays sacred per L1 rule #1.)

**Operating heuristic:** before exiting or re-entering, state out loud — *"net loss or smaller net profit?"* and *"is this stop protecting a gain or preventing a loss?"* — and trade accordingly.

---

## Lesson 2 — The ENTRY and the SCAN are where edge is won or lost (not the hold)
**Earned:** 2026-06-04, GOOGL re-entry retrospective.

We obsessed over managing the GOOGL *hold* (which was fine — capital preserved, +$0.72) while the real money was lost UPSTREAM, at the scan + entry. GOOGL was +3.8% on the day (mid-pack, not weak) — but we **bought it after the entire +3.9% move was already spent** ($358.99→$372.99 happened *before* our $373.00 entry), so we captured ~0%. Meanwhile 12 of the day's top ~18 movers (RDDT +8.7%, HOOD +5.4%, MDB +4.3%, NBIS +3.5%, SHOP +3.4%, NET +3.2%, CRDO +3.1%, ...) were **outside our 18-name basket** — we never even looked. Within the basket, MSTR/MRVL/NVDA/TSM all beat GOOGL since entry.

**Five flaws + the fixes:**

### 2a — Extended-entry blindness → add an entry-quality filter
We bought a leader that had already run. **Before entering, measure how much of the move is left:** distance above VWAP / opening-range, % of ATR already used, position within the day's range. Prefer **fresh breakouts or early-move names**, not ones already extended +3–4%. A great company at a late entry = a bad trade. Entry price IS the edge.

### 2b — Anchoring/familiarity bias → rank the whole field BLIND to what we last held
We re-entered GOOGL because we knew the story, not because it topped a clean screen. **Rank every candidate cross-sectionally on the same yardstick, ignoring prior holdings.** The name we just traded gets no bonus. (Distinct from L1's anti-chase: that's about exits; this is about not letting recency pick the entry.)

### 2c — Universe too narrow / too mega-cap → widen it, and respect beta
The biggest % moves live in higher-beta momentum + smaller names. An 18-name mega-cap basket structurally caps upside — GOOGL is low-beta, so even a *correct* call nets pennies. For a small account trying to GROW, when conviction is high, favor names with enough daily range to make a right call worth it. **Expanded universe is in ./watchboard.md "Scan universe v2."**

### 2d — Narrative over price → price/RS leads, narrative only confirms
We built a "rotation into mega-cap software" thesis and let it override raw relative-strength ranking; the tape never confirmed it (semis just chopped). **Rank by price/momentum/RS first; use narrative only to confirm or break ties — never to override a weaker-ranked name into the top slot.**

### 2e — Volume confirmation → gap CLOSED (2026-06-04) via WebFetch RVOL
The MCP quotes give no volume, but we can WebFetch it: `finance.yahoo.com/quote/TICKER` returns price + today-volume + avg-volume in one call (fallback: stockanalysis.com page + /statistics/). Compute **pace-adjusted RVOL = (vol-so-far ÷ fraction-of-session-elapsed) ÷ avg-daily-vol**; >1.5x confirms, ~1x = price moving on light volume (SUSPECT), >2.5x strong. Narrow to top ~5 on price first, then RVOL-confirm those (don't fetch all ~50). Proof it matters: 2026-06-04 NVDA was our #1 challenger on price all afternoon, but RVOL ~0.9x (unconfirmed) while MRVL ran ~2.2x+ (volume-backed) — volume reranked the quality.

### 2f — Don't "fix" a miss by chasing the day's biggest gainer
Seeing RDDT +8.7% after the fact and buying it is just flaw 2a again (late entry on a spent move). **Apply these lessons to the NEXT fresh setup, not a panic-rotation into today's top mover.**

**One-line takeaway:** spend the discipline on *what* to buy and *at what price*, scanned wide and ranked blind — the hold mostly takes care of itself.

---

## Lesson 3 — Act at the TURN of a washout: partial size on a confirmed curl, don't wait for the whole tape to go green
**Earned:** 2026-07-15 (user feedback), semis washout day.

**What happened:** Semis sold off hard intraday (SMH −4.1% at the low ~12:07–12:43 ET) while the BROAD market held green (SPY +0.2–0.4% the whole time). SMH then curled up making higher-lows, recovering to −1.8%; AVGO reclaimed green (+1.6%) and NBIS curled to +2.4%. I stayed fully cash the entire day, repeatedly noting "no volume-confirmed leader" — but I never *actively* pulled RVOL on the turn candidates at the moment they curled. User: too passive; that washout-and-reverse (with the broad market holding) is exactly the capitulation-reversal edge, and I under-weight it by demanding every box tick at once.

**Root cause:** I treated "sector index still red" as a veto and waited for SMH itself to go green — which never happened (it stalled at −1.8%). But the setup doesn't require the sector to be green; it requires a *confirmed curl in a leader on a supportive broad tape.* I also checked RVOL only passively (noting its absence) instead of proactively fetching it on the 1–2 leaders at the turn.

**The rule going forward (user-chosen calibration):**
1. **Loosen the TAPE requirement, not the entry-quality discipline.** On a **confirmed intraday curl** in a leader (higher-low + VWAP reclaim), with **SPY supportive (green/flat)** and **pace-adjusted RVOL >1x on that leader**, deploy **PARTIAL size (~$100 of ~$200)** with a stop just under the recovery low — **EVEN IF the sector index (SMH) is still red.** Keep ~$100 dry.
2. **Actively RVOL-check the 1–2 turn candidates AT the moment of the curl.** Don't write "no volume-confirmed leader" without having fetched the number. The active check at the turn is the whole point of the capitulation-reversal rule.
3. **Sizing scales with confirmation:** still-red-sector reversal = partial (~$100); fully supportive/green tape + >1.5x confirmation = full size. A washout-reversal confirmed on >1.5x volume is a top-tier setup, not a tentative one.
4. **Unchanged:** still require the curl + VWAP reclaim + RVOL; still don't chase a vertical spike (L2a) or catch a knife still making new lows on high volume. This loosens *when the tape qualifies*, not *what a clean entry looks like*.

**Honest caveat from the earning day:** even under this rule, 2026-07-15's specific bounce was marginal (recovery stalled below green, whippy action, volume never clearly >1x) — so it may still have been a small/no trade. The lesson is about *actively hunting and sizing into* the turn, not that every bounce is a buy.

---

## Lesson 4 — On a CONFIRMED strong-trend day, take an early continuation entry; don't let pullback-discipline + 15-min cadence make you miss the whole move
**Earned:** 2026-06-17, 2026-06-18, and 2026-07-21 (three-peat) — all strong risk-on semis trend days we sat out entirely, flat, while SMH ran +4–6%.

**What keeps happening:** Gap-up risk-on open on CONFIRMED heavy volume (7/21: MU 3.4x, NBIS 3.9x RVOL; SMH held +3–4% and made new highs midday — NOT a fade). I correctly decline to chase the +8% open (L2a), then wait for a pullback-to-VWAP-hold. One of two things then happens: (a) the name that pulls back FAILS its hold (MU broke $927 on 7/21) — good that I didn't buy it; OR (b) the leaders that DON'T pull back just grind higher all day and run away (NBIS +8%→+13%, MU reversed off $924 and ran $945→$956). Either way I end the morning flat while the sector rips. Compounding it: the **15-min cron only sees snapshots** — MU's continuation break >$945 happened *between* the 10:26 and 11:28 fires, so even when a valid trigger fired I couldn't act on it live.

**Root cause:** The pullback-hold entry is the *highest-quality* entry, but on a strong-trend day with a durable catalyst the deep pullback often never comes (or comes only as a failed-hold knife). Demanding it = structurally missing confirmed moves. The snapshot cadence makes it worse.

**The rule going forward:**
1. **When the setup is CONFIRMED — heavy RVOL (>2x) on the leaders + broad risk-on tape (SMH & SPY green) + gap HOLDING 30+ min (not fading like a dead-cat) — treat an EARLY CONTINUATION entry as valid, not just the pullback.** Specifically: a tight-consolidation-near-HOD that holds for 2+ bars, bought on the break of the consolidation high with a stop just below the consolidation (tight stop offsets the extension → R:R still ≥1.5). Don't wait only for a deep VWAP pullback that may never print.
2. **Partial size (~$100) is the risk control for the extension**, not staying flat. A confirmed trend day is exactly when the L3 aggression should apply — deploy partial early, add on a pullback if one comes.
3. **Distinguish this from a fade day (Mon 7/20):** the gate is VOLUME + gap-HOLD. 7/20 bounced on 0.55x and faded → correctly cash. 7/21 gapped on 3.4x and HELD/extended → should have participated. The RVOL check IS the discriminator; when it says >2x and the gap holds, act.
4. **Cadence:** on a confirmed trend day, tighten monitoring (don't rely on the 15-min snapshot to catch a continuation break). If attended, watch live; if not, accept that an early partial entry (which the cron CAN place at a scan) beats waiting for a break it will structurally miss between fires.

**One-line takeaway:** cash is correct on light-volume fades (7/20), but on a >2x-volume gap that HOLDS (7/21), waiting for a perfect pullback = missing a confirmed move — take the early continuation with a tight stop and partial size.

---

## Lesson 5 — Rank on TREND QUALITY + entry availability, not raw day-%; the highest-% names are usually the most extended
**Earned:** 2026-08-07 (user feedback), TSLA.

**What happened:** Broad risk-on grind-up day (QQQ +0.9%, SMH +1.4%, SPY +0.6%, all steadily green). Our scan ranked by raw day-% first, so the top slots were PLTR +9.5%, RDDT +7.9%, the +6% software earnings-gappers — every one EXTENDED and/or chopping at HOD, un-buyable by our own extension guard (L2a). We correctly passed them cycle after cycle — and sat cash all morning. Meanwhile **TSLA, ranked ~11th at "only" +3.3%, was quietly the cleanest TREND on the board:** gapped +0.9%, ran to +2.8%, pulled back to VWAP (~$323) by 10:10 and HELD (higher-low), then made a steady orderly higher-high/higher-low grind $323→$331 over the next hour. It offered a textbook non-extended VWAP-pullback entry at ~$323–324 that we never drilled into — because it wasn't a top-% name.

**Root cause:** We conflate "highest day-%" with "best setup." Raw relative-strength ranking structurally surfaces the names that have ALREADY moved most (hence most extended); the extension guard then correctly vetoes them — so we stare at un-buyable leaders and pass all day. A lower-% name in a clean, early, orderly uptrend WITH an actual entry is a BETTER trade than a +9% name chopping at HOD, but our process buried it at rank 11 and never inspected its structure.

**Honest caveat (so the fix is right, not just agreeable):** TSLA's grind ran on ~0.47x RVOL (below average), so by L2e's letter it wasn't "confirmed" — and that dismissal is exactly the second half of the flaw. On a BROAD risk-on grind-up tape, an orderly multi-bar higher-low trend on average/light volume reflects a LACK of sellers (no distribution), not a lack of demand — it is tradeable. Light volume is a red flag for a vertical SPIKE (L2e) or a RED-name reversal (L3), NOT for a calm, persistent, low-volatility uptrend on a green tape. Distinguish the two.

**The rule going forward:**
1. **Score TREND QUALITY + ENTRY AVAILABILITY as a PRIMARY factor, not a tiebreaker.** Among the day's green names, rank a *smooth orderly higher-low uptrend with a non-extended entry (VWAP pullback / early-stage)* ABOVE a *higher-% but extended/choppy-at-HOD leader.* The question is not "who's up most?" but "who's in the cleanest tradeable trend with the move still AHEAD of it?"
2. **Each cycle, actively drill into 1–2 modest movers (+2–4%) in ORDERLY trends — not just the +6–10% leaders.** A name quietly making higher-lows all morning is a candidate even at rank 8–12 on raw %. Inspect its structure; don't dismiss it for low rank.
3. **On a broad risk-on grind-up day, RELAX the volume gate for a clean orderly trend.** Don't demand >1.5x RVOL for a multi-bar higher-low uptrend when SPY/QQQ/SMH are all green and rising; average/light volume + steady higher-lows = no distribution = fine. Keep the strict volume gate for VERTICAL spikes (L2e) and RED-name reversals (L3). Partial size (~$100) manages the lighter-confirmation risk.
4. **The VWAP-pullback-hold on a leader is the highest-quality entry (mandate) — hunt it actively, regardless of the name's %-rank.** TSLA printed exactly that at 10:10 and we missed it because we were anchored on the extended top-% names. When ANY watch-name pulls to VWAP and holds a higher-low on a supportive tape, inspect it immediately.

**One-line takeaway:** rank by tradeable trend quality + entry availability, not raw day-% — the highest-% names are usually the most extended, and hunting only them makes us pass all day while clean catchable trends (TSLA: a smooth $323→$331 grind off a VWAP hold) run without us.

---

## Lesson 6 — High-conviction entries cluster EARLY; grade a midday continuation as LOWER conviction — miss the A+, wait for the next A+, don't take the B leftover
**Earned:** 2026-08-07 (user feedback), TSLA round-trip (−$0.64) — the direct sequel to L5.

**What happened:** TSLA's A+ entry was the morning VWAP-pullback-HOLD at ~$323 (10:10) — non-extended (+0.9% then), maximum move ahead, on the opening structure. We MISSED it (the L5 fixation on extended top-% leaders). By the time we'd encoded L5 and drilled TSLA (11:20–11:38), the only entry left was a midday breakout-CONTINUATION at $332.30 — AFTER the name had already run $322→$333.73 (+3.5%) on light day-RVOL (~0.5x). We took it (defined stop, R:R 1.8, partial size — a legitimately *structured* trade), it failed to follow through, and stopped out −$0.64.

**The insight (user):** Chasing never works well. The midday continuation was a form of reaching — the high-conviction, move-still-ahead setup was the MORNING VWAP-hold; the midday breakout was the lower-conviction leftover after most of the intraday range was spent. Hunt and EXECUTE the early high-conviction setups; do NOT compensate for missing one by taking a late continuation in the same name just to participate.

**Honest nuance (do NOT over-correct):** The STOP worked perfectly — instant, defined, tiny loss. That is risk management SUCCEEDING, not the lesson. And this does NOT revert L4 (confirmed early continuations on strong-trend days stay valid) or L5 (still drill modest movers). The refinement is CONVICTION-GRADING the entry by how early/non-extended it is — not refusing to trade. One stop-out is also partly variance; the point is the entry was B-grade, not that structured trades are bad.

**The rule going forward:**
1. **High-conviction entries cluster EARLY** — the opening-range hold, the first VWAP-pullback-reclaim, the fresh breakout off the morning base. That's where move-left is greatest and R:R richest. Be READY and drill clean candidates hardest in the first ~30–90 min (where L5's "drill the modest movers" pays most).
2. **Grade a midday continuation as LOWER conviction than a morning entry in the same name.** Once a name has run most of its intraday range (roughly >2.5–3% off the open) and/or is on light day-RVOL, a breakout-continuation is B-grade — smaller move left, compressed R:R. Require genuinely non-extended + volume-backed; else SIZE DOWN hard or PASS.
3. **Miss the A+ entry → wait for the NEXT A+ setup. Do NOT take the B-grade leftover in the same name to "participate."** Missing a setup costs nothing; a forced B-entry costs real money. The next clean setup (another name, or a genuine re-base) is worth more than the tail of a move you already missed.
4. **"Capture the upside" (L5) = catch the clean EARLY setups — not take late continuations.** The mandate's aggression is about being READY and DECISIVE on A+ entries, not lowering the entry bar as the day ages.

**One-line takeaway:** the edge is the early, non-extended, move-still-ahead entry — miss it and you wait for the next one; the midday continuation after a spent move is a chase in a nicer suit, and chasing never works well.


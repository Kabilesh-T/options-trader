---
name: "market-summary"
description: "End-of-day or end-of-week market summary for Kabilesh's options trading: index moves, VIX zone, why it moved, our open trades, and what to watch next. Use for 'how was the market today', 'weekly recap'."
---

# Market summary (daily or weekly)

Kabilesh paper-trades $5-wide credit spreads on QQQ, SPY, IWM and GLD (IBKR paper account, sized as $10,000 USD). He wants replies short and in simple language. Not financial advice: describe, don't predict.

Pick the mode from the request: "today" / "end of day" → DAILY. "this week" / "weekly" / a Friday-evening or weekend ask → WEEKLY. If unclear, DAILY.

## 1. Numbers (IBKR connector; load tools with ToolSearch)
Contract ids: SPY 756733, QQQ 320227571, IWM 9579970, GLD 51529211 (all @SMART); VIX 13455763@CBOE; S&P 500 index 416904@CBOE.
- DAILY: one get_price_snapshot batch with last + change (+ prior_close).
- WEEKLY: get_price_history (ONE_DAY bars, ~10 steps) per ETF; week % = last close vs prior Friday's close. Also the week's high/low for SPY and QQQ.
- For each ETF: 50-day average = mean of the last 50 completed daily closes (55 daily bars, drop today's partial bar); say above/below and by how much.
- After 1:00 pm Pacific the snapshot can show after-hours trades (23/5 stock trading): call it "about" the close.
- On "Service Unavailable" or empty results, wait ~30 s and retry once.

## 2. Why it moved
WebSearch with the full current date (e.g. "stock market today December 15 2026"). CHECK the date on every result: results from an earlier year are common and must be ignored. Use 1-3 real reasons from sources dated today/this week and cite them. If nothing current is found, say you couldn't find a clear reason instead of guessing.

## 3. Our trades
Use the trade-check skill's steps briefly: for each open trade, underlying price vs short strike (distance in $ and %), spread value and approx P&L (option quotes are ~15 min delayed), and whether any exit is close. Note if a GTC take-profit filled today.
WEEKLY also: trades opened/closed this week and their P&L, total P&L, and go-live progress from the playbook summary (Claude Docs container {kind: project, id: 94ca6ce0-43ef-4a48-a109-7c971db0e667}, node 7d036a92-c2a3, summary paragraph mxfstkvn595.8423), plus any update to the "Skipped trades" table.

## 4. What it means for us (playbook)
- VIX zone: <15 skip; 15-25 normal (delta ~0.20); 25-35 half size, delta ~0.15; >35 no new trades. Say if it changed zone.
- Trend per ETF: below 50-day → bear calls; above → bull puts; within 3% and VIX 15-25 → iron condor.
- Any big-move day (>2%) means no new trade that day.

## 5. What to watch next
WebSearch upcoming: FOMC decision date, CPI, jobs report, PCE, market holidays and early closes. Flag anything within 2 days (event rule: no new trades). For tomorrow / next week give possible paths in plain words (e.g. "a bounce would push SPY toward our $725 line; a further drop helps us"), not predictions.

## Format
DAILY: one-line headline, a small table (Price, Today % for SPY, QQQ, IWM, GLD, VIX), "Why" (1-3 bullets with cites), "Our trade" (2-3 bullets), "What it means / tomorrow" (2-3 bullets).
WEEKLY: same table with Week % and vs 50-day columns, then "This week's trades", "Why the market moved", "Next week's calendar", "Plan". Keep it under ~250 words.
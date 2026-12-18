---
name: "trade-check"
description: "Check Kabilesh's open paper option trades against the playbook exits, report P&L in simple words, and close and log trades that hit an exit. Use for 'how's our trade', 'did it close', end-of-day checks."
---

# Trade check

Paper account, IBKR connector (REVIEW_AND_APPROVE). Reply short and simple: price, distance to the short strike, spread value, P&L, action.

## 1. What's open
get_account_orders (show_completed true) and get_account_trades (TODAY or DAYS_7). get_account_positions can error; fall back to orders/trades. Cross-check the open rows in the Paper Trades dashboard (artifact df8e6995-b326-4f9e-8719-4734e719741b, datasets/trade).
- If the GTC take-profit shows FILLED: the trade is closed. Realized P&L = sum of realized_pnl on the closing fills (already net of fees). Go to step 4.
- If the take-profit order is missing (not working, not filled): tell him and offer to stage it again.

## 2. Price it
Quote the underlying (realtime) and both legs (bid_ask; delayed ~15 min, retry once if empty).
- Cost to close (natural) = short ask − long bid. Mid = short mid − long mid.
- P&L ≈ (entry credit − cost to close) × 100. Say prices are delayed.

## 3. Exits, in order
1. ETF closed past the short strike → EXIT.
2. Cost to close ≥ 2× entry credit → EXIT (stop).
3. Cost to close ≤ 50% of credit → take-profit should fill on its own; if it hasn't, check the order.
4. Date ≥ time stop (7 days before expiry) → EXIT.
5. Within 1-2 days of a Fed decision and up ≥ 30% → CLOSE.
Otherwise HOLD. Never move a stop or the take-profit target; never roll a loser.

To exit: stage BUY of the reversed combo (old short +1, old long −1) at a LIMIT near the natural cost, DAY; after it fills, remind him to cancel the GTC take-profit (it is a separate order).

## 4. Log a closed trade
Playbook: Claude Docs container {kind: project, id: 94ca6ce0-43ef-4a48-a109-7c971db0e667}, node 7d036a92-c2a3; read with view sinceRev first; in the trade's row of table mxfstkvn595.8504 fill Opened → closed, Exit, P&L ("+$55 (48% of max)"), Closed by, Lesson; update summary paragraph mxfstkvn595.8423 (closed count, wins, total P&L, go-live progress, open count). Full ids only.
Dashboard: set status "Closed", exit_value, realized_pnl, closed_date on the row in trade.json; upload_asset, then db_write update datasets/trade with the new source.url (ifVersion).
If a trade we skipped is being tracked in the playbook's "Skipped trades" table, update its outcome too.

## 5. Market line
One or two lines: SPY, QQQ, IWM, GLD % change and VIX, and whether VIX moved into a different playbook zone (15/25/35).
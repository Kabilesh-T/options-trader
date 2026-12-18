---
name: "open-credit-spread"
description: "Stage an approved credit-spread entry in IBKR, then the GTC take-profit after the fill, and log the trade in the playbook and Paper Trades dashboard. Use when Kabilesh says to take a trade."
---

# Open a credit spread

Only after Kabilesh explicitly says to take a specific trade. Paper account only. The IBKR connector is REVIEW_AND_APPROVE: you stage order instructions; he approves them in IBKR. Never claim an order is live until get_account_orders shows it. Reply short and simple.

## 1. Recheck
Re-quote both legs (bid_ask; option quotes are delayed, retry once if empty). Natural credit = short bid − long ask must still be ≥ $1.00 (or the strategy's minimum).

## 2. Entry order
- get_combo_identifier with legs: short leg size −1, long leg size +1.
- create_order_instruction: side BUY, quantity 1, LIMIT, limit_price = −(credit), tif DAY. The negative price means we RECEIVE the credit. Set it a few cents under the natural credit (e.g. natural 1.18 → −1.15).
- Give him the IBKR link from the result and tell him what it should show ("SPY Jan'27 725/730 Bear Call, BUY 1, limit −1.15, DAY").
- If it doesn't fill in 15-20 min: check get_account_orders. No working order = not submitted. Working but unfilled = re-quote and move it $0.05 toward natural.

## 3. After the fill
Confirm with get_account_orders (show_completed) and get_account_trades: actual leg prices → actual credit.
Stage the take-profit right away:
- get_combo_identifier with REVERSED legs (old short +1, old long −1).
- create_order_instruction: BUY, 1, LIMIT, limit_price = +50% of credit (round down to the cent), tif GTC.
- Tell him: it shows as the opposite strategy name (e.g. "Bull Call"), that's correct; it is NOT attached to the entry; if the trade is ever closed by hand, cancel it.

## 4. Exits to state
Stop when the spread costs 2× credit; exit if the ETF closes past the short strike; time stop 7 days before expiry; close 1-2 days before a Fed decision if up ≥ 30%.

## 5. Log it
Playbook (Claude Docs): container {kind: project, id: 94ca6ce0-43ef-4a48-a109-7c971db0e667}, doc node 7d036a92-c2a3. Read with view sinceRev first. Append a row to the trade log table mxfstkvn595.8504 (9 cells: #, Opened → closed, Trade with setup notes, Credit, Exit, P&L, Closed by, Rules followed?, Lesson) and update the summary paragraph mxfstkvn595.8423 ("N trades closed, N wins, total P&L +$X. Progress toward go-live: N of 20 trades. 1 open (#n)."). Always use full ids.

Dashboard: artifact slug df8e6995-b326-4f9e-8719-4734e719741b. Read datasets/trade with db_get (note version; current file is at source.url /_blob/<id>, read it with read_asset). Append a row: id, name, underlying, tag "options", short_contract_id, long_contract_id, short_strike, long_strike, contracts, expiry, entry_date, profit_target_pct 50, stop_multiple 2, time_exit, fed_decision, status "Open", entry_credit (net of fees). Upload the new trade.json with upload_asset, then db_write update datasets/trade (ifVersion) with the new source.url and updated {at, by: "Claude"}.
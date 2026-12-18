---
name: "options-scout"
description: "Scan QQQ, SPY, IWM and GLD for a credit-spread trade that passes Kabilesh's options playbook rules, using live IBKR data. Use for 'scout', 'any trades?', 'look for a new trade'."
---

# Options scout

Paper trading only (IBKR paper account, sized as if $10,000 USD). Read-only: never stage orders from this skill. Not financial advice: it checks his own written rules. Reply short and in simple language.

## Data
Use the Interactive Brokers (IBKR) connector (load tools with ToolSearch). Batch quotes in one get_price_snapshot call. ~30 calls/min limit: on a rate limit or "Service Unavailable", wait ~30-45 s and retry once.

Contract ids: QQQ 320227571, SPY 756733, IWM 9579970, GLD 51529211. VIX 13455763@CBOE. S&P 500 index 416904@CBOE.

Option quotes are DELAYED (~15 min) and the first request often comes back with empty bid/ask: retry once before giving up. Say in the reply that option prices are delayed.

## Gates (stop at the first that fails, and say which)
1. Market open; not in the first 30 min or last 15 min of the session.
2. Events: WebSearch the next FOMC decision and US CPI dates. Either within 2 days → no new trade.
3. Open trades (get_account_positions; if it errors use get_account_orders/get_account_trades): max 3 open, 1 per symbol, max 2 same direction, total max loss ≤ $1,500, and while testing at most 1 open credit spread.
4. VIX: <15 or >35 → no trade. 15-25 normal (short delta ~0.20, allowed 0.15-0.25). 25-35 half size, short delta ~0.15.
5. S&P 500 down >2% → no trade.
6. Per symbol, move vs prior close: <1% go; 1-2% wait 30-60 min; >2% skip.

## Setup per symbol
50-day average = mean of last 50 completed daily closes (get_price_history, 55 daily bars; drop today's partial bar).
- Below 50-day → bear call spread (sell call, buy call $5 higher).
- Above 50-day → bull put spread (sell put, buy put $5 lower).
- Within 3% of 50-day and VIX 15-25 → iron condor (~0.15 delta shorts, $5 sides), total credit ≥ $1.50.
- Snap-back: VIX ≥ 28, ETF ≥ 8% below 50-day, first up day after a down day → put credit spread ~0.15 delta, credit ≥ $1.25, half size.
- No debit spreads (backtest showed no edge). No single stocks until 20 closed trades.

## Pricing
Check every expiry 30-45 calendar days out (weeklies too). Quote $5-step strikes with bid_ask + option_greeks.
- Credit = NATURAL price = short bid − long ask (paper fills only at natural, never mid).
- Credit ≥ $1.00 on a $5 spread; max loss = (5 − credit) × 100 ≤ $500.
- Each leg's bid-ask gap ≤ $0.10.
- Pick the spread that pays most for its delta; break ties toward the steadier ETF (SPY) and the nearer expiry.

## Reply
One recommended trade (symbol, strikes, expiry, natural credit, max loss, short delta, today's move, VIX, checklist ticks), plus at most 2 runners-up in a small table. Or "No trade today" with the main reason per symbol. Offer to set up the order (use the open-credit-spread skill).
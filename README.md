# options-trader

Claude skills for a rules-based options paper-trading routine (IBKR paper account, credit spreads on QQQ, SPY, IWM and GLD).

| Skill | What it does |
|---|---|
| `options-scout` | Checks every playbook rule and finds the best credit spread or iron condor, or says why there's no trade. Read-only. |
| `open-credit-spread` | Stages the entry order for approval, then the GTC take-profit after the fill, and logs the trade. |
| `trade-check` | Checks open trades against the exit rules, reports P&L, and closes and logs trades. |
| `market-summary` | Daily or weekly market recap: moves, VIX zone, why it moved, our trades, what's next. |

Needs the Interactive Brokers (IBKR) connector. The IBKR connector runs in review-and-approve mode: orders are staged, and you approve them in IBKR.

Paper trading only. Not financial advice.

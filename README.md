# options-trader

Claude skills for a rules-based options paper-trading routine (IBKR paper account, credit spreads on QQQ, SPY, IWM and GLD).

| Skill | What it does |
|---|---|
| `options-scout` | Checks every playbook rule and finds the best credit spread or iron condor, or says why there's no trade. Read-only. |
| `open-credit-spread` | Stages the entry order for approval, then the GTC take-profit after the fill, and logs the trade. |
| `trade-check` | Checks open trades against the exit rules, reports P&L, and closes and logs trades. |
| `market-summary` | Daily or weekly market recap: moves, VIX zone, why it moved, our trades, what's next. |

Needs the Interactive Brokers (IBKR) connector. The IBKR connector runs in review-and-approve mode: orders are staged, and you approve them in IBKR.

## Getting started

### What you need

- [Claude Code](https://code.claude.com/docs) installed
- An Interactive Brokers **paper** account
- The IBKR connector set up in Claude

### 1. Install the plugin

Run these in your terminal:

```bash
claude plugin marketplace add Kabilesh-T/options-trader
claude plugin install options-trader@kabilesh-t-plugins
```

Or inside a Claude Code session:

```
/plugin marketplace add Kabilesh-T/options-trader
/plugin install options-trader@kabilesh-t-plugins
```

The skills show up under the plugin name, for example `/options-trader:options-scout`.

### 2. Or load it from a local copy

Handy if you want to edit the skills:

```bash
git clone https://github.com/Kabilesh-T/options-trader.git
claude --plugin-dir ./options-trader
```

### 3. Connect IBKR

Connect the Interactive Brokers connector and sign in with your paper account. The skills read prices and stage orders through it. Nothing is placed until you approve it in IBKR.

### 4. Try it

Ask Claude in plain words:

- "Any trades today?" → runs `options-scout`
- "Take that trade" → runs `open-credit-spread`
- "How's our trade?" → runs `trade-check`
- "How was the market today?" → runs `market-summary`

### Update

```bash
claude plugin marketplace update kabilesh-t-plugins
```

If you use a local copy, run `git pull` in the folder instead.

Paper trading only. Not financial advice.

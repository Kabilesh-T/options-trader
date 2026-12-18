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

### 1. Get the code

```bash
git clone https://github.com/Kabilesh-T/options-trader.git
```

### 2. Load the plugin

**Option A: load it as a plugin (recommended)**

Start Claude Code with the plugin folder:

```bash
claude --plugin-dir ./options-trader
```

The skills show up under the plugin name, for example `/options-trader:options-scout`.

**Option B: copy the skills**

To have the skills in every session without the flag, copy them into your personal skills folder:

```bash
mkdir -p ~/.claude/skills
cp -r options-trader/skills/* ~/.claude/skills/
```

Restart Claude Code after copying.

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
cd options-trader && git pull
```

If you copied the skills (Option B), copy them again after pulling.

Paper trading only. Not financial advice.

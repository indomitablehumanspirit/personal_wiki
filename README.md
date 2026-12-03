# personal_wiki

Personal knowledge base of research notes, written as interlinked markdown pages (`[[wiki-links]]`).

## Contents

- `backtesting/` — notes on testing and validating trading systems (future leak, walkforward, overfitting, permutation tests, bootstrap, feature selection, regimes), based on Timothy Masters' books. Start at `backtesting/index.md`.
- `vol_trading/` — volatility trading notes.
- `skills/` — Claude Code skills distilled from the wiki, for AI agents to use on demand.
  - `skills/backtesting/` — validate trading strategies and avoid leak, overfitting and selection bias.

## Using a skill

Copy the skill folder into your skills directory:

```bash
cp -r skills/backtesting ~/.claude/skills/
```

Each skill is a `SKILL.md` plus optional `references/` files.

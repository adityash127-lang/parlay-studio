# NBA Parlay Studio

A clean, **NBA-only**, **pre-game-only** parlay studio with **auto-tuned per-leg confidence & per-slip correlation**, **all 14 NBA player props (zero spreads)**, a **`$5` Fake-Money Tracker**, **Self-Learning Memory**, **Swap 1 → 2 Odds Matcher**, and **live FanDuel-only odds syncing** via [The Odds API](https://the-odds-api.com/).

## 5 Clean Pages
1. **Picks** — Pick bet amount, leg count, and payout goal (no confusing sliders). View top slips, best single pick per prop, risky legs to skip, Swap 1 → 2 odds matcher, and hidden-leg restore bar.
2. **$5 Tracker** — Starts with **`$5.00` fake cash** (`nba_parlay_studio_paper_v1`). Tells you how to split your balance across your **Top 2 slips**, lets you build your own $5 ticket, draws your balance curve, and tracks wins/losses/ROI.
3. **Learning** — Remembers logged/bet legs (`nba_parlay_studio_memory_v1`), lets you grade `Hit`/`Miss` or actual stats, and automatically shifts future picks based on what hits.
4. **Players & Odds** — Filter tonight's pre-game matchups, edit FanDuel odds inline, view recent game bars, and add custom props.
5. **Live Sync & Info** — FanDuel-only pre-game sync (`bookmakers=fanduel`, started games auto-skipped, all 14 props, zero spreads), paste parser, JSON backups, and the 6 baked-in NBA math repos.

## Baked-In NBA Repos
- `snandyala13/AIBall` • `hacksumn/NBA-Prop-Maker` • `kyleskom/NBA-Machine-Learning-Sports-Betting` • `NBA-Betting/NBA_Betting` • `ejjlittle/ev-betting-model` • `whyjai/SLIPPR`

> **Disclaimer:** For analytical/educational use only. Paper tracker uses fake money only. Your Odds API key stays strictly inside your own browser's `localStorage`.

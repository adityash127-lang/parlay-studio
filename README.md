# NBA Parlay Studio — Live FanDuel-Only Generator

A single-file, **NBA-only** parlay studio with **6 verified NBA GitHub repo math engines** compiled directly into JavaScript plus live **FanDuel-only** odds syncing via [The Odds API](https://the-odds-api.com/).

## Features
- **Doubt / Ban & Swap 1 → 2 Odds Matcher:** Flag weakest/risky legs ("Legs You Might Doubt"), ban legs you think won't hit (with a restore chip bar), or remove any leg and instantly find **2 different other legs** whose combined odds match the removed leg's odds — with one-click swapping into a custom chained slip.
- **Live FanDuel-Only Sync:** Fetches active NBA games and open markets strictly with `bookmakers=fanduel` (`h2h`, `spreads`, `totals`, `player_points`, `player_rebounds`, `player_assists`, `player_threes`).
- **Zero-API Paste Fallback:** Copy/paste real NBA lines straight from FanDuel if you don't want an API key.
- **6 Built-In NBA Repo Engines:**
  - `snandyala13/AIBall` (3-season `ln(σ)` fit + 122K right-skew under-bias)
  - `hacksumn/NBA-Prop-Maker` (4-tier blowout discount + `bias_advanced.json`)
  - `kyleskom/NBA-Machine-Learning-Sports-Betting` (Quarter-Kelly & EV)
  - `NBA-Betting/NBA_Betting` (rest/discipline)
  - `ejjlittle/ev-betting-model` (+EV edge scoring)
  - `whyjai/SLIPPR` (exact-milestone cliff detection)
- **Privacy:** Your Odds API key stays strictly inside your own browser's `localStorage`.

> **Disclaimer:** For analytical/educational use only. FanDuel has no public API for automated bet placement; always review and place bets manually and gamble responsibly.

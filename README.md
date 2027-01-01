# NBA Parlay Studio — Live FanDuel-Only Generator

A single-file, **NBA-only** parlay studio with **6 verified NBA GitHub repo math engines** compiled directly into JavaScript plus live **FanDuel-only** odds syncing via [The Odds API](https://the-odds-api.com/).

## Features
- **Organized 1–7 Workflow + $5 Fake-Money Paper Tracker:** Starts with **`$5.00` fake cash** in a persistent ledger (`nba_parlay_studio_paper_v1`), recommends how to split your current balance across your **Top 2 slips** (`50/50`, `60/40`, or `EV/Kelly`), includes a **Make Your Own $5 Parlay** builder, live **Equity Curve SVG**, `W–L–P` record, Net P/L, ROI%, and 1-click slip settlement that auto-grades matching legs into Learning Memory.
- **Self-Learning Memory & Calibration:** Logs every slip or tracked leg to a separate `localStorage` memory (`nba_parlay_studio_memory_v1`), lets you grade `Hit` / `Miss` / `Push` / `Void` (or enter actual box-score stats to auto-grade), tracks hit rate vs. predicted %, **Brier score**, and flat-1u ROI, and automatically shifts future picks using shrunk Bayesian residual calibration (`actual − rawBaseP`) by prop+direction, player, small-sample, B2B context, and global intercept. Pre-seeded with 7 verified Dec 31, 2026 outcomes.
- **Doubt / Ban & Swap 1 → 2 Odds Matcher:** Flag weakest/risky legs ("Legs You Might Doubt"), ban legs you think won't hit (with a restore chip bar), or remove any leg and instantly find **2 different other legs** whose combined odds match the removed leg's odds — with one-click swapping into a custom chained slip.
- **All 14 NBA Player Props (No Spreads):** Supports `PTS`, `REB`, `AST`, `3PM`, `BLK`, `STL`, `BLK+STL` (Stocks), `TOV`, `PRA`, `P+R`, `P+A`, `R+A`, `Double-Double`, and `Triple-Double` — using **Poisson CDF** for discrete rare-event counts (`BLK`, `STL`, `Stocks`, `TOV`, low `3PM`) and **AIBall `ln(σ)`** for volume props, plus a **Best Leg by Every Prop** board and **Diverse Props** slip toggle.
- **Live FanDuel-Only Sync:** Fetches active NBA games and open player prop markets strictly with `bookmakers=fanduel` (`player_points`, `player_rebounds`, `player_assists`, `player_threes`, `player_blocks`, `player_steals`, `player_blocks_steals`, `player_turnovers`, `player_points_rebounds_assists`, `player_points_rebounds`, `player_points_assists`, `player_rebounds_assists`, `player_double_double`, `player_triple_double`, plus optional `h2h`/`totals` — no spreads).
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

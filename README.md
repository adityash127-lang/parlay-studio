# Parlay Studio — Live FanDuel-Only NBA & NFL

A single-file, browser-based parlay studio with **9 open-source repo math engines** (6 NBA + 3 NFL) compiled directly into JavaScript plus live **FanDuel-only** odds syncing via [The Odds API](https://the-odds-api.com/).

## Features
- **Live FanDuel-Only Sync:** Fetches active games and open markets strictly with `bookmakers=fanduel` (`h2h`, `spreads`, `totals`, NFL & NBA player props).
- **Zero-API Paste Fallback:** Copy/paste real lines straight from FanDuel if you don't want an API key.
- **9 Built-In Repo Engines:**
  - NBA: `AIBall` (3-season `ln(σ)` fit + 122K under-bias), `NBA-Prop-Maker` (4-tier blowout discount + `bias_advanced.json`), `kyleskom` (Quarter-Kelly), `NBA_Betting`, `ev-betting-model`, `SLIPPR` (cliff detection).
  - NFL: `nfl-prop-model` (`Usage Index` & `Implied Team Total` gates), `gridiron-alpha` (Bayesian + vig-removed edge), `nfl-betting-prediction` (temporal benchmark).
- **Privacy:** Your Odds API key stays strictly inside your own browser's `localStorage`.

> **Disclaimer:** For analytical/educational use only. FanDuel has no public API for automated bet placement; always review and place bets manually and gamble responsibly.

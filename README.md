# ⚡ Dutch Blitz Scorekeeper

A mobile-first web app for keeping score in [Dutch Blitz](https://en.wikipedia.org/wiki/Dutch_Blitz). No install, no accounts, no server — open it in a phone browser and play.

## Scoring (official rules)

Each round, per player:

- **+1** for every card played to the Dutch Piles
- **−2** for every card left in the Blitz Pile (penalty configurable)

Rounds continue until a player reaches **75 points** (configurable); highest total wins. Round scores can be negative.

## Features

- Custom player names (2–8 players), color chips matching the four deck symbols
- Tap steppers or type scores directly (numeric keypad opens on mobile; tapping a value selects it so typing overwrites); `Next ▸` or Enter jumps to the next score field
- Sensible starting values each round: Dutch 10, Blitz 5 — adjust from there
- Explicit **Total** (cumulative) per player, live **Round** score next to each name
- Prominent round indicator at the top center with an animated transition when a new round starts
- Live round-score preview (`14 − 6 = +8`) before committing a round
- Running totals, current-leader crown, automatic win detection at the target score
- Undo last round; full score history with tap-to-edit any past round
- Rematch with the same players, or start a new game; "End Game" in settings closes a game early and records it
- Past Games log: finished games listed by date with final standings (History → Past Games)
- Light / Dark / System theme switcher (🌗 → ☀️ → 🌙)
- Everything autosaves to `localStorage` — survives refreshes and works offline

## Run it

It's a single static `index.html`. Serve it any way you like:

- **GitHub Pages:** Settings → Pages → deploy from branch, then open `https://<user>.github.io/DutchBlitzScoring/`
- Or locally: `python3 -m http.server` and open `http://localhost:8000`

Tip: use your phone browser's "Add to Home Screen" to run it like an app.

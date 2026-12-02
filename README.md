# SUNPETAL ESTATE — 24 beds, 8 crops, 4 seasons, 12 orders, 6 upgrades

[![Bounty](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200)
[![Rank](https://make.fun/badge/best-gardening-game-20261201-2200/billkarxyz/sunpetal-estate/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard)
[![Reward](https://make.fun/badge/best-gardening-game-20261201-2200/billkarxyz/sunpetal-estate/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard)

**Play the game in your browser: open `game/index.html` — no install, no server, no network.**

[Play on make.fun](https://make.fun/r/e4ex6rz8) · Built for the [Make the best gardening game](https://make.fun/bounty/best-gardening-game-20261201-2200) bounty.

## What it is

A complete original gardening game. Tend **24 raised beds** through a
28-day calendar of **4 seasons**, grow **8 crops** from sprout to leafy,
budding and ready, keep the soil moist with the watering can in the
gardener's hand, spray aphid outbreaks, fill the harvest basket, sell
produce, install **6 upgrades**, and deliver **12 market orders** to win
the Harvest Crown.

- **24 beds** — every bed shows its crop, growth stage, growth pips, soil
  moisture meter, ready state and aphid warnings.
- **8 crops** — Ember Tomato, Moon Carrot, Pearl Onion, Velvet Lettuce,
  Star Pepper, Honey Pumpkin, Azure Bean and Golden Wheat, each with its
  own seed price, growth time, sell price and favored season.
- **Seed + harvest inventory** — select seeds, right-click a seed chip to
  buy three more, harvest into the basket, or sell the whole basket.
- **Season calendar + weather** — Spring, Summer, Autumn and Winter over
  28 days, with sunny, cloudy, rain and heatwave days and a 3-day forecast.
- **12 market orders** — three active orders with progress, rewards,
  reputation stars and a final Harvest Crown win screen.
- **6 upgrades** — Copper Can, Bee Houses, Glasshouse, Rain Barrel, Wide
  Basket and Golden Trowel.
- **Full loop** — planting, watering, staged growth, pests, energy, coins,
  objectives, tutorial messages, synthesized sound and restart.
- **Everything original** — all art is drawn in code and all sound is
  synthesized with WebAudio; no external assets or network requests.

## Controls

| Action | Key / Mouse |
|---|---|
| Walk | **WASD** or **arrow keys** |
| Use selected tool on nearest bed | **Space** |
| Plant / Water / Harvest / Spray | **1 / 2 / 3 / 4** or click the toolbar |
| Cycle selected seed | **Q / E** or click a seed chip |
| Buy 3 seeds | **Right-click** a seed chip |
| Apply tool to a bed | **Click** the bed |
| Deliver order / sell / upgrade | **Click** the panel buttons |
| Next day | **N** or **NEXT DAY** |
| Mute | **M** |
| Restart after victory | **R** |

## How a year works

Watered crops grow overnight; dry soil stalls growth, rain soaks every
bed, and heatwaves dry soil faster. Crops grow faster in their favored
season. Aphids reduce yield until sprayed. Harvests can be sold for coins
or saved for market orders, which pay more and raise reputation. Energy
refills each morning. Deliver all 12 orders before the year ends to win.

## Files

- `game/index.html` — the complete self-contained game.
- `screenshots/` — four real renders of the game's own code:
  `1-cover.jpg` (dense summer garden, watering action, inventories,
  calendar and orders), `2-market.jpg` (autumn rain and ready deliveries),
  `3-winter.jpg` (winter calendar and glasshouse rows), and
  `4-victory.jpg` (Harvest Crown win screen).
- `main.ts` — hands the game in: copies `game/` + `screenshots/` and writes
  `dossier.json` with the vendored make.fun library.
- `serve.ts` — tiny static server for local play (`node serve.ts`).
- `shots.json` — deterministic screenshot routes used for the renders.

# ⛵ Sailing Steroid

**Speed, sail area and anchoring without guesswork.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for sailors and boat owners who want the number now, not another account.

![Sailing Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/sailing-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Hull speed** (knots)
- **Sail area ratio** (ratio)
- **Anchor chain scope** (m chain)
- **Fuel range** (nautical miles)
- **Passage time** (hours)
- **VMG upwind** (knots)
- **Reefing wind guide** (knots)
- **Battery days at anchor** (days)
- **Mooring cost split** (€/person)
- **Heel comfort margin** (degrees)
- **Water autonomy** (days)
- **Sail cloth cost** (€)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```

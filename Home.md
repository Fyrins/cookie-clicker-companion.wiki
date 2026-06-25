# Cookie Clicker Companion — Wiki

Cookie Clicker Companion is an all-in-one automation mod for Cookie Clicker (Steam / PC). It automates repetitive tasks without touching progression values — achievements and statistics remain unaffected.

The mod is registered under the key `"cookie clicker companion"` via `Game.registerMod(...)`. Each feature can be toggled independently from a draggable, collapsible panel. Settings are saved with the Cookie Clicker save file.

---

## Features

| Feature | Description |
|---|---|
| **Golden Cookie** | Auto-clicks golden cookies and reindeer every 500 ms |
| **Wrath Cookie** | Auto-clicks wrath cookies (red) every 500 ms |
| **Big Cookie** | Clicks the main cookie element every 100 ms |
| **Auto Buy** | Buys the building with the highest CPS/price ratio every 500 ms, and purchases non-excluded upgrades |
| **Wrinklers** | Calls `Game.CollectWrinklers()` every 500 ms once all wrinklers have reached phase 2 |
| **Spell** | Casts Force the Hand of Fate every 500 ms when the Grimoire's magic is fully charged |
| **Fortune** | Clicks fortune news ticker entries every 500 ms |
| **Dragon** | Levels up Krumblor every 500 ms when cost is met (up to level 5) |
| **One Mind** | Flag that allows Auto Buy to purchase the "One Mind" upgrade |

---

## Wiki Pages

- [Architecture](Architecture) — mod structure, init cycle, save/load, CSS injection
- [Auto Buy and Profitability](Auto-Buy-and-Profitability) — ratio formula, synergy calculation, upgrade exclusions
- [Automation Features](Automation-Features) — all 9 features with intervals and conditions
- [Localization](Localization) — language detection, file loading, supported languages
- [Interface](Interface) — panel structure, drag, collapse, toggles, color pickers

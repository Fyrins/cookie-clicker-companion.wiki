# FAQ

---

## Is this mod cheating? Will it ruin my achievements?

The mod never injects cookies, never edits your save values, and never touches your score — the game itself would not consider it cheating in that sense, and the shadow achievement "Cheated cookies taste awful" is never triggered.

However, the mod does play on your behalf, which has real consequences for achievements:

- **Some achievements become trivially easy.** Steam achievements that normally require hours of clicking can unlock with far less effort. Many players consider this unsporting, and it makes leaderboard comparisons meaningless.
- **Some achievements become impossible** while certain features are active. "Neverclick" and "True Neverclick" require never clicking the big cookie during a run — impossible if Big Cookie auto-click is on. "Hardcore" requires never buying upgrades — impossible if Auto Buy Upgrades is on.
- **"Uncanny clicker"** (click the big cookie very fast) is never earned or lost by the mod: it resets the click-speed counter on each auto-click, so that achievement stays in its current state.
- **The shadow achievement "Third-party"** (use a mod) is granted by the web version of the game only, never on Steam.

**What about the new v1.6.0 automations specifically?**

- **Stock Market, Garden, Pantheon:** these perform the same actions you would take yourself — trading stocks, harvesting plants, slotting gods. Any minigame achievements tied to those actions can still unlock naturally as a side effect.
- **Pantheon and Dragon Aura:** both pay their real in-game costs. Placing a god spends an actual worship swap (which recharges over hours). Setting the dragon aura sacrifices one building, exactly as the game's menu does. Nothing is bypassed.
- **Spell (Force the Hand of Fate):** the mod does not inject the golden cookie result — it predicts the outcome using the game's own random seed and skips casts that would backfire. This is the same technique as the community tool [FtHoF Planner](https://joseph3079.github.io/FtHoF-Planner-v5/). No game value is written; the prediction is read-only.

Bottom line: the save file stays clean from the game's perspective, but the mod plays for you. Avoid enabling automation if you care about fair records or milestone integrity.

---

## Does it work on the web version, or only Steam? On both Mac and Windows?

The mod is installed as a **Steam local mod** and works on the Steam version of Cookie Clicker on both Windows and Mac. Installation paths are described in the README.

It is not designed for the browser (web) version of the game.

---

## The Companion panel doesn't show up after I enable the mod — what should I check?

1. Make sure the mod folder is in the correct location (`mods/local/` inside your Cookie Clicker Steam directory).
2. In the game, open the menu and go to **Manage mods**. Confirm the mod is listed and has a checkmark.
3. Use **Save & Reload** (in the same menu) to fully restart the game with the mod active. A plain page refresh is not enough.

If the panel still doesn't appear after these steps, check the browser console (web) or the Steam overlay console for error messages.

---

## How do I change the language?

You don't need to. The mod detects the language Cookie Clicker is currently running in and switches automatically. If your language is not supported, it falls back to English.

To add a translation, see the [Localization](Localization) page.

---

## Why don't I see all the toggles?

Some options only appear when the corresponding game system has been unlocked. For example, the Wrath Cookie and Wrinklers rows are hidden until the Grandmapocalypse is at least stirring, the Spells section is invisible until you have an active Wizard Tower minigame (one Wizard Tower purchased with a sugar lump spent on it), and the Dragon and Dragon Sacrifice rows require the "A crumbly egg" upgrade. The Sugar Lumps row appears once you have earned one billion cookies lifetime. The Fortune row appears once you have bought the "Fortune cookies" upgrade.

Golden Cookie, Big Cookie, Auto Buy Buildings, Auto Buy Upgrades, and Lucky Reserve are always visible regardless of progress.

The panel rechecks unlock conditions continuously, so each row appears automatically the moment its requirement is met — you do not need to reload the game.

---

## Auto Buy isn't buying any buildings — why?

If Auto Buy Upgrades is also active, Auto Buy Buildings pauses whenever at least one eligible upgrade is still available in the store. The mod saves toward that upgrade rather than spending on a building, even if the upgrade is currently too expensive. This is the intended behavior: upgrades take strict priority over buildings when both toggles are on.

Once every eligible upgrade in the store has been purchased, building purchases resume automatically.

If you would prefer buildings to keep buying without waiting for upgrades, turn off Auto Buy Upgrades. Building purchases then proceed without any upgrade gate.

---

## Why didn't Auto Buy purchase a certain upgrade?

Auto Buy Upgrades intentionally skips upgrades that trigger irreversible game-state changes tied to the Grandmapocalypse — things like "Communal Brainsweep", "Elder Pact", and similar upgrades that permanently lock you into an end-of-game path.

The one exception is **"One Mind"** (the upgrade that starts the Grandmapocalypse). Auto Buy Upgrades will purchase it only if you have turned on the dedicated **One Mind** toggle in the Companion panel. That toggle is off by default.

---

## Is it safe to enable Dragon Sacrifice?

Dragon Sacrifice is safe in the sense that it is a deliberate opt-in and causes no data corruption. What it does is allow the mod to pay for Krumblor's higher levels (5 to 26) by sacrificing 100 buildings per level — exactly what the game does when you click the upgrade button yourself, just automated.

The main thing to be aware of: if Auto Buy Buildings is also running, the sacrificed buildings will be purchased back almost immediately, so the net effect is a one-time spike in spending equivalent to the cost of 100 buildings at the time of the sacrifice. In the late game, where individual buildings can cost trillions of cookies, enabling both Dragon Sacrifice and Auto Buy Buildings means accepting that cost repeatedly for each remaining dragon level. That is a deliberate strategic choice, not a bug — but make sure your cookie reserves are healthy before turning both on together.

---

## Does Auto Buy ascend or buy heavenly upgrades for me?

No. Auto Buy Buildings and Auto Buy Upgrades operate only within your current run. They buy buildings and store upgrades from the regular shop. They do not ascend, do not spend prestige points, and do not purchase heavenly upgrades on the ascension screen.

---

## Will a Steam update delete the mod?

No. Local mods are stored in a separate folder that Steam updates do not touch. Your mod files will remain after a game update.

That said, a major Cookie Clicker update may change parts of the game the mod relies on. If something stops working after an update, check the mod's GitHub page for a new release and replace your mod folder with the updated version.

---

## Can I customize the colours of the store ratios?

Yes. The Companion panel includes three color pickers — one for the worst ratio, one for the middle range, and one for the best ratio. Changes take effect immediately in the shop.

---

## Why do the ratio numbers change when I switch between 1, 10 and 100?

The ratio follows the store's bulk selector so it matches the price the game shows. With **1** you see the ratio for a single unit; with **10** or **100** you see the ratio for the whole batch, which is lower because each extra unit costs more than the last. The colors stay the same (the best building is still the best either way), only the numbers shrink. This is display only: Auto Buy always buys one unit at a time at the best ratio, which is the most efficient way to spend your cookies.

---

## How do I update the mod?

Download the latest release from the mod's GitHub Releases page and replace your existing mod folder with the new one. Your in-game settings are saved inside your Cookie Clicker save file, so they are not lost when you update the mod files.

---

## Which Grimoire spells does the mod cast automatically?

The mod automates a single spell: Force the Hand of Fate (the **Spell** toggle). As part of that safe-cast it may also cast Conjure Baked Goods internally, but only to reshuffle a predicted losing draw — it is not a feature you turn on separately. The mod never casts any other Grimoire spell, such as Stretch Time or Spontaneous Edifice. Those stay under your manual control, so the mod will not spend magic on a spell you did not enable.

---

## Is there a separate "Conjure Baked Goods" toggle?

No, not anymore. There is now a single spell toggle, **Spell** (Force the Hand of Fate). Conjure Baked Goods is no longer a feature you enable on its own — it survives only as an internal step of the safe-cast: when the Spell automation predicts a losing draw, it casts a cheap Conjure Baked Goods to reshuffle the outcome and bank a few cookies, then tries Force the Hand of Fate again on the next attempt. You do not need to configure any of this; the single Spell toggle handles it for you.

---

## Does the Sugar Lumps option harvest a lump before it is fully grown?

No. The mod waits until the lump is fully ripe — roughly 23 hours of growth — at which point harvesting is guaranteed to yield exactly +1 lump. It never acts during the earlier random window where the result is uncertain, so you will not accidentally lose a lump by harvesting too early.

---

## Is my save safe?

Yes. The mod stores its settings (which automations are on, your custom colors) inside your Cookie Clicker save file. It reads game state to make decisions, but it never writes cookie counts, achievement flags, or any other game values. If you remove the mod, your save is exactly as the vanilla game left it.

---

## Sources and community tools

The following resources were consulted during development or are referenced by this mod's features. They are useful companions if you want to go deeper into the game's mechanics.

| Resource | What it covers |
|---|---|
| [FtHoF Planner](https://joseph3079.github.io/FtHoF-Planner-v5/) | Interactive tool that predicts Force the Hand of Fate outcomes using the same seed-based scrying technique the Spell toggle uses |
| [Building and Upgrade Calculator](https://coderpatsy.bitbucket.io/cookies/cookies.html) | Detailed profitability calculator for buildings and upgrades; useful for cross-checking the mod's ratio scores |
| [Cookie Clicker Wiki — Pantheon Setups](https://cookieclicker.wiki.gg/wiki/Pantheon#Setups) | Community-vetted god lineups for idle and active play; the basis for the Pantheon automation's two-god idle setup |
| [Garden guide](https://docs.google.com/document/d/1ahOem9Lsg83gAdAMo6Cujxgcrr4c2JA9Fy8qEzw8E2I/) | Comprehensive reference for plant species, growth timings, mutation rules, and harvesting strategies |
| [Cookie Clicker Wiki — External Resources](https://cookieclicker.wiki.gg/wiki/External_Resources) | Community hub listing tools, calculators, and guides for the full game |

[← Home](Home)

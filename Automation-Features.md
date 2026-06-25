# Automation Features

Each automation in Cookie Clicker Companion can be turned on or off independently from the [Companion panel](Interface). Below is a plain-language description of what each one does, when it triggers, and any caveats worth knowing.

---

## Golden Cookie

**What it does:** Clicks golden cookies and reindeer shimmers the moment they appear on screen.

**How often:** The mod checks roughly **twice per second**. If a golden cookie or seasonal reindeer is present, it is clicked immediately on that check.

**Note:** This feature does not click wrath cookies (the red ones during the Grandmapocalypse). That is a separate toggle.

> 🔍 Implementation: [`main.js` L157–L164](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L157-L164)

---

## Wrath Cookie

**What it does:** Clicks wrath cookies — the red shimmers that appear during the Grandmapocalypse.

**How often:** Checks roughly **twice per second**, same as Golden Cookie. The two features are independent and can run simultaneously without conflict.

**Warning:** Wrath cookies can trigger negative effects (Clot, Ruin Cookies, Elder Frenzy with penalties, etc.). Enable this toggle only if you are comfortable with those outcomes.

> 🔍 Implementation: [`main.js` L165–L172](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L165-L172)

---

## Big Cookie

**What it does:** Clicks the large cookie in the center of the screen continuously.

**How often:** Roughly **ten times per second** — one click every 100 ms. This is the fastest interval the mod uses. The mod resets the game's internal autoclicker detection counter after each click, which means it never triggers the "Uncanny clicker" achievement — but that reset does not protect your achievements in general. Because the mod clicks the big cookie for you, the "Neverclick" and "True Neverclick" achievements (which require never clicking the big cookie in a run) become impossible to earn while this feature is on. See [FAQ](FAQ) for the full picture on achievements.

> 🔍 Implementation: [`main.js` L173–L179](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L173-L179)

---

## Auto Buy

**What it does:** Buys the most profitable building available, and purchases any affordable upgrade in the store (with a few important exceptions).

**How often:** Checks roughly **twice per second**.

For a full explanation of how "most profitable" is calculated, which upgrades are skipped, and what the ratio scores mean, see [Auto Buy and Profitability](Auto-Buy-and-Profitability).

> 🔍 Implementation: [`main.js` L246–L281](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L246-L281)

---

## Wrinklers

**What it does:** Pops (collects) all wrinklers at once, recovering the multiplied cookies they have been storing.

**How often:** Checks roughly **twice per second** — but it only pops when every wrinkler slot is occupied by a fully grown wrinkler. Wrinklers are never collected prematurely.

**Why wait for all slots to be full?** Wrinklers multiply the cookies they absorb while feeding, so letting them all reach maturity before collecting maximizes your total return.

> 🔍 Implementation: [`main.js` L180–L188](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L180-L188)

---

## Sugar Lumps

**What it does:** Automatically harvests a sugar lump as soon as it is fully ripe.

**How often:** Checks roughly **twice per second**.

**When does it harvest?** The mod waits until the lump has fully matured (roughly 23 hours of growth). It skips the earlier random window where the outcome is uncertain and acts only once the gain is a guaranteed +1. It is a no-op before that point, so it will never cost you a lump by harvesting too early.

> 🔍 Implementation: [`main.js` L189–L199](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L189-L199)

---

## Spell (Force the Hand of Fate)

**What it does:** Casts the Grimoire spell "Force the Hand of Fate" automatically when the magic meter is completely full.

**How often:** Checks roughly **twice per second**.

**Requirements:**
- You must have unlocked the Wizard Towers' minigame (the Grimoire).
- The spell is cast only when the magic meter is at its absolute maximum. It is never triggered on a partially charged meter, so you will not waste magic.

> 🔍 Implementation: [`main.js` L200–L207](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L200-L207)

---

## Conjure Baked Goods

**What it does:** Automatically casts the Grimoire spell "Conjure Baked Goods" whenever the magic meter holds enough to cover its cost.

**How often:** Checks roughly **twice per second**.

**Requirements:** You must have unlocked the Wizard Towers' minigame (the Grimoire).

**Important — shared magic with Spell:** "Conjure Baked Goods" and "Force the Hand of Fate" (the **Spell** toggle) draw from the **same magic meter**. Because Conjure Baked Goods costs less magic, enabling both toggles at once causes it to fire repeatedly and drain the meter before it ever reaches the maximum that Spell requires. Force the Hand of Fate will never get cast. Enable **one or the other** depending on your strategy: Spell for high-impact golden-cookie-style effects, Conjure for sustained cookie production boosts.

> 🔍 Implementation: [`main.js` L208–L218](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L208-L218)

---

## Fortune

**What it does:** Clicks fortune news items in the ticker at the bottom of the screen whenever one appears.

**How often:** Checks roughly **twice per second**. When the ticker is showing a fortune (a special rare news item marked with a golden symbol), it is clicked immediately. No action is taken for ordinary news items.

Fortune news items can grant cookies, upgrades, or other bonuses. They appear infrequently, making them easy to miss during long sessions.

> 🔍 Implementation: [`main.js` L219–L224](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L219-L224)

---

## Dragon

**What it does:** Trains Krumblor, your dragon, by upgrading him one level at a time until he reaches his final level (level 27).

**How often:** Checks roughly **twice per second**. Each check attempts one upgrade. If the next level is unaffordable at that moment, the check does nothing and tries again later.

**Key points:**
- The mod uses the game's own upgrade routine. Sounds play normally, and the "Here be dragon" achievement fires at level 27 exactly as it would if you had clicked the upgrade button yourself.
- The mod is a no-op once Krumblor is fully trained — there is no risk of it doing anything unexpected after that.
- **Your chosen dragon aura is never touched.** The mod only advances Krumblor's level; it does not change auras.
- **By default, the mod only pays for cookie-cost levels (0 to 4).** Levels 5 to 26 require sacrificing buildings, which the mod never does unless you also turn on Dragon Sacrifice (see below).

> 🔍 Implementation: [`main.js` L225–L241](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L225-L241)

---

## Dragon Sacrifice

**What it does:** Unlocks the second half of dragon training. This toggle is only visible when the Dragon toggle is also available (i.e., after you obtain "A crumbly egg").

**Why it exists:** Krumblor's first five levels (0 to 4) are paid in cookies — expensive, but straightforward. Levels 5 to 26 work differently: each one costs 100 buildings of a specific type, which the game removes from your farm instantly and without any confirmation prompt. Because that is irreversible until Auto Buy rebuilds them, the mod does not do it automatically by default.

Turning on Dragon Sacrifice is an explicit opt-in: once active, the Dragon automation will also advance through the sacrifice levels, paying 100 buildings per level as the game requires.

**Warning:** If Auto Buy is also running, the buildings sacrificed for each dragon level will be repurchased almost immediately — so the actual cost is the price of 100 buildings at the time of the sacrifice, not a permanent loss. This can become very expensive in the mid-to-late game when building prices are high. Make sure your cookie supply is large enough before enabling both toggles together.

> 🔍 Implementation: [`main.js` L242–L245](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L242-L245) (toggle flag) and [`main.js` L225–L241](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L225-L241) (checked inside Dragon)

---

## One Mind

**What it does:** This is a permission toggle, not an automation of its own. When enabled, it allows Auto Buy to also purchase the "One mind" upgrade — the upgrade that starts the Grandmapocalypse.

**Default:** Off. Unless you turn this on, Auto Buy will never trigger the Grandmapocalypse, no matter how many cookies you have.

**How it works:** The "One mind" upgrade comes with an in-game confirmation dialog. If this toggle is active and the upgrade appears in the store, Auto Buy purchases it and automatically confirms the dialog on your behalf.

> 🔍 Implementation: [`main.js` L282–L285](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L282-L285)

---

## Lucky Reserve

**What it does:** This is a modifier for Auto Buy, not a standalone automation. When enabled, Auto Buy keeps a reserve of $CPS \times 6000$ cookies in your bank and spends only the surplus above that threshold.

**Why $CPS \times 6000$?** A golden "Lucky!" cookie pays out up to 15% of your current bank, capped at $CPS \times 6000$ cookies. Maintaining that reserve ensures every Lucky! you click pays its maximum possible amount. See [Auto Buy and Profitability](Auto-Buy-and-Profitability) for the full explanation.

**Note:** Lucky Reserve slows Auto Buy noticeably early in a run while the bank is building up. If you are not chasing golden cookies, leaving this off gives faster progression.

> 🔍 Implementation: [`main.js` L286–L289](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L286-L289)

---

## Summary table

| Feature | Checks | Trigger condition |
|---|---|---|
| Golden Cookie | ~2×/sec | Golden cookie or reindeer on screen |
| Wrath Cookie | ~2×/sec | Wrath cookie on screen |
| Big Cookie | ~10×/sec | Always |
| Auto Buy | ~2×/sec | Always (see profitability page) |
| Wrinklers | ~2×/sec | All wrinkler slots fully grown |
| Sugar Lumps | ~2×/sec | Lump has fully matured (~23 h) |
| Spell | ~2×/sec | Grimoire magic meter at maximum |
| Conjure Baked Goods | ~2×/sec | Grimoire has enough magic for the spell cost |
| Fortune | ~2×/sec | Fortune news item in ticker |
| Dragon | ~2×/sec | Next dragon level is affordable (cookie-cost levels only by default) |
| Dragon Sacrifice | Permission flag | Allows Dragon to also advance through sacrifice levels (5–26) |
| One Mind | Permission flag | Allows Auto Buy to buy "One mind" |
| Lucky Reserve | Modifier | Keeps $CPS \times 6000$ in bank; Auto Buy spends the surplus |

[← Home](Home)

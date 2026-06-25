# Automation Features

Each automation in Cookie Clicker Companion can be turned on or off independently from the [Companion panel](Interface). Below is a plain-language description of what each one does, when it triggers, and any caveats worth knowing.

---

## Golden Cookie

**What it does:** Clicks golden cookies and reindeer shimmers the moment they appear on screen.

**How often:** The mod checks roughly **twice per second**. If a golden cookie or seasonal reindeer is present, it is clicked immediately on that check.

**Note:** This feature does not click wrath cookies (the red ones during the Grandmapocalypse). That is a separate toggle.

> 🔍 Implementation: [`main.js` L150–L157](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L150-L157)

---

## Wrath Cookie

**What it does:** Clicks wrath cookies — the red shimmers that appear during the Grandmapocalypse.

**How often:** Checks roughly **twice per second**, same as Golden Cookie. The two features are independent and can run simultaneously without conflict.

**Warning:** Wrath cookies can trigger negative effects (Clot, Ruin Cookies, Elder Frenzy with penalties, etc.). Enable this toggle only if you are comfortable with those outcomes.

> 🔍 Implementation: [`main.js` L158–L165](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L158-L165)

---

## Big Cookie

**What it does:** Clicks the large cookie in the center of the screen continuously.

**How often:** Roughly **ten times per second** — one click every 100 ms. This is the fastest interval the mod uses. The mod resets the game's internal autoclicker detection counter after each click, which means it never triggers the "Uncanny clicker" achievement — but that reset does not protect your achievements in general. Because the mod clicks the big cookie for you, the "Neverclick" and "True Neverclick" achievements (which require never clicking the big cookie in a run) become impossible to earn while this feature is on. See [FAQ](FAQ) for the full picture on achievements.

> 🔍 Implementation: [`main.js` L166–L172](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L166-L172)

---

## Auto Buy

**What it does:** Buys the most profitable building available, and purchases any affordable upgrade in the store (with a few important exceptions).

**How often:** Checks roughly **twice per second**.

For a full explanation of how "most profitable" is calculated, which upgrades are skipped, and what the ratio scores mean, see [Auto Buy and Profitability](Auto-Buy-and-Profitability).

> 🔍 Implementation: [`main.js` L207–L239](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L207-L239)

---

## Wrinklers

**What it does:** Pops (collects) all wrinklers at once, recovering the multiplied cookies they have been storing.

**How often:** Checks roughly **twice per second** — but it only pops when every wrinkler slot is occupied by a fully grown wrinkler. Wrinklers are never collected prematurely.

**Why wait for all slots to be full?** Wrinklers multiply the cookies they absorb while feeding, so letting them all reach maturity before collecting maximizes your total return.

> 🔍 Implementation: [`main.js` L173–L181](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L173-L181)

---

## Spell (Force the Hand of Fate)

**What it does:** Casts the Grimoire spell "Force the Hand of Fate" automatically when the magic meter is completely full.

**How often:** Checks roughly **twice per second**.

**Requirements:**
- You must have unlocked the Wizard Towers' minigame (the Grimoire).
- The spell is cast only when the magic meter is at its absolute maximum. It is never triggered on a partially charged meter, so you will not waste magic.

> 🔍 Implementation: [`main.js` L182–L189](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L182-L189)

---

## Fortune

**What it does:** Clicks fortune news items in the ticker at the bottom of the screen whenever one appears.

**How often:** Checks roughly **twice per second**. When the ticker is showing a fortune (a special rare news item marked with a golden symbol), it is clicked immediately. No action is taken for ordinary news items.

Fortune news items can grant cookies, upgrades, or other bonuses. They appear infrequently, making them easy to miss during long sessions.

> 🔍 Implementation: [`main.js` L190–L195](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L190-L195)

---

## Dragon

**What it does:** Trains Krumblor, your dragon, by upgrading him one level at a time until he reaches his final level (level 27).

**How often:** Checks roughly **twice per second**. Each check attempts one upgrade. If the next level is unaffordable at that moment, the check does nothing and tries again later.

**Key points:**
- The mod uses the game's own upgrade routine. Sounds play normally, and the "Here be dragon" achievement fires at level 27 exactly as it would if you had clicked the upgrade button yourself.
- The mod is a no-op once Krumblor is fully trained — there is no risk of it doing anything unexpected after that.
- **Your chosen dragon aura is never touched.** The mod only advances Krumblor's level; it does not change auras.

> 🔍 Implementation: [`main.js` L196–L206](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L196-L206)

---

## One Mind

**What it does:** This is a permission toggle, not an automation of its own. When enabled, it allows Auto Buy to also purchase the "One mind" upgrade — the upgrade that starts the Grandmapocalypse.

**Default:** Off. Unless you turn this on, Auto Buy will never trigger the Grandmapocalypse, no matter how many cookies you have.

**How it works:** The "One mind" upgrade comes with an in-game confirmation dialog. If this toggle is active and the upgrade appears in the store, Auto Buy purchases it and automatically confirms the dialog on your behalf.

> 🔍 Implementation: [`main.js` L240–L243](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L240-L243)

---

## Summary table

| Feature | Checks | Trigger condition |
|---|---|---|
| Golden Cookie | ~2×/sec | Golden cookie or reindeer on screen |
| Wrath Cookie | ~2×/sec | Wrath cookie on screen |
| Big Cookie | ~10×/sec | Always |
| Auto Buy | ~2×/sec | Always (see profitability page) |
| Wrinklers | ~2×/sec | All wrinkler slots fully grown |
| Spell | ~2×/sec | Grimoire magic meter at maximum |
| Fortune | ~2×/sec | Fortune news item in ticker |
| Dragon | ~2×/sec | Next dragon level is affordable |
| One Mind | Permission flag | Allows Auto Buy to buy "One mind" |

[← Home](Home)

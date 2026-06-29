# Strategy Modes

Cookie Clicker Companion v2.0.0 introduces a **mode selector** at the top of the Companion panel. Instead of configuring individual toggles one by one, you pick a play style — **Grind**, **Investor**, or **Manual** — and the mod adjusts all the relevant settings in one action.

---

## How it works

At the top of the Companion panel, a row of three buttons lets you choose between Grind, Investor, and Manual. Picking a mode sets several toggles at once to a coherent configuration. You can still flip any individual toggle by hand after that; if you change a toggle that belongs to the mode's preset, the selector automatically returns to **Manual** to reflect that you are now running a custom setup.

Your chosen mode is saved with your Cookie Clicker save file and restored the next time you load the game. The three mode names — Grind, Investor, and Manual — always appear in English regardless of the language the rest of the panel uses.

> 🔍 Mode selector logic: [`src/strategy.js`](https://github.com/Fyrins/cookie-clicker-companion/blob/main/src/strategy.js) · Panel integration: [`src/init.js`](https://github.com/Fyrins/cookie-clicker-companion/blob/main/src/init.js)

---

## Grind — maximum cookie production

**Goal:** push your cookies-per-second as high as possible, as fast as possible.

**What Grind enables:**
- Auto Buy Buildings
- Auto Buy Upgrades
- Dragon Aura (sets Radiant Appetite, which doubles total production once available at dragon level 19)

**What Grind disables:**
- Lucky Reserve — every cookie goes straight toward buildings and upgrades, none held back as a reserve
- Stock Market — no cookies diverted to trading
- Market Offices — no Cursor sacrifices for warehouse upgrades
- Pantheon — the idle lineup is not set, leaving god slots under your control

**When to use it:** early in a run when you want to snowball CPS quickly, or any time growth is the priority and you are not actively chasing income from golden cookies or the Bank. In Grind mode, the patience floor on Auto Buy Buildings (see [Auto Buy and Profitability](Auto-Buy-and-Profitability)) also lets the mod save up toward genuinely impactful top-tier buildings rather than bleeding cookies into cheap ones.

---

## Investor — maximum income

**Goal:** earn as many cookies as possible per unit of time by combining CPS growth with passive income from golden cookies and the Stock Market.

**What Investor enables, on top of building and upgrade auto-buy:**
- Lucky Reserve — keeps $CPS \times 6000$ in the bank so every golden "Lucky!" cookie pays its maximum possible amount
- Stock Market — uses a cost-averaging approach, buying on dips to lower the position's weighted average cost and selling the full position once the price recovers above that average with a margin to cover fees (see [Automation Features — Stock Market](Automation-Features#stock-market))
- Market Offices — upgrades Bank warehouse capacity to allow larger stock positions
- Pantheon — slots Mokalsium (the Mother) in the diamond seat to increase golden-cookie frequency

**When to use it:** mid-to-late game, once you have unlocked the Bank and Temple minigames and have a healthy stream of golden cookies. The gains from Lucky! payouts, trading profits, and Pantheon bonuses compound with each other and with your CPS.

If you have also unlocked the Golden clover seed and the Turbo-charged soil upgrade, combining Investor mode with the [Golden Clover Garden](Golden-Clover-Garden) automation produces the highest passive golden-cookie rate without any manual effort.

**Trade-off:** the Lucky Reserve means a portion of your cookies is always off-limits for purchases. CPS growth is slightly slower than in Grind mode, offset by the extra income the reserve enables.

---

## Manual — full control

**Goal:** run each toggle exactly as you have configured it.

Manual does not change any toggle. It is the state the mod starts in before you first pick a preset, and it is where the selector returns automatically whenever you adjust an individual toggle that belongs to a mode's configuration. Use it when you want a setup that neither Grind nor Investor covers, or when you simply prefer to manage every setting yourself.

---

## Switching mid-run

You can switch modes at any time during a run. When you switch:

- **Grind** or **Investor** applies its preset immediately, overwriting the current toggle states for all the settings it controls.
- **Manual** leaves every toggle exactly as it is.

Switching from Investor to Grind, for example, turns off Lucky Reserve, Stock Market, Market Offices, and Pantheon immediately.

[← Home](Home)

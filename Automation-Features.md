# Automation Features

Each automation in Cookie Clicker Companion can be turned on or off independently from the [Companion panel](Interface). Below is a plain-language description of what each one does, when it triggers, and any caveats worth knowing.

---

## Golden Cookie

**What it does:** Clicks golden cookies and reindeer shimmers the moment they appear on screen.

**How often:** The mod checks roughly **twice per second**. If a golden cookie or seasonal reindeer is present, it is clicked immediately on that check.

**Note:** This feature does not click wrath cookies (the red ones during the Grandmapocalypse). That is a separate toggle.

> 🔍 Implementation: [`main.js` L206–L212](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L206-L212)

---

## Wrath Cookie

**What it does:** Clicks wrath cookies — the red shimmers that appear during the Grandmapocalypse.

**How often:** Checks roughly **twice per second**, same as Golden Cookie. The two features are independent and can run simultaneously without conflict.

**Warning:** Wrath cookies can trigger negative effects (Clot, Ruin Cookies, Elder Frenzy with penalties, etc.). Enable this toggle only if you are comfortable with those outcomes.

> 🔍 Implementation: [`main.js` L214–L220](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L214-L220)

---

## Big Cookie

**What it does:** Clicks the large cookie in the center of the screen continuously.

**How often:** Roughly **ten times per second** — one click every 100 ms. This is the fastest interval the mod uses. The mod resets the game's internal autoclicker detection counter after each click, which means it never triggers the "Uncanny clicker" achievement — but that reset does not protect your achievements in general. Because the mod clicks the big cookie for you, the "Neverclick" and "True Neverclick" achievements (which require never clicking the big cookie in a run) become impossible to earn while this feature is on. See [FAQ](FAQ) for the full picture on achievements.

> 🔍 Implementation: [`main.js` L222–L228](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L222-L228)

---

## Auto Buy Buildings

**What it does:** Calculates the profitability ratio for every building and buys the best one you can currently afford each check. It never stalls for a top-ranked building that is out of reach — buying a cheaper building now means more CPS now, which gets you to the expensive one faster. The one exception is a building type you do not own at all yet: unlocking a new building also unlocks its entire upgrade line, so the mod saves toward it instead of spending on a lesser option.

**How often:** Checks roughly **twice per second**.

**Upgrade priority:** When Auto Buy Upgrades is also active, this toggle stands down only while an eligible upgrade is **affordable right now** — the upgrade is purchased that same tick, then building purchases resume. Unaffordable upgrades do not block buildings: the mod keeps buying buildings until your CPS catches up.

For a full explanation of how "most profitable" is calculated and what the ratio scores mean, see [Auto Buy and Profitability](Auto-Buy-and-Profitability).

> 🔍 Implementation: [`main.js` L423–L447](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L423-L447)

---

## Auto Buy Upgrades

**What it does:** Purchases every affordable upgrade currently in the store, with a few important exceptions (irreversible Grandmapocalypse upgrades are always skipped; "One mind" is skipped unless the One Mind toggle is active). See [Auto Buy and Profitability](Auto-Buy-and-Profitability) for the full skip list.

**How often:** Checks roughly **twice per second**.

**Note:** While this toggle is on, Auto Buy Buildings stands down only while an eligible upgrade is **affordable right now**. Unaffordable upgrades do not stall building purchases — the mod keeps buying buildings until your CPS catches up to the upgrade's price.

> 🔍 Implementation: [`main.js` L408–L421](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L408-L421)

---

## Wrinklers

**What it does:** Pops (collects) all wrinklers at once, recovering the multiplied cookies they have been storing.

**How often:** Checks roughly **twice per second** — but it only pops when every wrinkler slot is occupied by a fully grown wrinkler. Wrinklers are never collected prematurely.

**Why wait for all slots to be full?** Wrinklers multiply the cookies they absorb while feeding, so letting them all reach maturity before collecting maximizes your total return.

> 🔍 Implementation: [`main.js` L229–L236](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L229-L236)

---

## Sugar Lumps

**What it does:** Automatically harvests a sugar lump as soon as it is fully ripe.

**How often:** Checks roughly **twice per second**.

**When does it harvest?** The mod waits until the lump has fully matured (roughly 23 hours of growth). It skips the earlier random window where the outcome is uncertain and acts only once the gain is a guaranteed +1. It is a no-op before that point, so it will never cost you a lump by harvesting too early.

> 🔍 Implementation: [`main.js` L238–L247](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L238-L247)

---

## Spell (Force the Hand of Fate)

**What it does:** Casts the Grimoire spell "Force the Hand of Fate" — but only when the outcome is guaranteed to be a golden cookie. Before every cast, the mod peeks at the result by replaying the game's own random draw in isolation (without actually committing to anything). If the draw would produce a wrath cookie, the mod skips the cast and instead casts a cheap "Conjure Baked Goods" to advance the spell counter. Advancing the counter changes what the next draw will produce. The mod then waits for the magic meter to refill and tries again. This technique — previewing the outcome and steering around bad results — is the same approach used by the community tool [FtHoF Planner](https://joseph3079.github.io/FtHoF-Planner-v5/).

**How often:** Checks roughly **twice per second**.

**Requirements:** You must have unlocked the Wizard Towers' minigame (the Grimoire). The spell is only attempted when the magic meter is completely full.

**How the backfire risk works:** The chance of a backfire is $f = 0.15 + 0.15\,g$, where $g$ is the number of golden cookies already visible on screen. With a clear screen the base risk is 15%; it rises sharply if multiple golden cookies are already present. The mod commits to the spell only when the seeded preview confirms success.

**This is the only spell toggle.** "Conjure Baked Goods" is no longer a feature of its own — it now exists purely as an internal step of this safe-cast (the cheap spell fired to reshuffle a losing draw). Every other Grimoire spell — Stretch Time, Spontaneous Edifice, and so on — is left for you to cast by hand. The mod never spends your magic on a spell you did not enable.

> 🔍 Implementation: [`main.js` L249–L274](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L249-L274)

---

## Fortune

**What it does:** Clicks fortune news items in the ticker at the bottom of the screen whenever one appears.

**How often:** Checks roughly **twice per second**. When the ticker is showing a fortune (a special rare news item marked with a golden symbol), it is clicked immediately. No action is taken for ordinary news items.

Fortune news items can grant cookies, upgrades, or other bonuses. They appear infrequently, making them easy to miss during long sessions.

> 🔍 Implementation: [`main.js` L363–L367](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L363-L367)

---

## Dragon

**What it does:** Trains Krumblor, your dragon, by upgrading him one level at a time until he reaches his final level (level 27).

**How often:** Checks roughly **twice per second**. Each check attempts one upgrade. If the next level is unaffordable at that moment, the check does nothing and tries again later.

**Key points:**
- The mod uses the game's own upgrade routine. Sounds play normally, and the "Here be dragon" achievement fires at level 27 exactly as it would if you had clicked the upgrade button yourself.
- The mod is a no-op once Krumblor is fully trained — there is no risk of it doing anything unexpected after that.
- **This toggle does not change dragon auras.** It only advances Krumblor's level. Aura selection is handled by the separate Dragon Aura toggle (see below).
- **By default, the mod only pays for cookie-cost levels (0 to 4).** Levels 5 to 26 require sacrificing buildings, which the mod never does unless you also turn on Dragon Sacrifice (see below).

> 🔍 Implementation: [`main.js` L369–L384](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L369-L384)

---

## Dragon Sacrifice

**What it does:** Unlocks the second half of dragon training. This toggle is only visible when the Dragon toggle is also available (i.e., after you obtain "A crumbly egg").

**Why it exists:** Krumblor's first five levels (0 to 4) are paid in cookies — expensive, but straightforward. Levels 5 to 26 work differently: each one costs 100 buildings of a specific type, which the game removes from your farm instantly and without any confirmation prompt. Because that is irreversible until Auto Buy Buildings rebuilds them, the mod does not do it automatically by default.

Turning on Dragon Sacrifice is an explicit opt-in: once active, the Dragon automation will also advance through the sacrifice levels, paying 100 buildings per level as the game requires.

**Warning:** If Auto Buy Buildings is also running, the buildings sacrificed for each dragon level will be repurchased almost immediately — so the actual cost is the price of 100 buildings at the time of the sacrifice, not a permanent loss. This can become very expensive in the mid-to-late game when building prices are high. Make sure your cookie supply is large enough before enabling both toggles together.

> 🔍 Implementation: [`main.js` L386–L389](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L386-L389) (toggle flag) and [`main.js` L369–L384](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L369-L384) (checked inside Dragon)

---

## Dragon Aura

**What it does:** Sets Krumblor's primary dragon aura to Radiant Appetite, which doubles your total cookie production, as soon as that aura becomes available.

**How often:** Checks roughly **twice per second**, but this is a one-time action. Once Radiant Appetite is the active primary aura, every subsequent check does nothing.

**Requirements:** This toggle is only visible once you have the "A crumbly egg" upgrade. Radiant Appetite becomes selectable at dragon level 19.

**Real cost:** Switching a dragon aura in Cookie Clicker sacrifices one unit of the highest-level building you currently own — the same cost the in-game menu charges when you drag an aura in manually. The mod pays this cost exactly once. After that, the aura is set and the toggle never acts again.

> 🔍 Implementation: [`main.js` L390–L406](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L390-L406)

---

## One Mind

**What it does:** This is a permission toggle, not an automation of its own. When enabled, it allows Auto Buy Upgrades to also purchase the "One mind" upgrade — the upgrade that starts the Grandmapocalypse.

**Default:** Off. Unless you turn this on, Auto Buy Upgrades will never trigger the Grandmapocalypse, no matter how many cookies you have.

**How it works:** The "One mind" upgrade comes with an in-game confirmation dialog. If this toggle is active and the upgrade appears in the store, Auto Buy Upgrades purchases it and automatically confirms the dialog on your behalf.

**Wrath cookie bundling:** Once the Grandmapocalypse is underway — after "One mind" has been purchased and the angry grandmas appear — this toggle also activates the Wrath Cookie auto-click on your behalf the first time it detects the apocalypse state. The bundling happens once; if you turn Wrath Cookie off afterward, the mod respects that and does not re-enable it.

> 🔍 Implementation: [`main.js` L1038–L1054](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L1038-L1054)

---

## Lucky Reserve

**What it does:** A deliberate savings mode: when enabled, both auto-buy features pause all purchases until your cookie total exceeds $\text{rawCPS} \times 6000$, then spend only the surplus above that threshold. Any purchase that would dip the bank below the reserve is deferred.

**Why $\text{rawCPS} \times 6000$?** A golden "Lucky!" cookie pays out up to 15% of your current bank, capped at $\text{rawCPS} \times 6000$ cookies. The mod uses your raw cookies-per-second — the base production rate without active buffs such as Frenzies or Elder Frenzies — so the reserve stays stable and does not balloon during a ×7 Frenzy. Maintaining that floor ensures every Lucky! you click pays its maximum possible amount. See [Auto Buy and Profitability](Auto-Buy-and-Profitability) for the full explanation.

**Note:** Lucky Reserve slows both auto-buy features noticeably early in a run while the bank is building up. If you are not chasing golden cookies, leaving this off gives faster progression.

> 🔍 Implementation: [`main.js` L1062–L1066](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L1062-L1066)

---

---

## Stock Market

**What it does:** Trades stocks in the Bank minigame using a cost-averaging (DCA) approach. For each stock, the mod tracks a weighted average purchase price. It buys when the current price dips below the stock's long-run resting value and the price has not been seen at this level before — lowering the position's average cost with each purchase. Once the price climbs back above that weighted average by a margin wide enough to cover transaction fees, the mod sells the entire position in one shot.

**Note on timing:** The Bank minigame updates prices roughly once per minute and its trends play out over many minutes or hours. This is a slow, idle mechanic — meaningful gains build up over long sessions, not within a few minutes.

**How often:** Checks roughly **twice per second**.

**Requirements:** You must have unlocked the Bank minigame (spend a sugar lump on your Bank).

**What the resting price is:** Every stock has a natural value it tends to drift back toward. That resting value is:

$$V_{\text{rest}} = 10 + 10 \times \text{id} + (L - 1)$$

where $\text{id}$ is the building's position in the shop (0 for Cursors, 1 for Grandmas, and so on up to 18 for Cortex Bakers) and $L$ is your Bank's current level. Higher-tier buildings have higher resting prices. Buying when a stock is well below this value is the core of the strategy.

**Transaction fees and the overhead factor:** The cost overhead per trade is $1 + 0.2 \times 0.95^{\text{brokers}}$, where each broker reduces the fee rate by 5%. The mod sells only when the current price is at or above the weighted average cost multiplied by that overhead factor plus a small safety margin, guaranteeing the trade is profitable after fees. On a price reversal — the stock switching to a sharp downward mode while still profitable — the mod also exits immediately to lock in the gain.

**The average cost is saved** with your Cookie Clicker save file and restored on reload, so the strategy resumes correctly after a game restart.

**Buildings and upgrades come first:** Stock trading never competes with your growth. On each tick, if the auto-buy is about to spend cookies on a building or upgrade, the market skips buying entirely — it only invests the leftover surplus above the Lucky Reserve that the auto-buy will not use this tick. Of whatever surplus is left, the mod invests at most 25% per tick. During the saving pause for a brand-new building type the auto-buy makes no purchases, so the market can put the full idle surplus to work.

**Brokers:** The mod automatically hires brokers from the Bank's spare cookies. Each broker reduces the base transaction fee by 5 percentage points, lowering what you pay on every buy order and thinning the margin needed to turn a profit. Brokers are hired from surplus cookies that neither buildings nor upgrades have claimed.

**Selling is always allowed.** Selling only adds cookies, so it is never gated by the auto-buy. If a position is underwater, the mod waits for a recovery rather than locking in a loss.

**Note:** Stock prices are influenced by random events and are not fully predictable. This is a heuristic strategy, not a guarantee of profit.

> 🔍 Implementation: [`main.js` L657–L700](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L657-L700)

---

## Market Offices

**What it does:** Upgrades the Market Office inside the Bank, which expands the warehouse. A larger warehouse allows you to hold more shares of each stock, which means larger positions and, in turn, larger profits from the Stock Market automation.

**This toggle is opt-in.** The mod never upgrades offices without it. Enable it only once you are comfortable letting the mod spend Cursors on upgrades.

**How it works:** Each office level costs a fixed number of Cursors, which are removed from your buildings instantly. If Auto Buy Buildings is also running, those Cursors are typically repurchased within a few seconds. The real cost is the cookie price of those Cursors at the moment of the upgrade, not a permanent loss.

**Sugar level gate:** Office upgrades are locked behind your Cursor building's sugar level. A new level becomes available only after you have spent the required number of sugar lumps on your Cursors — so Market Offices does nothing until that condition is met.

**Requirements:** You must have unlocked the Bank minigame (spend a sugar lump on your Bank). This toggle is hidden until that requirement is met.

---

## Garden

**What it does:** Harvests garden plants when they are close to the end of their lifespan and immediately replants the same species in the same spot, keeping the garden productive without attention.

**How often:** Checks roughly **twice per second**.

**Requirements:** You must have unlocked the Farm minigame (spend a sugar lump on your Farm).

**When does it harvest?** A plant's age is tracked on a scale from 0 to 100. The mod acts when a plant is both fully mature *and* has reached age 90 or above — leaving a 10-point buffer before the plant would wither and vanish. This margin absorbs an unusually large age tick (for example, the speed-up caused by a nearby immortal Elderwort) so plants are never lost unharvested.

**Immortal plants are left alone.** Species that never die — such as Elderwort — are skipped entirely.

**Warning:** This automation is destructive. Whatever is planted in your garden will be harvested and replaced. It is not suitable for players trying to breed new species through mutations, since mutations require leaving specific plants undisturbed and in place. If mutation-farming is your goal, keep this toggle off.

> 🔍 Implementation: [`main.js` L313–L335](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L313-L335)

---

## Golden Clover Garden

**What it does:** Fills every plot in your garden with Golden clover plants and keeps them maintained. Each mature Golden clover tile boosts how often golden cookies appear on screen, and the bonuses stack across all tiles — a full garden can roughly double the golden-cookie appearance rate, which translates directly into more Lucky! payouts, Frenzy bonuses, and Force the Hand of Fate opportunities.

**How often:** Checks roughly **twice per second**.

**Requirements:** Two conditions must both be met for this toggle to appear:
- The **"Turbo-charged soil"** upgrade must be purchased. This makes planting free. Without it, each seed costs roughly $CPS \times 7500$ cookies — far too expensive — and the mod never spends cookies to plant, so the feature simply does nothing until this upgrade is owned.
- The **Golden clover seed** must be unlocked (discovered through garden cross-pollination and saved to your seed log).

**Warning:** Like the Garden automation, this is destructive — it harvests non-immortal plants and replaces them with Golden clover. It is not suitable for mutation breeding. Immortal plants are left untouched.

For the full explanation including the frequency math and soil bonuses, see [Golden Clover Garden](Golden-Clover-Garden).

> 🔍 Implementation: [`src/toggles/clovergarden.js`](https://github.com/Fyrins/cookie-clicker-companion/blob/main/src/toggles/clovergarden.js)

---

## Garden Breeder

**What it does:** Cross-pollinates plants in your garden to unlock high-value seeds you do not yet own, working through a fixed priority list: Golden clover first, then Shimmerlily, then Elderwort. For each target, it plants the required parent species in a checkerboard layout — alternating parent plants and empty cells — so that as many empty spots as possible are surrounded by the right neighbors. When a new plant appears in an empty cell, the mod harvests it, which records the seed in your log. It then moves on to the next target.

**This is a slow, long-idle feature.** Mutations happen at the garden's own tick rate — every 3 to 15 minutes depending on soil type — and the probability per empty cell per tick is very small (typically under 0.1%). Unlocking a single seed can take several hours or more of real time. The toggle is honest about this.

**How often:** Checks roughly **twice per second**, but the garden only advances at its own slow tick rate.

**Requirements:**
- The Farm minigame must be unlocked (spend a sugar lump on your Farm).
- The **"Turbo-charged soil"** upgrade must be owned, making planting free. Without it, each parent seed costs roughly $\text{rawCPS} \times 7500$ cookies to plant, which is far too expensive and would drain your bank.
- This toggle hides itself automatically once all three target seeds (Golden clover, Shimmerlily, Elderwort) are unlocked.

**Dependency chains:** Some target seeds require parents that are themselves uncommon. The mod resolves the full chain automatically: if you do not yet have Gildmillet (a prerequisite for Golden clover), the Breeder plants Thumbcorn and Cronerice first to unlock it, then continues up the chain.

**Plot ownership:** While the Garden Breeder is active, it takes exclusive control of the garden plot. The Garden and Golden Clover Garden automations stand down and do not interfere. Once all three targets are unlocked and the toggle hides, the plot is returned to whichever of those features you have enabled.

> 🔍 Implementation: [`main.js` L79–L84](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L79-L84) (dependency chains and target priority)

---

## Pantheon

**What it does:** Places an efficient god lineup in your Pantheon based on which auto-click features are currently active, using real worship swaps. The lineup is re-evaluated each tick, so changing your active auto-click toggles will trigger the appropriate swaps to update the slots.

**Lineups by play style:**

- **Golden Cookie auto-click on:** Selebrak (Seasons) in diamond for more frequent golden cookies; Vomitrax (Decadence) in ruby to extend their duration.
- **Golden Cookie auto-click off:** Mokalsium (the Mother) in diamond for an ongoing milk bonus tied to your achievements; Holobore (Asceticism) in ruby for a base CpS multiplier. Holobore un-slots itself and refunds swaps the instant any golden cookie is clicked, so it is only safe when the Golden Cookie toggle is off.
- **Big Cookie auto-click on (either golden setting):** Muridal (Labor) goes in the jade slot for extra click power.
- **Big Cookie auto-click off + Golden Cookie off:** Jeremy (Industry) fills the jade slot instead.

**How often:** Checks roughly **twice per second**, but each worship swap is spent at most once per slot change.

**Requirements:** You must have unlocked the Temple minigame (spend a sugar lump on your Temple). The mod waits if you are out of worship swaps.

**Worship swaps:** Placing a god costs one real worship swap, exactly as if you had dragged it into position in the game's own Pantheon menu. Swaps recharge slowly (roughly 1 hour, 4 hours, and 16 hours per slot).

> 🔍 Implementation: [`main.js` L884–L896](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L884-L896)

---

## Summary table

| Feature | Checks | Trigger condition |
|---|---|---|
| Golden Cookie | ~2×/sec | Golden cookie or reindeer on screen |
| Wrath Cookie | ~2×/sec | Wrath cookie on screen |
| Big Cookie | ~10×/sec | Always |
| Auto Buy Buildings | ~2×/sec | Best affordable building each tick; saves only when the top target is a building type not yet owned |
| Auto Buy Upgrades | ~2×/sec | Any affordable eligible upgrade in store |
| Wrinklers | ~2×/sec | All wrinkler slots fully grown |
| Sugar Lumps | ~2×/sec | Lump has fully matured (~23 h) |
| Fortune | ~2×/sec | Fortune news item in ticker |
| Dragon | ~2×/sec | Next dragon level is affordable (cookie-cost levels only by default) |
| Dragon Sacrifice | Permission flag | Allows Dragon to also advance through sacrifice levels (5–26) |
| Dragon Aura | ~2×/sec | Dragon level ≥ 19 and Radiant Appetite not yet set (fires once) |
| Spell | ~2×/sec | Magic meter full; outcome previewed as golden cookie |
| Stock Market | ~2×/sec | Sell full position when price exceeds weighted average cost × overhead; also sell on sharp downward reversal while in profit; buy surplus below resting value; hire brokers from spare cookies |
| Market Offices | ~2×/sec | Next office level unlocked (sugar gate met) and toggle enabled (opt-in) |
| Garden | ~2×/sec | Plant is mature and age ≥ 90 out of 100 |
| Golden Clover Garden | ~2×/sec | Plot is empty or contains a non-immortal non-clover plant; requires Turbo-charged soil + Golden clover seed |
| Garden Breeder | ~2×/sec | Cross-pollinates plants to unlock Golden clover, Shimmerlily, Elderwort; requires Turbo-charged soil; hides when all three are unlocked |
| Pantheon | ~2×/sec | God lineup set based on active auto-click toggles (golden + big cookie on/off); uses real worship swaps per slot change |
| One Mind | Permission flag | Allows Auto Buy Upgrades to buy "One mind"; also activates Wrath Cookie once the Grandmapocalypse begins |
| Lucky Reserve | Modifier | Keeps $\text{rawCPS} \times 6000$ in bank (uses raw CPS, stable during buffs); auto-buy and Stock Market spend the surplus |

[← Home](Home)

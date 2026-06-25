# Auto Buy and Profitability

This page explains how the mod decides what to buy each time the Auto Buy automation runs (roughly twice per second). No programming knowledge is needed to follow this.

---

## The core idea: a profitability ratio

Every building in the shop produces cookies per second. The mod assigns each building a **profitability ratio**: how much additional cookie production you gain per cookie you spend. A higher ratio means better value for your current investment.

The base formula is:

$$\text{ratio} = \frac{\text{production per unit} \times \text{global multiplier}}{\text{current price}} \times 100$$

Where:

- **Production per unit** — the average cookie-per-second contribution of a single copy of that building, measured from its actual in-game production (which already accounts for standard upgrade bonuses).
- **Global multiplier** — your current global CPS multiplier, including prestige bonuses, dragon auras, milk bonuses, and everything else that scales your production globally.
- **Current price** — the price you would pay right now for one more copy of that building. This rises each time you buy one, which is why it changes throughout a run.

The result is a normalized score. You can read it as "extra cookies per second gained for every 100 cookies spent."

**Special case:** If you do not yet own any copy of a building (you have never bought it), the production per unit cannot be measured from actual output, so the mod uses the building's base cookie-per-second value provided by the game instead.

> 🔍 Ratio formula and synergy calculation: [`main.js` L480–L520](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L480-L520)

---

## Synergy adjustments

Some combinations of buildings generate bonus production through synergy upgrades. The base ratio above does not capture these bonuses, so the mod adds a synergy adjustment whenever a relevant synergy upgrade has already been purchased:

$$\text{adjusted ratio} = \text{ratio} \times \left(1 + \frac{\text{synergy gain}}{\text{total production}}\right)$$

This adjustment only applies when the synergy boost is positive (i.e., the synergy upgrade is owned). Three types of synergy are considered:

### 1. Grandma synergies

Each grandma synergy upgrade (such as "Farmer grandmas" or "Miner grandmas") links grandmas to another building. When you own such an upgrade, buying more grandmas boosts the linked building's output. The mod accounts for this: the more grandmas you own, the higher their adjusted ratio becomes — because each additional grandma also lifts the production of the synergy partner.

### 2. Portal + Elder Pact

If you have purchased the "Elder Pact" upgrade, portals gain an extra bonus proportional to the number of grandmas you own. The mod adds this bonus to the portal's ratio calculation.

### 3. Standard building synergies

Many building pairs have synergy upgrades (for example, a synergy linking Farms and Grandmas, or Mines and Factories). When such an upgrade is owned, buying more of one building in the pair increases the other's production. The mod measures this effect and folds it into the ratio for each building in the pair — using a different weight depending on which building in the pair is being evaluated.

---

## What gets bought each tick

Each check (roughly twice per second), the mod runs three steps in order:

**Step 1 — Find the best building.** The mod calculates the ratio for every building and identifies the one with the highest score.

**Step 2 — Buy eligible upgrades.** The mod purchases every affordable upgrade currently in the store, with these exceptions:

| Skipped upgrade | Reason |
|---|---|
| Communal brainsweep | Grandmapocalypse path |
| Elder Pact | Grandmapocalypse path |
| Elder Pledge | Grandmapocalypse management |
| Elder Covenant | Grandmapocalypse management |
| Revoke Elder Covenant | Grandmapocalypse management |
| One mind | Only purchased if the One Mind toggle is active (see [Automation Features](Automation-Features)) |
| Toggle-type upgrades | Game switches, not production upgrades |
| Any upgrade more expensive than your current cookie balance | Unaffordable |

**Step 3 — Buy the best building.** If the highest-ratio building is affordable at this moment, the mod buys one copy of it.

> 🔍 Auto Buy purchase loop: [`main.js` L234–L268](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L234-L268)

---

## Color coding in the shop

The mod overlays a small ratio score on each building card. The color tells you at a glance how that building compares to all the others right now:

| Color | Meaning |
|---|---|
| First color (default: red) | The building with the **worst** ratio — least efficient purchase at this moment |
| Second color (default: yellow) | All buildings in the **middle** range |
| Third color (default: green) | The building with the **best** ratio — most efficient purchase right now |

All three colors are customizable from the Companion panel. See [Interface](Interface) for details.

Ratios update every game tick and after every store refresh, so the colors always reflect your current situation.

## Bulk purchases (the 1 / 10 / 100 selector)

The score on each card follows the store's bulk selector. With **1** selected it is the ratio of a single unit. With **10** or **100** it is the ratio of the whole batch, because each extra unit costs 15% more than the last, so a big batch is less efficient per cookie spent. The batch ratio is the single-unit ratio multiplied by

$$\frac{N \times 0.15}{1.15^{N} - 1}$$

where $N$ is the selected amount (the factor is exactly 1 when $N = 1$). This scaling is identical for every building, so the colors (which building is best) never change; only the numbers shrink to show how much less efficient a large one-shot batch is.

Auto Buy is unaffected: it always buys one unit at a time at the best marginal ratio, which is the most efficient approach no matter which selector you have set.

## Lucky Reserve

When the **Lucky Reserve** toggle is on, Auto Buy keeps a reserve of $CPS \times 6000$ cookies in your bank at all times. The formula behind that number:

A golden "Lucky!" cookie pays out **15% of your current bank**, capped at $CPS \times 900$ cookies (about 15 minutes of production). 15% of the bank reaches that cap exactly when:

$$\text{bank} \geq CPS \times 6000$$

With Lucky Reserve active, the spendable amount at each Auto Buy tick is:

$$\text{spendable} = \text{cookies} - (CPS \times 6000)$$

Auto Buy only spends that surplus. Buildings and upgrades that would dip the bank below the reserve are skipped until you accumulate more cookies.

**Trade-off:** The reserve slows early-game purchases because your bank must stay ahead of a target that grows as your CPS grows. If you are not actively clicking golden cookies, leaving Lucky Reserve off gives faster building progression. It pays off most during late-game runs where your CPS is high and Lucky! payouts are substantial.

> 🔍 Implementation: [`main.js` L274–L277](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L274-L277) (toggle flag) and [`main.js` L239](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L239) (reserve deducted from spendable budget)

[← Home](Home)

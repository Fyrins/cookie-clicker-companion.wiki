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

> 🔍 Ratio formula and synergy calculation: [`main.js` L520–L565](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L520-L565)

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

Auto Buy is split into two independent toggles: **Auto Buy Buildings** and **Auto Buy Upgrades**. Each runs its own check roughly twice per second, and they can be enabled separately or together.

**Auto Buy Upgrades** scans the store and purchases every affordable upgrade that is not on the skip list below.

**Auto Buy Buildings** calculates the profitability ratio for every building and buys one copy of the highest-scoring one — subject to the priority rule below.

**Strict upgrade priority:** When both toggles are active at the same time, Auto Buy Buildings will not spend on a building while any eligible upgrade is still in the store, even if that upgrade is currently unaffordable. The mod saves toward the upgrade rather than buying a building. Once the last eligible upgrade has been purchased, building purchases resume automatically.

This is a deliberate trade-off: if a very expensive upgrade sits in the store for a long time, buildings are on hold until it is bought. If you prefer buildings to keep buying in the meantime, turn off Auto Buy Upgrades — building purchases then proceed without any upgrade gate.

The following upgrades are always skipped by Auto Buy Upgrades:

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

> 🔍 Upgrade eligibility: [`main.js` L159–L166](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L159-L166) · Auto Buy Upgrades loop: [`main.js` L263–L277](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L263-L277) · Auto Buy Buildings loop: [`main.js` L278–L297](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L278-L297)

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

Auto Buy Buildings is unaffected: it always buys one unit at a time at the best marginal ratio, which is the most efficient approach no matter which selector you have set.

## Lucky Reserve

When the **Lucky Reserve** toggle is on, Auto Buy keeps a reserve of $CPS \times 6000$ cookies in your bank at all times. The formula behind that number:

A golden "Lucky!" cookie pays out **15% of your current bank**, capped at $CPS \times 900$ cookies (about 15 minutes of production). 15% of the bank reaches that cap exactly when:

$$\text{bank} \geq CPS \times 6000$$

With Lucky Reserve active, the spendable amount at each Auto Buy Buildings and Auto Buy Upgrades tick is:

$$\text{spendable} = \text{cookies} - (CPS \times 6000)$$

Auto Buy only spends that surplus. Buildings and upgrades that would dip the bank below the reserve are skipped until you accumulate more cookies.

**Trade-off:** The reserve slows early-game purchases because your bank must stay ahead of a target that grows as your CPS grows. If you are not actively clicking golden cookies, leaving Lucky Reserve off gives faster building progression. It pays off most during late-game runs where your CPS is high and Lucky! payouts are substantial.

> 🔍 Implementation: [`main.js` L303–L306](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L303-L306) (toggle flag) · reserve deducted in Auto Buy Upgrades at [`main.js` L267](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L267) and in Auto Buy Buildings at [`main.js` L281](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L281)

[← Home](Home)

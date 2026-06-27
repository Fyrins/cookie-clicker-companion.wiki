# Auto Buy and Profitability

This page explains how the mod decides what to buy each time the Auto Buy automation runs (roughly twice per second). No programming knowledge is needed to follow this.

---

## The core idea: a profitability ratio

Every building in the shop produces cookies per second. The mod gives each building a **profitability ratio**: how much extra cookie production you gain for every cookie you spend. A higher ratio means better value for your current investment.

The base formula is:

$$\text{ratio} = \frac{\text{production per unit} \times \text{global multiplier}}{\text{current price}} \times 100$$

Where:

- **Production per unit** — the average cookie-per-second contribution of a single copy of that building, measured from its actual in-game production (which already accounts for standard upgrade bonuses).
- **Global multiplier** — your current global CPS multiplier, including prestige bonuses, dragon auras, milk bonuses, and everything else that scales your production globally.
- **Current price** — the price you would pay right now for one more copy of that building. It rises each time you buy one, which is why it changes throughout a run.

The result is a normalized score. Read it as "extra cookies per second gained for every 100 cookies spent."

**Special case:** If you do not own any copy of a building yet (you have never bought it), its production per unit cannot be measured from actual output, so the mod uses the building's base cookie-per-second value provided by the game instead.

> 🔍 Ratio formula and synergy calculation: [`main.js` L675–L721](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L675-L721)

---

## Looking ahead to the next milestone

The base ratio only looks at the very next copy you would buy. That makes it short-sighted, because it never sees the big jump that happens when a building's count crosses a **tier milestone**.

In Cookie Clicker, reaching a certain number of copies of a building unlocks a tier upgrade that **doubles** that building's output. These milestones are fixed:

| Copies owned | Tier unlocked | Effect |
|---|---|---|
| 1 | Tier 1 | ×2 production |
| 5 | Tier 2 | ×2 production |
| 25 | Tier 3 | ×2 production |
| 50 | Tier 4 | ×2 production |
| 100 | Tier 5 | ×2 production |
| 150 | Tier 6 | ×2 production |
| 200 | Tier 7 | ×2 production |
| 250 | Tier 8 | ×2 production |
| 300 | Tier 9 | ×2 production |
| 350 | Tier 10 | ×2 production |
| 400 | Tier 11 | ×2 production |
| 450 | Tier 12 | ×2 production |
| 500 | Tier 13 | ×2 production |
| 550 | Tier 14 | ×2 production |
| 600 | Tier 15 | ×2 production |

Note that there is **no milestone at 10**: after 5 copies, the next one is at 25.

A building sitting just below a milestone looks mediocre to the base ratio, yet pushing it over the line unlocks a ×2 that the plain score never accounts for. So the mod also computes a **milestone ratio**: the value of buying every missing copy up to the next milestone and then buying the ×2 upgrade, treated as one package.

$$\text{milestone ratio} = \frac{\text{current output} \times \left(\dfrac{2T}{a} - 1\right)}{\text{cost of the missing copies} + \text{tier upgrade price}} \times 100$$

Where $a$ is how many copies you own now and $T$ is the next milestone count. The numerator is the extra production you end up with: output grows in proportion to the copy count (from $a$ to $T$), then doubles, for a net gain of $\text{output} \times (2T/a - 1)$. The cost of the missing copies follows the same 15%-per-copy growth as the base price.

The mod scores each building as the higher of its base ratio and its milestone ratio, and that keeps the behavior sane on its own. Far from a milestone, the ×2 is spread across hundreds of ever more expensive copies, so the milestone ratio is no better than the base ratio and nothing changes. Close to one, the ×2 is reached cheaply, the milestone ratio spikes, and the building climbs to the top of the ranking.

In practice: when a building is a few copies away from doubling, the mod sees that finishing the milestone is worth more than its raw per-copy value suggests, and goes for it.

> 🔍 Milestone (amortised) score: [`main.js` L735–L771](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L735-L771)

---

## Synergy adjustments

Some combinations of buildings generate bonus production through synergy upgrades. The base ratio above does not capture these bonuses, so the mod adds a synergy adjustment whenever a relevant synergy upgrade has already been purchased:

$$\text{adjusted ratio} = \text{ratio} \times \left(1 + \frac{\text{synergy gain}}{\text{total production}}\right)$$

**Important:** the "synergy gain" in this formula is the extra production that *one additional unit* of this building contributes through the synergy — not the total synergy bonus you are currently receiving from all the units you already own. Using the total would make a building score higher and higher simply because you already own a lot of them, distorting comparisons between building types. The marginal approach keeps the ranking honest regardless of how many you have.

This adjustment only applies when the synergy boost is positive (the synergy upgrade is owned). Three types of synergy are considered:

### 1. Grandma synergies

Each grandma synergy upgrade (such as "Farmer grandmas" or "Miner grandmas") links grandmas to another building. When you own such an upgrade, buying more grandmas boosts the linked building's output. The mod accounts for this: the more grandmas you own, the higher their adjusted ratio becomes, because each extra grandma also lifts the production of the synergy partner.

### 2. Portal + Elder Pact

If you have purchased the "Elder Pact" upgrade, portals gain a bonus proportional to the number of grandmas you own. The mod adds this bonus to the portal's ratio calculation.

### 3. Standard building synergies

Many building pairs have synergy upgrades (for example, a synergy linking Farms and Grandmas, or Mines and Factories). When such an upgrade is owned, buying more of one building in the pair increases the other's production. The mod measures this effect and folds it into the ratio for each building in the pair, using a different weight depending on which building in the pair is being evaluated.

---

## What gets bought each tick

Auto Buy is split into two independent toggles: **Auto Buy Buildings** and **Auto Buy Upgrades**. Each runs its own check roughly twice per second, and they can be enabled separately or together.

**Auto Buy Upgrades** scans the store and purchases every affordable upgrade that is not on the skip list below.

**Auto Buy Buildings** scores every building (base ratio or milestone ratio, whichever is higher) and buys the best one you can afford right now. It never stalls for a top-ranked building that is currently out of reach — buying a cheaper building today means more CPS today, which makes the expensive one affordable sooner.

The one exception is a building type you do not own at all yet. Unlocking a new building type also triggers a cascade of tier upgrades specific to it, so the wait is worth it. During that saving pause the mod makes no building purchases, but the Stock Market automation is free to put the idle cookie surplus to work.

**Patience floor — avoiding wasteful purchases:** Even among buildings you can afford right now, not every purchase is worth making. The mod compares the best affordable building's ratio against the ratio of the single most efficient building in the entire shop — whether you can afford it yet or not. It only buys if:

$$\text{ratio}_{\text{affordable}} \ge 0.05 \times \text{ratio}_{\text{best}}$$

If the best thing you can buy today is less than one-twentieth as efficient as the top building overall, the mod skips the purchase entirely and lets your cookie total grow. This prevents a steady bleed of cookies into near-worthless cheap buildings while a much better one is just out of reach — and is what allows the mod to eventually afford the top-tier buildings that deliver the largest CPS gains. In Grind mode this is especially impactful: the patience floor keeps your bank building toward a genuinely good next purchase rather than draining it on marginal ones.

> 🔍 Patience floor: [`src/toggles/buybuildings.js`](https://github.com/Fyrins/cookie-clicker-companion/blob/main/src/toggles/buybuildings.js)

**Upgrade priority (affordable upgrades first):** When both toggles are active, Auto Buy Buildings stands down only while an eligible upgrade is **affordable right now**, so the upgrade gets bought first that same tick. An upgrade that is still out of reach no longer blocks building purchases: the mod keeps buying buildings (and chasing milestones), and your rising CPS will make the expensive upgrade affordable in time.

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
| Any upgrade more expensive than your spendable cookies | Unaffordable for now |

> 🔍 Upgrade eligibility: [`main.js` L165–L172](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L165-L172) · Affordable-upgrade check: [`main.js` L177–L183](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L177-L183) · Auto Buy Upgrades loop: [`main.js` L408–L421](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L408-L421) · Auto Buy Buildings loop: [`main.js` L423–L447](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L423-L447)

---

## Color coding in the shop

The mod overlays a small ratio score on each building card. The color tells you at a glance how that building compares to all the others right now:

| Color | Meaning |
|---|---|
| First color (default: red) | The building with the **worst** ratio — least efficient purchase at this moment |
| Second color (default: yellow) | All buildings in the **middle** range |
| Third color (default: green) | The building with the **best** ratio — most efficient purchase right now |

The score shown is the same one the auto-buy uses, so a building approaching a milestone will climb toward green as it nears the ×2. All three colors are customizable from the Companion panel. See [Interface](Interface) for details.

Ratios update every game tick and after every store refresh, so the colors always reflect your current situation.

## Bulk purchases (the 1 / 10 / 100 selector)

The score on each card follows the store's bulk selector. With **1** selected it is the ratio of a single unit. With **10** or **100** it is the ratio of the whole batch, because each extra unit costs 15% more than the last, so a big batch is less efficient per cookie spent. The batch ratio is the single-unit ratio multiplied by

$$\frac{N \times 0.15}{1.15^{N} - 1}$$

where $N$ is the selected amount (the factor is exactly 1 when $N = 1$). This scaling is identical for every building, so the colors (which building is best) never change; only the numbers shrink to show how much less efficient a large one-shot batch is.

Auto Buy Buildings is unaffected: it always buys one unit at a time at the best marginal ratio, which is the most efficient approach no matter which selector you have set.

## Lucky Reserve

When the **Lucky Reserve** toggle is on, Auto Buy keeps a reserve of $CPS \times 6000$ cookies in your bank at all times. The reasoning behind that number:

A golden "Lucky!" cookie pays out **15% of your current bank**, capped at $CPS \times 900$ cookies (about 15 minutes of production). 15% of the bank reaches that cap exactly when:

$$\text{bank} \geq CPS \times 6000$$

With Lucky Reserve active, the spendable amount at each Auto Buy Buildings and Auto Buy Upgrades tick is:

$$\text{spendable} = \text{cookies} - (CPS \times 6000)$$

Auto Buy only spends that surplus. Buildings and upgrades that would dip the bank below the reserve are skipped until you accumulate more cookies.

**Trade-off:** The reserve slows early-game purchases because your bank must stay ahead of a target that grows as your CPS grows. If you are not actively clicking golden cookies, leaving Lucky Reserve off gives faster building progression. It pays off most during late-game runs where your CPS is high and Lucky! payouts are substantial.

> 🔍 Toggle flag: [`main.js` L453–L456](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L453-L456) · reserve deducted in Auto Buy Upgrades at [`main.js` L412](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L412) and in Auto Buy Buildings at [`main.js` L426](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L426)

[← Home](Home)

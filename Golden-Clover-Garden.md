# Golden Clover Garden

The **Golden Clover Garden** automation fills every available plot in your Farm's garden with Golden clover plants and keeps them maintained. When fully grown, each Golden clover tile increases how often golden cookies appear on screen — and golden cookies are the dominant income source in Cookie Clicker, making this one of the most powerful passive gains the mod can set up for you automatically.

---

## What Golden clover does

Each mature Golden clover tile in your garden adds a flat bonus to golden-cookie frequency, and the bonuses from every tile stack. With a fully grown garden of $34$ tiles, each contributing $+3\%$:

$$\text{total boost} = 34 \times 3\% = +102\%$$

That is roughly double the baseline rate of golden cookies. Clay soil — the highest-tier soil type — multiplies the production bonus of every plant by $1.25$, pushing the effective boost even higher once you reach it.

Because golden cookies trigger buffs, Frenzy multipliers, and Lucky! payouts that all scale with your CPS, doubling how often they appear can outpace almost any other passive improvement at the same stage of the game.

> 🔍 Implementation: [`src/toggles/clovergarden.js`](https://github.com/Fyrins/cookie-clicker-companion/blob/main/src/toggles/clovergarden.js)

---

## Requirements

Two conditions must both be met before this toggle appears in the Companion panel:

**1. The "Turbo-charged soil" upgrade must be purchased.**

This is the critical gate. Turbo-charged soil makes planting seeds free. Without it, planting a single Golden clover seed costs roughly $CPS \times 7500$ cookies — and with up to 34 plots to fill, the total is simply unaffordable. The mod never spends cookies to plant seeds, so it does nothing until planting is free. Once you have Turbo-charged soil, the cost drops to zero and the automation can fill every plot without touching your cookie balance.

**2. The Golden clover seed must be unlocked.**

Golden clover is not available from the start. It is a rare seed obtained by successfully cross-pollinating specific plant combinations in your garden — most commonly by placing a Four-leaf clover next to a Bakeberry under the right conditions. You must have discovered the seed and saved it to your seed log before the automation can plant it.

When both conditions are met, the toggle appears automatically in the Companion panel the next time it checks — no reload needed.

---

## What the automation does

On each check (roughly twice per second), the mod scans every plot:

- Any **empty** plot receives a Golden clover seed.
- Any plot containing a **non-immortal plant that is not a Golden clover** is harvested (if mature enough to yield something) and replanted with a Golden clover seed.
- **Immortal plants** — species that never die on their own, such as Elderwort — are left completely untouched.
- Mature Golden clovers are maintained in place and only replaced when they reach the end of their lifespan.

The automation never spends cookies. Planting only happens while Turbo-charged soil is active and makes it free.

**Warning:** this automation is incompatible with mutation breeding. Breeding requires leaving specific parent plants undisturbed in precise positions for extended periods. If you are trying to discover a new species through cross-pollination, keep this toggle off — it will harvest and replant whatever is in your garden.

---

## When to use it

Golden Clover Garden is a late-game feature. It pays off most when:

- You have **Clay soil** (requires spending sugar lumps to level up your Farm).
- You have a **large garden** (more plots unlock as your Farm level increases).
- You are actively clicking golden cookies — or have the **Golden Cookie** toggle on — to take advantage of the higher appearance rate.

If you are using **Investor mode**, the Pantheon automation also slots Mokalsium in the diamond seat for an additional golden-cookie frequency bonus. Running both together produces the highest achievable golden-cookie rate without any manual effort.

[← Home](Home)

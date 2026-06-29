<p align="center">
  <img src="https://raw.githubusercontent.com/Fyrins/cookie-clicker-companion/main/docs/banner.jpg" alt="Cookie Clicker Companion" width="720">
</p>

# Cookie Clicker Companion

Cookie Clicker Companion (v2.1.0) is a mod that automates the repetitive tasks in Cookie Clicker — clicking golden cookies, purchasing buildings, training your dragon — so you can focus on strategy rather than constant clicking. It never modifies your saved values or injects cookies, and leaves you fully in control of every meaningful decision. That said, because it plays on your behalf, it does affect achievements: some become trivially easy, others (like "Neverclick") become impossible while the mod runs. See [FAQ](FAQ) for the full picture.

Your settings (which automations are on, your strategy mode, your custom ratio colors) are saved inside your Cookie Clicker save file and restored automatically each session. No need to reconfigure after reloading the game.

## What the mod does

- Clicks golden cookies, reindeer, wrath cookies, and the big cookie automatically.
- Buys the best affordable building each tick; only saves toward a more expensive one when it would unlock a brand-new building type and its entire upgrade line. Always buys affordable upgrades before spending on buildings.
- Collects wrinklers once every slot is filled with a fully grown one.
- Harvests sugar lumps as soon as they are fully ripe (gain guaranteed, never early).
- Predicts the result of the Grimoire's "Force the Hand of Fate" spell using the game's own seed before committing to it. Casts only when a golden cookie is guaranteed; if the next draw would backfire, it casts a cheap "Conjure Baked Goods" first to reshuffle the outcome, then tries again next tick.
- Clicks fortune news items in the ticker.
- Trains Krumblor the dragon all the way to his final level, at the game's own pace.
- Sets Krumblor's primary aura to Radiant Appetite (×2 production) once it becomes available at dragon level 19, paying the real in-game switching cost exactly once.
- Trades Bank stocks using a cost-averaging strategy: buys when a stock dips below its long-run resting price (lowering the weighted average cost with each purchase), and sells the entire position once the price recovers above that average by enough to cover transaction fees. Automatically hires brokers from the Bank's surplus to reduce fees. Never dips into the Lucky Reserve.
- Optionally upgrades Market Offices inside the Bank to expand warehouse capacity, enabling larger and more profitable stock positions — each office level requires sacrificing some Cursors, which Auto Buy Buildings repurchases automatically.
- Harvests garden plants near the end of their lifespan and replants the same species in place. Immortal plants are left untouched.
- Optionally fills every garden plot with Golden clover, which stacks per tile to roughly double how often golden cookies appear — potentially the single largest passive income lever in the game. Requires the Turbo-charged soil upgrade and the Golden clover seed.
- Optionally cross-pollinates plants in the garden to unlock high-value seeds (Golden clover, Shimmerlily, Elderwort) automatically, planting the required parents in a checkerboard layout and harvesting any mutations that appear. Requires Turbo-charged soil. A slow, idle process that can take hours per seed — the mod hides this feature once all three targets are unlocked.
- Places a god lineup in the Pantheon that adapts to your active auto-click settings: golden-cookie gods (Selebrak, Vomitrax) when Golden Cookie auto-click is on, CpS gods (Mokalsium, Holobore) when it is off, and Muridal in jade when Big Cookie clicking is active. Uses real worship swaps.
- Optionally keeps a $\text{rawCPS} \times 6000$ cookie reserve in your bank so golden "Lucky!" cookies always pay their maximum amount. Uses raw (unbuffed) CPS so the reserve stays stable during Frenzies.
- Displays a profitability score on each building card in the shop so you can see at a glance what is worth buying.

Every feature can be turned on or off individually. Nothing is forced. Options that depend on a game system you have not yet reached (such as Spells before you have a Wizard Tower, or Dragon before you have the right upgrade) are hidden from the panel and appear automatically once the requirement is met.

## Pages

- [Strategy Modes](Strategy-Modes) — the Grind, Investor, and Manual presets and what each one configures
- [Automation Features](Automation-Features) — every automation explained in plain language, including the Minigames section (Stock Market, Garden, Golden Clover Garden, Pantheon)
- [Auto Buy and Profitability](Auto-Buy-and-Profitability) — how the mod decides what to buy, including the math and the patience floor
- [Golden Clover Garden](Golden-Clover-Garden) — how the Golden clover automation boosts golden-cookie frequency
- [Interface](Interface) — guide to the Companion panel
- [Localization](Localization) — supported languages and how to contribute a translation
- [FAQ](FAQ) — common questions about cheating, achievements, compatibility, and setup — includes a Sources section linking to community tools used or referenced by this mod

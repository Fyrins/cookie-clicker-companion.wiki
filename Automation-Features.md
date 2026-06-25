# Automation Features

All interval-based features use `makeToggle(intervalFn, delay, onKey, offKey)`, which internally calls `setInterval(intervalFn, delay)` when activated and `clearInterval` when deactivated. The `onemind` feature uses `makeBoolToggle` instead (no interval — it is a flag, not a timed action).

| Feature | Config key | Interval | Factory |
|---|---|---|---|
| Golden Cookie | `autoClickGoldenCookie` | 500 ms | `makeToggle` |
| Wrath Cookie | `autoClickWrathCookie` | 500 ms | `makeToggle` |
| Big Cookie | `autoClickBigCookie` | 100 ms | `makeToggle` |
| Auto Buy | `autoBuy` | 500 ms | `makeToggle` |
| Wrinklers | `autoCollectWrinklers` | 500 ms | `makeToggle` |
| Spell | `autoCastSpell` | 500 ms | `makeToggle` |
| Fortune | `autoFortuneNews` | 500 ms | `makeToggle` |
| Dragon | `autoDragon` | 500 ms | `makeToggle` |
| One Mind | `oneMind` | — (flag) | `makeBoolToggle` |

---

## Golden Cookie

**Interval:** 500 ms

**Action:**

```js
Game.shimmers.forEach(function(s) {
    if ((s.type === 'golden' && s.wrath === 0) || s.type === 'reindeer') s.pop();
});
```

Pops every active shimmer that is either a non-wrath golden cookie (`s.wrath === 0`) or a reindeer. Wrath cookies (`s.wrath === 1`) are not popped by this toggle.

---

## Wrath Cookie

**Interval:** 500 ms

**Action:**

```js
Game.shimmers.forEach(function(s) {
    if (s.type === 'golden' && s.wrath === 1) s.pop();
});
```

Pops only shimmers of type `golden` with `wrath === 1`. This toggle is independent of Golden Cookie. Both can be active simultaneously without conflict since they operate on disjoint sets of shimmers.

**Note:** wrath cookies appear during the Grandmapocalypse. The README flags this as a caution.

---

## Big Cookie

**Interval:** 100 ms

**Action:**

```js
cookieEl.dispatchEvent(clickEvent);
Game.autoclickerDetected = 0;
```

`cookieEl` is `l('bigCookie')`, cached once at init. The click event is a `MouseEvent` with `{ detail: 1 }`. After each dispatch, `Game.autoclickerDetected` is reset to `0` to suppress the game's own anti-autoclicker flag.

This is the fastest interval in the mod (100 ms vs 500 ms for all others).

---

## Auto Buy

**Interval:** 500 ms

For the full description of the buying logic, ratio formula, excluded upgrades, and the One Mind special case, see [Auto Buy and Profitability](Auto-Buy-and-Profitability).

Summary of what happens each tick:
1. Finds the building with the highest `calculateRatio` value.
2. Buys all affordable, non-excluded upgrades in `Game.UpgradesInStore`.
3. Buys one unit of the most profitable building if affordable.

---

## Wrinklers

**Interval:** 500 ms

**Action:**

```js
for (var i = 0; i < Game.getWrinklersMax(); i++) {
    if (Game.wrinklers[i].phase !== 2) return;
}
Game.CollectWrinklers();
```

Checks every wrinkler slot up to `Game.getWrinklersMax()`. If any wrinkler has a phase other than `2`, the function returns immediately without collecting. Only when all wrinklers are at phase 2 does it call `Game.CollectWrinklers()`.

Phase 2 is the fully-attached, mature stage of a wrinkler. This guard ensures wrinklers are only popped once they have all finished feasting.

---

## Spell

**Interval:** 500 ms

**Action:**

```js
var mg = Game.ObjectsById[7].minigame;
if (mg && mg.magic === mg.magicM) mg.castSpell(mg.spellsById[1]);
```

`Game.ObjectsById[7]` is the Wizard Tower. `mg` is its minigame (the Grimoire). The spell cast is `mg.spellsById[1]`, which is Force the Hand of Fate.

The guard `mg.magic === mg.magicM` ensures the spell is only cast when the magic meter is at its maximum value. If the Grimoire minigame is not loaded (`mg` is falsy), nothing happens.

---

## Fortune

**Interval:** 500 ms

**Action:**

```js
if (Game.TickerEffect && Game.TickerEffect.type === 'fortune') Game.tickerL.dispatchEvent(clickEvent);
```

Checks whether the current news ticker effect is of type `'fortune'`. If so, dispatches a click on `Game.tickerL` (the news ticker element). No action is taken when the ticker is showing any other content.

---

## Dragon

**Interval:** 500 ms

**Action:**

```js
if (Game.dragonLevel < 5) {
    if (Game.dragonLevels[Game.dragonLevel].cost()) {
        PlaySound('snd/shimmerClick.mp3');
        Game.dragonLevels[Game.dragonLevel].buy();
        Game.dragonLevel = (Game.dragonLevel + 1) % Game.dragonLevels.length;
        if (Game.dragonLevel >= Game.dragonLevels.length - 1) Game.Win('Here be dragon');
        Game.recalculateGains = 1;
        Game.upgradesToRebuild = 1;
    }
} else {
    Game.dragonAura = 1;
}
```

**When `Game.dragonLevel < 5`:** checks whether the cost function of the current level returns a truthy value (meaning the cost is met). If so:
- Plays `snd/shimmerClick.mp3`.
- Calls `.buy()` on the current dragon level.
- Increments `Game.dragonLevel` modulo the total number of levels.
- If the resulting level is at or above the last index, triggers the `'Here be dragon'` achievement.
- Sets `Game.recalculateGains = 1` and `Game.upgradesToRebuild = 1` to force game state refresh.

**When `Game.dragonLevel >= 5`:** sets `Game.dragonAura = 1`. This branch does not attempt to buy further levels.

---

## One Mind

**Factory:** `makeBoolToggle` (no interval)

One Mind is not a timed action — it is a boolean flag. When active, the Auto Buy loop will purchase the "One Mind" upgrade if it appears in the store:

```js
if (upg.name === 'One mind' && TOGGLES.onemind.t.isActive()) {
    upg.buy(); l('promptOption0').dispatchEvent(clickEvent);
}
```

The confirmation dialog (`promptOption0`) is automatically dismissed when the upgrade is bought. When the toggle is inactive, "One mind" is silently skipped by Auto Buy (it does not appear in the hardcoded exclusion list, but the `if` condition prevents the `else { upg.buy(); }` branch from running).

[← Home](Home)

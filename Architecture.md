# Architecture

## Mod registration

The entire mod is a single object literal passed to `Game.registerMod`:

```js
Game.registerMod("cookie clicker companion", {
    values:   new Array(20).fill(0),
    colors:   ['#ff6666', '#ffff66', '#66ff66'],
    CSS:      `...`,
    FEATURES: [...],
    // methods: loadStrings, init, calculateRatio, updateRatios,
    //          createSpan, createColor, save, load
});
```

### Top-level properties

| Property | Type | Purpose |
|---|---|---|
| `values` | `Array(20)` of numbers | Stores the last calculated ratio for each building by `me.id` |
| `colors` | Array of 3 hex strings | Ratio display colors: worst / middle / best |
| `CSS` | string | Full CSS injected into `<head>` on init |
| `FEATURES` | Array of objects | Ordered list of feature descriptors (id, labelKey, section) |

### FEATURES array

```js
FEATURES: [
    { id: 'golden',    labelKey: 'golden',    section: 'clicks' },
    { id: 'wrath',     labelKey: 'wrath',     section: 'clicks' },
    { id: 'bigcookie', labelKey: 'bigCookie', section: 'clicks' },
    { id: 'buy',       labelKey: 'buy',       section: 'auto'   },
    { id: 'wrinklers', labelKey: 'wrinklers', section: 'auto'   },
    { id: 'spell',     labelKey: 'spell',     section: 'auto'   },
    { id: 'fortune',   labelKey: 'fortune',   section: 'auto'   },
    { id: 'dragon',    labelKey: 'dragon',    section: 'auto'   },
    { id: 'onemind',   labelKey: 'oneMind',   section: 'other'  },
]
```

Each entry drives both the panel row order and the section it belongs to (`clicks`, `auto`, `other`).

---

## Initialisation cycle

`init()` is called by the game when the mod loads. The entire setup is wrapped in a `setTimeout(..., 200)` to defer execution until the game DOM is ready:

```js
init: function() {
    var MOD = this;
    setTimeout(function() {
        // language detection and string loading
        // toggle factory definitions (makeToggle / makeBoolToggle)
        // TOGGLES registry
        // activateFns map
        // ratio display setup
        // CSS injection
        // panel DOM construction
        // drag and collapse event listeners
        // _pendingLoad consumption
    }, 200);
},
```

### Language detection

Inside the deferred function, before anything else:

```js
var lang = (typeof locId !== 'undefined' ? locId : (Game.language || 'EN')).toUpperCase();
var S    = MOD.loadStrings(lang) || MOD.loadStrings('EN');
```

If both calls return null, a hardcoded English fallback object is used for `S`.

### Toggle factories

Two factory functions produce toggle objects:

**`makeToggle(intervalFn, delay, onKey, offKey)`** — used by 8 of the 9 features. Internally stores a `timer` variable. `toggle()` either calls `setInterval(intervalFn, delay)` or `clearInterval(timer)`. `activate()` calls `toggle()` only if the timer is not already running. `isActive()` returns `timer !== null`.

**`makeBoolToggle(onKey, offKey)`** — used exclusively by `onemind`. No interval; stores a boolean `active`. Same `toggle()` / `activate()` / `isActive()` interface.

### The TOGGLES registry

Each entry has a `configKey` (used for save/load) and a `t` object produced by one of the factories:

```js
var TOGGLES = {
    golden:    { configKey: 'autoClickGoldenCookie', t: makeToggle(...) },
    wrath:     { configKey: 'autoClickWrathCookie',  t: makeToggle(...) },
    bigcookie: { configKey: 'autoClickBigCookie',    t: makeToggle(...) },
    wrinklers: { configKey: 'autoCollectWrinklers',  t: makeToggle(...) },
    spell:     { configKey: 'autoCastSpell',         t: makeToggle(...) },
    fortune:   { configKey: 'autoFortuneNews',       t: makeToggle(...) },
    dragon:    { configKey: 'autoDragon',            t: makeToggle(...) },
    buy:       { configKey: 'autoBuy',               t: makeToggle(...) },
    onemind:   { configKey: 'oneMind',               t: makeBoolToggle(...) },
};
```

### activateFns

After the TOGGLES registry is built, a flat map is created on `MOD`:

```js
MOD.activateFns = {};
for (var id in TOGGLES) {
    (function(entry) {
        MOD.activateFns[entry.configKey] = function() { entry.t.activate(); };
    })(TOGGLES[id]);
}
```

`load()` uses this map to restore active toggles by config key.

### Game hooks

Two integrations with the game loop are registered:

```js
Game.registerHook('check', function() { MOD.updateRatios(MOD); });
```

```js
var _origRefreshStore = Game.RefreshStore;
Game.RefreshStore = function() { _origRefreshStore.apply(this, arguments); MOD.updateRatios(MOD); };
```

The `check` hook fires on every game tick. `Game.RefreshStore` is monkey-patched to also update ratios after each store refresh.

### _pendingLoad

`load()` can be called by the game before `init()` has finished (before `activateFns` exists). In that case, the raw string is stored:

```js
load: function(str) {
    if (!this.activateFns) { this._pendingLoad = str; return; }
    ...
}
```

At the end of the `setTimeout` block in `init()`, the pending load is consumed:

```js
if (MOD._pendingLoad) {
    var _pl = MOD._pendingLoad;
    MOD._pendingLoad = null;
    MOD.load(_pl);
}
```

---

## CSS injection

The `MOD.CSS` string is injected once, at the end of the DOM construction phase:

```js
var style = document.createElement('style');
style.textContent = MOD.CSS;
document.head.appendChild(style);
```

The panel is appended to `l('game')` (the game's root element).

---

## save() / load()

### save()

```js
save: function() {
    return JSON.stringify({ config: this.config, colors: this.colors });
},
```

`this.config` is a plain object built by `updateConfig()` each time a toggle changes:

```js
function updateConfig() {
    var cfg = {};
    for (var id in TOGGLES) cfg[TOGGLES[id].configKey] = TOGGLES[id].t.isActive();
    MOD.config = cfg;
}
```

The saved payload therefore contains:
- `config`: one boolean per `configKey` (`autoBuy`, `autoClickGoldenCookie`, etc.)
- `colors`: the current 3-element array of hex color strings

### load()

1. If `activateFns` is not yet set, defers to `_pendingLoad`.
2. Parses the JSON string.
3. If `data.colors` exists, restores it to `this.colors` and updates the three `<input type="color">` pickers.
4. For each key in `config`, if the value is `true` and a matching `activateFns[key]` exists, calls it (activates the toggle).
5. Calls `this.updateRatios(this)` to refresh the store display.

[← Home](Home)

# Auto Buy and Profitability

## calculateRatio(me)

`calculateRatio` receives a building object (`me` from `Game.Objects`) and returns a profitability score. A higher score means the building is a better purchase relative to its current price.

### Base formula

```js
var ratio = Number((((me.storedTotalCps / me.amount) * Game.globalCpsMult) / me.price * 100).toPrecision(3));
```

- Returns `0` immediately if `me.amount === 0` (no units owned yet).
- `me.storedTotalCps / me.amount` gives the average CPS contribution per unit.
- Multiplied by `Game.globalCpsMult` to account for global multipliers.
- Divided by `me.price` (current purchase price).
- Multiplied by `100` and rounded to 3 significant figures.

### Synergy mechanism 1 — Grandma synergies

Applies when `me.name === 'Grandma'`. Iterates `Game.GrandmaSynergies`; for each entry where the upgrade is owned (`Game.Has(...)`), finds the synergy partner building (`buildingTie`) and computes:

```js
var mult  = me.amount * 0.01 * (1 / (other.id - 1));
var boost = (other.storedTotalCps * Game.globalCpsMult)
          - (other.storedTotalCps * Game.globalCpsMult) / (1 + mult);
synergyBoost += boost;
```

`mult` scales with the number of Grandmas owned and inversely with the partner building's position in the tech tree (`other.id - 1`).

### Synergy mechanism 2 — Portal + Elder Pact

Applies when `me.name === 'Portal'` and `Game.Has('Elder Pact')` is true:

```js
var other = Game.Objects['Grandma'];
var boost = (me.amount * 0.05 * other.amount) * Game.globalCpsMult;
synergyBoost += boost;
```

The boost scales with the number of Portals owned times the number of Grandmas.

### Synergy mechanism 3 — generic building synergies

Iterates `me.synergies` (the synergy upgrades associated with this building). For each owned synergy:

```js
var weight = 0.05;
var other  = it.buildingTie1;
if (me === it.buildingTie1) { weight = 0.001; other = it.buildingTie2; }
var boost = (other.storedTotalCps * Game.globalCpsMult)
          - (other.storedTotalCps * Game.globalCpsMult) / (1 + me.amount * weight);
synergyBoost += boost;
```

- If the current building is `buildingTie1` (the primary in the synergy pair), `weight = 0.001` and `other` is the secondary.
- Otherwise, `weight = 0.05` and `other` is the primary.

### Synergy adjustment to the final ratio

```js
if (synergyBoost > 0) ratio = Number((ratio + (ratio * (synergyBoost / Game.cookiesPs))).toPrecision(3));
```

`synergyBoost / Game.cookiesPs` is the fractional CPS gain attributable to synergies. The base ratio is scaled up proportionally.

---

## Auto-buy loop (toggle 'buy', interval 500 ms)

```js
t: makeToggle(function() {
    var toBuy = null, maxRatio = 0;

    // Phase 1: find best building
    for (var i in Game.Objects) {
        var obj   = Game.Objects[i];
        var ratio = MOD.calculateRatio(obj);
        if (!ratio || isNaN(ratio)) ratio = (obj.cps(obj) * Game.globalCpsMult / obj.price) * 100;
        if (ratio > maxRatio) { toBuy = obj; maxRatio = ratio; }
    }

    // Phase 2: buy eligible upgrades
    for (var i in Game.UpgradesInStore) {
        var upg      = Game.UpgradesInStore[i];
        var upgPrice = upg.getPrice ? upg.getPrice() : upg.basePrice;
        if (upg.pool === 'toggle' || upgPrice >= Game.cookies) continue;
        if (upg.name === 'Communal brainsweep' || upg.name === 'Elder Pact' ||
            upg.name === 'Elder Pledge'        || upg.name === 'Elder Covenant' ||
            upg.name === 'Revoke Elder Covenant') continue;
        if (upg.name === 'One mind' && TOGGLES.onemind.t.isActive()) {
            upg.buy(); l('promptOption0').dispatchEvent(clickEvent);
        } else {
            upg.buy();
        }
    }

    // Phase 3: buy best building if affordable
    if (toBuy && toBuy.price < Game.cookies) toBuy.buy(1);
}, 500, 'buyOn', 'buyOff'),
```

### Phase 1 — building selection

Iterates all `Game.Objects`. `calculateRatio` is called for each. If the result is falsy or `NaN` (building not yet owned, `me.amount === 0`), the fallback ratio is used:

```js
ratio = (obj.cps(obj) * Game.globalCpsMult / obj.price) * 100;
```

The building with the highest ratio is selected as `toBuy`.

### Phase 2 — upgrade purchases

Each upgrade in `Game.UpgradesInStore` is evaluated:

**Skipped unconditionally:**
- `upg.pool === 'toggle'`
- Price >= current cookies (`upgPrice >= Game.cookies`)
- `Communal brainsweep`
- `Elder Pact`
- `Elder Pledge`
- `Elder Covenant`
- `Revoke Elder Covenant`

**Skipped unless One Mind toggle is active:**
- `One mind` — only purchased when `TOGGLES.onemind.t.isActive()` returns true. When purchased, the confirmation dialog is also dismissed by dispatching a click on `l('promptOption0')`.

**All other upgrades** are bought immediately without further checks.

### Phase 3 — building purchase

```js
if (toBuy && toBuy.price < Game.cookies) toBuy.buy(1);
```

Buys one unit of the most profitable building if it is affordable.

---

## updateRatios(M)

Called on every game `check` hook and after every `Game.RefreshStore`. Updates the ratio displayed on each building tile in the store and applies color coding.

### Pass 1 — calculate and store

```js
for (var j in Game.Objects) {
    var ratio = M.calculateRatio(me);
    M.values[me.id] = ratio > 0 ? ratio : 0;
    if (el && ratio > 0) {
        el.textContent = ratio;
        if (ratio < min) min = ratio;
        if (ratio > max) max = ratio;
    }
}
```

Ratios are stored in `M.values` indexed by `me.id`. Min and max across all buildings are tracked.

### Pass 2 — color assignment

```js
el.style.color = v === min ? M.colors[0] : v === max ? M.colors[2] : M.colors[1];
```

| Condition | Color index | Default |
|---|---|---|
| Lowest ratio | `colors[0]` | `#ff6666` (red) |
| Highest ratio | `colors[2]` | `#66ff66` (green) |
| All others | `colors[1]` | `#ffff66` (yellow) |

Colors are user-configurable via the three `<input type="color">` pickers in the store header. The span element per building has class `ccc-store-ratio` and is appended to the building tile's parent node via `createSpan`.

[← Home](Home)

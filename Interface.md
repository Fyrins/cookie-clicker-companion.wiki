# Interface

## Panel structure

The panel is built entirely from JavaScript DOM calls during `init()` and appended to `l('game')`:

```
#ccc-panel                ← fixed-position outer wrapper
└── #ccc-inner            ← styled container (gradient background, border)
    ├── #ccc-header       ← draggable header bar
    │   ├── #ccc-title    ← "🍪 Companion" label
    │   └── #ccc-collapse ← collapse/expand arrow button
    └── #ccc-body         ← collapsible content area
        ├── .ccc-sec-hdr  (CLICKS)
        ├── .ccc-row × 3  ← golden, wrath, bigcookie
        ├── .ccc-sep
        ├── .ccc-sec-hdr  (AUTOMATION)
        ├── .ccc-row × 5  ← buy, wrinklers, spell, fortune, dragon
        ├── .ccc-sep
        ├── .ccc-sec-hdr  (OTHER)
        ├── .ccc-row × 1  ← onemind
        └── .ccc-actions
            ├── .ccc-btn  (enable all)
            └── .ccc-btn  (disable all)
```

The panel also appends a `#ccc-tooltip` div directly to `document.body` (outside `#ccc-panel`).

---

## Initial position

From `MOD.CSS`:

```css
#ccc-panel {
    position: fixed;
    bottom: 60px;
    left: 10px;
    width: 215px;
    z-index: 9999;
}
```

---

## Dragging

The header (`#ccc-header`) is draggable. The drag is implemented with three event listeners:

```js
var isDragging = false, dragSX, dragSY, pSL, pST;

header.addEventListener('mousedown', function(e) {
    if (e.target === colBtn) return;  // ignore clicks on the collapse button
    isDragging = true;
    dragSX = e.clientX; dragSY = e.clientY;
    pSL = panel.offsetLeft; pST = panel.offsetTop;
    e.preventDefault();
});

document.addEventListener('mousemove', function(e) {
    if (!isDragging) return;
    panel.style.left   = Math.max(0, pSL + e.clientX - dragSX) + 'px';
    panel.style.top    = Math.max(0, pST + e.clientY - dragSY) + 'px';
    panel.style.bottom = 'auto';
});

document.addEventListener('mouseup', function() { isDragging = false; });
```

Position is clamped to `Math.max(0, ...)` on both axes. When dragging starts, `bottom` is set to `'auto'` to allow `top` positioning to take over (the initial CSS uses `bottom: 60px`).

The header cursor is `grab` in CSS, switching to `grabbing` on `:active`. Clicking on `#ccc-collapse` is excluded from drag initiation.

---

## Collapse / expand

`#ccc-collapse` toggles visibility of `#ccc-body`:

```js
colBtn.addEventListener('click', function(e) {
    e.stopPropagation();
    body.classList.toggle('hidden');
    colBtn.classList.toggle('open');
    tooltip.style.opacity = '0';
});
```

- When `#ccc-body` has class `hidden`: `max-height: 0; padding: 0` (from CSS) — the body is hidden.
- When the class is absent: `max-height: 500px; padding: 7px 0`.
- `#ccc-collapse` has class `open` when expanded; `transform: rotate(180deg)` in CSS flips the arrow when `open` is present.
- The tooltip is hidden on each toggle to avoid orphaned tooltips.

---

## Feature rows and toggles

Each feature from `MOD.FEATURES` produces one `.ccc-row` div:

```js
var row = document.createElement('div');
row.className = 'ccc-row';
row.id        = 'ccc-row-' + f.id;

var lblEl = document.createElement('span');
lblEl.className   = 'ccc-row-lbl';
lblEl.textContent = S.labels[f.labelKey];

row.appendChild(lblEl);
row.appendChild(document.createElement('div')).className = 'ccc-tog';
```

Clicking a row calls `TOGGLES[f.id].t.toggle()`. The `updateInfo()` function adds or removes the `on` class on each row based on `t.isActive()`:

```js
row.classList.toggle('on', states[id]);
```

The CSS `toggle` element (`.ccc-tog`) is styled to appear as a pill switch: off state is dark, on state shows amber color and a shadow glow.

---

## Tooltip

A single `#ccc-tooltip` div is shared by all rows. If a feature has a description in `S.descriptions[f.labelKey]`, the row gets `mouseenter` / `mouseleave` listeners:

```js
row.addEventListener('mouseenter', function() {
    var rect = row.getBoundingClientRect();
    tooltip.textContent   = desc;
    tooltip.style.left    = (rect.right + 10) + 'px';
    tooltip.style.top     = rect.top + 'px';
    tooltip.style.opacity = '1';
});
row.addEventListener('mouseleave', function() { tooltip.style.opacity = '0'; });
```

The tooltip appears 10 px to the right of the row. Visibility is controlled by `opacity` (with a 0.15s CSS transition).

---

## Enable all / Disable all

```js
function switchAll(val) {
    for (var id in TOGGLES) {
        if (TOGGLES[id].t.isActive() !== val) TOGGLES[id].t.toggle();
    }
}

btnOn.addEventListener('click',  function() { switchAll(true);  });
btnOff.addEventListener('click', function() { switchAll(false); });
```

Both buttons iterate all entries in `TOGGLES` and toggle any that are not already in the target state.

---

## Color pickers

Three `<input type="color">` elements are injected into the building store area via `createColor`:

```js
createColor: function(parent, before, id, value) {
    var input       = document.createElement('input');
    input.type      = 'color';
    input.id        = id;
    input.value     = value;
    input.className = 'ccc-store-color';
    l(parent).insertBefore(input, l(before));
},
```

They are inserted before `l('storeBulk')` inside `l('products')`. IDs are `ccc-ratioColor0`, `ccc-ratioColor1`, `ccc-ratioColor2`. The first two are offset 26 px and 13 px from the right respectively via inline styles set in `init()`.

Default values: `['#ff6666', '#ffff66', '#66ff66']` (from `MOD.colors`).

Each picker's `change` event updates `MOD.colors[j]` and calls `MOD.updateRatios(MOD)`:

```js
l('ccc-ratioColor' + j).addEventListener('change', function() {
    MOD.colors[j] = this.value;
    MOD.updateRatios(MOD);
});
```

Color values are persisted in `save()` and restored in `load()`.

[← Home](Home)

# Interface

## The Companion Panel

When the mod loads, a small panel labeled **🍪 Companion** appears in the lower-left corner of the game screen. It stays on top of the game UI at all times.

> 🔍 Panel construction: [`main.js` L513–L624](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L513-L624) · Panel styles: [`main.js` L26–L54](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L26-L54)

---

## Moving the panel

Click and hold the header bar (the strip showing "🍪 Companion") and drag it anywhere on the screen. The panel cannot be dragged off-screen — it stops at the edges. Clicking the collapse arrow while dragging does not initiate a drag.

---

## Collapsing and expanding

The small arrow button (▲) in the top-right corner of the header toggles the panel body:

- Click once to **collapse** — the content area hides smoothly.
- Click again to **expand** — the content area slides back into view.

This is useful when the panel overlaps something you need to see, like a golden cookie spawning near the bottom-left.

---

## Sections

The panel body is organized into five sections:

| Section | Options |
|---|---|
| **Clicks** | Golden Cookie, Wrath Cookie, Big Cookie |
| **Automation** | Auto Buy Buildings, Auto Buy Upgrades, Wrinklers, Sugar Lumps, Fortune, Dragon, Dragon Sacrifice, Dragon Aura |
| **Spells** | Spell |
| **Minigames** | Stock Market, Garden, Pantheon |
| **Other** | One Mind, Lucky Reserve |

Options appear progressively as you unlock the corresponding game systems. Golden Cookie, Big Cookie, Auto Buy Buildings, Auto Buy Upgrades, and Lucky Reserve are always visible. The others are hidden until their system is available — for example, the Dragon and Dragon Sacrifice rows only appear after you obtain the "A crumbly egg" upgrade, the Spells section appears only once the Wizard Tower minigame is active, and each Minigames row (Stock Market, Garden, Pantheon) appears once you have spent a sugar lump on the matching building (Bank, Farm, Temple). When every row in a section is hidden (for example, Spells before you have a Grimoire), the section header is hidden as well. Each row reveals itself automatically the moment the unlock condition is met, so there is nothing to refresh manually.

> 🔍 Progressive visibility logic: [`main.js` L642–L658](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L642-L658) · Feature definitions: [`main.js` L56–L74](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L56-L74)

---

## Enabling and disabling options

Click anywhere on an option's row to toggle it. The row lights up (amber text, glowing switch) when active, and returns to a dim state when off. A brief in-game notification confirms each change.

---

## Tooltips

Hover over any option row to see a short description of what that automation does. The tooltip appears to the right of the panel and disappears when you move the cursor away. Tooltips are translated with the rest of the interface.

The **Lucky Reserve** tooltip also shows the exact number of cookies currently being held in reserve (your current CPS multiplied by 6000), updated live while you hover — so you can see at a glance how the reserve tracks your production.

---

## Color pickers for ratio display

Three small color swatches appear in the building shop (above the building list, near the bulk-buy selector). These control the colors used to highlight the profitability scores on each building card:

- **First swatch** — color for the building with the worst ratio (default: red).
- **Second swatch** — color for buildings in the middle range (default: yellow).
- **Third swatch** — color for the building with the best ratio (default: green).

Click any swatch to open the system color picker and choose a new color. The shop display updates immediately.

---

## Settings are saved automatically

All toggle states and color choices are saved as part of your Cookie Clicker save file. They are restored automatically the next time you load your game — no need to reconfigure after each session.

[← Home](Home)

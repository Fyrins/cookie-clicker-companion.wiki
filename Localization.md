# Localization

## Supported languages

The mod ships with 12 language files under `lang/`:

`EN` · `FR` · `DE` · `NL` · `CS` · `PL` · `IT` · `ES` · `PT-BR` · `JA` · `ZH-CN` · `RU`

---

## Language detection

At the start of `init()`, inside the `setTimeout` block:

```js
var lang = (typeof locId !== 'undefined' ? locId : (Game.language || 'EN')).toUpperCase();
var S    = MOD.loadStrings(lang) || MOD.loadStrings('EN');
```

1. If the global variable `locId` is defined (set by the game when a language is active), it is used.
2. Otherwise falls back to `Game.language`.
3. If both are absent, falls back to `'EN'`.

The result is converted to uppercase before being passed to `loadStrings`.

If `loadStrings` returns null for both the detected language and `'EN'`, a hardcoded English object is used as a last resort:

```js
S = S || {
    modEnabled: 'Cookie Clicker Companion loaded',
    enableAll: '+ Enable all', disableAll: '- Disable all',
    sections: { clicks: 'Clicks', auto: 'Automation', other: 'Other' },
    labels: { golden: 'Golden Cookie', wrath: 'Wrath Cookie', bigCookie: 'Big Cookie',
              wrinklers: 'Wrinklers', spell: 'Spell', fortune: 'Fortune',
              dragon: 'Dragon', buy: 'Auto Buy', oneMind: 'One Mind' },
    descriptions: {},
    notify: { goldenOn: '', goldenOff: '', ... },
};
```

---

## loadStrings(langCode)

```js
loadStrings: function(langCode) {
    if (typeof XMLHttpRequest === 'undefined') return null;
    var rawDir = ((Game.mods['cookie clicker companion'] || {}).dir
                  || 'mods/local/Cookie Clicker Companion').replace(/\/$/, '');
    var norm   = langCode.toLowerCase().replace(/_/g, '-');
    var codes  = norm.length > 2 ? [norm, norm.substring(0, 2)] : [norm];
    var prefix = (rawDir.charAt(0) === '/') ? 'file://' : '';
    for (var i = 0; i < codes.length; i++) {
        var xhr = new XMLHttpRequest();
        xhr.open('GET', prefix + encodeURI(rawDir + '/lang/' + codes[i] + '.json'), false);
        xhr.overrideMimeType('application/json; charset=utf-8');
        try {
            xhr.send();
            if (xhr.status === 200 || xhr.status === 0) return JSON.parse(xhr.responseText);
        } catch(e) {}
    }
    return null;
},
```

### Steps

1. **Guard:** if `XMLHttpRequest` is not defined, returns `null` immediately. There is no Node.js `fs`/`path` fallback in the code.

2. **Mod directory:** read from `Game.mods['cookie clicker companion'].dir`. Falls back to `'mods/local/Cookie Clicker Companion'` if not set. Trailing slash is stripped.

3. **Code normalisation:**
   - Lowercased.
   - Underscores replaced with hyphens (`_` → `-`).
   - If the resulting code is longer than 2 characters, two attempts are made: the full code first, then the first two characters (e.g. `pt-br` tries `pt-br.json`, then `pt.json`). If the code is exactly 2 characters, only one attempt is made.

4. **File protocol prefix:** if `rawDir` starts with `/` (absolute path, typical for Steam on macOS/Linux), the URL is prefixed with `file://` so `XMLHttpRequest` can load it from disk.

5. **Synchronous XHR:** `xhr.open(..., false)` — blocking call. `overrideMimeType` forces UTF-8 JSON parsing. A status of `200` (HTTP) or `0` (local file) is treated as success.

6. Returns the parsed JSON object on success, `null` on all failures.

---

## Adding a language

Based on the loading logic, adding a language requires:

1. Creating `lang/<code>.json` where `<code>` matches a lowercased, hyphen-separated locale identifier (e.g. `ko.json` for Korean, `zh-tw.json` for Traditional Chinese).
2. The file must be valid JSON parseable by the same structure as the existing language files (keys: `modEnabled`, `enableAll`, `disableAll`, `sections`, `labels`, `descriptions`, `notify`).

No changes to `main.js` are needed — the file-based lookup is dynamic.

[← Home](Home)

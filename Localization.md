# Localization

## Supported languages

Cookie Clicker Companion ships with translations for 12 languages:

| Code | Language |
|---|---|
| EN | English |
| FR | French |
| DE | German |
| NL | Dutch |
| CS | Czech |
| PL | Polish |
| IT | Italian |
| ES | Spanish |
| PT-BR | Brazilian Portuguese |
| JA | Japanese |
| ZH-CN | Simplified Chinese |
| RU | Russian |

---

## Automatic language detection

The mod reads the language currently set in your copy of Cookie Clicker and loads the matching translation automatically. No configuration is needed on your part.

If the game is set to a regional variant (for example, a regional dialect or locale), the mod first tries the full regional code, then falls back to the two-letter base code (for example, it tries "pt-br" first, then "pt"). If no match is found at all, the mod falls back to English. As a last resort, a minimal built-in English string set is used so the panel always displays something readable.

> 🔍 Language loading logic: [`main.js` L71–L87](https://github.com/Fyrins/cookie-clicker-companion/blob/main/main.js#L71-L87)

---

## Contributing a translation

If your language is not in the list above, you can add it by creating a translation file and placing it in the mod's `lang/` folder. The file name should be the lowercased language code with a `.json` extension (for example, `ko.json` for Korean, `zh-tw.json` for Traditional Chinese).

No changes to any code file are needed. The mod detects new language files automatically based on the game's active language setting.

To get started, open one of the existing language files in the `lang/` folder and copy its structure as a template. Each entry is a short piece of text shown somewhere in the Companion panel or in in-game notifications.

[← Home](Home)

# Resource packs

Everything visual is in `assets/spawnerextraction/`.

## Textures
In `textures/item/`, 16x16:

| File | Used for |
|---|---|
| `echo_extractor.png` | Extractor |
| `echo_extractor_charging_0.png`, `echo_extractor_charging_1.png` | First and second half of a ritual |
| `sealed_tome.png` | Tome |
| `sealed_tome_seal.png` | Seal, tinted with the theme's colour. Keep it in shades of grey |
| `blessed_incense.png` | Incense |

## Text and translations
Copy [`en_us.json`](https://github.com/dr3ams/spawner-extraction/blob/main/src/main/resources/assets/spawnerextraction/lang/en_us.json) to `assets/spawnerextraction/lang/<language>.json`. You only need the lines you want to change.

| Keys | Text |
|---|---|
| `extraction_theme.<namespace>.<name>` and `.message` | Theme names and opening lines |
| `spawnerextraction.journal.guide.1.title` to `7.text` | The guide in the journal |
| `spawnerextraction.journal.*.tip` | Hover help |
| `spawnerextraction.msg.*` | Chat and action bar |

`%s` is filled with a number or name by the game. Keep the same number of them. `%%` is a percent sign.

Translations are welcome as pull requests.

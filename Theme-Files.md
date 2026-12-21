# Theme files

`data/<namespace>/extraction_themes/<name>.json`

```json
{
  "name": "Harvest",
  "message": "Dry husks and seeds pour out between the pages.",
  "color": "#E0A030",
  "particle": "minecraft:composter",
  "weight": 10,
  "mobs": ["minecraft:zombie_villager", "#minecraft:raiders"],
  "loot": {
    "common": [
      {"item": "minecraft:wheat", "min": 4, "max": 8, "weight": 20},
      {"item": "minecraft:bone_meal", "min": 2, "max": 6},
      "minecraft:pumpkin"
    ],
    "uncommon": [{"item": "minecraft:golden_carrot", "min": 2, "max": 4}],
    "rare": [{"item": "minecraft:golden_apple", "min": 1, "max": 2}],
    "epic": [{"item": "minecraft:enchanted_golden_apple", "scales": false}]
  }
}
```

## Fields
| Field | Default | Meaning |
|---|---|---|
| `name` | from the language file | Name shown to players, plain text |
| `message` | from the language file | Line in chat when the tome is opened |
| `color` | `"white"` | Minecraft colour name (`dark_purple`) or `"#RRGGBB"`. Dark colours are lightened so that they stay readable |
| `particle` | `"minecraft:enchanted_hit"` | Particle when the tome is opened. Only particles without extra options, so not `minecraft:dust` |
| `weight` | `10` | How often the theme is rolled compared with others. `0` = never, only from commands, rewards or loot tables |
| `hidden` | `false` | Not listed in the journal until discovered, and does not count towards the collection |
| `mobs` | `[]` | Mobs tied to this theme: entity ids, or entity tags starting with `#` |
| `loot` | empty | Lists for `common`, `uncommon`, `rare` and `epic` |
| `disabled` | `false` | `true` removes the theme |

JSON does not allow comments.

### Names in several languages
Leave out `name` and `message` and add these keys to a [resource pack](Resource-Packs):
```json
{
  "extraction_theme.examplepack.harvest": "Harvest",
  "extraction_theme.examplepack.harvest.message": "Dry husks and seeds pour out between the pages."
}
```

## Loot entries
Short form, 1 item with the default weight:
```json
"minecraft:pumpkin"
```
Long form:
```json
{"item": "minecraft:wheat", "min": 4, "max": 8, "weight": 20, "scales": true}
```
| Field | Default | Meaning |
|---|---|---|
| `item` | required | Item id |
| `min`, `max` | `1`, same as `min` | Stack size |
| `weight` | `10` | Chance compared with the other entries of the same rarity |
| `scales` | `true` | `false` = no extra items at high Tiers. Use it for unique or strong items |

**Good to know**
- One entry is dropped per tome. The player's Tier picks the rarity, then the weights pick the entry. See [the odds](Expertise-and-Loot#loot-odds).
- Items from mods that are not installed are skipped, so one pack can serve several setups.
- An empty rarity falls to the next lower one. Always fill `common`, otherwise some tomes are empty.
- Entries are item ids without NBT. For enchanted books, potions and similar, change the drop with the [TomeOpened event](For-Developers#events).

## How a theme is chosen
1. If the spawner's mob is listed in one or more themes, there is a 50% chance (`mobAttunementChance`) that only those themes are rolled.
2. Otherwise all themes are rolled.
3. `weight` decides within that group.

With the 30 built-in themes at weight 10 each, a theme with weight 20 comes up twice as often as any other.

The journal shows up to 5 mobs per theme. Tags work, but are not shown there; list the ids as well if you want players to see them.

## Checking your files
`/reload`, then `/extraction debug`. For each problem it names the theme, the rarity and the item. A theme with broken JSON is left out completely, and the reason is written to `logs/latest.log`.

Try a theme straight away with `/extraction give @s tome examplepack:harvest`.

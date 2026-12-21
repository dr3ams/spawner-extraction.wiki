# Configuration

File: `config/spawnerextraction.toml`, created on the first start. On a server, the server's file decides the rules. Themes, loot and rewards are not in here; they are [datapack files](Datapacks).

Chances are written as fractions: `0.05` is 5%.

## `[ritual]`
| Setting | Default | Meaning |
|---|---|---|
| `castSeconds` | `10.0` | Extraction time at Expertise 0 |
| `castSecondsMin` | `2.0` | Shortest extraction time |
| `cooldownSeconds` | `30.0` | Cooldown at Expertise 0 |
| `cooldownSecondsMin` | `5.0` | Shortest cooldown |
| `fullSpeedLevel` | `150` | Expertise at which both are shortest |
| `fuelItems` | `["spawnerextraction:blessed_incense", "kubejs:blessed_incense"]` | Accepted fuel, 1 per ritual. `[]` = no fuel needed |
| `extractableBlocks` | `["minecraft:spawner=minecraft:obsidian"]` | Which blocks can be drained and what they become |

`extractableBlocks` uses `block=replacement`. Separate several replacements with `|` to pick one at random:
```toml
extractableBlocks = ["minecraft:spawner=minecraft:obsidian|minecraft:crying_obsidian", "somemod:cursed_spawner=minecraft:air"]
```

## `[risk]`
| Setting | Default | Meaning |
|---|---|---|
| `backfireStart` | `0.3` | Backfire at Expertise 0. Drops by 0.1% per level |
| `backfireMin` | `0.05` | Lowest backfire chance |
| `instability` | `0.05` | Chance to fail at any level. 3 in 10 of these destroy the spawner |

## `[loot]`
| Setting | Default | Meaning |
|---|---|---|
| `levelsPerTier` | `10` | Expertise per Tier |
| `rareTier` | `3` | Tier that unlocks Rare loot |
| `epicTier` | `10` | Tier that unlocks Epic loot |
| `bonusGoldChance` | `0.7` | Chance of bonus gold |
| `jackpotChance` | `0.01` | Chance of a Nether Star from Tier 50 |
| `mobAttunementChance` | `0.5` | Chance that the theme follows the mob in the spawner. `0` = always random |
| `collectionRewards` | `true` | Rewards for discovering themes |

## `[interface]`
| Setting | Default | Meaning |
|---|---|---|
| `hideUnseenLoot` | `true` | Show loot you have not found yet as `???` |
| `extractorStorage` | `false` | The journal can hold one Echo Extractor |
| `actionBarMessages` | `true` | Short text above the hotbar when a ritual is refused or breaks off |

## Example: relaxed
```toml
[ritual]
    castSeconds = 5.0
    cooldownSeconds = 10.0
    fuelItems = []
[risk]
    backfireStart = 0.1
    backfireMin = 0.0
    instability = 0.0
```

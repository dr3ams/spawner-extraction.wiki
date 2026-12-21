# Datapacks

Themes, loot, collection rewards and recipes are plain datapack files. You can change every one of them without touching the mod.

| What | Path |
|---|---|
| Themes and loot | `data/<namespace>/extraction_themes/<name>.json` |
| Collection rewards | `data/<namespace>/extraction_collections/<name>.json` |
| Recipes | `data/spawnerextraction/recipes/echo_extractor.json`, `blessed_incense.json` |

## Quick start
1. Download the [example datapack](https://github.com/dr3ams/spawner-extraction/tree/main/examples/example_datapack). It adds a theme, replaces one, removes one, adds a reward and changes a recipe.
2. Put the folder, or a zip of it, into `saves/<world>/datapacks`. On a server: `<world>/datapacks`.
3. Run `/reload`.
4. Run `/extraction debug`. It shows how many themes are loaded and lists every skipped item.

```
example_datapack/
├─ pack.mcmeta
└─ data/
   ├─ examplepack/                     your own additions
   │  ├─ extraction_themes/harvest.json
   │  └─ extraction_collections/first_steps.json
   └─ spawnerextraction/               changes to the mod's files
      ├─ extraction_themes/skeletal.json
      ├─ extraction_themes/ichorous.json
      └─ recipes/echo_extractor.json
```
`pack.mcmeta` for 1.20.1:
```json
{"pack": {"pack_format": 15, "description": "My extraction loot"}}
```

## Add, replace, remove
- **Add:** use your own namespace, for example `data/mypack/extraction_themes/harvest.json`. Its id is `mypack:harvest`.
- **Replace:** use the same path as the original, for example `data/spawnerextraction/extraction_themes/skeletal.json`. The whole file is replaced, so include everything you want to keep. Copy the original from the [built-in themes](https://github.com/dr3ams/spawner-extraction/tree/main/src/main/resources/data/spawnerextraction/extraction_themes).
- **Remove:** same path, with only this content:
```json
{"disabled": true}
```

## For modpacks
Datapacks in `saves/<world>/datapacks` only affect that world. To ship your changes with a pack:
- **KubeJS:** put the files into `kubejs/data/`, for example `kubejs/data/spawnerextraction/extraction_themes/skeletal.json`. No `pack.mcmeta` is needed.
- **A global datapack mod** such as Open Loader.
- **Your own mod:** put them into its `data` folder and declare a dependency on `spawnerextraction` with `ordering="AFTER"`, so that your files win.

## Recipes
Replace a recipe with the same path. To remove one, give it a condition that is never true:
```json
{"conditions": [{"type": "forge:false"}]}
```

## Tomes in chests, quests and mob drops
The theme is stored in the item's NBT as `theme`. In a loot table:
```json
{
  "type": "minecraft:item",
  "name": "spawnerextraction:sealed_tome",
  "functions": [{"function": "minecraft:set_nbt", "tag": "{theme:\"spawnerextraction:eldritch\"}"}]
}
```
As a command: `/give @s spawnerextraction:sealed_tome{theme:"spawnerextraction:eldritch"}`. A tome without a theme counts as Forgotten. Opening a tome from any source also discovers its theme.

Next: [Theme files](Theme-Files)

# KubeJS and mod developers

## Events
Posted on `MinecraftForge.EVENT_BUS`, server side. All are nested classes of `com.dreams.spawnerextraction.api.ExtractionEvent` and have `getPlayer()`.

| Event | When | Extra |
|---|---|---|
| `Start` | Before fuel is taken | `getPos()`. Cancel it to forbid the ritual, and send your own message |
| `Success` | After an extraction | `getPos()`, `getTheme()`, `getLevel()` (new Expertise) |
| `Failure` | After a failed ritual | `getPos()`, `getKind()`: `STABILITY`, `CRITICAL` (spawner destroyed), `BACKFIRE` |
| `ThemeDiscovered` | First time a player gets a theme | `getTheme()`, `getTotal()` |
| `TomeOpened` | Before the loot drops | `getTheme()`, `getLoot()`, `setLoot(stack)` |

## KubeJS 6
Forge events go into `kubejs/startup_scripts/`. Restart the game after a change.

A stage after 25 different themes:
```js
ForgeEvents.onEvent('com.dreams.spawnerextraction.api.ExtractionEvent$ThemeDiscovered', event => {
  if (event.getTotal() >= 25) event.getPlayer().stages.add('echo_scholar')
})
```
An enchanted book instead of the normal loot, in 5% of Eldritch tomes:
```js
ForgeEvents.onEvent('com.dreams.spawnerextraction.api.ExtractionEvent$TomeOpened', event => {
  if (event.getTheme().id().toString() == 'spawnerextraction:eldritch' && Math.random() < 0.05) {
    event.setLoot(Item.of('minecraft:enchanted_book', '{StoredEnchantments:[{id:"minecraft:mending",lvl:1s}]}'))
  }
})
```
No extraction in the End:
```js
ForgeEvents.onEvent('com.dreams.spawnerextraction.api.ExtractionEvent$Start', event => {
  if (String(event.getPlayer().level.dimension) == 'minecraft:the_end') event.setCanceled(true)
})
```
Themes and rewards need no script; put the JSON into `kubejs/data/` ([Datapacks](Datapacks#for-modpacks)).

## Java
Put the jar into `libs` and add:
```gradle
dependencies {
    compileOnly fg.deobf(files("libs/spawnerextraction-1.2.1.jar"))
}
```
`com.dreams.spawnerextraction.api.ExtractionApi` (server side):

| Method | Result |
|---|---|
| `level(player)`, `tier(player)` | Expertise and Tier |
| `discovered(player)` | Discovered themes that count towards the collection |
| `ownsExtractor(player)` | In the inventory or stored in the journal |
| `extractor()`, `incense(count)` | New item stacks |
| `openJournal(player)` | Opens the journal |
| `forceStorage()` | Turns extractor storage on, whatever the config says |

### Your own journal look
Implement `com.dreams.spawnerextraction.client.JournalStyle` and register it on the client:
```java
event.enqueueWork(() -> JournalStyle.set(new MyStyle()));   // FMLClientSetupEvent
```
The bar under the crosshair uses the same style.

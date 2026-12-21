# Commands

| Command | Who | What it does |
|---|---|---|
| `/extraction` | everyone | Opens the journal |
| `/extraction info` | everyone | Your Expertise, risk and odds in chat |
| `/extraction info <player>` | operators | The same for another player |
| `/extraction give <player> extractor` | operators | Echo Extractor |
| `/extraction give <player> incense [count]` | operators | Blessed Incense, 16 by default |
| `/extraction give <player> tome <theme> [count]` | operators | Sealed Tome |
| `/extraction set <player> <level>` | operators | Sets Expertise |
| `/extraction add <player> <level>` | operators | Adds Expertise; negative numbers subtract |
| `/extraction discover <player> <theme>` | operators | Unlocks one theme |
| `/extraction discover <player> all` | operators | Unlocks all themes that are not hidden |
| `/extraction reset <player>` | operators | Deletes progress. A stored extractor is kept |
| `/extraction debug` | operators | Loaded themes, fuel, and every skipped loot item |

Operators need permission level 2, so command blocks and FTB Quests command rewards work too. Built-in themes can be written without a namespace: `eldritch` instead of `spawnerextraction:eldritch`.

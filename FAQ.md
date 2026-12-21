# FAQ

**Is it needed on the client and the server?**
Yes, on both.

**Can I use it in my modpack?**
Yes, no need to ask.

**Do I need other mods?**
No. The built-in loot only uses vanilla items.

**Does it work with modded spawners?**
Add the block to `extractableBlocks` in the [config](Configuration). The mob is recognised if the spawner stores its data like a vanilla one. If not, the theme is random.

**Can I add loot from other mods?**
Yes, with a [datapack](Datapacks).

**My loot does not show up.**
Run `/reload` and `/extraction debug`. Skipped items are listed there. Also check that the player's Tier has unlocked that rarity.

**The journal shows `???` for loot I just added.**
Loot stays hidden until it has dropped once. Set `hideUnseenLoot = false` to show everything.

**What is the Forgotten theme?**
A hidden one. Extraction never gives it; it is the reward for completing the collection.

**Do I lose Expertise when I die?**
No.

**I used the old KubeJS version from RAD3.**
Expertise and discovered themes are imported once per player, and the old items are converted. Remove `echo_extractor.js` and its client script, otherwise both systems run at once.

**Will there be a NeoForge 1.21.1 version?**
It is planned.

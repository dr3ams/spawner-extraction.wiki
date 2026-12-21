# Collection rewards

Players receive a reward as soon as they have discovered a certain number of themes. The built-in ones:

| Themes | File | Reward |
|---|---|---|
| 10 | `novice.json` | 300 XP, 8 Blessed Incense, 2 golden apples |
| 20 | `adept.json` | 800 XP, 16 Blessed Incense, 4 echo shards, 4 diamonds |
| 30 | `complete.json` | 2000 XP, 3 Sealed Forgotten Tomes, 1 Nether Star |

XP is given as points, not levels. Hidden themes do not count.

## File format
`data/<namespace>/extraction_collections/<name>.json`

```json
{
  "count": 5,
  "xp": 100,
  "rewards": [
    {"item": "spawnerextraction:blessed_incense", "count": 4},
    {"tome": "examplepack:harvest", "count": 1}
  ]
}
```

| Field | Default | Meaning |
|---|---|---|
| `count` | required | Discovered themes needed |
| `xp` | `0` | Experience points |
| `rewards` | `[]` | `{"item": id, "count": n}` or `{"tome": theme, "count": n}` |
| `disabled` | `false` | `true` removes the reward |

Replace a built-in reward with the same path, for example `data/spawnerextraction/extraction_collections/novice.json`.

**Good to know**
- Give every reward its own `count`. The mod remembers received rewards by that number, so of two rewards with the same count only one is paid.
- If you add or remove themes, adapt `complete.json`. With fewer than 30 visible themes its reward cannot be reached and its mark disappears from the journal.
- New rewards that a player has already earned are paid at the next login or discovery.
- `collectionRewards = false` in the [config](Configuration) turns all of them off.

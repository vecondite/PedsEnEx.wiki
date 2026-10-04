# Settings File (`config.ini`)

General options for the mod. If the file doesn't exist, the mod generates it with default values and shows a message box saying so.

## Default File

```ini
[settings]
cheat = PENEX
cramfix = 1
savepeds = 3
logging = 0
```

> [!WARNING]
> Keep all four keys present and numeric where a number is expected. A missing or non-numeric value can crash the game on load.

## Options

| Key | Default | Type | Description |
|-----|---------|------|-------------|
| `cheat` | `PENEX` | text | Cheat code to type in-game to reload all configs |
| `cramfix` | `1` | `1`/`0` | Prevents peds from spawning while the door is already open |
| `savepeds` | `3` | integer | How many recently used ped models are remembered |
| `logging` | `0` | `1`/`0` | Writes spawns to `PedsEnEx.log` |

### `cheat`

Typing this code in-game reloads `locations.txt`, `pedModels.txt`, `copModels.txt`, `timeRanges.txt` and `config.ini` without restarting. A message appears on screen showing how many locations were loaded and the current settings.

> Like normal GTA cheats, use uppercase letters. The default `PENEX` is a good template.

### `cramfix`

When `1`, a ped will not spawn while the door is open. This stops peds from cramming into the doorway at busy locations. Set to `0` to disable.

### `savepeds`

The mod remembers the models of the last `savepeds` peds that spawned or walked into a door. Existing peds with those models are **not** picked to walk into a door. This stops a ped that just came out from immediately turning around and going back in.

> Keep this at `1` or higher.

### `logging`

When `1`, every spawn appends a line to `PedsEnEx.log`, with the model, the location ID (the `id` field in [`locations.txt`](Locations-File)) and the coordinates:

```
Ped Model: 12 - At location ID: 5 - Coordinates: 1979.554688 -2036.890625 12.539062
Cop Model: 280 - At location ID: 5 - Coordinates: 1979.554688 -2036.890625 12.539062
```

The log is cleared each time the game starts. It's useful for tracking down a problem ped model or location. Peds walking *into* doors are not logged.
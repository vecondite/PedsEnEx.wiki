# Configuration Overview

> [!WARNING]
> Error catching is not yet implemented, so if a crash occurs, **please check that all your configs are proper before reporting!** See [Common Pitfalls](#common-pitfalls) below.

## Config Files

| File | Purpose | Page |
|------|---------|------|
| `config.ini` | General options: cheat code, logging, etc. Generated automatically if missing. | [Settings File](Settings-File) |
| `locations.txt` | Defines every location where peds spawn. **The first and most important file.** | [Locations File](Locations-File) |
| `pedModels.txt` | Defines ped model IDs for each `pid` used in `locations.txt` | [Ped Models File](Ped-Models-File) |
| `copModels.txt` | Defines cop model IDs for each `c` ID used in `locations.txt` | [Cop Models File](Cop-Models-File) |
| `timeRanges.txt` | Defines time ranges for each `trid` used in `locations.txt` | [Time Ranges File](Time-Ranges-File) |

These files are read from the mod's own folder.

## General Rules (the `.txt` files)

- A line is skipped as a comment if its **first character** starts one of these: `//`, `#` or `;`.
- Comments only work at the **start** of a line. Inline comments (after data) are not supported.
- Empty lines are skipped.
- In `locations.txt`, fields can be separated by spaces or tabs.
- In `pedModels.txt`, `copModels.txt` and `timeRanges.txt`, each line looks like `id = value,value,...` and must contain exactly one `=`.
- Whitespace around values is ignored, so `1 = 120, 121, 122` works.

## Reloading In-Game

You don't need to restart the game after editing a config. Type the cheat code from `config.ini` (default: `PENEX`) while playing to reload every file. A message shows how many locations were loaded and your current settings. See [Settings File](Settings-File).

## The `-1` Fallback

`pedModels.txt`, `copModels.txt` and `timeRanges.txt` all support an entry with ID `-1`. It is used whenever a location refers to an ID that doesn't exist in that file.

## Common Pitfalls

| Problem | Result |
|---------|--------|
| A line in `locations.txt` doesn't have exactly **18 fields** | The line is silently skipped |
| No `-1` entry in `pedModels.txt` or `copModels.txt`, and a location uses an ID that isn't defined | Empty model list, which can crash the game when a spawn is attempted |
| No `0` entry in `timeRanges.txt` | Cops never spawn (see [Time Ranges File](Time-Ranges-File)) |
| No `-1` entry in `timeRanges.txt`, and a location uses an ID that isn't defined | Peds never spawn at that location |
| A comment placed after data, or indented before `//` | Treated as data, so the line is skipped or breaks parsing |
| Missing or non-numeric keys in `config.ini` | Can crash the game on load |
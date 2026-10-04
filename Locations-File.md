# Locations File (`locations.txt`)

This is the very first and most important file. It defines all the locations where peds are to spawn.

> [!NOTE]
> Lines starting with `//`, `#` or `;` are skipped. See [Configuration Overview](Configuration-Overview).

> [!WARNING]
> Every location line must have **exactly 18 fields**. Lines with any other number of fields are silently skipped. Fields can be separated by spaces or tabs.

## Format

```
id(0) x(1) y(2) z(3) r(4) m(5) int(6) prob(7) walk(8) wt(9) iw(10) pid(11) trid(12) c(13) cp(14) co(15) lp(16) lfb(17)
```

## Example

```
1 1979.554688 -2036.890625 12.539062 20.0 1532 30000 100.0 2.5 60000 0 -1 -1 1 15.0 0 40.0 0
```

## Quick Reference

| # | Field | Type | Summary |
|---|-------|------|---------|
| 0 | `id` | integer | Identifier of the location (shown in the log) |
| 1 | `x` | float | X coordinate of the location |
| 2 | `y` | float | Y coordinate of the location |
| 3 | `z` | float | Z coordinate of the location |
| 4 | `r` | float | Radius |
| 5 | `m` | integer | Model of the door |
| 6 | `int` | integer (ms) | Interval at which the ped spawning logic fires |
| 7 | `prob` | float (%) | Probability a spawn attempt goes ahead |
| 8 | `walk` | float | Distance a ped walks to exit the door |
| 9 | `wt` | integer (ms) | Maximum time a ped can spend walking |
| 10 | `iw` | boolean (`1`/`0`) | Inverts the walk destination |
| 11 | `pid` | integer | ID in `pedModels.txt` |
| 12 | `trid` | integer | ID in `timeRanges.txt` |
| 13 | `c` | integer | Cop switch and ID in `copModels.txt` |
| 14 | `cp` | float (%) | Cop spawn probability (multiplied by stars) |
| 15 | `co` | boolean (`1`/`0`) | Cops-only location |
| 16 | `lp` | float (%) | Probability a ped enters/leaves |
| 17 | `lfb` | boolean (`1`/`0`) | Leave fallback |

> [!NOTE]
> All probabilities (`prob`, `cp`, `lp`) are **percentages from 0 to 100**. `100.0` means always, `40.0` means 40% of the time.

---

## Field Details

### Identification

**`id`** (`integer`)
Identifies the location. It is only used to tell locations apart in `PedsEnEx.log` (see [Settings File](Settings-File)), so keep it unique.

### Position and Area

**`x`, `y`, `z`** (`float`)
Define the coordinates of the location. This is where spawned peds appear, and where peds walking into the door end up.

**`r`** (`float`)
Defines the radius.

> The code only spawns peds if the player is within this radius, and only peds within this radius will enter the door. The door itself is also searched for within this radius.

### Door and Spawning

**`m`** (`integer`)
The model of the door. The mod uses the closest object of this model within `r` of the location. If there is none, nothing happens.

**`int`** (`integer`, milliseconds)
The interval at which the ped spawning logic will be fired.

**`prob`** (`float`, percent)
The probability that a ped will spawn when a spawn request is fired.

### Walking

**`walk`** (`float`)
The distance the ped will walk to exit the door. The ped will be given the wandering AI after it moves a distance of this value towards the door.

**`wt`** (`integer`, milliseconds)
The maximum time a ped can spend walking. If it takes longer than that to walk (out or in), it will be teleported to the destination.

> [!NOTE]
> This is the **maximum** time, not a forced time. If the ped takes only `10000` ms out of the allowed `60000` ms, it will not wait for the remaining `50000` ms. It is therefore recommended to give this a high value.

**`iw`** (`boolean`, `1`/`0`)
Inverts the walk destination. Set this to `1` if the ped walks towards the wall instead of towards the door. Otherwise, leave it at `0`. (Useful when adding interior locations.)

### Filtering

**`pid`** (`integer`)
Stands for the identifier field in `pedModels.txt`. For example, if this is set to `3`, only peds defined as the following in `pedModels.txt` will spawn at this location (and only peds with those models will walk into its door):

```
3 = ...
```

If no entry with this ID exists, the `-1` fallback entry is used. See [Ped Models File](Ped-Models-File).

**`trid`** (`integer`)
Behaves similarly to `pid`, but with `timeRanges.txt`. If no entry with this ID exists, the `-1` fallback entry is used. See [Time Ranges File](Time-Ranges-File).

### Cops

For cops to spawn at a location, **all** of the following must be true: `c` is greater than `0`, the player is wanted, time range `0` in `timeRanges.txt` contains the current in-game time, and the `cp` roll succeeds.

**`c`** (`integer`)
Acts as both a switch and an identifier field (like `pid`). If `0` (or lower), cops will not spawn at this location when the player is wanted. Any other value selects the matching entry in `copModels.txt`. See [Cop Models File](Cop-Models-File).

**`cp`** (`float`, percent)
The probability that a cop will spawn if the player is wanted.

> This value is **multiplied by the number of stars**. For example, with `cp` set to `15.0`, the chance is 15% at one star, 45% at three stars and 90% at six stars.

**`co`** (`boolean`, `1`/`0`)
Set this to `1` if the location will only have cops spawning.

### Entering and Leaving

**`lp`** (`float`, percent)
The probability that a ped will enter (if from outside) or leave (if from inside). When this roll succeeds, an existing ped nearby walks into the door. When it fails, a new ped walks out instead. See [How It Works](How-It-Works).

**`lfb`** (`boolean`, `1`/`0`)
Stands for *leave fallback*. This applies when no ped is found in the radius to enter/exit:

| Value | Behavior |
|-------|----------|
| `0` | Nothing happens |
| `1` | A ped will walk out (if from outside) or walk in (if from inside) |
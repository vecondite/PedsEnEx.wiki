# Locations File (`locations.txt`)

This is the very first and most important file. It defines all the locations where peds are to spawn.

> [!NOTE]
> Lines starting with `//`, `#` or `;` are skipped. See [Configuration Overview](Configuration-Overview).

## Format

Each location has **17 fields**:

```
x(0)		y(1)		z(2)		r(3)	m(4)	int(5)	prob(6)	walk(7)	wt(8)	iw(9)	pid(10)	trid(11)	c(12)	cp(13)	co(14)	lp(15)	lfb(16)
```

## Quick Reference

| # | Field | Type | Summary |
|---|-------|------|---------|
| 0 | `x` | float | X coordinate of the location |
| 1 | `y` | float | Y coordinate of the location |
| 2 | `z` | float | Z coordinate of the location |
| 3 | `r` | float | Radius |
| 4 | `m` | integer | Model of the door |
| 5 | `int` | integer (ms) | Interval at which the ped spawning logic fires |
| 6 | `prob` | float | Probability a ped spawns per spawn request |
| 7 | `walk` | float | Distance a ped walks to exit the door |
| 8 | `wt` | integer (ms) | Maximum time a ped can spend walking |
| 9 | `iw` | boolean (`1`/`0`) | Inverts the walk destination |
| 10 | `pid` | integer | ID in `pedModels.txt` |
| 11 | `trid` | integer | ID in `timeRanges.txt` |
| 12 | `c` | integer | Cop switch and ID in `copModels.txt` |
| 13 | `cp` | float | Cop spawn probability (multiplied by stars) |
| 14 | `co` | boolean (`1`/`0`) | Cops-only location |
| 15 | `lp` | float | Probability a ped enters/leaves |
| 16 | `lfb` | boolean (`1`/`0`) | Leave fallback |

---

## Field Details

### Position and Area

**`x`, `y`, `z`** (`float`)
Define the coordinates of the location.

**`r`** (`float`)
Defines the radius.

> The code only spawns peds if the player is within this radius, and only peds within this radius will enter the door.

### Door and Spawning

**`m`** (`integer`)
The model of the door.

**`int`** (`integer`, milliseconds)
The interval at which the ped spawning logic will be fired.

**`prob`** (`float`)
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
Stands for the identifier field in `pedModels.txt`. For example, if this is set to `3`, only peds defined as the following in `pedModels.txt` will spawn at this location:

```
3 = ...
```

See [Ped Models File](Ped-Models-File).

**`trid`** (`integer`)
Behaves similarly to `pid`, but with `timeRanges.txt`. See [Time Ranges File](Time-Ranges-File).

### Cops

**`c`** (`integer`)
Acts as both a switch and an identifier field (like `pid`). If `0`, cops will not spawn at this location when the player is wanted. See [Cop Models File](Cop-Models-File).

**`cp`** (`float`)
The probability that a cop will spawn if the player is wanted.

> This value is **multiplied by the number of stars**.

**`co`** (`boolean`, `1`/`0`)
Set this to `1` if the location will only have cops spawning.

### Entering and Leaving

**`lp`** (`float`)
The probability that a ped will enter (if from outside) or leave (if from inside).

**`lfb`** (`boolean`, `1`/`0`)
Stands for *leave fallback*. This applies when no ped is found in the radius to enter/exit:

| Value | Behavior |
|-------|----------|
| `0` | Nothing happens |
| `1` | A ped will walk out (if from outside) or walk in (if from inside) |
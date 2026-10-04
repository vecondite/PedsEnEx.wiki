# How It Works

This page explains what the mod does behind the scenes, which makes the fields in [`locations.txt`](Locations-File) easier to tune.

## The Cycle

Every location runs the following logic independently:

1. **Player in range?** Nothing happens unless the player is within `r` of the location's coordinates.
2. **Interval and time check.** When at least `int` milliseconds have passed since the last attempt, the mod checks the in-game clock:
   - **Civilians** are allowed if the time falls inside the location's [time range](Time-Ranges-File) (`trid`).
   - **Cops** are allowed if the location has cops enabled (`c`), the player is wanted, and the time falls inside time range `0`.

   The interval timer only restarts when at least one of these passes.
3. **Spawn roll.** The attempt succeeds with a chance of `prob` (a percentage).
4. **Find the door.** The mod looks for the nearest door object of model `m` within `r` of the location. If none is found, nothing happens. If the door is found, it is unlocked.
5. **Enter or exit roll.** A roll against `lp` (a percentage) decides what happens:

| Roll | Result |
|------|--------|
| Succeeds | An **existing** ped nearby walks into the door and fades out (see below) |
| Fails | A **new** ped is spawned at the door and walks out |

## Entering Peds

When the `lp` roll succeeds, the mod picks the closest ped that:

- is alive and on foot (not in a vehicle),
- is within `r` of the location,
- has a model listed for this location's `pid` (see [Ped Models File](Ped-Models-File)),
- does **not** have one of the last `savepeds` models used (see [Settings File](Settings-File)).

That ped walks to the spot in front of the door and then to the door itself. Once its walk finishes, it fades out.

If no suitable ped is found, the `lfb` field decides: `0` does nothing, `1` spawns a new ped walking out instead.

## Spawned Peds

A newly spawned ped appears at the location's coordinates, facing away from the door, and walks `walk` units out. The `iw` field flips the direction. After that:

- **Civilians** get the wandering AI and carry on as normal pedestrians.
- **Cops** are armed with either a pistol or a nightstick, walk out, and then go after the player.

If the player is wanted and the cop roll passes (`cp` × stars, see [Locations File](Locations-File)), a cop spawns. Otherwise a civilian spawns, unless the location is cops-only (`co`).

With `cramfix` enabled (see [Settings File](Settings-File)), no ped spawns while the door is already open, which stops peds from stacking in the doorway.
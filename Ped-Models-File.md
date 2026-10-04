# Ped Models File (`pedModels.txt`)

This file defines the peds (model IDs) for each `pid` in [`locations.txt`](Locations-File).

## Format

```
id = int,int,int
```

Spaces after the commas are fine.

## Example

```
1 = 120,121,122
```

In the `pid` field of `locations.txt`, the value should then be `1`.

## What the List Controls

- Which models are chosen when a **new** ped spawns at the location.
- Which **existing** peds are allowed to walk into the location's door.

## Fallback

> [!TIP]
> ID `-1` is the **fallback** entry. If an entry with the ID defined in `locations.txt` isn't found, this one will be used.

> [!WARNING]
> Always define a `-1` entry. If a location uses an ID that doesn't exist and there is no fallback, the model list is empty, which can crash the game when a ped tries to spawn.

## Troubleshooting

If a model can't be loaded, an on-screen message reading `Failed to load ped model: <id>` appears and no ped spawns. Enable `logging` in [`config.ini`](Settings-File) to find out which location the model belongs to.
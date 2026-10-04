# Cop Models File (`copModels.txt`)

This file defines the cops (model IDs) for each cop ID (the `c` field) in [`locations.txt`](Locations-File).

## Format

```
id = int,int,int
```

## Example

```
1 = 280,281,282
```

In the `c` field of `locations.txt`, the value should then be `1`.

## Fallback

> [!TIP]
> ID `-1` is the **fallback** entry. If an entry with the cop ID defined in `locations.txt` isn't found, this one will be used.

> [!WARNING]
> Always define a `-1` entry. If a cop-enabled location uses an ID that doesn't exist and there is no fallback, the model list is empty, which can crash the game when a cop tries to spawn.

## Reserved ID

> [!WARNING]
> Do **NOT** use ID `0`. Setting the `c` field to `0` in `locations.txt` is the hardcoded switch that completely disables cops for that location.

## Remember

Cops also need a time range with ID `0` in [`timeRanges.txt`](Time-Ranges-File), otherwise they never spawn.
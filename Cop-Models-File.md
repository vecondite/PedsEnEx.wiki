# Cop Models File (`copModels.txt`)

This file defines the cops (model IDs) for each cop ID (the `c` field) in [`locations.txt`](Locations-File).

## Format

```
id = int,int,int
```

## Example

```
1 = 120,121,122
```

In the `c` field of `locations.txt`, the value should then be `1`.

## Fallback

> [!TIP]
> ID `-1` is the **fallback** entry. If an entry with the cop ID defined in `locations.txt` isn't found, this one will be used.

## Reserved ID

> [!WARNING]
> Do **NOT** use ID `0`. Setting the `c` field to `0` in `locations.txt` is the hardcoded switch that completely disables cops for that location.
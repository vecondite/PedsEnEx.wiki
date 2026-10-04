# Ped Models File (`pedModels.txt`)

This file defines the peds (model IDs) for each `pid` in [`locations.txt`](Locations-File).

## Format

```
id = int,int,int
```

## Example

```
1 = 120,121,122
```

In the `pid` field of `locations.txt`, the value should then be `1`.

## Fallback

> [!TIP]
> ID `-1` is the **fallback** entry. If an entry with the ID defined in `locations.txt` isn't found, this one will be used.
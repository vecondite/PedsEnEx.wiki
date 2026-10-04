# Time Ranges File (`timeRanges.txt`)

This file defines the time ranges for each `trid` defined in [`locations.txt`](Locations-File).

- ID `0` is the time range for **cops**.
- ID `-1` is the **fallback** range, used when a location's `trid` isn't found.
- Times use the **24-hour format** (`HH:MM`).
- Both ends of a range are **inclusive**.

## Format

```
id = timeStart-timeEnd,timeStart-timeEnd
```

## Examples

```
// peds spawn all day
-1 = 00:00-23:59

// cops may spawn at any time
0 = 00:00-23:59

// morning and evening rush
1 = 06:00-09:00,16:00-19:00
```

In the `trid` field of `locations.txt`, the value should then be `1`.

> [!IMPORTANT]
> `timeStart` **MUST** be a value lower than `timeEnd` for it to work.

## Ranges Across Midnight

A range can't wrap around midnight, so split it in two:

```
// 22:00 to 05:00
2 = 22:00-23:59,00:00-05:00
```

## Cops (ID `0`)

> [!WARNING]
> If `timeRanges.txt` has no `0` entry, **cops never spawn**, even at locations where they are enabled.
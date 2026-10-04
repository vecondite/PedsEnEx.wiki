# Time Ranges File (`timeRanges.txt`)

This file defines the time ranges for each `trid` defined in [`locations.txt`](Locations-File).

- ID `0` is the time range for **cops**.
- Times use the **24-hour format**.

## Format

```
id = timeStart-timeEnd,timeStart-timeEnd
```

## Example

```
1 = 08:00-09:00
```

In the `trid` field of `locations.txt`, the value should then be `1`.

> [!IMPORTANT]
> `timeStart` **MUST** be a value lower than `timeEnd` for it to work.
# Configuration Overview

> [!WARNING]
> Error catching is not yet implemented, so if a crash occurs, **please check that all your configs are proper before reporting!**

## General Rules

All configuration files skip lines starting with:

| Prefix | Meaning |
|--------|---------|
| `//` | Comment |
| `#` | Comment |
| `;` | Comment |

## Config Files

Those are all the files you need to know about to configure the mod.

| File | Purpose | Page |
|------|---------|------|
| `locations.txt` | Defines every location where peds spawn. **The first and most important file.** | [Locations File](Locations-File) |
| `pedModels.txt` | Defines ped model IDs for each `pid` used in `locations.txt` | [Ped Models File](Ped-Models-File) |
| `copModels.txt` | Defines cop model IDs for each cop ID used in `locations.txt` | [Cop Models File](Cop-Models-File) |
| `timeRanges.txt` | Defines time ranges for each `trid` used in `locations.txt` | [Time Ranges File](Time-Ranges-File) |

The mod comes by default with 150+ locations. (See the screenshots on the [Home](Home) page.)
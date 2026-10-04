# PedsEnEx

> A GTA:SA mod that adds ambient peds walking in and out of buildings.

> [!IMPORTANT]
> 📝 **This wiki was reformatted, restructured and updated by Claude (Anthropic)**, based on the original README and the mod's current source code. The mod itself and all of its content are the work of its author, `vecondite`.

<img width="1365" height="767" alt="Screenshot 2026-10-03 145244" src="https://github.com/user-attachments/assets/56706e87-5b21-45bb-a977-a4da08590e7d" />
<img width="1365" height="767" alt="PedsEnEx screenshot 1" src="https://github.com/user-attachments/assets/1b68b36c-cef0-44cb-bd27-7ac71b56a153" />
<img width="1365" height="767" alt="PedsEnEx screenshot 2" src="https://github.com/user-attachments/assets/1d619ec6-a883-4316-8da0-8f36beb18c13" />

---

## About

PedsEnEx is an extended, much better `ASI` version of my previous `CLEO` version of this mod.

- ~~Still requires manual mapping.~~
- **NO LONGER REQUIRES MANUAL MAPPING!** The mod comes with over **150** locations configured by default!

> Inspired by the mod `Doorway Life` by `LKBoss`.

## Why?

I loved the idea of `LKBoss`' mod, but the customizability/configuration was minimal in their version.

Plus, I have added many features that were missing in both their mod and my previous `CLEO` version of this mod:

- Filtering by in-game time
- Filtering by model
- Ability to add/remove locations
- Cops coming out of doors (if enabled) when you're wanted
- Reloading all configs in-game with a cheat code
- Optional logging and an anti-cramming fix for crowded doorways

## Note on AI

This was one of my first, if not the very first, C++ project. I used Gemini to learn some concepts (such as vectors), to learn how to do some things (such as reading files), and to map out certain functions from `plugin-sdk`.

- AI was also used to spot bugs I didn't spot.
- The core logic was developed by me, with the knowledge I'd attained from my previous CLEO attempt of this mod.

## Wiki Contents

| Page | Description |
|------|-------------|
| [How It Works](How-It-Works) | What the mod does each time a door "rings" |
| [Configuration Overview](Configuration-Overview) | Read this first: general rules, file list, common pitfalls |
| [Settings File](Settings-File) | `config.ini`: cheat code, logging, and other options |
| [Locations File](Locations-File) | `locations.txt`: where and how peds spawn |
| [Ped Models File](Ped-Models-File) | `pedModels.txt`: which ped models spawn at which locations |
| [Cop Models File](Cop-Models-File) | `copModels.txt`: which cop models spawn at which locations |
| [Time Ranges File](Time-Ranges-File) | `timeRanges.txt`: in-game time filtering |
| [Credits](Credits) | Everyone who helped make this mod |
| [Support and Contributing](Support-and-Contributing) | Help, bug reports, and license |

Have fun! ❤️

---

<sub>This wiki was reformatted and updated by [Claude](https://claude.ai) (Anthropic).</sub>
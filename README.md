# MORPH

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.3, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Morph.png" height="380" alt="MORPH in VCV Rack">

One knob that moves every NoiZee knob in your rack. Save up to 8 snapshots of your rack, then blend or glide between them.

## First patch

1. Set your rack how you like it and press **SAVE START**.
2. Change the sound and press **SAVE END**.
3. Turn **MORPH**. The whole rack moves between the two.

It moves the knobs of NoiZee ToyZ modules only, and never touches cables, buttons, tempo or master levels. A knob you are holding stays yours.

## Controls

| Control | What it does |
|---|---|
| **SNAPSHOTS 1 to 8** | Click to glide there. Shift-click to save the rack there. Right-click for more. |
| **MORPH** | Blends from START to END |
| **SAVE START**, **SAVE END** | Save the rack as the start or end sound |
| **MUTATE** | Makes END a small random variation of START |
| **GLIDE** (knob) | How long a glide takes, from instant to 16 bars |
| **GLIDE** (button) | Glides to END |
| **NEXT** | Glides to the next saved snapshot |
| **BACK** | Glides back to snapshot 1 |

Right-click a snapshot to glide there, save it, make it START or END, or clear it.

## Jacks

| Jack | What it does |
|---|---|
| **CLOCK** | 1/16 notes. Glides are timed on it and only move while it runs. |
| **RESET** | Restarts a glide |
| **MORPH CV** | Adds to the MORPH knob, 0 to 10 V |
| **GLIDE**, **NEXT**, **BACK** | A trigger presses that button |
| **END** | A pulse when a glide finishes. Patch it into NEXT to keep moving through your snapshots. |

## Right-click menu

- **Tempo:** used when nothing is patched into CLOCK
- **CV picks the snapshot:** 0 to 7 V at MORPH CV chooses snapshot 1 to 8
- **Leave a module alone (LOCK):** MORPH won't touch that module
- **Clear a snapshot**

## In this repo

Module: **MORPH**. Code as in SynTHBloK 2.4.3:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/FxEditScreen.hpp`](src/FxEditScreen.hpp)
- [`src/FxTypes.hpp`](src/FxTypes.hpp)
- [`src/JackLed.hpp`](src/JackLed.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/Matrix8_ui.hpp`](src/Matrix8_ui.hpp)
- [`src/MorphLink.hpp`](src/MorphLink.hpp)
- [`src/Morph_dsp.hpp`](src/Morph_dsp.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztLook.hpp`](src/NztLook.hpp)
- [`src/NztSoftKey.hpp`](src/NztSoftKey.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/NztWordKey.hpp`](src/NztWordKey.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/PolishTheme.hpp`](src/PolishTheme.hpp)
- [`src/SharedSlot.hpp`](src/SharedSlot.hpp)
- [`src/SongLink.hpp`](src/SongLink.hpp)
- [`src/SynTHBloKMorph.cpp`](src/SynTHBloKMorph.cpp)
- [`src/UserHold.hpp`](src/UserHold.hpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-Morph/commits): updates from SynTHBloK
- [Every change to `src/SynTHBloKMorph.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKMorph.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)

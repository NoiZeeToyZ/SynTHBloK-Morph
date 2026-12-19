# MORPH

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Morph.png" height="380" alt="MORPH in VCV Rack">

One knob for the whole rig. It saves 8 snapshots of the NoiZee knobs in your rack, blends between your START and END sounds on the MORPH knob, and glides to a snapshot when the song changes section, anywhere from instant to 16 bars. COMPOSER's SECTION out can pick the snapshot, MUTATE makes a small random variation, and BACK takes the rack home to snapshot 1. Knobs you lock or are holding stay put.

## In this repo

Module: **MORPH**. Code as in SynTHBloK 2.4.1:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/FxEditScreen.hpp`](src/FxEditScreen.hpp)
- [`src/FxTypes.hpp`](src/FxTypes.hpp)
- [`src/JackLed.hpp`](src/JackLed.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/Matrix8_ui.hpp`](src/Matrix8_ui.hpp)
- [`src/MorphLink.hpp`](src/MorphLink.hpp)
- [`src/Morph_dsp.hpp`](src/Morph_dsp.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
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

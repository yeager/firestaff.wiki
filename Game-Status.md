# Game Status

**Firestaff main** -- status reviewed 2026-09-09. See the repository's
[operational platform status](https://github.com/yeager/firestaff/blob/main/docs/PLATFORM_STATUS.md)
and [native verification matrix](Native-Platform-Verification) for canonical
edition and start-route boundaries.

| Game | Platform | Reference Source | Engine Status | Playability |
|------|----------|-----------------|---------------|-------------|
| Dungeon Master | DOS PC 3.4, Atari ST, Amiga, FM Towns | ReDMCSB and original media | Source-owned runtime slices | Bounded routes verified; broader parity open |
| Chaos Strikes Back | Atari ST, Amiga, FM Towns | ReDMCSB and original media | Native real-media startup slices | Verified start routes; campaign parity open |
| DM2: Skullkeep | DOS PC, Amiga, FM Towns, Macintosh | Original media and skproject reference | Native startup/data/presentation slices | Verified routes; full parity open |
| Dungeon Master Nexus | Sega Saturn | Retail media and SH-2 disassembly | Native title/data slices | Bounded title route; menu, HUD and dungeon capture-gated |
| Theron's Quest | PC Engine CD | Original CD media and PC Engine analysis | Native startup/data slices | JP/US boot verified; transition and presentation capture-gated |

## Dungeon Master

The strongest and most mature target. PC 3.4, Atari ST, Amiga and FM Towns
containers are admitted in memory and reach maintained native routes. ReDMCSB
anchors the PC 3.4 source work. The route evidence is substantial, but it does
not establish complete original-vs-Firestaff capture, cadence, platform
presentation, or campaign parity.

## Chaos Strikes Back

CSB shares important DM1/CSB reference material but has independent boot,
DSA, viewport callback and platform graphics paths. Original Atari ST, Amiga
and FM Towns media reach verified native start routes. There was no original
DOS/PC CSB release, so Firestaff does not present a PC route. Broader campaign,
saves, audio and original-capture parity remain open.

## DM2: Skullkeep

DM2 has independent DOS, Amiga, FM Towns and Macintosh media paths. Original
containers pass bounded title, menu and gameplay handoffs, with platform data
kept source-owned. Those receipts do not prove a complete renderer, mechanics,
save, audio or original-capture match; the remaining boundaries are tracked in
the operational matrix.

## Dungeon Master Nexus

Retail Saturn media supplies the native MAPD title route and source-owned
world/material parsers. The renderer fails closed for unproved UI and dungeon
routes: an authentic same-revision VDP1/VDP2, VRAM, CRAM, register and timing
capture is still required for menu placement, HUD and viewport presentation.
See [Nexus Saturn Hardware](Nexus-Saturn-Hardware) for the hardware analysis.

## Theron's Quest

JP and US Track 02 identity, parser and bounded later-dungeon records are
verified. The authentic JP CUE and US CloneCD packages reach native startup in
memory. A CD-to-RAM consumer trace, full transition presentation, saves and
complete gameplay remain open; the game is not documented as fully playable.

## Shared presentation priority

The main project uses one evidence order for every game:

1. **Startup** — authentic media admission, title/intro route and launch gate.
2. **Menu** — source-bound navigation, options and game selection.
3. **HUD** — real bitmap, palette, font and layout ownership.
4. **Viewport** — source-backed map, object, creature, lighting and camera output.

Each stage must be stable before the next one is described as complete. A
working launcher, parser, or synthetic HUD fixture is not by itself proof of
original-data gameplay.

## Current inventory

The build and test inventory changes frequently and is intentionally not
duplicated as a stale static count here. Use CMake test registration for test
counts and [`po/README.md`](https://github.com/yeager/firestaff/blob/main/po/README.md)
for the generated localisation matrix: it currently lists 20 languages in
total, with 19 localized catalogs plus English. Firestaff builds for macOS,
Windows, Linux and Steam Deck.

# Need for Speed: Most Wanted (2005) for PSP

**English** | [Español](README.es.md)

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Console](https://img.shields.io/badge/console-PSP--2000%20%7C%20PSP--3000-blue)
![Full game](https://img.shields.io/badge/full%20game-~45%25%20(estimate)-red)
![City on a real PSP](https://img.shields.io/badge/city%20on%20a%20real%20PSP-~21%20FPS-yellow)
![Goal](https://img.shields.io/badge/goal-steady%2030%20FPS-green)

An unofficial port of the **PlayStation 2** version to the PSP. It runs the logic of the original game (physics, rival AI, police, menus and story scripts), adapted to the console. It is not a new engine, and it is not related to *Need for Speed: Most Wanted 5-1-0*, the official PSP game.

> **In development.** There is no download, and this repository has no code yet: it only shows the progress.

![Race against Razor](capturas/54-luz-coche-carrera.png)

*The pictures come from the PPSSPP emulator, at the resolution of the PSP (480x272).*

## Progress (24 December 2026)

| Part | Estimate |
|---|---|
| One playable race | 80 % |
| Full game, with sound and cutscenes | 45 % |

These are estimates, not measurements. 346 functions and data tables are still to be written:

| Topic | Pending |
|---|---|
| Sound and voices | 110 |
| Game | 101 |
| Not used on PSP (wheel, keyboard, network, debugging) | 65 |
| PS2 memory card | 26 |
| Cutscenes and animation | 25 |
| Videos | 19 |

## Performance on a real PSP-2000

First tests on the console, 24 December 2026. The goal is a steady 30 FPS: 33.3 ms per frame.

| Test | Result |
|---|---|
| Automatic drive through the city (18,000 frames) | 21 FPS on average, between 18 and 30, no crashes |
| Processor, same test | 39 ms per frame on average |
| Graphics chip, crowded crossing (56,693 vertices) | 19 ms per frame |
| Worst hitch when a new area loads | 208 ms |

The graphics chip already fits in 30 FPS. The processor is the limit, and the current work is there. The optimisations made after this test have not been measured on the console yet.

The game data was read from a PC over USB: loading times from a memory stick have not been measured.

## Status by part

| Part | Status |
|---|---|
| Boot, title screen and main menu | ✅ Works |
| 3D garage | ✅ Works |
| Free roam, with traffic | ✅ Works |
| Nitrous and Speedbreaker | ✅ Works |
| Buying the first car | ✅ Works |
| Saving with the PSP system | ✅ Works |
| Story prologue | 🟡 Completed in automatic tests; not yet played through by hand |
| Rivals and Blacklist | 🟡 In testing |
| Pursuits, arrest and fine | 🟡 In testing |
| Upgrade shop | 🟡 In testing |
| Collisions, breakable objects, sparks and smoke | 🟡 In testing |
| Car lighting | 🟡 Works; still to be compared with the original |
| Cameras and HUD | 🟡 Work; the mirror has no picture |
| Story cutscenes | 🟡 One checked, without voices |
| Performance | 🟡 Being optimised |
| Sound, voices and videos | 🔴 To do |
| Reflections and rain | 🔴 To do |

## Pictures

| | |
|---|---|
| ![Start of a race](capturas/17-hud-en-carrera.png) | ![Free roam](capturas/25-ciudad-libre.png) |
| Start of a race | Free roam in Rosewood |
| ![Police](capturas/20-policia.png) | ![Pursuit](capturas/49-patrulla-volcada-con-piezas-colgando.png) |
| Police in the city | Pursuit, with a police car on its side |
| ![Car dealer](capturas/35-concesionario.png) | ![Shop](capturas/50-tienda-kit-de-carroceria.png) |
| Buying the first car | Body kits in the shop |

![Main menu](capturas/55-luz-coche-menu.png)

*Main menu, with the 3D garage.*

## How it is made

1. Part of the code comes from a public, unfinished decompilation. What is missing is written by studying the original game.
2. Graphics, controls, saving and data loading are written again for the PSP.
3. Every change is tested with automatic games in PPSSPP, which measure time, memory and errors.
4. Speed is then measured on the console: the emulator does not imitate all of its costs.

## Next steps

1. A steady 30 FPS on the console, with smaller hitches.
2. More of the story: cutscenes and Blacklist rivals.
3. Stability in long sessions.
4. Sound and voices.
5. Reflections, rain and mirror.

## Planned compatibility

- **PSP-2000 and PSP-3000** (64 MB of memory), with custom firmware. Tested only on a PSP-2000.
- **PSP-1000:** not planned. It has 32 MB and the game needs more.

## What you will need

- Your own original copy of the game for PlayStation 2. Development uses the US NTSC version (`SLUS-21267`, v2.00). The others, PAL included, have not been checked.
- This repository does not include the ISO, the executable or any file extracted from the game.

## Credits

- [dbalatoni13/nfsmw](https://github.com/dbalatoni13/nfsmw): the decompilation this project builds on. Its authors have no part in this port.
- [pablonolascoo/nfs-mw-2005-ps2-port](https://github.com/pablonolascoo/nfs-mw-2005-ps2-port): reference for data formats (MIT licence).
- [PSPDEV](https://github.com/pspdev/pspdev), [PSPLINK](https://github.com/pspdev/psplinkusb) and [PPSSPP](https://www.ppsspp.org/).

## Notice

A fan project, not related to Electronic Arts. Need for Speed and its contents belong to their owners.

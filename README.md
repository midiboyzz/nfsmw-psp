# Need for Speed: Most Wanted (2005) for PSP

**English** | [Español](README.es.md)

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Console](https://img.shields.io/badge/console-PSP--2000%20%7C%20PSP--3000-blue)
![Full game](https://img.shields.io/badge/full%20game-~60%25-orange)
![City on a real PSP](https://img.shields.io/badge/city%20on%20a%20real%20PSP-42%20FPS%20on%20average-green)
![Goal](https://img.shields.io/badge/goal-60%20FPS-blue)

The PlayStation 2 version of *Need for Speed: Most Wanted*, running on a PSP: the open city of Rockport, the Blacklist and the pursuits, with the physics, rivals, police and story of the original game. An unofficial port. It is not a new engine, and it is not related to *Need for Speed: Most Wanted 5-1-0*, the official PSP game.

> **In development.** There is no download, and this repository has no code yet: it only shows the progress.

![Race against Razor](capturas/54-luz-coche-carrera.png)

*The pictures come from the PPSSPP emulator, at the resolution of the PSP (480x272).*

## Current status

| | |
|---|---|
| Full game, with sound and cutscenes | ~60 % |
| Functions already in the program | 16,100 |
| Functions and data still to be written | 151 |

Pending, by topic:

| Topic | Pending |
|---|---|
| Game | 105 |
| Cutscenes and animation | 25 |
| Videos | 19 |
| Sound and voices | 2 |

Some of the functions already written are still being tested.

## Performance on a real PSP-2000

| | 24 December 2026 | 25 December 2026 |
|---|---|---|
| Average FPS in the city | 21 | **42** |
| Worst stretch | 18 | 31 |

Both measurements are from builds without sound. The build with sound, music and voices has not been measured on the console yet.

The processor is the limit, and the current work is there. The figures come from the PSP itself, through the logs that the game writes and PSPLINK.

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
| Story cutscenes | 🟡 One checked, with its sound; the others are still to do |
| Performance | 🟡 Being optimised |
| Sound: engines, effects, music and voices | 🟡 Works in the emulator; still to be measured on the console |
| Videos | 🔴 To do |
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

## Next steps

1. A steady 60 FPS.
2. Fixing small visual glitches.
3. More of the story.
4. Stability in long sessions.
5. Reflections, rain and mirror.

## Planned compatibility

- **PSP-2000 and PSP-3000** (64 MB of memory), with custom firmware. Tested only on a PSP-2000.
- **PSP-1000:** not planned. It has 32 MB and the game needs more.

## What you will need

- Your own original copy of the game for PlayStation 2. Development uses the US NTSC version (`SLUS-21267`, v2.00). The others, PAL included, have not been checked.
- This repository does not include the ISO, the executable or any file extracted from the game.

## Credits

[PSPDEV](https://github.com/pspdev/pspdev), [PSPLINK](https://github.com/pspdev/psplinkusb) and [PPSSPP](https://www.ppsspp.org/).

## Notice

A fan project, not related to Electronic Arts. Need for Speed and its contents belong to their owners.

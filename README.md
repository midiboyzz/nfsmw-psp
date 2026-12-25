# Need for Speed: Most Wanted (2005) for PSP

<details open>
<summary><b>English</b></summary>

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Console](https://img.shields.io/badge/console-PSP--2000%20%7C%20PSP--3000-blue)
![Full game](https://img.shields.io/badge/full%20game-~60%25-orange)
![City on a real PSP](https://img.shields.io/badge/city%20on%20a%20real%20PSP-42%20FPS%20on%20average-green)
![Goal](https://img.shields.io/badge/goal-60%20FPS-blue)

The PlayStation 2 version of *Need for Speed: Most Wanted*, running on a PSP: the open city of Rockport, the Blacklist and the pursuits, with the physics, rivals, police and story of the original game. An unofficial port. It is not a new engine, and it is not related to *Need for Speed: Most Wanted 5-1-0*, the official PSP game.

> **In development.** There is no download, and this repository has no code yet: it only shows the progress.

![Race against Sonny, in the PPSSPP emulator](capturas/gif-carrera.gif)

*This is a GIF recorded in the emulator: it does not show the real performance of the port on a PSP.*

*The pictures come from the PPSSPP emulator, at the resolution of the PSP (480x272).*

## Current status

| | |
|---|---|
| Full game, with sound and cutscenes | ~60 % |
| Functions already in the program | 16,100 |
| Functions and data still to be written | 121 |

Pending, by topic:

| Topic | Pending |
|---|---|
| Game | 97 |
| Cutscenes and animation | 22 |
| Sound and voices | 2 |

Some of the functions already written are still being tested.

## Changelog

**[Full changelog](CHANGELOG.md)**, with everything new in each version.

There is nothing to download yet: these are the versions of the work in progress.

| Version | What changes |
|---|---|
| **0.1.3** | Story videos and cutscenes play one after the other, with sound |
| 0.1.2 | Colour correction: the yellow tone and the contrast of the original game |
| 0.1.1 | Rain and fog; cutscenes with animated characters; phone calls |
| 0.1 | First published version: menu, city, races, police, sound, music and voices |

Versions 0.1.1 to 0.1.3 have only been tested in the PPSSPP emulator.

## Performance on a real PSP-2000

| | First measurement | Latest measurement |
|---|---|---|
| Average FPS in the city | 21 | **42** |
| Worst stretch | 18 | 31 |

**No overclocking.** Tested on ARK-4 with the CPU clock set to Auto, which lets the game ask for 333 MHz, the highest standard speed of the PSP. The first measurement was taken with a firmware setting that kept the console at 222 MHz, so a large part of the improvement comes from that change and not only from optimisation.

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
| Cameras and HUD | 🟡 Work in the emulator, with the rear-view mirror |
| Story cutscenes | 🟡 One checked, with its sound; the others are still to do |
| Performance | 🟡 Being optimised |
| Sound: engines, effects, music and voices | 🟡 Works in the emulator; still to be measured on the console |
| Story videos | 🟡 Play in the emulator, with sound |
| Rain and fog | 🟡 Work in the emulator |
| Reflections | 🟡 On cars, and of the lights on the wet road, in the emulator; sky and buildings on the wet road still to do |
| Money: purchases, fines and race prizes | 🟡 Checked in the emulator, also after saving and loading |

## Pictures

![New: colour of the original game](capturas/66-tono-de-color.png)

*New: the yellow tone of the original game, computed with its own values. Tested in the PPSSPP emulator.*

| | |
|---|---|
| ![Start of a race](capturas/gif-escena.gif) | ![Free roam](capturas/25-ciudad-libre.png) |
| Scene before a race | Free roam in Rosewood |
| ![Police](capturas/gif-persecucion.gif) | ![Pursuit](capturas/49-patrulla-volcada-con-piezas-colgando.png) |
| Escaping from the police | Pursuit, with a police car on its side |
| ![Car dealer](capturas/35-concesionario.png) | ![Shop](capturas/50-tienda-kit-de-carroceria.png) |
| Buying the first car | Body kits in the shop |

![Main menu](capturas/55-luz-coche-menu.png)

*Main menu, with the 3D garage.*

## Next steps

1. A steady 60 FPS.
2. Fixing small visual glitches.
3. More of the story.
4. Stability in long sessions.
5. Reflections and mirror.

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

</details>

<details>
<summary><b>Español</b> (pulsa para abrir)</summary>

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-orange)
![Consola](https://img.shields.io/badge/consola-PSP--2000%20%7C%20PSP--3000-blue)
![Juego completo](https://img.shields.io/badge/juego%20completo-~60%25-orange)
![Ciudad en consola](https://img.shields.io/badge/ciudad%20en%20PSP%20real-42%20FPS%20de%20media-green)
![Objetivo](https://img.shields.io/badge/objetivo-60%20FPS-blue)

*Need for Speed: Most Wanted* de PlayStation 2, funcionando en una PSP: la ciudad abierta de Rockport, la Lista Negra y las persecuciones, con la física, los rivales, la policía y la historia del juego original. Port no oficial. No es un motor nuevo ni una imitación, y no tiene relación con *Need for Speed: Most Wanted 5-1-0*, el juego oficial de PSP.

> **En desarrollo.** No hay descarga y este repositorio todavía no contiene código: solo muestra el avance.

![Carrera contra Sonny, en el emulador PPSSPP](capturas/gif-carrera.gif)

*Esto es un GIF grabado en el emulador: no muestra el rendimiento real del port en una PSP.*

*Las capturas son del emulador PPSSPP, a la resolución de la PSP (480x272).*

## Estado actual

| | |
|---|---|
| Juego completo, con sonido y escenas | ~60 % |
| Funciones ya en el programa | 16 100 |
| Funciones y datos por escribir | 121 |

Pendientes, por tema:

| Tema | Pendientes |
|---|---|
| Juego | 97 |
| Escenas y animación | 22 |
| Sonido y voces | 2 |

Parte de las funciones escritas todavía está en pruebas.

## Changelog (novedades)

**[Lista completa de cambios](CHANGELOG.md)**, con todo lo nuevo de cada versión.

Todavía no hay descarga: son las versiones del trabajo en curso.

| Versión | Qué cambia |
|---|---|
| **0.1.3** | Los vídeos de la historia se ven con sonido, seguidos de sus escenas |
| 0.1.2 | Corrección de color: el tono amarillo y el contraste del juego original |
| 0.1.1 | Lluvia y niebla; escenas con personajes animados; llamadas de teléfono |
| 0.1 | Primera versión publicada: menú, ciudad, carreras, policía, sonido, música y voces |

Las versiones 0.1.1 a 0.1.3 solo se han probado en el emulador PPSSPP.

## Rendimiento en una PSP-2000 real

| | Primera medida | Última medida |
|---|---|---|
| FPS de media en la ciudad | 21 | **42** |
| Peor tramo | 18 | 31 |

**Sin overclock.** Se prueba en ARK-4 con el reloj del procesador en Auto, que deja al juego pedir 333 MHz, la velocidad estándar más alta de la PSP. La primera medida se hizo con un ajuste del firmware que dejaba la consola a 222 MHz, así que gran parte de la mejora viene de ese cambio y no solo de optimizar.

Las dos medidas son de versiones sin sonido. La versión con sonido, música y voces está pendiente de medir en la consola.

El límite es el procesador, y ahí se centra el trabajo actual. Los datos se obtienen en la propia PSP, con los registros que genera el juego y con PSPLINK.

## Estado por partes

| Parte | Estado |
|---|---|
| Arranque, título y menú principal | ✅ Funciona |
| Garaje 3D | ✅ Funciona |
| Conducción libre, con tráfico | ✅ Funciona |
| Nitro y cámara lenta | ✅ Funciona |
| Compra del primer coche | ✅ Funciona |
| Guardado con el sistema de la PSP | ✅ Funciona |
| Prólogo de la historia | 🟡 Completado en pruebas automáticas; falta jugarlo entero a mano |
| Rivales y Lista Negra | 🟡 En pruebas |
| Persecuciones, arresto y multa | 🟡 En pruebas |
| Tienda de mejoras | 🟡 En pruebas |
| Choques, objetos rompibles, chispas y humo | 🟡 En pruebas |
| Luz de los coches | 🟡 Funciona; falta compararla con el original |
| Cámaras y marcador | 🟡 Funcionan en el emulador, con el retrovisor |
| Escenas de la historia | 🟡 Una comprobada, con su sonido; faltan las demás |
| Rendimiento | 🟡 En optimización |
| Sonido: motores, efectos, música y voces | 🟡 Funciona en el emulador; falta medirlo en la consola |
| Vídeos de la historia | 🟡 Se ven en el emulador, con sonido |
| Lluvia y niebla | 🟡 Funcionan en el emulador |
| Reflejos | 🟡 En los coches, y de las luces en el asfalto mojado, en el emulador; faltan el cielo y los edificios en el asfalto |
| Dinero: compras, multas y premios de carrera | 🟡 Comprobado en el emulador, también tras guardar y cargar |

## Capturas

![Nuevo: color del juego original](capturas/66-tono-de-color.png)

*Nuevo: el tono amarillo del juego original, calculado con sus propios valores. Probado en el emulador PPSSPP.*

| | |
|---|---|
| ![Salida de una carrera](capturas/gif-escena.gif) | ![Conducción libre](capturas/25-ciudad-libre.png) |
| Escena antes de una carrera | Conducción libre en Rosewood |
| ![Policía](capturas/gif-persecucion.gif) | ![Persecución](capturas/49-patrulla-volcada-con-piezas-colgando.png) |
| Huyendo de la policía | Persecución, con una patrulla volcada |
| ![Concesionario](capturas/35-concesionario.png) | ![Tienda](capturas/50-tienda-kit-de-carroceria.png) |
| Compra del primer coche | Kits de carrocería en la tienda |

![Menú principal](capturas/55-luz-coche-menu.png)

*Menú principal, con el garaje en 3D.*

## Próximos pasos

1. Llegar a 60 FPS constantes.
2. Corregir pequeños fallos visuales.
3. Seguir con la historia.
4. Estabilidad en sesiones largas.
5. Reflejos y retrovisor.

## Compatibilidad prevista

- **PSP-2000 y PSP-3000** (64 MB de memoria), con firmware modificado. Probado solo en una PSP-2000.
- **PSP-1000:** no prevista. Tiene 32 MB y el juego necesita más.

## Qué hará falta

- Tu propia copia original del juego para PlayStation 2. El desarrollo usa la versión NTSC de EE. UU. (`SLUS-21267`, v2.00). Las demás, incluida la PAL, están sin comprobar.
- Este repositorio no incluye la ISO, el ejecutable ni archivos extraídos del juego.

## Créditos

[PSPDEV](https://github.com/pspdev/pspdev), [PSPLINK](https://github.com/pspdev/psplinkusb) y [PPSSPP](https://www.ppsspp.org/).

## Aviso

Proyecto de aficionados sin relación con Electronic Arts. Need for Speed y sus contenidos pertenecen a sus propietarios.

</details>

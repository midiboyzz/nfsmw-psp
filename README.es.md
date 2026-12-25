# Need for Speed: Most Wanted (2005) para PSP

[English](README.md) | **Español**

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-orange)
![Consola](https://img.shields.io/badge/consola-PSP--2000%20%7C%20PSP--3000-blue)
![Juego completo](https://img.shields.io/badge/juego%20completo-~60%25-orange)
![Ciudad en consola](https://img.shields.io/badge/ciudad%20en%20PSP%20real-42%20FPS%20de%20media-green)
![Objetivo](https://img.shields.io/badge/objetivo-60%20FPS-blue)

*Need for Speed: Most Wanted* de PlayStation 2, funcionando en una PSP: la ciudad abierta de Rockport, la Lista Negra y las persecuciones, con la física, los rivales, la policía y la historia del juego original. Port no oficial. No es un motor nuevo ni una imitación, y no tiene relación con *Need for Speed: Most Wanted 5-1-0*, el juego oficial de PSP.

> **En desarrollo.** No hay descarga y este repositorio todavía no contiene código: solo muestra el avance.

![Carrera contra Razor](capturas/54-luz-coche-carrera.png)

*Las capturas son del emulador PPSSPP, a la resolución de la PSP (480x272).*

## Estado actual

| | |
|---|---|
| Juego completo, con sonido y escenas | ~60 % |
| Funciones ya en el programa | 16 100 |
| Funciones y datos por escribir | 151 |

Pendientes, por tema:

| Tema | Pendientes |
|---|---|
| Juego | 105 |
| Escenas y animación | 25 |
| Vídeos | 19 |
| Sonido y voces | 2 |

Parte de las funciones escritas todavía está en pruebas.

## Rendimiento en una PSP-2000 real

| | 24 de diciembre de 2026 | 25 de diciembre de 2026 |
|---|---|---|
| FPS de media en la ciudad | 21 | **42** |
| Peor tramo | 18 | 31 |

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
| Cámaras y marcador | 🟡 Funcionan; retrovisor sin imagen |
| Escenas de la historia | 🟡 Una comprobada, con su sonido; faltan las demás |
| Rendimiento | 🟡 En optimización |
| Sonido: motores, efectos, música y voces | 🟡 Funciona en el emulador; falta medirlo en la consola |
| Vídeos | 🔴 Pendiente |
| Reflejos y lluvia | 🔴 Pendiente |

## Capturas

| | |
|---|---|
| ![Salida de una carrera](capturas/17-hud-en-carrera.png) | ![Conducción libre](capturas/25-ciudad-libre.png) |
| Salida de una carrera | Conducción libre en Rosewood |
| ![Policía](capturas/20-policia.png) | ![Persecución](capturas/49-patrulla-volcada-con-piezas-colgando.png) |
| Policía en la ciudad | Persecución, con una patrulla volcada |
| ![Concesionario](capturas/35-concesionario.png) | ![Tienda](capturas/50-tienda-kit-de-carroceria.png) |
| Compra del primer coche | Kits de carrocería en la tienda |

![Menú principal](capturas/55-luz-coche-menu.png)

*Menú principal, con el garaje en 3D.*

## Próximos pasos

1. Llegar a 60 FPS constantes.
2. Corregir pequeños fallos visuales.
3. Seguir con la historia.
4. Estabilidad en sesiones largas.
5. Reflejos, lluvia y retrovisor.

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

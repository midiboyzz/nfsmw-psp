# Need for Speed: Most Wanted (2005) para PSP

[English](README.md) | **Español**

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-orange)
![Consola](https://img.shields.io/badge/consola-PSP--2000%20%7C%20PSP--3000-blue)
![Juego completo](https://img.shields.io/badge/juego%20completo-~45%25%20(estimado)-red)
![Ciudad en consola](https://img.shields.io/badge/ciudad%20en%20PSP%20real-~21%20FPS-yellow)
![Objetivo](https://img.shields.io/badge/objetivo-30%20FPS%20constantes-green)

Port no oficial de la versión de PlayStation 2 a PSP. Funciona la lógica del juego original (física, inteligencia de los rivales, policía, menús y guiones de la historia), adaptada a la consola. No es un motor nuevo ni una imitación, y no tiene relación con *Need for Speed: Most Wanted 5-1-0*, el juego oficial de PSP.

> **En desarrollo.** No hay descarga y este repositorio todavía no contiene código: solo muestra el avance.

![Carrera contra Razor](capturas/54-luz-coche-carrera.png)

*Las capturas son del emulador PPSSPP, a la resolución de la PSP (480x272).*

## Avance (24 de diciembre de 2026)

| Parte | Estimación |
|---|---|
| Una carrera jugable | 80 % |
| Juego completo, con sonido y escenas | 45 % |

Son estimaciones, no medidas. Quedan 346 funciones y datos por escribir:

| Tema | Pendientes |
|---|---|
| Sonido y voces | 110 |
| Juego | 101 |
| No se usan en PSP (volante, teclado, red, depuración) | 65 |
| Tarjeta de memoria de PS2 | 26 |
| Escenas y animación | 25 |
| Vídeos | 19 |

## Rendimiento en una PSP-2000 real

Primeras pruebas en la consola, el 24 de diciembre de 2026. El objetivo son 30 FPS constantes: 33,3 ms por fotograma.

| Prueba | Resultado |
|---|---|
| Conducción automática por la ciudad (18 000 fotogramas) | 21 FPS de media, entre 18 y 30, sin cuelgues |
| Procesador, en esa misma prueba | 39 ms de media por fotograma |
| Chip gráfico, en un cruce lleno (56 693 vértices) | 19 ms por fotograma |
| Peor tirón al entrar en una zona nueva | 208 ms |

El chip gráfico ya cabe en 30 FPS. El límite es el procesador, y ahí se centra el trabajo actual. Las optimizaciones posteriores a esta prueba aún no se han medido en la consola.

Los datos del juego se leyeron desde un PC por USB: los tiempos de carga con una tarjeta de memoria están sin medir.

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
| Escenas de la historia | 🟡 Una comprobada, sin voces |
| Rendimiento | 🟡 En optimización |
| Sonido, voces y vídeos | 🔴 Pendiente |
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

## Cómo se trabaja

1. Parte del código viene de una descompilación pública incompleta. Lo que falta se escribe estudiando el juego original.
2. La gráfica, los mandos, el guardado y la lectura de datos se escriben de nuevo para la PSP.
3. Cada cambio se prueba con partidas automáticas en PPSSPP, que miden tiempo, memoria y errores.
4. La velocidad se mide después en la consola: el emulador no imita todos sus costes.

## Próximos pasos

1. Llegar a 30 FPS constantes en la consola y reducir los tirones.
2. Seguir con la historia: escenas y rivales de la Lista Negra.
3. Estabilidad en sesiones largas.
4. Sonido y voces.
5. Reflejos, lluvia y retrovisor.

## Compatibilidad prevista

- **PSP-2000 y PSP-3000** (64 MB de memoria), con firmware modificado. Probado solo en una PSP-2000.
- **PSP-1000:** no prevista. Tiene 32 MB y el juego necesita más.

## Qué hará falta

- Tu propia copia original del juego para PlayStation 2. El desarrollo usa la versión NTSC de EE. UU. (`SLUS-21267`, v2.00). Las demás, incluida la PAL, están sin comprobar.
- Este repositorio no incluye la ISO, el ejecutable ni archivos extraídos del juego.

## Créditos

- [dbalatoni13/nfsmw](https://github.com/dbalatoni13/nfsmw): descompilación en la que se apoya el proyecto. Sus autores no participan en este port.
- [pablonolascoo/nfs-mw-2005-ps2-port](https://github.com/pablonolascoo/nfs-mw-2005-ps2-port): referencia de formatos de datos (licencia MIT).
- [PSPDEV](https://github.com/pspdev/pspdev), [PSPLINK](https://github.com/pspdev/psplinkusb) y [PPSSPP](https://www.ppsspp.org/).

## Aviso

Proyecto de aficionados sin relación con Electronic Arts. Need for Speed y sus contenidos pertenecen a sus propietarios.

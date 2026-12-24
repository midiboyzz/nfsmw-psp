# Need for Speed: Most Wanted (2005) para PSP

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-orange)
![Consola](https://img.shields.io/badge/consola-PSP--2000%20%7C%20PSP--3000-blue)
![Carrera jugable](https://img.shields.io/badge/carrera%20jugable-~80%25%20(estimado)-yellow)
![Juego completo](https://img.shields.io/badge/juego%20completo-~40%25%20(estimado)-red)

Port no oficial de la versión de PlayStation 2 a PSP. El objetivo es el mismo juego funcionando en la consola, no un motor nuevo.

> Proyecto en desarrollo. No hay descarga y este repositorio no contiene código por ahora: solo muestra el avance.

![El coche en la ciudad](capturas/25-ciudad-libre.png)

*Conducción libre en Rosewood. Todas las capturas son del emulador PPSSPP: todavía no se ha probado en una PSP real.*

## Avance (24 de diciembre de 2026)

**Medido**

| Dato | Valor |
|---|---|
| Funciones que el programa pide y faltan por escribir | 269 |
| Datos que faltan por rellenar | 119 |
| Prólogo de la historia, hasta el concesionario | Completado en pruebas automáticas, sin accesos inválidos a memoria |

Las funciones que faltan son sobre todo de sonido, voces, vídeos y escenas.

Las pruebas automáticas usan ayudas (conducción automática y saltos entre puntos de control). Falta jugar el prólogo entero a mano.

**Estimado:** una carrera jugable en el emulador, 80 %; el juego entero en PSP, 40 %.

## Estado por partes

| Parte | Estado |
|---|---|
| Arranque, título y menú principal | Funciona |
| Garaje 3D | Funciona, sin la iluminación original |
| Ciudad, calles y cielo | Funciona, con zonas negras en algunos ángulos |
| Conducción y choques con muros | Funciona, en pruebas |
| Cámara de carrera | Funciona, con fallos por corregir |
| Marcador y minimapa | Funciona, sin imagen en el retrovisor |
| Rivales | Funciona, en pruebas |
| Policía | Persecuciones, arresto y multa funcionan, en pruebas |
| Guiones de la historia | Funciona el prólogo |
| Compra del primer coche | Funciona |
| Tienda de mejoras | Funciona la compra de piezas de motor; el resto, en pruebas |
| Objetos rompibles, chispas y humo | Funciona, en pruebas |
| Nitro y cámara lenta | Funciona |
| Conducción libre | Funciona, con tráfico |
| Escenas de vídeo | Pendiente |
| Sonido | Pendiente |
| Partidas guardadas | Funciona con el sistema de guardado de la PSP |
| Luces, reflejos y lluvia | Pendiente |
| Rendimiento en una PSP real | Pendiente de medir |

## Capturas

| Carrera contra Razor | Compra del primer coche |
|---|---|
| ![Carrera contra Razor](capturas/18-rival-razor.png) | ![Concesionario](capturas/35-concesionario.png) |

## Próximos pasos

1. Seguir con la historia después del prólogo: carreras y rivales de la Lista Negra.
2. Reducir más las llamadas de dibujo.
3. Primera prueba en una PSP real.
4. Estabilidad en sesiones largas.
5. Escenas y sonido.
6. Luces, reflejos y efectos.

## Compatibilidad prevista

- **PSP-2000 y PSP-3000** (64 MB de memoria), con firmware modificado.
- **PSP-1000:** no prevista. Tiene 32 MB y el juego necesita más.

## Qué hará falta

- Tu propia copia original del juego para PlayStation 2. El desarrollo usa la versión NTSC de EE. UU. (`SLUS-21267`, v2.00). Las demás, incluida la PAL, están sin comprobar.
- Este repositorio no incluye la ISO, el ejecutable ni archivos extraídos del juego.

## Créditos

- [dbalatoni13/nfsmw](https://github.com/dbalatoni13/nfsmw): descompilación en la que se apoya el proyecto.
- [pablonolascoo/nfs-mw-2005-ps2-port](https://github.com/pablonolascoo/nfs-mw-2005-ps2-port): referencia de formatos de datos (licencia MIT).
- [PSPDEV](https://github.com/pspdev/pspdev) y [PPSSPP](https://www.ppsspp.org/).

## Aviso

Proyecto de aficionados sin relación con Electronic Arts. Need for Speed y sus contenidos pertenecen a sus propietarios.

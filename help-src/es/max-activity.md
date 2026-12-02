---
title: Actividad en Cora Max
description: Comprueba en Cora Max si una orden llegó de verdad a tu equipo, quién o qué la pidió y por qué se rechazó.
section: Cora Max
reviewed: 2026-12-02
order: 12
group: Records
twin: mobile-activity
---

Actividad es el registro de cada intento de cambiar algo en tu equipo y de lo que pasó con él. Es el mismo registro que muestra tu teléfono. Mira aquí primero cuando algo que pediste no parece haber pasado.

Ábrelo desde el **menú del acuario** (toca el nombre del acuario en la barra superior) o desde **Ajustes → [tu acuario] → Actividad**.

![El registro de actividad en Cora Max](img/max-activity.webp "La leyenda de arriba explica cada resultado.")

## Qué indica cada entrada {#what-each-entry-tells-you}

Cada fila muestra el equipo y lo que se pidió, por ejemplo *Retorno: Apagado*, y la hora. También te dice dos cosas más.


Para ver qué hizo una escena o una automatización, toca **Casa** (o **Todo**).

**Acuario, Casa o Todo.** Arriba hay tres etiquetas: el nombre de tu acuario, **Casa** y **Todo**. **Casa** lista las acciones que no pertenecen a ningún acuario. Una escena o automatización que no toca ningún acuario, o toca más de uno, archiva aquí su fila **Escena** (*Escena ejecutada*). **Todo** muestra el acuario y Casa juntos, lo más reciente primero.

**Quién lo pidió.** Por ejemplo **Tocado en este Cora**, **Voz en este Cora**, **App de Cora**, **Voz en la app de Cora**, **Regla de automatización** o **Enviado desde la nube**.


**Por dónde fue.** **LAN** significa que fue por tu propia red. **VÍA LA NUBE** significa que pasó por Cora Cloud. Si tienes más de un Cora Max, la entrada también dice cuál la ejecutó.

## Los cuatro resultados

La leyenda de la parte superior de la pantalla los repite.

| Resultado | Significa |
|---|---|
| **Confirmado** | El equipo respondió que lo hizo |
| **Sin confirmar** | Se envió, pero no llegó respuesta. No sabemos si funcionó |
| **Rechazado** | No se ejecutó. Lo bloqueó una regla de seguridad, un bloqueo o el propio equipo |
| **Sin cambios** | Ya estaba como lo pediste |

Debajo de una entrada **Rechazado** o **Sin confirmar**, una línea explica por qué y qué revisar antes de volver a intentarlo. Por ejemplo: *Ningún dispositivo respondió a tiempo, así que PUEDE que se haya ejecutado. Comprueba el equipo antes de repetirlo.*

Un relleno temporizado de un ReefATO+ aparece como **Relleno temporizado**. Si Cora Max no pudo confirmar que un cabezal DŌS se detuvo después de una dosis manual, la entrada lo dice y te pide abrir Apex Fusion y poner el cabezal otra vez en Auto.

## Cuando algo no ha pasado

En una pantalla táctil, una orden que se envió pero nunca se confirmó se ve igual que una que funcionó. Esta pantalla te muestra la diferencia.

1. Busca la entrada de lo que pediste.
2. Si es **Rechazado**, lee el motivo que aparece debajo. No se ejecutó nada.
3. Si es **Sin confirmar**, revisa el propio equipo antes de volver a intentarlo, para no hacerlo dos veces.

Si aun así no te cuadra, consulta [Saber por qué ha cambiado algo](/help/troubleshooting#establishing-why-something-changed).

## Con el diario al lado

Actividad muestra lo que hizo el sistema. El [diario](/help/max-records#journal) muestra lo que hiciste tú a mano. Entre los dos se explican la mayoría de las sorpresas.

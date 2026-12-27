---
title: Registro de actividad en Cora Max
description: Comprueba en Cora Max si una orden llegó de verdad a tu equipo, quién o qué la pidió y por qué se rechazó.
section: Cora Max
reviewed: 2026-12-22
order: 14
group: Records
twin: mobile-activity
---

El Registro de actividad es el registro de los intentos de cambiar algo en tu equipo, como conmutar tomas, dosis, ajustes de bombas y luces, horarios, y de lo que pasó con cada uno. Es el mismo registro que muestra tu teléfono. Mira aquí primero cuando algo que pediste no parece haber pasado.

Ábrelo desde el **menú del acuario** (toca el nombre del acuario en la barra superior) o desde **Ajustes → [tu acuario] → Registro de actividad**. El mosaico **Registro de actividad** de la pantalla de ajustes muestra el mismo registro de todos los acuarios, con un filtro para **Todo**, **Casa** y cada acuario.

![El registro de actividad en Cora Max](img/max-activity.webp "La leyenda de arriba explica cada resultado.")

## Qué indica cada entrada {#what-each-entry-tells-you}

Cada fila muestra el equipo y lo que se pidió, por ejemplo *Retorno: Apagado*, y la hora. Si hay un valor, un cabezal o un puerto, la fila lo muestra. También te dice dos cosas más.

Los comandos de Hydor aparecen en el Registro de actividad, en el teléfono y en Cora Max, como filas **Bomba de circulación**: por ejemplo *Apagado*, *Ajustado a Suave 35-45%*, *Horario iniciado*, *Horario cambiado*, *Pausado para alimentar (10 min)*, *Alimentación finalizada*. Cada fila también dice qué los pidió.

Las acciones de las luces GNC también aparecen en el Registro de actividad, en el teléfono y en Cora Max: iniciar o detener una tormenta (con su duración) e iniciar o terminar los colores manuales. Cada fila también dice qué la pidió, por ejemplo tú, una automatización o Cora por voz.
Las acciones de la luz ATI Straton X también aparecen en el Registro de actividad, bajo **ATI**, en tu teléfono y en el Cora Max. Cada fila indica además qué las pidió.


Para ver qué hizo una escena o una automatización, toca **Casa** (o **Todo**).

**Acuario, Casa o Todo.** Arriba hay tres etiquetas: el nombre de tu acuario, **Casa** y **Todo**. **Casa** lista las acciones que no pertenecen a ningún acuario. Una escena o automatización que no toca ningún acuario, o toca más de uno, archiva aquí su fila **Escena** (*Escena ejecutada*). **Todo** muestra el acuario y Casa juntos, lo más reciente primero.

**Quién lo pidió.** Por ejemplo **Tocado en este Cora**, **Voz en este Cora**, **App de Cora**, **Voz en la app de Cora**, **Regla de automatización**, **Enviado desde Cora Cloud** o **Cambiado en el dispositivo**.


**Por dónde fue.** **LAN** significa que fue por tu propia red. **VÍA LA NUBE** significa que pasó por Cora Cloud. Si tienes más de un Cora Max, la entrada también dice cuál la ejecutó.

## Cambios hechos fuera de Cora {#outside-changes}

Una toma de Neptune Apex o una bomba ReefRun de Red Sea que se conmuta en el propio dispositivo o en la app de su fabricante aparece como **Cambiado en el dispositivo**. Una toma del Apex cuenta cuando se pone a mano en encendido o apagado. Lo que hace el programa del Apex en Auto no se registra.
Lo mismo vale para las tomas Meross.

Solo se registran el encendido y el apagado, no las velocidades ni los modos. Cora ve el cambio en su siguiente lectura, así que la hora de la fila puede llegar unos minutos tarde. Las bombas Jecod también se registran. Se leen con menos frecuencia, cada 30 minutos si no lo cambias, así que su fila puede llegar con ese retraso. No se registra nada si el cambio se hizo mientras Cora no estaba leyendo el dispositivo, por ejemplo mientras este Cora Max estaba apagado. Cuando Cora no puede saber quién lo conmutó, no pone la fila.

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

El Registro de actividad muestra lo que hizo el sistema. El [diario](/help/max-records#journal) muestra lo que hiciste tú a mano. Entre los dos se explican la mayoría de las sorpresas.

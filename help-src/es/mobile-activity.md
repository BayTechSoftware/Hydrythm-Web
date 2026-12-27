---
title: Registro de actividad y línea de tiempo
description: Ve cada cambio enviado a tus equipos, quién o qué lo pidió y si funcionó, y lee la línea de tiempo del acuario alrededor de una fecha.
section: Cora Mobile
reviewed: 2026-12-22
order: 32
group: Records
twin: max-activity
---

El Registro de actividad muestra los intentos de cambiar algo en tus equipos: tomas que se encienden o apagan, ciclos de alimentación, dosis, ajustes de bombas y luces, horarios y todo lo que haya hecho una escena o una automatización. Cada fila muestra qué lo pidió y qué pasó después, incluidas las solicitudes que no funcionaron. Si hay un valor, un cabezal o un puerto, la fila lo muestra.

Los comandos de Hydor aparecen en el Registro de actividad, en el teléfono y en Cora Max, como filas **Bomba de circulación**: por ejemplo *Apagado*, *Ajustado a Suave 35-45%*, *Horario iniciado*, *Horario cambiado*, *Pausado para alimentar (10 min)*, *Alimentación finalizada*. Cada fila también dice qué los pidió.

Las acciones de las luces GNC también aparecen en el Registro de actividad, en el teléfono y en Cora Max: iniciar o detener una tormenta (con su duración) e iniciar o terminar los colores manuales. Cada fila también dice qué la pidió, por ejemplo tú, una automatización o Cora por voz.
Las acciones de la luz ATI Straton X también aparecen en el Registro de actividad, bajo **ATI**, en tu teléfono y en el Cora Max. Cada fila indica además qué las pidió.


Ve a **Ajustes** y toca el mosaico **Registro de actividad**, o abre el panel y toca **Registro de actividad** en **Más para este acuario → Control**. Desde el panel se abre en ese acuario. Elige qué mostrar con las etiquetas de arriba: **Todo**, **Casa** o uno de tus acuarios (mira [Todo, Casa y acuarios](#scopes)).

Un relleno temporizado de un ReefATO+ aparece como **Relleno temporizado**. Si Cora Max no pudo confirmar que un cabezal DŌS se detuvo después de una dosis manual, el detalle de la fila lo dice y te pide abrir Apex Fusion y poner el cabezal otra vez en Auto.

![El Registro de actividad en Cora Mobile](img/mobile-activity.webp "La leyenda de resultados arriba y después cada acción con su resultado, su origen y su ruta.")

## Todo, Casa y acuarios {#scopes}

Para ver qué hizo una escena o una automatización, abre el **Registro de actividad** y toca **Casa** (o **Todo**).

- **Una etiqueta de acuario** lista lo que pasó en ese acuario.
- **Casa** lista las acciones que no pertenecen a ningún acuario. Una escena o automatización que no toca ningún acuario, o toca más de uno, archiva aquí su fila **Escena**.
- **Todo** muestra todos los acuarios y Casa juntos, lo más reciente primero. La leyenda de cada fila empieza con el nombre del acuario, o **Casa**.

Sin ningún acuario, Casa es la única lista y las etiquetas no se muestran.


## Cambios hechos fuera de Cora {#outside-changes}

Algunos equipos también se pueden conmutar en el propio dispositivo o en la app de su fabricante. En las tomas de Neptune Apex y en las bombas ReefRun de Red Sea, Cora también lo registra, como **Cambiado en el dispositivo**. Una toma del Apex cuenta cuando se pone a mano en encendido o apagado. Lo que hace el programa del Apex en Auto no se registra.
Lo mismo vale para las tomas Meross.

Solo se registran el encendido y el apagado, no las velocidades ni los modos. Cora ve el cambio en su siguiente lectura, así que la hora de la fila puede llegar unos minutos tarde. Las bombas Jecod también se registran. Se leen con menos frecuencia, cada 30 minutos si no lo cambias, así que su fila puede llegar con ese retraso. No se registra nada si el cambio se hizo mientras Cora no estaba leyendo el dispositivo, por ejemplo mientras el Cora Max estaba apagado. Cuando Cora no puede saber quién lo conmutó, no pone la fila.

## Qué significan los resultados {#outcomes}

Cada fila lleva un resultado. La misma leyenda está arriba en la pantalla, en **QUÉ SIGNIFICAN LOS RESULTADOS**.

| Resultado | Significa |
|---|---|
| **Confirmado** | El dispositivo dijo que lo hizo |
| **Sin confirmar** | Se envió, pero no llegó respuesta. Puede que haya llegado al dispositivo o puede que no |
| **Rechazado** | Se denegó y no se ejecutó. Lee la fila para ver por qué |
| **Sin cambios** | El equipo ya estaba en ese estado, así que no se envió nada |

Hay un rechazo distinto. *Ningún dispositivo respondió a tiempo* significa que la solicitud podría haberse ejecutado. Revisa el equipo antes de volver a intentarlo.

Una orden que no hizo nada sin avisar es justo lo que te interesa encontrar aquí, así que las solicitudes fallidas y sin cambios se guardan junto a las que funcionaron.

## Qué lo provocó {#causes}

Cada fila indica su origen:

| Origen | Significa |
|---|---|
| **Esta aplicación** | Lo tocaste en Cora Mobile |
| **Voz en esta aplicación** | Lo pediste con la voz, en este teléfono |
| **Toque en un Cora** | Alguien usó la pantalla de un Cora Max. La fila indica cuál |
| **Voz en un Cora Max** | Alguien le habló a un Cora Max |
| **Cora Assistant** | Le pediste a Cora Assistant que lo hiciera en un chat |
| **Regla de automatización** | Lo hizo una [automatización o escena](/help/mobile-automation). Una ejecución de escena o de automatización aparece como una sola fila **Escena**, *Escena ejecutada*, con su nombre |
| **Enviado desde Cora Cloud** | Llegó desde tu cuenta a través de Cora Cloud |
| **Cambiado en el dispositivo** | Conmutado fuera de Cora. Mira [Cambios hechos fuera de Cora](#outside-changes) |
| **Origen desconocido** | Se registró antes de que Cora pudiera saber de dónde venía |

## Por dónde llegó {#route}

Cada fila lleva también una etiqueta de ruta. Cuando algo sale mal, cómo llegó la solicitud a tu equipo suele explicar por qué.

| Etiqueta | Significa |
|---|---|
| **LAN** | Se envió por tu propia red, directamente al equipo |
| **VÍA LA NUBE** | Se envió a través de tu cuenta, para equipos a los que Cora no llega directamente |
| **¿RUTA?** | Se registró antes de que se guardaran las rutas, así que no se sabe la ruta |

Si tienes más de un Cora Max, la fila también indica cuál ejecutó la solicitud.

## La línea de tiempo del acuario {#tank-timeline}

El Registro de actividad trata de los equipos. La línea de tiempo del acuario, llamada **Historia del acuario** en pantalla, trata del acuario. Ordena por fecha las entradas del diario, el mantenimiento, los cambios de fauna, las pruebas de agua y las alertas, con hitos por el camino.

Para abrirla, ve al [diario](/help/mobile-journal) y toca el icono **Línea de tiempo del acuario** de arriba. Usa las etiquetas de arriba para mostrar solo **Diario**, **Mantenimiento**, **Fauna**, **Pruebas de agua** o **Alertas**, o **Todos**. **Cargar historia anterior** va más atrás. Desde aquí también puedes añadir una **Nueva entrada** o dictarla.

Usa el Registro de actividad cuando quieras saber *"¿qué hizo algo?"*. Usa la línea de tiempo cuando quieras saber *"¿qué estaba pasando por estas fechas?"*.

:::note Usa la línea de tiempo con el diario
La línea de tiempo reúne lo que registró Cora. El diario guarda lo que hiciste tú y por qué. Léelos juntos para ver qué causó qué alrededor de una fecha.
:::

### Qué pasó en [tu acuario] {#tank-story}

Esta tarjeta está al principio de la línea de tiempo. Cubre los últimos 32 días: la curva de un valor del agua, como la alcalinidad o el calcio, y lo que se registró en esos días, como entradas del diario, órdenes a los equipos, animales, dosificación y mantenimiento. La cercanía en el tiempo no demuestra la causa.

En Cora Max, abre el **Diario** y toca **Qué pasó en [tu acuario]** arriba.


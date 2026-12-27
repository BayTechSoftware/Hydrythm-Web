---
title: Automatizaciones en Cora Max
description: Crea, activa, edita y elimina automatizaciones en Cora Max: disparadores, condiciones, ramas Si y Siempre, pasos, horas y el historial de ejecuciones.
section: Cora Max
reviewed: 2026-12-22
order: 12
group: Alerts and automation
twin: mobile-automation
---

Una **automatización** es una regla que Cora ejecuta por ti: *cuando pase esto, comprueba aquello y luego haz esto otro.* Puedes crear y editar automatizaciones tanto en Cora Max como en tu teléfono. Son las mismas automatizaciones, compartidas en toda tu cuenta: una que creas en Cora Max aparece en Cora Mobile, y al revés.

Las automatizaciones no son lo mismo que las escenas. Una escena es un conjunto guardado de acciones que ejecutas cuando quieres o con un horario, y no tiene disparador. Una automatización tiene disparadores y puede ejecutar una escena como uno de sus pasos. Las escenas están en [Escenas en Cora Max](/help/max-automation). La página del teléfono cubre ambas: [Automatizaciones y escenas](/help/mobile-automation).

:::warning Las reglas actúan sobre equipos reales
Si una automatización apaga una bomba, la bomba se apaga aunque nadie esté mirando la pantalla. Crea las automatizaciones de una en una y comprueba qué hizo en el **Historial de ejecuciones** antes de añadir la siguiente.
:::

## Dónde están {#where-to-find-them}

Abre **Ajustes** y toca el mosaico **Automatizaciones**. El mosaico **Escenas**, a su lado, es la lista aparte de escenas.

La lista muestra todas las automatizaciones de todos los acuarios de tu cuenta. Si tienes más de un acuario, hay una etiqueta de filtro para cada uno, además de **Todos los acuarios**.

Cada fila muestra:

- el nombre de la automatización
- un resumen de una línea de su primer disparador, con **+2 más** (por ejemplo) cuando tiene otros
- **Última ejecución** con la hora, o **Aún no se ha ejecutado**
- un interruptor que la activa o desactiva sin abrirla

Toca una fila para editarla. Si todavía no hay ninguna, la lista dice *Aún no hay automatizaciones. Una automatización ejecuta sus pasos sola cuando salta uno de sus disparadores.*

Toca **Nueva automatización** para crear una. Si tienes más de un acuario y no hay ningún filtro de acuario elegido, Cora Max pregunta primero **¿Para qué acuario son los pasos?** Un paso de un dispositivo sigue el acuario de ese dispositivo, así que puedes usar dispositivos de todos los acuarios de este Cora Max.

## Crear una automatización {#building}

El editor se titula **Nueva automatización**, o **Editar automatización** si ya existe. De arriba abajo tiene:

1. **Nombre.** Toca el campo del nombre (**Ponle nombre a esta automatización**) y escribe un nombre. Es obligatorio.
2. **Activada.** Un interruptor. Desactívalo para conservar la automatización sin ejecutarla.
3. **Cuando.** Uno o más disparadores. *Cualquiera de estos inicia la automatización.* Toca **Añadir disparador**.
4. **Si.** El primer bloque de condiciones y pasos. Toca **Añadir si no, si** para añadir otro bloque debajo.
5. **Espera entre ejecuciones** y **Horas activas**.

Toca **Guardar** abajo. Cora Max dice **Automatización guardada.** y vuelve a la lista. **Cancelar** sale sin guardar. Si falta algo, Cora Max te lo dice: *Ponle nombre a la automatización.*, *Añade al menos un disparador.* o *Añade al menos un paso.*

## Qué pone en marcha una automatización {#triggers}

Toca **Añadir disparador**. Elige un **Tipo**, rellena sus campos y toca **Añadir**. Puedes añadir varios disparadores. Si tienes más de un acuario, un disparador que lee un acuario también pide el **Acuario**.

| Disparador | Se activa cuando |
|---|---|
| **Cuando cambia una lectura** | Una **Lectura** pasa de un valor que tú fijas. Elige la **Dirección**: **Subiendo**, **Bajando** o **Cualquier cambio** |
| **Cuando salta una alerta** | Una alerta queda **Activada**, **Resuelta**, o cualquiera de las dos, según **Cuando está**. Elige qué alerta en **Alerta**, como muestra la tabla siguiente |
| **A una hora del día** | Una **Hora** del día, en los **Días** que elijas (ninguno elegido es todos los días). Se ejecuta en tu propia zona horaria |
| **Cuando un dispositivo Cora se desconecta o se conecta** | Un dispositivo Cora (elígelo en **Dispositivo**) queda **Desconectado**, vuelve a estar **Conectado**, o cualquiera de las dos, según **Cuando pasa a** |
| **Cuando una toma se enciende o se apaga** | Una toma se conmuta, la conmute lo que la conmute. Elige la **Toma** (de todos los acuarios de este Cora Max) y el **Cambio**: **Se enciende**, **Se apaga** o **Se enciende o se apaga** |
| **Cuando empieza una alimentación** | Empieza una alimentación en el acuario. Elige **Alimentación de**: **Cualquier alimentación**, **Ciclo de alimentación Neptune Apex**, **Alimentación de bomba Jecod** o **Una alimentación iniciada por Cora** (desde Cora Mobile, una automatización o Cora Assistant). Úsalo para apagar una bomba o un skimmer en cada alimentación |

**Cuando una toma se enciende o se apaga** se ejecuta cuando Cora ve cambiar la toma, así que puede ir un poco por detrás del cambio. Que una toma pase de auto a manual sin conmutarse no cuenta. Una automatización que conmuta la misma toma que vigila espera al menos 2 minutos antes de volver a ejecutarse. Si no hay nada que elegir, dice *Aún no hay ninguna toma que vigilar.*
También funciona con tomas Meross. Las tomas del Apex están abiertas a todos.

:::tip Entérate cuando un dispositivo Cora se desconecta
Una automatización con **Cuando un dispositivo Cora se desconecta o se conecta** y el paso **Enviarme una notificación** te avisa cuando el Cora Max que lee tus equipos se queda sin corriente o sin Wi-Fi. Para los equipos de otra marca (Neptune Apex, Red Sea y otros), elige **Cuando salta una alerta** y después **Un dispositivo deja de informar**.
:::

### Qué alerta {#which-alert}

Con **Cuando salta una alerta**, la lista **Alerta** ofrece:

| Opción | Qué cubre |
|---|---|
| **Cualquier alerta** | Todas las alertas del acuario |
| **Fuga** | Una alerta de fuga |
| **Umbral** | Una lectura fuera de su rango saludable |
| **Velocidad de cambio** | Una lectura que cambia más deprisa de lo que permites |
| **Un dispositivo deja de informar** | Un dispositivo se quedó callado. Elige el tipo de dispositivo, por ejemplo Neptune Apex, Red Sea o AquaWiz. Cora usa la misma alerta de *dejó de informar* que en [Alertas](/help/mobile-alerts#stopped-reporting), así que la espera antes de que salte es tu propio ajuste de alertas |
| **Cualquier problema de un dispositivo** | Cualquiera de los problemas de la lista siguiente |
| **Un problema concreto de un dispositivo** | Un problema que eliges de la lista siguiente |
| **Una alerta sobre una lectura** | Una alerta sobre una sola lectura que eliges |

La vigilancia del skimmer añade dos opciones más: **Vaso del skimmer lleno** y **Rendimiento del skimmer cambiado**. Para **Un dispositivo deja de informar**, ves además EcoTech (red, luz, dosificador), Cámara, Inkbird, Hydor, GNC y ATI.

Los problemas de dispositivo que puedes elegir:

- **Fallo del Trident** y **Fallo del Trident NP**
- **Cabezal DŌS en espera**, **Dosis DŌS omitida**, **Fallo de dosificación DŌS** y **Cambio de agua DŌS: entrada y salida desfasadas**
- Un fallo de una bomba de circulación Jecod
- **Fallo de la bomba AquaWiz**, **Nivel de agua AquaWiz**, **Sonda de pH AquaWiz averiada** y **Sonda de pH AquaWiz al final de su vida útil**
- **Fallo del ReefATO+**, **Fallo del ReefMat**, **Fallo del ReefDose** y **Fallo del ReefRun**
- **Fallo de un dispositivo EcoTech**, **Luz EcoTech demasiado caliente** y **El reloj EcoTech va desfasado**
- **Luz GNC demasiado caliente**
- **ATI Straton demasiado caliente** y **Reloj del ATI Straton desfasado**
- **Versa sigue en pausa después de una alimentación**

## Condiciones {#conditions}

Las condiciones deciden si se ejecutan los pasos de un bloque. En **Si** (o **Si no, si**), toca **Añadir condición**, elige un **Tipo** y rellénalo. Para un dispositivo o una toma eliges el propio dispositivo, entre todos los acuarios de este Cora Max, agrupados bajo el nombre de cada acuario. Si no se puede leer un acuario, Cora Max dice *No se pudo comprobar <tank>.* y muestra **Reintentar**.

| Condición | Comprueba |
|---|---|
| **Lectura por encima o por debajo de un valor** | Una **Lectura**, con **Comparación** y un **Valor** |
| **Lectura dentro o fuera de un rango** | Una **Lectura** frente a un **Mín** y un **Máx**. Activa **Dentro del rango** para "entre" y desactívalo para "fuera". Mín debe ser menor que Máx |
| **Alerta activa o resuelta** | Si una **Alerta** está activa ahora mismo (**Está activa**) o no |
| **Enchufe Apex encendido o apagado** | Un **Enchufe** del Apex, **Está encendido** o apagado |
| **Una toma Meross está encendida o apagada** | Esa toma, encendida o apagada |
| **Dispositivo Cora conectado o desconectado** | Un **Dispositivo**, **Está conectado** o desconectado |
| **El dispositivo funciona, rellena, está en alimentación, en pausa o en un modo** | Elige un **Dispositivo y estado** y después si está o no en ese estado. Los estados son **En marcha**, **Rellenando**, **Modo alimentación activo** y **En pausa**, cada uno con su contrario. Un dispositivo que no ha informado hace poco cuenta como desconocido, y entonces la condición no se cumple. Si ningún dispositivo del acuario informa de lo que hace, la lista dice *Ningún dispositivo de este acuario informa todavía de lo que está haciendo.* |
| **Hora del día** | Una franja, **Desde** y **Hasta**. Las dos horas deben ser distintas |

Cuando un bloque tiene más de una condición, elige cómo se combinan: **Todas estas** o **Cualquiera de estas**.

Una condición de estado de dispositivo también cubre un controlador ATI Straton en un modo temporizado (**En un modo temporizado**, o **En modo Atenuación**, **En modo Foto** y así).

## Si, Si no, si y Siempre {#branches}

Una automatización puede hacer cosas distintas en casos distintos. Su primer bloque es **Si**. Toca **Añadir si no, si** para añadir otro bloque debajo. Cora ejecuta el primer bloque cuyas condiciones se cumplen, y ninguno más.

- **Añadir si no, si** aparece en gris hasta que **Si** tiene una condición: *Añada una condición a Si antes de añadir otra rama.*
- El último bloque puede no tener condición. Se llama **Si no**, y se ejecuta cuando ningún bloque anterior coincidió. Solo el último bloque puede no tener condición: *Solo la última rama puede no tener condición. Añádale una condición o quite las ramas posteriores.*
- Toca la papelera de un bloque para quitarlo (**Quitar esta rama**). El bloque **Si** no se puede quitar.
- Cada bloque que tiene condiciones necesita al menos un paso: *Cada rama con condiciones necesita un paso. Añade uno o quita la rama.*

### Siempre {#anytime}

Cuando una automatización tiene un solo bloque, **Si** muestra una etiqueta **En cualquier momento**. Elígela y el bloque no tiene condición: *Los pasos se ejecutan cada vez que salta el disparador.* Si el bloque ya tenía condiciones, Cora Max pregunta antes **¿Quitar las condiciones de esta rama?**, y el botón **Quitar condiciones** lo confirma. Toca **Añadir condición** para volver a un **Si** normal.

## Pasos {#steps}

En **Entonces**, toca **Añadir paso** para elegir qué hace la automatización. Un paso hace una sola cosa, y se ejecutan en orden. Los pasos son los mismos que en una escena, y solo se ofrecen los tipos de equipo que tienen tus acuarios en este Cora Max. Todos están en [Escenas en Cora Max](/help/max-automation#building-a-scene).

En cada paso:

- Las flechas lo suben o lo bajan, y la cruz lo quita.
- El icono de filtro es **Solo si**. Tócalo para dar a ese paso su propia condición. El paso muestra entonces **Solo si** y la condición. Sin condición, dice **Se ejecuta siempre**. En el **Solo si** de un paso también puedes comprobar cómo fue un paso anterior (**Resultado de un paso anterior**, con **Funcionó**, **Falló** u **Omitido**): "prueba esto y, si no funciona, haz esto otro".

Un paso creado en tu teléfono que Cora Max no puede editar dice **No editable aquí**. Se ejecuta igualmente. Edítalo en tu teléfono.

:::warning Una dosis no se puede deshacer, y tiene un límite
Una dosis no se puede sacar del acuario. Cada cabezal dosificador tiene su propio límite diario para automatizaciones, escenas y Cora Assistant: el **Límite diario para automatizaciones y el asistente** en un cabezal Neptune DŌS (10 mL al día si no lo cambias en los ajustes del cabezal) y la **Dosis diaria máxima** en un cabezal ReefDose. Un paso que superaría el límite de su cabezal se rechaza al ejecutarse. Nadie está ahí para confirmarlo, así que revisa el límite antes de crear una automatización que dosifique.
:::

## Cuándo puede ejecutarse {#when-it-may-run}

- **Espera entre ejecuciones** impide que una automatización vuelva a saltar demasiado pronto. Tócala e introduce los minutos entre ejecuciones, de 0 a 1440. Empieza en 10 minutos.
- **Horas activas** la limita a una franja, por ejemplo solo de día. Tócala y elige el inicio y el final (**Desde** y **Hasta**). Deben ser distintos. Por defecto es **Todo el día**. La cruz de al lado lo devuelve a **Todo el día**.

Un disparador que salta durante la espera, o fuera de las horas activas, no ejecuta los pasos. El historial de ejecuciones lo registra como *No se ejecutó: Cora la retuvo*.

## Historial de ejecuciones {#run-history}

Abre una automatización y toca el icono del reloj de la barra superior (**Historial de ejecuciones**) para ver qué hizo. Cada ejecución muestra:

- la hora a la que empezó
- el resultado: **3 hechos, 0 fallidos, 1 omitidos**, o **En curso** mientras sigue en marcha
- **Rama 2** y así, cuando la automatización tiene más de un bloque, para decirte qué bloque se ejecutó
- en un paso omitido, qué paso y por qué (por ejemplo *su condición no se cumplió*)

Una ejecución retenida muestra **No se ejecutó: Cora la retuvo**. Si todavía no hay ejecuciones, dice **Aún no hay ejecuciones.** Si no se puede cargar, ves **No se pudo cargar el historial.** y **Reintentar**.

Un paso que falla o que tendría que esperar no se queda pendiente. Caduca al instante, la ejecución se registra como fallida y recibes una notificación que nombra la automatización, el paso y el motivo. Un paso falla, por ejemplo, si su dispositivo está sin conexión, si ningún Cora Max puede ejecutarlo, si el dispositivo lo rechaza o no responde, o si un calentador o enfriador se acaba de conmutar. Cada acción que hace una automatización queda registrada en el [Registro de actividad](/help/max-activity) con **Regla de automatización** como origen.

## Desactivar o eliminar una automatización {#turning-off-or-deleting}

Para ponerla en pausa, desactiva su interruptor en la lista, o **Activada** en el editor. Sus ajustes se conservan. Para quitarla, ábrela y toca la papelera (**Eliminar automatización**). Cora Max pregunta **¿Eliminar esta automatización?** y dice *Dejará de ejecutarse en todas partes. No se puede deshacer.*

## Automatizaciones, escenas y bloqueo infantil {#scenes-and-child-lock}

- Una automatización puede ejecutar una escena con el paso **Ejecutar una escena**, y activar o desactivar otra automatización o escena con **Activar o desactivar una automatización o una escena**. Una escena también puede contener esos dos pasos. Cora no ejecuta una escena que se llama a sí misma.
- Mientras el [Bloqueo infantil](/help/max-settings#child-lock) tiene la pantalla bloqueada, se ignora cualquier toque, así que no puedes abrir, cambiar ni activar una automatización desde ella, igual que cualquier otro control. Desbloquéala primero. Las automatizaciones siguen ejecutándose con la pantalla bloqueada.

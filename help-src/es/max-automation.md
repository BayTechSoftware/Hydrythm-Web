---
title: Escenas en Cora Max
description: Crea, ejecuta, edita y elimina escenas en Cora Max, desde Ajustes, Escenas o una tarjeta de escena en el panel, con todos los tipos de paso que puede tener una escena.
section: Cora Max
reviewed: 2026-12-23
order: 11
group: Alerts and automation
twin: mobile-automation
---

Una **escena** es un conjunto guardado de acciones sobre los equipos que se ejecutan juntas, durante un tiempo fijo o hasta que la detienes. Puedes crear, ejecutar y editar escenas en Cora Max. Las escenas creadas en tu teléfono y en Cora Max son las mismas.

Una escena no tiene disparador: la ejecutas tú, o la ejecuta una automatización. Las reglas de "cuando pase esto, haz aquello" son **automatizaciones**, y también puedes crearlas en Cora Max. Están en [Automatizaciones en Cora Max](/help/max-rules). La página del teléfono cubre ambas: [Automatizaciones y escenas](/help/mobile-automation).

![La lista de escenas en Cora Max, con una etiqueta de filtro para cada acuario y un botón Nueva escena](img/max-automation.webp "La lista de escenas, filtrada por acuario. Si todavía no hay escenas, lo dice y ofrece Nueva escena.")

## Dónde están las escenas {#where-to-find-scenes}

**Ajustes → Escenas** abre la lista de todas las escenas de todos tus acuarios. Si tienes más de un acuario, hay una etiqueta de filtro para cada uno, además de **Todos los acuarios**. Al lado está el mosaico **Automatizaciones**, que es la lista de automatizaciones, no de escenas.

Toca una escena para editarla, o toca **Nueva escena** para crear una. Si tienes más de un acuario y no hay ningún filtro elegido, Cora Max pregunta **¿Para qué acuario es esta escena?**

## Crear una escena {#building-a-scene}

**¿Cómo inicio Cora Assistant desde una automatización?** Añade a la escena o a la automatización el paso **Iniciar Cora Assistant**: inicia una sesión de voz en tu Cora Max.

![Un formulario Nueva escena vacío en Cora Max](img/max-scene-builder.webp "Una escena nueva: un nombre, Permanente o Temporizada, Preguntar antes de ejecutar y después Añadir paso.")

1. Escribe un **Nombre de la escena**.
2. Toca **Añadir paso** y elige qué hace el paso. Ves los tipos de equipo que tiene cualquier acuario de este Cora Max. En un paso de dispositivo eliges el dispositivo entre todos esos acuarios, agrupados bajo el nombre de cada acuario, así que una escena puede usar varios acuarios. Si no se puede leer un acuario, Cora Max dice *No se pudo comprobar <tank>.* y muestra **Reintentar**. Los tipos de paso son:
   - **Controlar equipo del Apex**: pon una toma de Neptune Apex en **ENCENDIDO**, **APAGADO** o **AUTO**.
   - **Controlar un equipo Red Sea**: elige un **Dispositivo Red Sea** y qué **Hacer**. Mira la lista de más abajo.
   - **Controlar una bomba Jecod o de circulación**: fija el caudal, el modo de olas o la frecuencia de una bomba Jecod, enciéndela o apágala, o usa **Pausar para alimentar**. El Cora Max del acuario vuelve a poner la bomba como estaba cuando termina la alimentación. Una bomba que solo se comunica por Bluetooth no se puede usar en una escena ni en una automatización.
   - **Iniciar o terminar un ciclo de alimentación Apex**: elige el **Ciclo** (Alimentación A, B y así) y **Iniciar el ciclo de alimentación**, o **Terminar ahora el ciclo de alimentación**. El Apex lleva el temporizador y se reanuda solo.
   - **Iniciar una prueba Trident**: alcalinidad, combinada o nutrientes. Cada ejecución gasta reactivo.
   - **Dosificar con un cabezal DŌS**: elige el **Cabezal DŌS** y **Qué hacer**: **Dosificar ahora** (con una cantidad), **Pausar el horario del cabezal**, **Reanudar el horario del cabezal** o **Fijar el volumen del recipiente** (el volumen actual del recipiente y, si quieres, su tamaño).
   - **Esperar antes del siguiente paso**: hace una pausa de hasta 60 segundos. Una escena puede esperar 60 segundos en total.
   - **Enviarme una notificación**: una notificación push para ti, con **Título** y **Mensaje** opcionales.
   - **Iniciar Cora Assistant**: inicia una sesión de voz en **Cada Cora Max de este acuario** o en **Este Cora Max**. Solo se ofrece en un acuario que tiene un Cora Max, y el Cora Max la inicia solo si la petición tiene menos de 2 minutos.
   - **Leer el AquaWiz ahora**: pide una lectura nueva al AquaWiz KH Controller, igual que **Leer ahora** en su página. Lee como máximo una vez cada 15 minutos por AquaWiz. Una escena o automatización que se ejecuta antes se salta la lectura.
   - **Ejecutar una escena**: ejecuta otra escena desde dentro de esta.
   - **Activar o desactivar una automatización o una escena**: activa o desactiva otra automatización o escena.
   - **Crear una tarea de mantenimiento**: pone una tarea en la lista de mantenimiento del acuario. Ponle un **Nombre de la tarea**, o haz que venza una tarea existente.
   - **Controlar una toma Meross**: elige la **Toma** y ponla en **Encendido** o **Apagado**. No tiene modo automático.
   - **Controlar una bomba de circulación Hydor**: fijar un modo y un flujo, apagar, ejecutar el programa guardado o pausar para alimentar.
   - **Controlar un dispositivo EcoTech**: intensidad o escena de una Radion, **Radion: luz de luna encendida o apagada**, una dosis de Versa, **Versa: recipiente rellenado** (fija la cantidad restante al recipiente lleno y no dosifica nada, así que úsalo el día que lo rellenes), **Versa: fijar el tamaño del recipiente**, o volver al horario.
   - **Controlar una luz GNC**: **GNC: iniciar una tormenta** (de 1 a 60 minutos) o **GNC: detener la tormenta**.
   - **Controlar una luz ATI Straton X**: elige la luz y luego **ATI: iniciar Atenuación, Foto o Peces** (de 1 a 60 minutos), **ATI: volver a su horario**, **ATI: usar un horario** (uno integrado o guardado), **ATI: ajustar el brillo** o **ATI: ajustar su reloj** (Cora Max pone la luz en su propia hora y zona).
3. Añade más pasos de la misma forma. Puedes reordenarlos o quitarlos. Un paso que esta pantalla no puede editar dice **No editable aquí**. Edítalo en tu teléfono.
4. Elige cuánto dura. **Temporizada** dura los minutos que pongas en **Ejecutar durante (minutos)**, de 1 a 1440. **Permanente** dura hasta que la detienes. Cuando una escena temporizada termina, Cora devuelve sus tomas a como estaban. *Solo se restauran al final los pasos de toma.*
5. Deja **Preguntar antes de ejecutar** activado salvo que estés seguro de que la escena nunca toca nada que necesite una segunda mirada.
6. Toca **Guardar**.

**Qué puede hacer un paso de Red Sea.** Solo aparece lo que tienen los dispositivos de tu acuario:

- **ReefDose:** **dosificar ahora**, **configurar dosis diaria**, **horario activado/desactivado**, **configurar volumen de la botella**, **restablecer el cabezal** (una regla lo hace como máximo una vez cada 30 minutos).
- **ReefRun:** **bomba encendida/apagada**, **configurar velocidad de la bomba** (del 5 al 100 %), **control por sensor**, **sobreespumado y vaso lleno**, **restablecer la bomba tras un fallo** y **anular la parada de emergencia** (reinicia la bomba, y una regla la anula como máximo una vez cada 30 minutos).
- **ReefMat:** **avanzar el rollo**, **avance automático**, **reanudar tras un atasco**, **sensor limpiado**, **avance programado**. Una regla reanuda el ReefMat como máximo una vez cada 30 minutos.
- **ReefATO+:** **ATO: iniciar un llenado manual**, **detener el llenado**, **llenado automático**, **configurar volumen del depósito**, **borrar fallo / reanudar** y **rellenar durante un tiempo elegido** (de 1 a 60 segundos; Cora Max detiene la bomba al terminar el tiempo).


:::note Dosis en una escena
Un cabezal Neptune DŌS es un paso de escena: usa **Dosificar con un cabezal DŌS**. Un paso **ReefDose: dosificar ahora** también lo es, y tiene su propio **Máximo por dosis (mL)**. Déjalo vacío para 10 mL. Una dosis por encima de ese tope se rechaza, nunca se reduce.

Además, cada cabezal dosificador tiene su propio límite diario para escenas, automatizaciones y Cora Assistant, que se aplica cuando la escena se ejecuta: el **Límite diario para automatizaciones y el asistente** en un cabezal DŌS (10 mL al día si no lo cambias en los ajustes del cabezal) y la **Dosis diaria máxima** en un cabezal ReefDose. Un paso que superaría el límite de su cabezal se rechaza. Deja **Preguntar antes de ejecutar** activado en cualquier escena que dosifique.
:::


### Pausar todo para dar de comer {#pause-for-feeding}

**¿Cómo pauso todo mientras doy de comer?** Crea dos escenas y vincúlalas a Alimentación.

1. Crea una escena para el inicio de la comida. Hazla **Temporizada**, unos minutos más larga de lo que sueles necesitar.
2. Añade los pasos: pon las bombas en modo alimentación, pon en **Apagado** el skimmer y las demás tomas que no quieres en marcha, y empieza un ciclo de alimentación del Apex si tienes un Apex.
3. En **Mostrar en el menú de alimentación**, elige **Iniciar comida**.
4. Crea una segunda escena que lo vuelva a encender todo, y elige **Terminar comida** para ella.
5. Desliza hacia arriba en el panel y toca tu escena de inicio. Cuando termines, toca tu escena de fin.

Una escena puede empezar y terminar una pausa de ReefRun (bomba apagada y encendida) y un ciclo de alimentación del Apex. Puede hacer lo mismo con EcoTech y Hydor. Una alimentación de Jecod termina sola cuando pasa su tiempo.

:::warning Vuelve a encender la bomba de retorno y el calentador
Si **Iniciar comida** apaga la bomba de retorno o el calentador, **Terminar comida** debe volver a encenderlos. En una toma del Apex, vuelve a ponerla en **Auto**. Deja la escena **Iniciar comida** como **Temporizada**: cuando se acaba el tiempo, Cora restaura solo las tomas. El resto de equipos se queda como lo dejó la escena, así que **Terminar comida** todavía tiene que volver a arrancarlo.
:::

## Ejecutar una escena {#running-a-scene}

Las escenas aparecen como tarjetas en el panel. Toca **Ejecutar** para empezar una.

Si la escena pregunta antes de ejecutarse, Cora Max lista primero lo que va a hacer, una línea por paso. Léelo y después ejecútala o cancela.

Mientras una escena temporizada está en marcha, su tarjeta hace una cuenta atrás hasta el final y muestra **Detener** por si quieres terminarla antes. La tarjeta de una escena permanente la muestra en marcha hasta que tocas **Detener**. Cuando una escena termina o la detienes, la tarjeta muestra **Restaurando…** mientras Cora devuelve los equipos a como estaban.

Ejecutar o detener una escena pasa por Cora Cloud, como cualquier otra orden. Encontrarás el resultado en el [Registro de actividad](/help/max-activity).

También puedes ejecutar una escena por voz: *"Ejecuta la escena de cambio de agua."* El bloqueo infantil lo impide como cualquier otro control. Si no, usa la tarjeta, **Ajustes → Escenas** o tu teléfono.

Si una escena no se ejecuta o no se detiene, echa un vistazo a [Solución de problemas](/help/troubleshooting).

:::note El bloqueo infantil también cubre las escenas
Mientras el [Bloqueo infantil](/help/max-settings#child-lock) tiene la pantalla bloqueada, no puedes ejecutar, detener ni editar una escena desde ella, igual que cualquier otro control.
:::

Un paso que falla o que tendría que esperar no se queda pendiente. Caduca al instante, la ejecución se registra como fallida y recibes una notificación que nombra la automatización, el paso y el motivo. Un paso falla, por ejemplo, si su dispositivo está sin conexión, si ningún Cora Max puede ejecutarlo, si el dispositivo lo rechaza o no responde, o si un calentador o enfriador se acaba de conmutar. Por un paso en un acuario eliminado no recibes notificaciones.

## Editar o eliminar una escena {#editing-or-deleting-a-scene}

Para cambiar una escena, ábrela desde **Ajustes → Escenas** o mantén pulsada su tarjeta en el panel. Cambia lo que necesites y toca **Guardar**. Para quitarla, toca **Eliminar escena**. No se puede deshacer.

:::note Un Cora Max más antiguo puede ejecutar una escena pero no editarla
Las versiones antiguas de Cora Max siguen mostrando y ejecutando todas las escenas, pero no pueden cambiar ninguna. Actualiza Cora Max ([Actualizaciones y recuperación](/help/max-updates)), o edita la escena en tu teléfono.
:::

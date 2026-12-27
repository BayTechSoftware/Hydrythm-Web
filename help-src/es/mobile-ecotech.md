---
title: Luces y dosificadoras EcoTech
description: Vincula luces EcoTech Radion y dosificadoras Versa a Cora por Bluetooth, y mira qué puedes hacer con ellas.
section: Cora Mobile
reviewed: 2026-12-23
order: 18
group: Equipment
---

Usa esta página para vincular luces EcoTech Radion y dosificadoras Versa a Cora y controlarlas. Empieza en **Dispositivos → Agregar dispositivo → Mobius (EcoTech)**. 

## Qué necesitas {#what-you-need}

- Un Cora Max en el acuario. Es quien hace la lectura y envía tus órdenes al equipo por Bluetooth. Sin uno, la fila **Mobius (EcoTech)** muestra **Requiere Cora Max** y se queda en gris.
- El Bluetooth del teléfono activado, con permiso de Bluetooth para Cora. Cora lo pide cuando buscas.
- Equipos encendidos y al alcance del Cora Max.

## Vincularlo {#linking-it}

1. Ve a **Dispositivos → Agregar dispositivo → Mobius (EcoTech)**.
2. Cora busca luces, bombas y dosificadoras cercanas. Las luces que ya están conectadas a la app Mobius de EcoTech pueden no aparecer.
3. Los equipos de la misma red Bluetooth se agrupan como un único **Acuario Mobius**. Toca **Vincular a…** y elige el acuario de Cora al que pertenece.
4. Ponle nombre al grupo cuando Cora te lo pida, y ya está vinculado.

Un dispositivo marcado como **Solo lectura** muestra sus lecturas, pero Cora todavía no puede controlarlo. El control de ese modelo llega después de probarlo.

Si la misma red Bluetooth también tiene luces de otro acuario, y los dos acuarios los leen Cora Max distintos, Cora indica **Lo lee un solo Cora Max**. En ese caso, un solo Cora Max lee toda la red para los dos acuarios.


Si no se encuentra nada, comprueba que el Bluetooth está activado y que el equipo está encendido, y toca **Buscar de nuevo**.

### Buscar ahora {#look-for-it-now}

En la página de una Radion o una Versa, y en la tarjeta EcoTech del teléfono, **Buscar ahora** pide al Cora Max que busque el dispositivo enseguida. Cora dice *Cora Max está buscando Bomba arrecife. Suele tardar unos 30 segundos.* Después llega una de tres respuestas:

- *Cora Max encontró Bomba arrecife y lo leyó.*
- *Cora Max detecta Bomba arrecife pero no pudo leerlo. Lo intentará de nuevo en 5 minutos.*
- *Cora Max no detecta Bomba arrecife en este momento. Puede estar fuera de alcance, desenchufado o conectado a la app Mobius.* Toca **Reiniciar Bluetooth en Cora Max y buscar de nuevo** para reiniciar el Bluetooth de ese Cora Max y buscar otra vez. Eso corta un momento todos los enlaces Bluetooth de ese Cora Max.

La página de un dispositivo mantiene su enlace Bluetooth mientras la pantalla está encendida, lo suelta cuando se atenúa y vuelve a conectar cuando la tocas. Una automatización también puede hacer un paso de búsqueda inmediata, y Cora Assistant puede reiniciar el Bluetooth de un Cora Max si dices que sí. Un simple «búscalo» solo lee.

## Luces Radion {#radion}

![La página de una Radion en Cora Mobile](img/mobile-radion.webp "El estado, las luces de esta red (todas o una) y después la intensidad y cada canal de color.")

La página de la luz tiene un editor de horario y escenas rápidas (**Horario**, **Tormenta**, **Nubes**, **Colores**, **Alimentación**, **Apagado**). También puedes configurar la aclimatación, el ventilador, el ciclo lunar y el reloj.

Donde Cora escribe el horario, la página muestra **Horario gestionado por Cora**. Consulta [Horarios que gestiona Cora](/help/mobile-ecotech#managed-by-cora).

En el editor de horario, **Vista previa del día** reproduce el día a gran velocidad para que lo veas sin esperar. **Detener vista previa** devuelve las luces a su estado. **Deshacer** y **Rehacer** recorren tus cambios. El anillo **Brillo** sube o baja a la vez todos los colores encendidos de todo el horario y deja la luz de luna como está. **100 %** es el horario tal como estaba cuando arrastraste el anillo por primera vez, y tras cualquier otra edición el horario tal como queda pasa a ser el nuevo 100 %. Nada llega a la luz hasta que guardas, y un arrastre del anillo es un paso de **Deshacer**.

Cora lee las luces cada cierto tiempo. En **Ajustes de Radion** (**Ajustes** en el menú de tres puntos de la página de la luz), dentro de **Lectura**, **Leer las luces cada** fija cada cuánto. Cuanto menos a menudo, más suave para las luces. Abrir la página y cada orden siguen leyendo las luces al instante.

**Ajustes de Radion** también tiene:

- **Ajustar reloj**, para poner en hora el reloj de la luz.
- **Aclimatación**, para corales nuevos: todo el horario sube poco a poco durante los días que elijas. Al activarla, vuelve a empezar desde el nivel más bajo.
- **Alertas**: **La luz deja de responder**, **Fallo: calor, ventilador o LED**, **Reloj desviado 5 min** y **Temperatura de los LED**. Activa las que quieras.

**Atenuación** fija desde tu teléfono una atenuación temporizada de toda la red. Elige 1, 5, 15, 30 o 60 minutos. El Cora Max junto a las luces las atenúa y devuelve el brillo al acabar el tiempo. **Detener Atenuación** la termina antes.

Una regla o escena puede encender o apagar la luz de luna de una Radion con el paso **Radion: luz de luna encendida o apagada**, y Cora Assistant puede hacerlo después de tu sí.

En Cora Max, el editor de programación de Radion tiene **Rehacer** junto a **Deshacer** y el mismo anillo **Brillo**.

**Mapa de luz** (un cubo) en una página Radion abre el mapa de todo el acuario. Una red Radion también puede ser una entrada de un grupo de luces. Mira [Grupos de luces, mapa de luz y disposición](/help/mobile-lights).


## Dosificadoras Versa {#versa}

La página de una Versa muestra su recipiente, sus dosis y sus límites. Puedes fijar el tamaño del recipiente, tocar **Marcar como rellenado**, hacer **Dosificar ahora**, **Pausar** la dosificación hasta medianoche y editar el horario. Cora guarda un historial de dosis de cada cabezal. **Alertas** en el menú de tres puntos de la página configura alertas de reposición por días restantes o por lo lleno que está el recipiente, como se explica en [Consumibles](/help/mobile-consumables).

La tarjeta **Consumo** de la pestaña **Dispositivo** de una Versa funciona como la de un ReefDose: **Usar la dosificadora para el consumo** es un solo interruptor para toda la unidad, también en un VX-4, y cada cabezal tiene su propio producto en **Cuenta como**. Reef Buddy cuenta el volumen diario del horario que ejecuta el cabezal, no lo que ya ha dosificado hoy. Consulta [Consumo](/help/mobile-dosing#consumption).

En el panel, una base Versa con más de un cabezal, como una VX-4, puede ser una sola tarjeta que muestra cada cabezal, como una tarjeta ReefDose. Consulta [Tarjetas de dosificadora](/help/mobile-widgets#doser-tiles).

Dos pasos en reglas, escenas y en el Asistente se ocupan del recipiente. **Versa: recipiente rellenado** pone lo que queda al recipiente lleno y no dosifica nada, así que úsalo el día que rellenes. **Versa: fijar el tamaño del recipiente** (**Tamaño del recipiente (mL)**) pone el tamaño y lo que queda en el mismo número. Una Versa también tiene una **Dosis diaria máxima**, de 500 mL al día para empezar, como se describe en [Controlar tus equipos](/help/mobile-device-control#reefdose).

En el editor de horario de la Versa cada bloque tiene **Recuperar**. Termina la dosis del bloque si se interrumpe. Un bloque con **Recuperar** activado muestra una etiqueta **Recuperar** en la lista, y **Recuperar en cada bloque**, encima de la lista, lo activa o lo desactiva en todos los bloques a la vez.

**Copiar horario a…**, en el menú de la barra superior del editor de horario: elige uno o más cabezales de la misma base, confirma, y Cora escribe este horario en ellos. Cada cabezal conserva su propio aditivo. No se envía nada hasta que confirmes.

Un cabezal Versa también tiene:

- **Color:** en la pestaña **Dispositivo** del cabezal, **Cambiar** abre una lista de colores; **Color del aditivo** vuelve al color propio del aditivo. Ese color es el del cabezal en Cora y en la app de EcoTech.
- **Pausa durante la alimentación**: cuando hay una alimentación en el acuario, la Cora Max del acuario pausa este cabezal y lo vuelve a poner en marcha cuando termina.
- **Recordatorio del tubo:** **Recordarme cada** 30, 60, 90 (por defecto), 120 o 180 días; **Tubo cambiado hoy** registra el cambio. La página muestra cuándo se cambió el tubo por última vez y cuándo toca el próximo cambio. El recordatorio también es una tarea en **Mantenimiento**, así que recibes su notificación como cualquier recordatorio de mantenimiento.

:::warning Todavía no probado en hardware real
Las órdenes a las dosificadoras Versa todavía no se han probado en hardware real. La lectura funciona. Revisa el propio equipo las primeras veces que cambies algo, y cuéntanos qué ves desde [Informar de un problema](/help/mobile-support).
:::

### Horarios que gestiona Cora {#managed-by-cora}

Las páginas de Radion y Versa muestran **Horario gestionado por Cora** donde Cora escribe el horario; tócalo para abrir los detalles. La app de EcoTech guarda su propia copia más antigua del horario y muestra esa, no lo que ejecuta el equipo. En la app de EcoTech:

- No pulses **Save** en la pantalla del horario.
- No uses **Settings → Troubleshoot → Verify Settings → Resolve**. Ambos vuelven a escribir la copia antigua encima del horario de Cora.
- **Verify Settings** seguido de **Cancel** es seguro.
- No uses nunca **Remove from tank** ahí: restablece el equipo a los ajustes de fábrica.

## Alertas {#alerts}

Cora considera que un dispositivo EcoTech está en silencio tras tres lecturas perdidas, según su propio intervalo de lectura. Una red de solo luces se lee cada 30 minutos por defecto, así que eso tarda al menos 90 minutos. Consulta [Alertas y umbrales](/help/mobile-alerts). Las luces Radion también tienen sus propias alertas en **Ajustes de Radion**, descritas más arriba.

Cómo juzga la pestaña Dispositivos a un dispositivo Bluetooth que se ha quedado callado está explicado en [Dispositivos Bluetooth](/help/mobile-devices#devices-bluetooth).

## En Cora Max {#on-cora-max}

El mismo equipo tiene sus propias páginas en la pantalla de pared. Más información en [Controlar equipos desde Cora Max](/help/max-device-control).

---
title: Automatizaciones y escenas
description: Haz que Cora actúe sola ante una lectura, una alerta, una alimentación, una hora o un dispositivo que se desconecta, y agrupa acciones en escenas que ejecutas con un toque.
section: Cora Mobile
reviewed: 2026-12-23
order: 26
group: Alerts and automation
twin: max-automation
---

Una automatización es una regla que Cora ejecuta por ti: *cuando pase esto, comprueba aquello y luego haz esto otro.* Una escena reúne varias acciones en una sola cosa que ejecutas cuando quieres.

Ve a **Ajustes** y toca el mosaico **Automatizaciones**. Las escenas tienen su propia página: toca el mosaico **Escenas**. Las dos están también en el panel, en **Más para este acuario → Control**.

![La pantalla Automatización en Cora Mobile](img/mobile-automation.webp "Cada regla tiene su propio interruptor.")

**Automatizaciones** y **Escenas** son dos páginas distintas, con un botón **Nueva automatización** o **Nueva escena**. Cada regla muestra un resumen de una línea, un interruptor para activarla y un menú para **Editar** o **Eliminar**. Una regla que todavía no se ha ejecutado lo indica.

:::warning Las reglas actúan sobre equipos reales
Si una regla apaga una bomba, la bomba se apaga aunque no estés mirando. Crea las reglas de una en una y comprueba que cada una hace lo que esperas antes de añadir la siguiente.
:::

## Cómo es una regla {#shape}

Cada automatización tiene tres partes.

- El disparador la pone en marcha.
- Las condiciones también tienen que cumplirse.
- Las acciones son lo que hace después, en orden.

![Un formulario Nueva automatización vacío en Cora Mobile](img/mobile-rule-builder.webp "Una automatización nueva: disparadores, condiciones Si, acciones Entonces, O si y Si no, y después el tiempo de espera y la franja horaria.")

## Qué pone en marcha una regla {#triggers}

Añade uno o más disparadores en **Cuando: cualquier detonante**. Cualquiera de ellos pone en marcha la regla.

| Disparador | Se activa cuando |
|---|---|
| **Cuando un parámetro cambia** | Un parámetro pasa de un valor que tú fijas. Elige la **Dirección**: **Subida**, **Bajada** o **Cualquier cambio** |
| **Cuando se activa una alerta** | Una alerta queda **Activada**, **Resuelta**, o cualquiera de las dos. Elige qué alerta en **Tipo de alerta**, como muestra la lista siguiente |
| **A una hora del día** | Una hora del día, en tu propia zona horaria |
| **Cuando un dispositivo se desconecta** | Un dispositivo Cora (por ejemplo tu Cora Max) queda **Sin conexión**, vuelve a estar **En línea**, o cualquiera de las dos |
| **Cuando una toma se enciende o se apaga** | Una toma se conmuta, la conmute lo que la conmute. Elige la **Toma** (salen las tomas de todos tus acuarios) y **Cuando**: **se enciende**, **se apaga** o **se enciende o se apaga** |
| **Cuando empieza una alimentación** | Empieza una alimentación en el acuario. Elige **Alimentación de**: **Cualquier alimentación**, **Ciclo de alimentación Neptune Apex**, **Alimentación de bomba Jecod** o **Una alimentación iniciada por Cora** (desde Cora Mobile, una automatización o Cora Assistant). Úsalo para apagar una bomba o un skimmer en cada alimentación |

**Cuando una toma se enciende o se apaga** se ejecuta cuando Cora ve cambiar la toma, así que puede ir un poco por detrás del cambio. Que una toma pase de auto a manual sin conmutarse no cuenta. Una regla que conmuta la misma toma que vigila espera al menos 2 minutos antes de volver a ejecutarse. Si no hay nada que elegir, dice *Aún no se encontró ninguna toma en tus acuarios.*
También funciona con tomas Meross. Las tomas del Apex están abiertas a todos.

Con **Cuando se activa una alerta**, **Tipo de alerta** ofrece:

- **Cualquier alerta**, **Fuga**, **Umbral** y **Tasa de cambio**
- **Un dispositivo deja de informar**: un dispositivo se quedó callado. Elige el tipo de dispositivo, por ejemplo Neptune Apex, Red Sea o AquaWiz. Usa la misma alerta de *dejó de informar* que en [Alertas](/help/mobile-alerts#stopped-reporting), así que la espera antes de que salte es tu propio ajuste de alertas
- **Cualquier problema de un dispositivo**, o **Un problema concreto de un dispositivo** y después el que quieras, de la lista de más abajo
- **Una alerta sobre una lectura**, para una sola lectura que eliges
- **Vaso del skimmer lleno** y **Producción del skimmer cambiada** (vigilancia del skimmer). Para **Un dispositivo deja de informar**, ves además EcoTech (red, luz, dosificador), Cámara, Inkbird, Hydor, GNC y ATI.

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

:::tip Entérate cuando tu Cora Max se desconecta
Una regla con **Cuando un dispositivo se desconecta** y **Enviarme una notificación** te avisa cuando el Cora Max que lee tus equipos se queda sin corriente o sin Wi-Fi. Para los equipos de otra marca, usa **Cuando se activa una alerta** y después **Un dispositivo deja de informar**.
:::

## Condiciones {#conditions}

Las condiciones deciden si se ejecutan las acciones. Toca **Agregar condición** y elige un tipo. Para un dispositivo o una toma eliges el propio dispositivo, entre todos tus acuarios, agrupados bajo el nombre de cada acuario. No eliges primero el acuario. Las lecturas, las alertas y la hora del día siguen pidiendo el **Acuario** donde importa.

Si Cora no puede leer los dispositivos de un acuario, dice *No se pudo comprobar <tank>.* y muestra **Reintentar**. Los dispositivos de los demás acuarios se siguen mostrando.

Los tipos son:

- **Comparación de parámetro**, una lectura por encima, por debajo o igual a un valor
- **Parámetro dentro / fuera de un rango**
- **Alerta activa**
- **La toma está encendida / apagada**, para una toma del Apex
- **Una toma Meross está encendida o apagada**
- **El dispositivo está en línea / sin conexión**: elige el **Tipo de dispositivo**, **Dispositivo Cora** u **Otra marca en un acuario**, y después el dispositivo
- **El dispositivo funciona, rellena, está en alimentación, en pausa o en un modo**: elige un **Dispositivo y estado** y después si está o no en ese estado. Los estados son **En marcha**, **Rellenando**, **Modo alimentación activo** y **En pausa**, cada uno con su contrario. Un dispositivo que no ha informado hace poco cuenta como desconocido, y entonces la condición no se cumple. Si ningún dispositivo del acuario informa de lo que hace, la lista dice *Ningún dispositivo de este acuario informa todavía de lo que está haciendo.*
- **Hora del día**, una franja como de 22:00 a 06:00
- **Cómo fue un paso anterior**, que comprueba si un paso anterior salió **Correcto** u **Omitido**. Úsala para "prueba esto y, si no funciona, haz esto otro"
- **Luz del sensor de presencia**: **Oscuro** o **Luminoso**. El sensor actualiza su luz solo mientras ve a alguien, así que hasta que tenga una lectura la condición no se cumple
- **Alguien ante un sensor de presencia**: **Ahora mismo**, el sensor ve a alguien o no ve a nadie
- **El electrodoméstico está encendido / apagado**, para un dispositivo IR, con un **Modo**. Cora comprueba la última orden que envió, no el aparato en sí
- La lista de estados también incluye un controlador ATI Straton en un modo temporizado (**En un modo temporizado**, o **En modo Atenuación**, **En modo Foto** y así)

Con varias condiciones, pon **Coincidir** en **Todas (Y)** o **Cualquiera (O)**.

## Ramas y comprobaciones por paso {#branches}

Una automatización puede hacer cosas distintas en casos distintos. Su primer bloque es **Si**. Toca **O si** para añadir otro caso, o añade un bloque **Si no** para todo lo demás. Cora ejecuta el primer bloque cuyas condiciones se cumplen.

Cuando un bloque deba ejecutarse siempre, elige **Siempre**: *Sin condición: las acciones se ejecutan cada vez que se activa el disparador.* Si añades un **O si** después, vuelve a ser un **Si**.

También puedes condicionar una sola acción. Toca **Solo si…** en ese paso y dale su propia condición. Sin condición, el paso siempre se ejecuta.

## Cuándo puede ejecutarse {#when-it-may-run}

- **Tiempo de espera entre ejecuciones** impide que una regla vuelva a saltar demasiado pronto. Empieza en 10 min.
- **Ejecutar solo entre** limita la regla a una franja horaria, por ejemplo solo de día.
- **Probar con valores en vivo** comprueba la regla con las lecturas actuales de tu acuario, sin hacer nada. Te dice qué *se ejecutaría*, o por qué no se ejecutaría nada.

## Qué puede hacer una regla {#actions}

**¿Cómo inicio Cora Assistant desde una automatización?** Añade a la regla o a la escena la acción **Iniciar Cora Assistant**: inicia una sesión de voz en tu Cora Max.

Una acción que necesita un equipo aparece cuando alguno de tus acuarios lo tiene. Eliges el dispositivo y Cora toma de él el acuario. Una escena o automatización puede usar dispositivos de varios acuarios. Si hay una sola cosa que elegir que no es un dispositivo, como un ciclo de alimentación o una tarea de mantenimiento, Cora pide el **Acuario** cuando hay más de uno posible.

| Acción | Qué hace |
|---|---|
| **Controlar equipo del Apex** | Enciende o apaga una toma |
| **Iniciar o terminar un ciclo de alimentación Apex** | **Iniciar el ciclo de alimentación**, o **Terminar ahora el ciclo de alimentación**. El Apex lleva el temporizador de la alimentación y se reanuda solo |
| **Iniciar una prueba Trident** | Lanza una prueba. Cada ejecución gasta reactivo |
| **Dosificar con un cabezal DŌS** | Da una dosis medida con un cabezal DŌS, pausa o reanuda su horario, o fija el volumen de su recipiente |
| **Controlar un equipo Red Sea** | Maneja una unidad ReefBeat. Mira la lista de más abajo |
| **Controlar una bomba Jecod o de circulación** | Ajusta el caudal, el modo de olas o la potencia de una bomba Jecod, o usa **Pausar para alimentar**. El Cora Max del acuario vuelve a poner la bomba como estaba cuando termina la alimentación. Una bomba que solo se comunica por Bluetooth no se puede usar: *Solo Bluetooth: Cora no puede alcanzarla desde las automatizaciones* |
| **Leer el AquaWiz ahora** | Pide una lectura nueva al AquaWiz KH Controller. Como máximo una vez cada 15 minutos por AquaWiz. Una regla que se ejecuta antes se salta la lectura |
| **Iniciar Cora Assistant** | Inicia una sesión de voz en cada Cora Max de este acuario, o en uno. Solo se ofrece en un acuario que tiene un Cora Max. El Cora Max la inicia solo si la petición tiene menos de 2 minutos |
| **Controlar una toma Meross** | Pone una toma de una regleta Meross en **Encendido** o **Apagado**. No tiene modo automático |
| **Controlar una bomba de circulación Hydor** | Ajusta el modo y el flujo de una bomba Hydor, la apaga, ejecuta su programa guardado o la pausa para alimentar. Consulta [Hydor](/help/mobile-hydor#automations) |
| **Controlar un dispositivo EcoTech, GNC o ATI** | Fija la intensidad o la escena de una Radion, o **luz de luna encendida o apagada**. Dosifica con una Versa, marca su **recipiente rellenado** (fija la cantidad restante al recipiente lleno y no dosifica nada, así que úsalo el día que lo rellenes), o **fija el tamaño del recipiente**. Devuelve cualquiera de ellas a su horario. Para una luz GNC: **Iniciar una tormenta** (de 1 a 60 minutos) o **Detener la tormenta**. Para una luz ATI Straton X, elige la luz en el paso: cambia a un horario integrado o guardado, inicia **Atenuación**, **Foto** o **Peces** de 1 a 60 minutos o termínalo, ajusta el brillo como % del horario, o **Ajustar su reloj**. Mira [Luces ATI Straton X](/help/mobile-straton#automations-voice-activity) |
| **Enviarme una notificación** | Te envía una notificación push con tu propio **Título** y **Mensaje** |
| **Esperar antes del siguiente paso** | Hace una pausa antes de seguir |
| **Ejecutar una escena** | Ejecuta una escena desde dentro de esta regla |
| **Activar o desactivar una automatización o una escena** | Activa o desactiva otra regla o escena |
| **Crear una tarea de mantenimiento** | Pone una tarea en la lista de [mantenimiento](/help/mobile-maintenance) del acuario, por ejemplo cambiar el medio del depurador de CO2 cuando el pH baja de un valor |

**Qué puede hacer un paso de Red Sea.** Solo aparece lo que tienen los dispositivos de tu acuario:

- **ReefDose:** **dosificar ahora**, **configurar dosis diaria**, **horario activado/desactivado**, **configurar volumen de la botella**, **restablecer el cabezal** (una regla lo hace como máximo una vez cada 30 minutos).
- **ReefRun:** **bomba encendida/apagada**, **configurar velocidad de la bomba** (del 5 al 100 %), **control por sensor**, **sobreespumado y vaso lleno**, **restablecer la bomba tras un fallo** y **anular la parada de emergencia** (reinicia la bomba, y una regla la anula como máximo una vez cada 30 minutos).
- **ReefMat:** **avanzar el rollo**, **avance automático**, **reanudar tras un atasco**, **sensor limpiado**, **avance programado**. Una regla reanuda el ReefMat como máximo una vez cada 30 minutos.
- **ReefATO+:** **ATO: iniciar un llenado manual**, **detener el llenado**, **llenado automático**, **configurar volumen del depósito**, **borrar fallo / reanudar** y **rellenar durante un tiempo elegido** (de 1 a 60 segundos; Cora Max detiene la bomba al terminar el tiempo).




:::warning Una dosis no se puede deshacer, y tiene un límite
Una dosis no se puede sacar del acuario. Una regla solo puede dosificar con un cabezal que se haya medido con **Medir para dosificar** en un Cora Max. La dosis la ejecuta un Cora Max del acuario. Cada cabezal tiene su propio límite diario para reglas, escenas y Cora Assistant: el **Límite diario para automatizaciones y el asistente** en un cabezal Neptune DŌS (10 mL al día si no lo cambias en los ajustes del cabezal) y la **Dosis diaria máxima** en un cabezal ReefDose. El editor muestra el límite al añadir el paso, y un paso que lo superaría se rechaza al ejecutarse. Nadie está ahí para confirmarlo.
:::

:::note Qué hace Crear una tarea de mantenimiento
Elige el acuario y después **Tarea existente** (una tarea que ya existe pasa a vencer ahora) o **Tarea nueva** (ponle un **Nombre de la tarea**). Una tarea nueva es única, vence enseguida y la regla no la vuelve a crear mientras siga abierta. Recibes una sola notificación, y la tarea única sale de la lista cuando la completas.
:::

:::note La espera es corta
**Esperar antes del siguiente paso** hace una pausa de hasta 60 segundos, y una rama puede esperar 60 segundos en total. Después de la pausa, el siguiente paso ve lecturas nuevas. Para una pausa más larga, como una bomba de retorno apagada 30 minutos durante un cambio de agua, usa una escena con **Ejecutar durante** (más abajo).
:::


## Escenas {#scenes}

Una escena es un grupo de acciones con nombre, como "Cambio de agua", "Modo foto" o "Noche". Abre la página **Escenas** y toca **Nueva escena**. Una escena no tiene disparador. La ejecutas con **Ejecutar ahora** en la lista, desde dentro de una regla con **Ejecutar una escena**, o con un horario mediante una regla con **A una hora del día**.

**Ejecutar durante** fija cuánto dura una escena: un número de minutos u horas, o **Hasta que yo lo cambie**. Cuando se acaba el tiempo, Cora devuelve las tomas de la escena a como estaban. Los demás equipos se quedan como los dejó la escena. Mientras una escena con tiempo está en marcha, la lista muestra una cuenta atrás y un botón **Detener** que la termina antes.

Si una escena enciende o apaga una toma importante, como un calentador, un enfriador, la bomba de retorno o la reposición, Cora pregunta antes de ejecutarla y lista esos pasos. Puedes desactivarlo con **Preguntar antes de ejecutar** en la escena.

Una escena puede llamar a otra escena, hasta 3 niveles. Cora no ejecuta una escena que se llama a sí misma, porque podría entrar en un bucle y seguir actuando sobre el acuario.

Después de que una escena se ejecuta, ves qué ha pasado paso a paso, incluido lo que haya fallado o no se haya ejecutado.

### Pausar todo para dar de comer {#pause-for-feeding}

**¿Cómo pauso todo mientras doy de comer?** Crea dos escenas y vincúlalas a Alimentar.

1. Crea una escena para el inicio de la comida. Pon en **Duración** unos minutos más de lo que sueles necesitar.
2. Añade los pasos: pon las bombas en modo alimentación, pon en **Apagado** el skimmer y las demás tomas que no quieres en marcha, y empieza un ciclo de alimentación del Apex si tienes un Apex.
3. En **Mostrar en el menú Alimentar**, elige **Iniciar comida**.
4. Crea una segunda escena que lo vuelva a encender todo, y elige **Terminar comida** para ella.
5. Toca **Alimentar** en el panel y después tu escena de inicio. Cuando termines, toca tu escena de fin.

Una escena puede empezar y terminar una pausa de ReefRun (bomba apagada y encendida) y un ciclo de alimentación del Apex. Puede hacer lo mismo con EcoTech y Hydor. Una alimentación de Jecod termina sola cuando pasa su tiempo.

:::warning Vuelve a encender la bomba de retorno y el calentador
Si **Iniciar comida** apaga la bomba de retorno o el calentador, **Terminar comida** debe volver a encenderlos. En una toma del Apex, vuelve a ponerla en **Auto**. Pon también **Duración** en la escena **Iniciar comida**: cuando se acaba, Cora restaura solo las tomas. El resto de equipos se queda como lo dejó la escena, así que **Terminar comida** todavía tiene que volver a arrancarlo.
:::

## Escenas y automatizaciones creadas en Cora Max {#scenes-on-cora-max}

También puedes crear y editar escenas y automatizaciones en un Cora Max. En Cora Max, **Ajustes → Escenas** es la lista de escenas y **Ajustes → Automatizaciones** es la lista de automatizaciones, cada una con un interruptor, un editor y un **Historial de ejecuciones**. Son las mismas escenas y automatizaciones que en tu teléfono, compartidas en toda la cuenta. Un Cora Max más antiguo todavía puede ejecutar una escena creada en el teléfono. Editar en el dispositivo es más reciente, así que un Cora Max antiguo puede mostrar una escena sin dejarte cambiarla. En ese caso, edítala desde el teléfono. Más información en [Escenas en Cora Max](/help/max-automation) y [Automatizaciones en Cora Max](/help/max-rules).

## Desactivar una regla {#turning-a-rule-off}

Cada regla tiene un interruptor para activarla. Desactivar una regla conserva sus ajustes, algo útil cuando quieres recuperarla la próxima temporada.

## Ver qué hizo una regla {#seeing-what-a-rule-did}

Cada acción que hace una regla queda registrada con **Regla de automatización** como origen. La encontrarás en el [Registro de actividad](/help/mobile-activity). En Cora Max, el **Historial de ejecuciones** de cada automatización lista sus ejecuciones y cuántos pasos funcionaron, fallaron o se omitieron. Consulta [Automatizaciones en Cora Max](/help/max-rules#run-history).

Un paso que falla o que tendría que esperar no se queda pendiente. Caduca al instante, la ejecución se registra como fallida y recibes una notificación que nombra la automatización, el paso y el motivo. Un paso falla, por ejemplo, si su dispositivo está sin conexión, si ningún Cora Max puede ejecutarlo, si el dispositivo lo rechaza o no responde, o si un calentador o enfriador se acaba de conmutar. Por un paso en un acuario eliminado no recibes notificaciones.

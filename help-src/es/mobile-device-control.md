---
title: Controlar tus equipos
description: Abre la página de un dispositivo para ver su estado en directo y manejar tomas, bombas, cabezales de dosificación y analizadores, marca a marca.
section: Cora Mobile
reviewed: 2026-12-27
order: 13
group: Equipment
twin: max-device-control
---

Usa la página propia de un dispositivo para ver su estado en directo y cambiar lo que está haciendo. Ábrela desde **Dispositivos** → toca el dispositivo, o toca su tarjeta en el panel.

![La página de un ReefATO+ en Cora Mobile](img/mobile-device-detail.webp "El estado, las lecturas de hoy y el nivel del agua, y después fugas, rellenados y la bomba.")

Todas las páginas de dispositivo se organizan igual. El nombre y los datos están arriba, y después una fila de lecturas en directo, cualquier estado que informe el dispositivo y sus controles. El menú de tres puntos arriba a la derecha tiene **Renombrar**, **Alertas**, **Ajustes** y **Quitar dispositivo**, y muestra solo lo que admite el dispositivo. **Alertas** fija los umbrales de alerta de ese dispositivo, como se explica en [Consumibles](/help/mobile-consumables). El acuario al que pertenece y su conexión están en **Ajustes**. Cómo añadir un dispositivo está en [Conectar tus equipos](/help/mobile-connections).

Ve directamente a tu equipo: [Neptune Apex](#neptune-apex) · [Trident](#trident) · [DŌS](#dos) · [Red Sea](#red-sea) · [ReefDose](#reefdose) · [ReefRun](#reefrun) · [ReefMat](#reefmat) · [ReefATO+](#reefato) · [Alertas de dosificadoras](#doser-alerts) · [Jecod](#jecod) · [AquaWiz](#aquawiz)

:::warning Estos controles actúan sobre equipos en funcionamiento
No hay vista previa ni deshacer. Algunos controles te piden que confirmes primero.
:::

## Qué pasa cuando envías una orden {#what-happens-when-you-send-a-command}

Una orden no siempre llega. Cora te dice cuál de estas cuatro cosas ha pasado:

| Resultado | Significa |
|---|---|
| **Confirmado** | El equipo aceptó el cambio e informó de su nuevo estado |
| **Sin confirmar** | La orden salió, pero no llegó respuesta. **Significa "no lo sabemos". No significa que funcionara.** Revisa el estado del propio dispositivo |
| **Rechazado** | Algo la denegó (una regla de seguridad, un bloqueo o el propio equipo), o ningún dispositivo Cora la recogió a tiempo. Se canceló y no se ejecutó nada |
| **Sin cambios** | El equipo ya estaba como lo pediste |

Cada resultado queda registrado en el [Registro de actividad](/help/mobile-activity), junto con lo que lo provocó.

Sin un Cora Max en el acuario, los equipos Neptune Apex, Red Sea y Jecod solo funcionan en local: tu teléfono tiene que estar en la misma red (o al alcance del Bluetooth) para enviar una orden. Con un Cora Max en el acuario, Cora Mobile la envía a través de ese Cora Max, incluso cuando estás fuera de casa.

## En curso {#running-now}

Mientras algo está en marcha, en la cabecera del panel aparece una píldora **En curso**: un modo de alimentación, una escena temporizada o una dosis. Tócala para abrir una hoja con una fila por cada tarea en marcha y su reloj. Donde Cora sabe detener ese tipo de tarea, la fila tiene un botón **Detener**. Al tocarlo pasa a **Detenido**, o a **Sin confirmar** en naranja si el dispositivo no lo confirmó. Una alimentación iniciada fuera de Cora no muestra la píldora.

## Neptune Apex {#neptune-apex}

![La página de un Apex en Cora Mobile, con su estado, sus módulos Trident y Asignación de parámetros](img/mobile-apex.webp "La página del Apex: Estado, Módulos y Asignación de parámetros.")

La página del Apex muestra el estado del controlador, y después **Módulos** y **Asignación de parámetros**. Su menú de tres puntos tiene **Renombrar**, **Ajustes** y **Quitar dispositivo**.

- **Módulos** lista cada Trident y DŌS instalado. Toca uno para abrir su propia página.
- **Asignación de parámetros** es donde eliges qué alimenta cada sonda. Las sondas llegan a Cora como fuentes, y puedes ponerlas en un panel. Consulta [Asignación de parámetros y sondas](/help/mobile-probes).
- **Acuarios**, en **Ajustes** del menú, muestra a qué acuarios sirve el Apex. Toca **Cambiar** para editarlos.
- Las **tomas** se cambian entre **Auto**, **Apagado** y **Encendido** desde un widget **Toma** del panel. Auto devuelve el control a la programación de tu Apex. Consulta [Referencia de widgets](/help/mobile-widgets#outlet).
- **Apagado N min.** En la hoja de un enchufe, **Apagar 30 min** apaga el enchufe al instante, y Cora lo vuelve a encender cuando se acaba el tiempo. Elige 1, 5, 10, 15, 20, 30, 45, 60, 90 o 120 minutos con **Más corto** y **Más largo**. Cora dice *Apagado. Cora lo enciende de nuevo en 30 min.* Si no pudo poner el temporizador, o si no hay ningún Cora Max en línea que pueda volver a encender el enchufe, lo dice, y lo enciendes tú. El botón no se ofrece cuando el enchufe ya está apagado, y cualquier orden posterior al enchufe cancela el temporizador.

Tu Apex sigue con su propia programación. Cora solo cambia una toma cuando se lo pides.

## Trident {#trident}

La página del Trident muestra el estado actual de la prueba y los niveles de reactivo y de agua residual. Desde aquí puedes empezar una prueba.

También puedes fijar una alerta para las pruebas restantes y para la botella de residuos, para que Cora te avise antes de que se acabe el reactivo o se llene la botella. Consulta [Consumibles](/help/mobile-consumables).

## DŌS {#dos}

![La página de un DŌS que dice que el DŌS no responde en el AquaBus, con su última autonomía, la dosis de hoy y el plan diario](img/mobile-dos.webp "Un DŌS que está fuera del AquaBus: la página muestra sus últimos datos conocidos y una tarjeta Necesita atención.")

Un DŌS QD funciona exactamente igual que un DŌS, y todo lo de aquí se aplica a los dos. Cuando un Cora Max lee tu Apex, los cabezales de dosificación aparecen en la página del DŌS. Nunca aparecen en la lista de tomas.

Cada cabezal de dosificación muestra qué dosifica, su horario, lo que ha dosificado hoy y cuánto queda en el recipiente. También muestra la **autonomía**, es decir, cuántos días durará eso al ritmo actual.

Si el DŌS deja de responder en el AquaBus, su página muestra **Fuera del bus** y una tarjeta **Necesita atención**. Los datos de la página son entonces los últimos que informó, no lo que está haciendo ahora. Revisa el cable AquaBus del módulo y el Apex.

Para cada cabezal puedes:

- **Pausar** y **Reanudar** su horario
- **Llenar**, para decirle a Cora que el recipiente vuelve a estar lleno o fijar cuánto tiene (**Volumen total** es el tamaño del recipiente, **Volumen restante** es lo que tiene ahora y **Lleno** iguala uno al otro)
- **Dosificar ahora**, para una dosis medida a mano

:::note Edita los horarios en Apex Fusion
Cora muestra el horario y sigue lo que se ha dosificado, pero no cambia el horario. El horario, el ritmo de dosificación y el número de dosis se editan en la app Apex Fusion. Pausar, llenar y dosificar a mano funcionan aquí.
:::

:::note Mide un cabezal antes de dosificar a mano
Cora no dosifica a mano con un cabezal hasta que el cabezal se haya medido. **Medir para dosificar** y **Volver a medir** están en el Cora Max que dosifica para el acuario. Cora hace funcionar el cabezal veinte segundos, tú mides lo que salió y Cora calcula el ritmo real del cabezal. Una medición vale para todos los Cora Max y Cora Mobile. Mide cada cabezal una vez, y otra vez después de cambiarle el tubo.
:::

:::warning Un DŌS sigue dosificando con el recipiente vacío
La unidad no tiene sensor de nivel y no se para sola. Fija una alerta de reposición para cada cabezal en **Alertas** en el menú de tres puntos de la página del DŌS, para que Cora te avise antes de que el recipiente se vacíe. Consulta [Alertas de dosificadoras](#doser-alerts).
:::

La tarjeta **Consumo** de la página de un DŌS funciona como la de un ReefDose: **Usar la dosificadora para el consumo** es un solo interruptor para todo el DŌS, y cada cabezal tiene su propio producto en **Cuenta como**. Reef Buddy cuenta el volumen diario programado para el cabezal, no lo que ya ha dosificado hoy. No se cuenta un cabezal con el horario apagado ni uno que uses para la reposición, los cambios de agua o la comida. Consulta [Consumo](/help/mobile-dosing#consumption).

### Si un cabezal podría seguir dosificando {#dos-held-head}

Tras una dosis manual, Cora Max detiene el cabezal y comprueba que se haya detenido. Si no puede confirmarlo, un aviso rojo lo dice: *Cora no pudo confirmar que Yodo se detuviera tras una dosis manual, así que puede que siga dosificando. Abre Apex Fusion ahora y vuelve a poner el cabezal en Auto. Cora sigue intentando detenerlo.* También recibes una sola notificación crítica, *Yodo: puede que siga dosificando*. Abre Apex Fusion y vuelve a poner el cabezal en Auto. Cuando ya no esté en Manual On, borra el aviso con el botón del aviso y confirma **¿Borrar el aviso de Yodo?** Cora deja entonces de intentarlo, y no se envía nada al Apex. En el teléfono la petición pasa por el Cora Max del acuario: *Se pidió a Cora Max que borre el aviso. Desaparece aquí en cuanto Cora Max lo haya hecho.*

Fuera de la red del Apex, **Rellenar** y **Pausar** o **Reanudar** también pasan por el Cora Max del acuario, y Cora relee el resultado. Al lado ves *Cora Max respondió por última vez a las 14:05.* Si es antiguo, añade *Puede que no responda ahora, así que un cambio enviado ahora podría esperar o cancelarse.*

### Para qué se usa cada cabezal {#dos-head-use}

Dale a cada cabezal un **tipo de uso** para que Cora sepa qué hace y hable de él correctamente. Las opciones son **Suplemento**, **Cambio de agua: entrada de agua salada nueva**, **Cambio de agua: salida de agua vieja**, **Kalkwasser**, **Reactor de calcio**, **Alimento**, **Relleno** y **Otro**. Fíjalo en **Usado para** en los ajustes del cabezal.

Los dos tipos de uso de cambio de agua van en **parejas**. Pon en el **Cabezal emparejado** de un cabezal el cabezal que mueve el agua en sentido contrario, y Cora trata los dos como una pareja de cambio de agua.

Un recipiente puede tener hasta 1.000 L, en todos los tipos de uso. El propio Apex solo cuenta hasta 150 L, así que por encima de eso Cora sigue el recipiente a partir de lo que dosifica el cabezal. Introduce el **Volumen total** al configurarlo. Cora también restablece de vez en cuando el contador propio del Apex, y el Registro de actividad lo muestra como *Contador propio del Apex restablecido a 150 L*.

Cada cabezal, salvo los de Suplemento y Alimento, tiene además un límite de **Dosis manual más grande**, para que una errata no convierta una dosis manual en algo mucho mayor de lo que querías. Los cabezales de Suplemento y Alimento mantienen en su lugar un tope pequeño y fijo. Una vez fijado ese límite, el cabezal también puede tener un **Límite diario para automatizaciones y el asistente**, que sustituye al valor por defecto de 10 mL al día.

## Red Sea ReefBeat {#red-sea}

Cada unidad Red Sea tiene una página adaptada a lo que hace:

| Unidad | La página muestra | Puedes |
|---|---|---|
| [ReefDose](#reefdose) | Cada cabezal, su recipiente y lo que ha dosificado | Dosificar, cambiar la dosis diaria |
| [ReefRun](#reefrun) | La velocidad y el estado de las bombas de retorno y del skimmer | Cambiar la velocidad, encender o apagar una bomba |
| [ReefMat](#reefmat) | El rollo restante, en días y metros | Avanzar el fieltro, fijar los **Ajustes de ReefMat**, registrar un rollo nuevo |
| [ReefATO+](#reefato) | El nivel del depósito y la actividad de reposición | Fijar una alerta del depósito |



Cuando estás fuera de la red de la unidad, Cora Mobile envía las órdenes de Red Sea a través de un Cora Max del acuario. Si ningún Cora Max puede hacerlo, la página lo indica y no se envía nada.

## ReefDose {#reefdose}

![La página de una ReefDose 4 en Cora Mobile](img/mobile-reefdose.webp "El estado, los cabezales y el total de hoy, Usar la dosificadora para el consumo, y después cada cabezal de dosificación.")

Para cada cabezal puedes fijar la **Dosis por día** y lo **Restante en la botella**, hacer **Dosificar ahora** y **Activar horario**. Las alertas de reposición se fijan por cabezal con **Alertas** en el menú de tres puntos, como se explica en [Alertas de dosificadoras](#doser-alerts). Cuando un cabezal tiene un producto en **Cuenta como**, **Abrir la ficha del producto** en el cabezal lleva a la página de ese producto.

Cada cabezal tiene una **Dosis diaria máxima**, de 300 mL al día para empezar. Limita lo que pueden dosificar en un día las automatizaciones, el Asistente, la voz y la dosis diaria que fijes. Toca la casilla **Dosis diaria máxima**, escribe los mL por día (más de 0, hasta 10.000) y guarda, o toca **Usar el valor predeterminado**. Por encima del límite Cora dice *40 mL supera la dosis diaria máxima de 30 mL de este cabezal. Sube primero la dosis diaria máxima en los ajustes de este cabezal.* Los demás dosificadores comparten este ajuste. Un Versa empieza en 500 mL. Un Neptune DŌS conserva su propio **Límite diario para automatizaciones y el asistente**, de 10 mL para empezar.

La sección **Dosificación** muestra las **Próximas dosis**, lo que ha dosificado hoy cada cabezal (**Dosificado hoy hasta ahora**) y **Dosificado por cabezal** en los **Últimos 7 días** o en **Total**. Cora lo lee mientras un Cora Max o tu teléfono está en tu red doméstica.


## ReefRun {#reefrun}

ReefRun controla bombas de retorno y de skimmer. No es una bomba de circulación. Puedes cambiar la velocidad de una bomba, encenderla o apagarla y ajustar los ajustes del skimmer.


## ReefMat {#reefmat}

La página de ReefMat muestra cuánto rollo queda, en días y metros. Toca **Avanzar ahora** para mover el fieltro a mano. Cora pregunta antes **¿Avanzar el tapete ahora?** También puedes fijar una alerta de reposición para el rollo.

Abre **Ajustes** en el menú de tres puntos y toca **Ajustes de ReefMat**:

- **Avance programado** activa un avance a una hora fija, aparte del sensor de avance automático que ya está en la página. Actívalo y fija cada cuánto, y cuánto mueve el fieltro cada avance.
- **Modelo de ReefMat** y **Posición del motor** (**Izquierda** o **Derecha**) le dicen a Cora qué unidad y qué orientación tienes.

Después de poner un rollo nuevo, díselo a Cora con **Nuevo rollo**: su grosor y, si lo sabes, su diámetro exterior. **Avanzar ahora** solo mueve el fieltro que ya tienes puesto.

## ReefATO+ {#reefato}

La página de ReefATO+ muestra el nivel del depósito y las reposiciones recientes. Fija una alerta del depósito con **Alertas** en el menú de tres puntos. Cora calcula cuántos días le quedan al depósito según el uso reciente de la reposición, y también puedes preguntárselo al Asistente.

### Relleno temporizado {#reefato-timed}

Junto a **Iniciar reposición** y **Detener reposición** hay una reposición temporizada. Elige de 1 a 60 segundos (10 para empezar) y toca **Rellenar 10 segundos**. Cora pregunta **¿Iniciar un relleno temporizado?**: *El agua de ósmosis entra en el acuario durante 10 segundos y luego Cora Max para la bomba.* Después dice *Rellenando durante 10 segundos. Cora Max para la bomba cuando se acaba el tiempo.* Un relleno temporizado siempre pasa por el Cora Max del acuario y por internet, así que tiene que haber uno en línea. Si no lo hay, Cora dice *El relleno temporizado pasa por internet y Cora no pudo conectarse. No se inició nada.* Mientras uno está en marcha, un segundo dice *Ya hay un relleno temporizado en marcha en este ReefATO+. No se inició nada nuevo.* La actividad muestra **Relleno temporizado**.

La página también lista cada lectura que informa la unidad, y cada una se puede usar en una regla. La lectura bruta de fuga se llama **Valor bruto del sensor de fugas del ATO** y no se trata como un sensor de fugas.

## Cuando una unidad Red Sea se detiene sola {#red-sea-stops}

Una unidad puede detenerse sola. Una bomba ReefRun lo hace cuando se llena el vaso del skimmer, por ejemplo. Cuando pasa, la página dice por qué y ofrece la solución:

| Unidad | La página dice | Toca |
|---|---|---|
| ReefRun | Qué bomba se detuvo y por qué, por ejemplo *Vaso lleno. Vacíalo y reanuda.* | **Reanudar** |
| ReefRun o ReefMat | **Parada de emergencia** | **Borrar emergencia** |
| ReefMat | **Tapete atascado**, **Error de instalación** o **Error de configuración** | **Reanudar** |
| ReefMat | *Carga un rollo nuevo, luego confírmalo en la aplicación de Red Sea.* | **Ya cargué un rollo nuevo** |
| ReefMat | **El sensor necesita limpieza** | **Sensor limpiado** |
| ReefDose | **Fallo del cabezal**, con el nombre del cabezal | **Restablecer** |
| ReefATO+ | **Borrar fallo** | **Reanudar** |

Algunas te piden que confirmes primero. Fuera de la red de la unidad pasan por un Cora Max del acuario, como se explica en [Red Sea ReefBeat](#red-sea).

## Alertas de dosificadoras {#doser-alerts}

Un DŌS y una ReefDose guardan sus alertas en su propia página. La pestaña **Reglas** de [Umbrales de alerta](/help/mobile-alerts) tiene una fila por dosificadora que la abre, y el botón **Abrir dosificadora** de una alerta de dosificadora también te trae aquí.

En la página de un DŌS, toca **Alertas** en el menú de tres puntos. La hoja lista todos los cabezales, y para cada uno puedes fijar:

- *[cabezal] · días restantes*, por ejemplo *Yodo · días restantes*: recibes una alerta por debajo de esos días de suministro
- *[cabezal] · restante*: recibes una alerta cuando queda menos de esa cantidad en el recipiente
- **Espacio restante en el recipiente de residuos**, para un cabezal que saca agua vieja: recibes una alerta cuando el recipiente de residuos se está llenando
- **Alertas de dosis omitida**: un interruptor que te avisa cuando el cabezal se salta una dosis programada

Cada umbral tiene su propio interruptor, así que puedes desactivar uno y conservar su valor. Toca **Guardar** cuando termines.

En la página de una ReefDose, toca **Alertas** en el menú de tres puntos. Cada cabezal tiene su propio umbral de días restantes y su interruptor.

Los valores predeterminados y otros consumibles están en [Consumibles](/help/mobile-consumables).

## Bombas Jecod / Jebao {#jecod}

La página de la bomba muestra el patrón de olas (modo) y la intensidad actuales, y puedes cambiar los dos. Todas las páginas de bombas de circulación en Cora Mobile (Jecod y Hydor) tienen la misma organización: el estado en la fila del título, junto al nombre de la bomba, luego la tarjeta superior con el interruptor y **Alimentación**, y luego un selector con **Manual** y **Horario** y una tarjeta para cada uno. El selector marca el que está en marcha con *· en marcha*, y la página se abre en él.

Todo cambio en el horario pasa por el editor del horario, y no se envía nada hasta que tocas **Aplicar** allí. Crear un horario diario, y copiarlo desde otras bombas o a ellas, guardarlo o compartirlo, se explica en [Programar equipos](/help/mobile-schedules).

Si la bomba forma parte de un grupo, la página muestra su papel, como **Lidera el grupo**, **Sigue: en sincronía** o **Sigue: alternando**.

### Pausa de alimentación {#jecod-feeding}

Empieza una pausa de alimentación desde **Alimentación** en la página de la bomba: toca **5**, **10**, **15** o **30** min. Algunas bombas terminan la pausa por sí mismas, y la página dice *La bomba termina esto por sí misma.*

:::warning Deja abierta la página de la bomba durante una pausa de alimentación
Algunas bombas no terminan una alimentación por sí mismas, y la página lo indica. En esas, y en cualquier bomba con horario, Cora Mobile devuelve el patrón de olas y el horario solo mientras la página de la bomba sigue abierta. Si sales de la página, la bomba se queda parada en modo alimentación, o fuera de su horario, hasta que la vuelvas a cambiar o toques **Horario**.
:::

Si tu hogar tiene un Cora Max, él termina la alimentación y devuelve la bomba a su programa cuando acaba el tiempo, incluso con Cora Mobile cerrado. La advertencia de arriba solo importa entonces cuando no hay un Cora Max.

Una bomba Bluetooth tiene que estar al alcance de tu teléfono para empezar una alimentación, y una bomba de red tiene que estar en tu red.

### Comprobaciones de fallos {#jecod-fault-checks}

**Comprobaciones de fallos** fija cada cuánto vuelve a leer Cora la bomba para poder avisarte de un fallo, como una bomba atascada o una que funciona en seco. Si lo pones en desactivado, esos avisos se detienen para esa bomba. Las comprobaciones de fallos necesitan un Cora Max en el acuario. Tu elección se guarda y las comprobaciones empiezan cuando se añade uno. **Usar esto para todas las bombas de este acuario** copia el ajuste a todas ellas.

### Funcionar en oposición a otra bomba {#jecod-anti-sync}

En el editor del horario, **Anti-sync desde** carga el día de otra bomba Jecod del mismo acuario en el editor de esta bomba, con cada velocidad invertida: el 30 % de allí pasa a ser 70 % aquí. Los periodos de parada y de alimentación se quedan como están. Elige la otra bomba en **¿En oposición a qué bomba?** No se envía nada a esta bomba hasta que toques **Aplicar**. Si ninguna otra bomba Jecod del acuario tiene un horario, Cora dice *Ninguna otra bomba Jecod de este acuario tiene un horario que invertir.*

Una dosificadora Jecod abre una página que muestra el plan de cada cabezal, solo para leer, y una tarjeta **Consumo**: **Usar la dosificadora para el consumo** es un solo interruptor para la dosificadora, y cada cabezal tiene su propio producto en **Cuenta como**. Reef Buddy cuenta el volumen diario del horario de un cabezal mientras su programa está activo y dosifica cada día. Consulta [Consumo](/help/mobile-dosing#consumption).

## AquaWiz {#aquawiz}

La tarjeta de AquaWiz muestra tus lecturas de alcalinidad, y el pH si tu unidad lo informa. Cora no puede controlar un AquaWiz, así que cambia sus ajustes en la app de AquaWiz.

En **Controlador**, en la página del dispositivo, Cora muestra lo que informa el controlador, cada línea solo si la informa:

- el KH objetivo;
- cuánto suplemento de alcalinidad queda, con el nivel de aviso que fijaste en el controlador (por ejemplo *bajo a 100 mL*);
- cuántos mL hacen falta para 1 dKH (por ejemplo *48 mL por dosis de dKH*);
- la dosis máxima por medición (*Hasta 20 mL por medición*);
- la versión del firmware.

Debajo de las lecturas, la tarjeta dice cuándo se midió la última (por ejemplo *Medido 14:00*) y de dónde viene: **Cada hora desde tu Cora Max** o **Desde la nube de AquaWiz, cada 12 horas**. También muestra el **cambio de pH**. Al abrir la página se pide una lectura nueva, y **Leer ahora** la pide otra vez, como máximo cada 15 minutos. Si una lectura no ha cambiado, es normal: la unidad solo mide de vez en cuando.

La tarjeta también muestra la bomba y la sonda de pH, y Cora te avisa cuando la bomba informa de un fallo, o la sonda de pH ha fallado o está cerca del final de su vida. Esto vale para cualquier AquaWiz, con o sin Cora Max. Cuando un Cora Max lee la unidad cada hora, la tarjeta muestra además el nivel de la caja de agua, y Cora te avisa cuando se queda bajo o alto más de una hora.

Si tu unidad sigue su recipiente, Cora te avisa cuando el suplemento se está acabando, en el nivel de aviso que fijaste en el controlador. Aún puedes cambiarlo desde su regla en [Umbrales de alerta](/help/mobile-alerts), y tu cambio se conserva.

Una regla o escena puede pedir una lectura nueva con el paso **Leer el AquaWiz ahora**. Lee como máximo una vez cada 15 minutos por AquaWiz, y una regla que se ejecute antes omite la lectura.


## EcoTech, GNC, ATI, Inkbird, Hydor y cámaras {#ecotech-inkbird-cameras}

Tienen sus propias páginas:

- Luces EcoTech Radion y dosificadoras Versa: [Luces y dosificadoras EcoTech](/help/mobile-ecotech)
- Luces GNC (BluRay X): [Luces GNC](/help/mobile-gnc)
- Luces ATI Straton X: [Luces ATI Straton X](/help/mobile-straton)
- Bombas de circulación Hydor Koralia Wi-Fi: [Bombas Hydor Koralia Wi-Fi](/help/mobile-hydor)
- Los monitores de aire de habitación Inkbird solo informan de lecturas, así que no hay nada que controlar: [Conectar tus equipos](/help/mobile-connections#inkbird-room-air-monitor)
- Cámaras y vigilancia del skimmer: [Cámaras y vigilancia del skimmer](/help/mobile-cameras)


## Qué pasa después de cambiar algo {#what-happens-after-you-change-something}

Cada cambio queda registrado en el [Registro de actividad](/help/mobile-activity), con la superficie desde la que se hizo. Si un dispositivo no acepta un cambio, también queda registrado ahí.

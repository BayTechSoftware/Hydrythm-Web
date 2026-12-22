---
title: Controlar equipos desde Cora Max
description: Las páginas de dispositivo en Cora Max para Neptune Apex, Trident y DŌS, Red Sea ReefBeat, Jecod y AquaWiz, marca a marca.
section: Cora Max
reviewed: 2026-12-22
order: 6
group: Equipment
twin: mobile-device-control
---

Esta página explica qué puedes ver y hacer en la página de cada dispositivo en Cora Max, marca a marca. Cora Max llega a los mismos equipos que tu teléfono. Abre la página de un dispositivo desde el icono de dispositivos de la barra superior, desde **Ajustes → Dispositivos** o tocando la tarjeta de un dispositivo en el panel.

![La página de un Apex en Cora Max con sus botones de alimentación y sus tomas](img/max-device-control.webp "Feed A a D y Cancelar, y después las tomas, organizadas para una pantalla de pared.")

:::warning Estos controles actúan sobre equipos en funcionamiento
No hay vista previa ni deshacer. Una orden sale en cuanto tocas, pero enviarla no significa que esté hecha. Vuelve como **Confirmado**, **Sin confirmar**, **Rechazado** o **Sin cambios**, y puedes ver cuál en el [Registro de actividad](/help/max-activity).
:::

Los equipos se añaden en Cora Max (**Añadir dispositivo** en **Ajustes → Dispositivos**) o en tu teléfono. Moverlos a otro acuario y quitarlos se hace en tu teléfono. Cora Max los muestra en cuanto tu cuenta los tiene. Consulta [Añadir y quitar dispositivos](/help/max-devices#adding-and-removing-devices) y [Conectar tus equipos](/help/mobile-connections).

## Qué tiene página {#what-has-a-page}

| Dispositivo | Muestra |
|---|---|
| **Neptune Apex** | Sondas y tomas, y puedes cambiar cada toma |
| **Trident** | El estado de la prueba, los niveles de reactivo y de residuos, y un botón para empezar una prueba |
| **DŌS**, incluido el DŌS QD | La dosificación, el horario, la autonomía y el volumen del recipiente de cada cabezal (con pausa, llenado, dosificar ahora y una medición única de veinte segundos) |
| **Red Sea ReefBeat** | Lo que tenga la unidad: cabezales de dosificación, depósito, días de rollo, modo de las bombas |
| **Jecod** | El modo y la intensidad de la bomba, y su programa diario |
| **AquaWiz** | Sus lecturas y la bomba, **Leer ahora** y el interruptor **Leer también su pH** |

La mayoría de las páginas de dispositivo tienen arriba a la derecha un menú de tres puntos con **Renombrar**, **Alertas**, **Ajustes**, **Mover a otro acuario** y **Quitar**, y muestran solo lo que admite el dispositivo. La página del Apex no tiene ninguno. En las luces, elige una luz o un grupo antes de **Renombrar**. El nombre nuevo también aparece en tu teléfono. Más información en [Dispositivos y estado de los dispositivos](/help/max-devices).

## Cuando no hay internet {#internet-down}

Este Cora Max conmuta algunos equipos directamente por tu red doméstica, por ejemplo tus tomas de Neptune Apex en el Cora Max del acuario. Ahí un toque puede seguir funcionando aunque no tengas internet. Las órdenes desde tu teléfono, las escenas, las automatizaciones y las órdenes desde un segundo Cora Max pasan por Cora Cloud, así que necesitan internet.

## En curso {#running-now}

Mientras algo está en marcha, en la cabecera aparece una píldora **En curso**: un modo de alimentación, una escena temporizada, una dosis, la descarga de una actualización o una calibración. Tócala para abrir una tarjeta con una fila por cada tarea en marcha y su reloj. Una fila tiene un botón **Detener** donde Cora sabe detener ese tipo de tarea, y un botón que abre la página del dispositivo. Al tocar **Detener** pasa a **Detenido**, o a **Sin confirmar** en naranja si el dispositivo no lo confirmó. Una alimentación iniciada fuera de Cora no aparece.

## Neptune Apex {#neptune-apex}

La página del Apex lista tus sondas y tomas, con tus ciclos de alimentación arriba. Cada toma cambia entre **Auto**, **Apagado** y **Encendido**, y las tomas con candado te piden que confirmes. Cómo funcionan los tres estados y el modo alimentación se explica en [Tomas y controles](/help/max-controls).

También puedes llegar a las tomas desde el cajón **Alimentación y tomas**, que abres deslizando hacia arriba desde la parte de abajo del panel. Lista las tomas activadas para este panel (o todas, si no has elegido ninguna).

Un Apex grande con varios módulos muestra todas sus tomas y sondas. Los cabezales DŌS nunca aparecen en la lista de tomas, así que no puedes encender uno ahí y dejarlo funcionando. Dosifica desde la página del propio cabezal.

La hoja de un enchufe también tiene **Apagar 30 min**. Apaga el enchufe al instante, y Cora lo vuelve a encender cuando se acaba el tiempo. Elige 1, 5, 10, 15, 20, 30, 45, 60, 90 o 120 minutos con **Más corto** y **Más largo**. Cora dice *Apagado. Cora lo enciende de nuevo en 30 min.* Si no pudo poner el temporizador, o si no hay ningún Cora Max en línea que pueda volver a encender el enchufe, lo dice, y lo enciendes tú. El botón no se ofrece cuando el enchufe ya está apagado, y cualquier orden posterior al enchufe cancela el temporizador.

Si en la dirección de tu acuario responde otro Neptune Apex, con otro número de serie, Cora Max muestra una tarjeta que dice **Aquí responde otro Neptune Apex**. Si cambiaste o restableciste tu Apex, toca **Este es mi nuevo Neptune Apex** y luego **Usarlo** en la ventana **¿Usar este Neptune Apex?**: *Cora usará el nuevo Neptune Apex desde la próxima lectura.* Si no, toca **Seguir buscando**.

### Trident {#trident}

La página del Trident muestra el estado de la prueba y los niveles de reactivo y de residuos. Desde aquí puedes empezar una prueba, y fijar una alerta de reposición con **Alertas** en el menú de tres puntos de la página.

## Cabezales DŌS {#dos-heads}

Tienes que medir un cabezal DŌS una vez antes de que Cora dosifique con él a mano. **Medir para dosificar** hace funcionar el cabezal veinte segundos dentro de un recipiente medidor, y tú introduces cuánto salió. Cora guarda una medición por cabezal y usa la más reciente, la haya tomado el Cora Max que sea. La página del cabezal muestra dónde y cuándo se midió.

Después de una dosis manual, un cabezal que tenías en Off en Apex Fusion se queda en Off. Cualquier otro cabezal vuelve a Auto.

Un DŌS no tiene sensor de nivel y sigue dosificando con el recipiente vacío. Fija una alerta de reposición con **Alertas** en el menú de tres puntos de la página del DŌS. Más información en [Alertas de dosificadoras](/help/mobile-device-control#doser-alerts).

El botón **Consumo** de la parte superior de la página del DŌS abre **Usar la dosificadora para el consumo**, un solo interruptor para todo el DŌS, y el producto **Cuenta como** de cada cabezal, igual que en tu teléfono. Consulta [Consumo](/help/mobile-dosing#consumption).

### Si un cabezal podría seguir dosificando {#dos-held-head}

Tras una dosis manual, Cora Max detiene el cabezal y comprueba que se haya detenido. Si no puede confirmarlo, un aviso rojo lo dice: *Cora no pudo confirmar que Yodo se detuviera tras una dosis manual, así que puede que siga dosificando. Abre Apex Fusion ahora y vuelve a poner el cabezal en Auto. Cora sigue intentando detenerlo.* También recibes una sola notificación crítica, *Yodo: puede que siga dosificando*, y tu teléfono muestra el mismo aviso. Abre Apex Fusion y vuelve a poner el cabezal en Auto. Cuando ya no esté en Manual On, borra el aviso con el botón del aviso y confirma **¿Borrar el aviso de Yodo?** Cora deja entonces de intentarlo, y no se envía nada al Apex.

### Para qué se usa un cabezal {#what-a-head-is-used-for}

En la hoja de ajustes de un cabezal (**Ajustes** en el menú de tres puntos) puedes fijar su tipo de uso en **Usado para**. Las opciones son **Suplemento**, **Cambio de agua: entrada de agua salada nueva**, **Cambio de agua: salida de agua vieja**, **Agua de kalk**, **Reactor de calcio**, **Alimento** o **Reposición**, y **Otro**. El tipo de uso cambia dos cosas.

- El tamaño del recipiente que puede seguir. Todos los tipos de uso pueden seguir un recipiente de hasta 1.000 litros. Por encima del contador propio del Apex de 150 litros, Cora sigue el volumen por su cuenta, y restablece el contador del Apex cada 100 litros.
- Si puede dar una dosis grande a mano. Los cabezales de Suplemento y Alimento mantienen el tope actual, pequeño y prudente. Todos los demás tipos de uso pueden tener su propio límite de **Dosis manual más grande**, hasta un tope máximo de 10 litros, y su propio **Límite diario para automatizaciones y el asistente**.

Puedes vincular una pareja de cambio de agua (entrada de agua salada nueva, salida de agua vieja) como **Cabezal emparejado** y fijar una cantidad en **Aviso de balance por encima de**. Si los totales del día de los dos cabezales se separan más que eso, Cora te avisa. Una pareja desequilibrada suele significar que uno de los lados no bombea como debería.


## Red Sea ReefBeat {#red-sea}

Cada unidad Red Sea tiene una página adaptada a lo que hace: los cabezales y recipientes de ReefDose, el depósito de ReefATO+, los días de rollo de ReefMat y las velocidades de las bombas ReefRun. Las alertas de suministro de los cabezales ReefDose, el depósito de ReefATO+ y el rollo de ReefMat se fijan con **Alertas** en el menú de tres puntos de la página de la unidad. En la página de una ReefDose, el botón **Dosificación** contiene **Cola de dosificación**.

En la página de un ReefDose también puedes fijar aquí **Usar la dosificadora para el consumo** y el producto **Cuenta como** de cada cabezal, igual que en tu teléfono. Cora Max lista los productos integrados; un producto personalizado creado en tu teléfono aparece como **Producto personalizado**. Consulta [Consumo](/help/mobile-dosing#consumption).

Si una unidad Red Sea se detiene sola, su página te dice qué pasa y pone la solución justo al lado. Es **Reanudar**, **Borrar emergencia**, **Sensor limpiado**, **Ya cargué un rollo nuevo** o **Restablecer** para un cabezal de dosificación.

### Dosis diaria máxima {#reefdose-max-daily}

Cada cabezal tiene una **Dosis diaria máxima**, de 300 mL al día para empezar. Limita lo que pueden dosificar en un día las automatizaciones, el Asistente, la voz y la dosis diaria que fijes. Toca la casilla **Dosis diaria máxima**, escribe los mL por día (más de 0, hasta 10.000) y guarda, o toca **Usar el valor predeterminado**. Por encima del límite Cora dice *40 mL supera la dosis diaria máxima de 30 mL de este cabezal. Sube primero la dosis diaria máxima en los ajustes de este cabezal.* Un Neptune DŌS conserva su propio **Límite diario para automatizaciones y el asistente**, de 10 mL para empezar.

### Relleno temporizado {#reefato-timed}

Junto a **Iniciar reposición** y **Detener reposición** hay una reposición temporizada. Elige de 1 a 60 segundos (10 para empezar) y toca **Rellenar 10 segundos**. Cora pregunta **¿Iniciar un relleno temporizado?**: *El agua de ósmosis entra en el acuario durante 10 segundos y luego Cora Max para la bomba.* Después dice *Rellenando durante 10 segundos. Cora Max para la bomba cuando se acaba el tiempo.* Un relleno temporizado siempre pasa por el Cora Max del acuario y por internet, así que tiene que haber uno en línea. Si no lo hay, Cora dice *El relleno temporizado pasa por internet y Cora no pudo conectarse. No se inició nada.* Mientras uno está en marcha, un segundo dice *Ya hay un relleno temporizado en marcha en este ReefATO+. No se inició nada nuevo.* La actividad muestra **Relleno temporizado**.

La página también lista cada lectura que informa la unidad, y cada una se puede usar en una regla. La lectura bruta de fuga se llama **Valor bruto del sensor de fugas del ATO** y no se trata como un sensor de fugas.



## Jecod {#jecod}

La página de Jecod muestra el modo y la intensidad de la bomba, y puedes cambiar los dos. Todas las páginas de bombas de circulación en Cora Max (Jecod) tienen la misma organización: el estado de la bomba en la fila del título, junto a su nombre, luego una barra superior con el interruptor y **Alimentación**, y luego dos tarjetas, **Manual** y **Horario**.

En una bomba Jecod, la barra superior tiene el interruptor, el patrón que se ejecuta ahora y **Alimentación** con cuatro botones: **5**, **10**, **15** y **30** min. Toca uno para pausar la bomba ese tiempo. Debajo de la barra están las dos tarjetas:

- **Manual**: toca un ajuste para ejecutarlo todo el día.
- **Horario**: el gráfico del día y la lista de planes, con **ahora** en el actual. **Editar** abre el editor y el menú ⋮ tiene **Copiar horario a…**, **Guardar horario como…**, **Horarios guardados…** y **Copiar de…**.

La tarjeta en marcha tiene un contorno y una etiqueta **En marcha**. Una bomba Jecod no tiene el botón **Terminar alimentación**. Toda bomba Jecod que puede pausarse para alimentar muestra los botones de **5**, **10**, **15** y **30** min. En una Jecod Pro, la tarjeta Alimentación de los patrones de ola hace lo mismo, durante 10 minutos. Por un Cora Max lejos del acuario, una bomba Jecod solo alimenta 10 minutos. Una bomba que ahora no puede alimentar muestra el motivo en una línea corta bajo los botones, y una pulsación larga muestra la frase completa. Una alimentación iniciada desde el teléfono también la termina Cora Max: cuando acaba el tiempo, la bomba vuelve a su programa.

Puedes crear horarios diarios de bombas Jecod en la pantalla de pared igual que en tu teléfono. El editor es el mismo, con un gráfico del día, una lista de periodos y una fila de acciones. Los planes de la tarjeta Horario son solo de lectura: todo cambio en el horario pasa por el editor, y no se envía nada hasta que tocas **Guardar en la bomba** allí. Un horario elegido en **Horarios guardados…** o **Copiar de…** se abre en el editor de la misma forma. Si cierras el editor con cambios sin guardar, primero te pregunta. Más información en [Programar equipos](/help/mobile-schedules).

### Copiar un horario {#copying-a-schedule}

**Copiar de…** toma el horario de otra bomba de circulación de cualquier acuario que atienda este Cora Max. Cada plan recibe el modo más parecido que tenga esta bomba, las velocidades se ajustan a lo que puede dar, y **Qué cambia en esta bomba** muestra cada cambio. **Cargar en el editor** pone la copia en el editor de esta bomba. No se envía nada hasta que tocas **Guardar en la bomba** allí. Una bomba cuyo horario Cora aún no ha leído aparece en gris, con el motivo.

**Copiar horario a…** pasa este día a otras bombas de cualquier acuario que atiende este Cora Max, cada una con el formato *Acuario · Bomba*. Marca las bombas y toca **Revisar**. Todavía no se envía nada. **Revisar copias** muestra cada bomba con su estado, **Sin guardar**, **Guardado en la bomba** o **Error** con el motivo, y cuántos cambios recibe. **Abrir editor** abre el editor propio de esa bomba con el día copiado, y solo su propio guardado lo envía, y solo a esa bomba. Si un guardado falla, el borrador se conserva para que puedas intentarlo de nuevo. Si sales con bombas sin guardar, Cora pregunta primero *¿Descartar las copias sin guardar?*

### Funcionar en oposición a otra bomba {#jecod-anti-sync}

En el editor del horario, **Anti-sync desde** carga el día de otra bomba Jecod del mismo acuario en el editor de esta bomba, con cada velocidad invertida: el 30 % de allí pasa a ser 70 % aquí. Los periodos de parada y de alimentación se quedan como están. Elige la otra bomba en **¿En oposición a qué bomba?** No se envía nada a esta bomba hasta que toques **Guardar en la bomba**. Si ninguna otra bomba Jecod del acuario tiene un horario, Cora dice *Ninguna otra bomba Jecod de este acuario tiene un horario que invertir.*


## AquaWiz {#aquawiz}

Un AquaWiz KH Controller tiene página propia en Cora Max. Ábrela desde su fila en **Dispositivos**. **Leer ahora** pide al controlador una lectura nueva, como máximo una vez cada 15 minutos por controlador. Cora dice *Actualizado*, o *Actualizado hace poco, la próxima actualización estará disponible a las 14:20*, o *No se pudo conectar con AquaWiz. Inténtalo de nuevo en un momento.* El interruptor **Leer también su pH** añade la sonda de pH del controlador junto a tus otras fuentes de pH. Puedes renombrarlo desde su fila en **Dispositivos**. Añádelo con **Añadir dispositivo → AquaWiz** o en el teléfono. Consulta [Conectar tus equipos](/help/mobile-connections). Una regla o escena también puede leerlo, con el paso **Leer el AquaWiz ahora**.

### Lectura cada hora desde Cora Max {#aquawiz-hourly}

AquaWiz solo deja que Cora lea su nube cada 12 horas. Para mantener la alcalinidad al día, el Cora Max principal del acuario también lee el controlador directamente, una vez por hora, diez minutos antes de cada hora en punto:

- Se conecta unos segundos al Wi-Fi propio del controlador, lee el último resultado y vuelve enseguida a tu Wi-Fi de casa. El Cora Max queda sin conexión unos 4 segundos.
- La contraseña de tu Wi-Fi de casa nunca se guarda ni se envía a ningún sitio por esto.
- Solo lo hace el Cora Max principal del acuario. Un segundo Cora Max en el mismo acuario no.
- Espera mientras el Cora Max está ocupado (hablando contigo, actualizándose, emparejándose o cambiando de Wi-Fi) y lo intenta de nuevo cada uno o dos minutos hasta el final de esa hora. Después espera a la hora siguiente.
- El controlador debe estar al alcance del Wi-Fi del Cora Max, y su firmware debe ofrecer acceso local. Si fallan dos lecturas seguidas, el Cora Max deja de intentarlo el resto del día y la lectura de la nube cada 12 horas continúa.

Una lectura de Cora Max muestra **Cada hora desde tu Cora Max** en la tarjeta de AquaWiz del teléfono. También trae los avisos del nivel de la caja de agua descritos en [Alertas](/help/mobile-alerts#equipment-faults). Los avisos de bomba y sonda de pH no necesitan un Cora Max.


## Si el Bluetooth deja de funcionar {#bluetooth-stopped}

Cora Max lee luces, bombas y sensores por Bluetooth. Si su Bluetooth se detiene y solo un reinicio lo recupera, aparece una tarjeta sobre la pantalla: **El Bluetooth dejó de funcionar**, con **Reiniciar ahora** y **Más tarde**. Los pasos están en [Cora Max dice "El Bluetooth dejó de funcionar"](/help/troubleshooting#bluetooth-stopped-working).

## Consumibles {#consumables}

Los umbrales de reposición (reactivo, recipientes, depósitos) se fijan aquí en la propia página del dispositivo, igual que en tu teléfono. Más información en [Consumibles](/help/mobile-consumables).

## Anotar y calcular junto al acuario {#logging-and-calculating-at-the-tank}

Hay dos cosas que a menudo son más fáciles en la pantalla de pared que en un teléfono.

- **Registrar parámetros** te deja escribir resultados de pruebas con el teclado en pantalla. Está en el menú del acuario.
- **Calculadora de dosis** calcula una corrección a partir del volumen del acuario y la concentración de tus productos. Ábrela desde la página de un parámetro. Usa el mismo volumen y las mismas concentraciones que tu teléfono, así que una dosis calculada aquí coincide con una calculada allí. Más información en [Dosificación](/help/mobile-dosing).

## En un segundo Cora Max {#on-a-second-cora-max}

Cuando más de un Cora Max muestra un acuario, uno de ellos lee los equipos de ese acuario. Las páginas de dispositivo lo llaman el Cora Max del acuario. Los demás también pueden abrir las páginas de dispositivo, y una etiqueta de estado que dice **Nube** significa que estás en uno de ellos. Muestran lo que leyó por última vez el Cora Max del acuario y hace cuánto. Cada orden pasa por Cora Cloud hasta el Cora Max del acuario, que la ejecuta.

Algunas cosas solo funcionan en el Cora Max del acuario.

- **Medir para dosificar** y **Volver a medir** solo aparecen ahí. Cuando un cabezal está medido, **Dosificar ahora** funciona desde cualquier Cora Max.
- Puedes cambiar un horario de Jecod desde otro Cora Max solo si el Cora Max del acuario ha leído la bomba en la última hora, y nunca en una bomba que solo se comunica por Bluetooth. Un **Guardar en la bomba** desde ahí envía como mucho 12 cambios, así que envía una edición más grande por partes.

## Qué se cambió, y qué lo cambió {#what-was-changed-and-by-what}

Cada acción queda registrada junto con lo que la provocó. Más información en [Registro de actividad en Cora Max](/help/max-activity).

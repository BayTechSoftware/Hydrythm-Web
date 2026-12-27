---
title: Controlar equipos desde Cora Max
description: Las páginas de dispositivo en Cora Max para Neptune Apex, Trident y DŌS, Red Sea ReefBeat, Jecod y AquaWiz, marca a marca.
section: Cora Max
reviewed: 2026-12-27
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
| **EcoTech** | Luces Radion y dosificadoras Versa, cada una con su propia página. Las órdenes a Versa todavía no se han probado en hardware real |
| **GNC** | La temperatura y los colores de una luz BluRay X, **Tormenta**, **Atenuación**, **Foto**, **Peces** y **Colores**, el brillo y, con una cuenta GNC vinculada, sus programas, que puedes editar. Se abre desde su fila en **Dispositivos** o desde su tarjeta del panel |
| **ATI** | Una luz ATI Straton X: el horario de hoy, los seis canales, el brillo, **Editar horario**, **Horarios**, **Atenuación**, **Foto**, **Peces** y **Colores**. Se abre desde la página Lights |
| **Inkbird** | Lecturas del aire de la habitación, solo lectura |
| **Hydor** | El encendido de una bomba Koralia Wi-Fi, la pausa de alimentación, el ajuste **Manual** y el horario diario |
| **Cámara** | Una imagen de tu cámara, como tarjeta en el panel o en su propia página, con la vigilancia del skimmer |


La mayoría de las páginas de dispositivo tienen arriba a la derecha un menú de tres puntos con **Renombrar**, **Alertas**, **Ajustes**, **Mover a otro acuario** y **Quitar**, y muestran solo lo que admite el dispositivo. La página del Apex no tiene ninguno. En las luces, elige una luz o un grupo antes de **Renombrar**. El nombre nuevo también aparece en tu teléfono. Más información en [Dispositivos y estado de los dispositivos](/help/max-devices).

## Cuando no hay internet {#internet-down}

Este Cora Max conmuta algunos equipos directamente por tu red doméstica, por ejemplo tus tomas de Neptune Apex en el Cora Max del acuario. Ahí un toque puede seguir funcionando aunque no tengas internet. Las órdenes desde tu teléfono, las escenas, las automatizaciones y las órdenes desde un segundo Cora Max pasan por Cora Cloud, así que necesitan internet.
Lo mismo vale para las tomas Meross en el Cora Max que las gestiona.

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

En la página de un ReefDose también puedes fijar aquí **Usar la dosificadora para el consumo** y el producto **Cuenta como** de cada cabezal, igual que en tu teléfono. Cora Max lista los productos integrados; un producto personalizado creado en tu teléfono aparece como **Producto personalizado**. Consulta [Consumo](/help/mobile-dosing#consumption). Debajo de los cabezales, **En la biblioteca de suplementos** muestra qué aporta el producto de un cabezal y abre su página. Hace falta un producto en **Cuenta como** o un nombre de cabezal que Cora conozca.

Si una unidad Red Sea se detiene sola, su página te dice qué pasa y pone la solución justo al lado. Es **Reanudar**, **Borrar emergencia**, **Sensor limpiado**, **Ya cargué un rollo nuevo** o **Restablecer** para un cabezal de dosificación.

### Dosis diaria máxima {#reefdose-max-daily}

Cada cabezal tiene una **Dosis diaria máxima**, de 300 mL al día para empezar. Limita lo que pueden dosificar en un día las automatizaciones, el Asistente, la voz y la dosis diaria que fijes. Toca la casilla **Dosis diaria máxima**, escribe los mL por día (más de 0, hasta 10.000) y guarda, o toca **Usar el valor predeterminado**. Por encima del límite Cora dice *40 mL supera la dosis diaria máxima de 30 mL de este cabezal. Sube primero la dosis diaria máxima en los ajustes de este cabezal.* Los demás dosificadores comparten este ajuste. Un Versa empieza en 500 mL. Un Neptune DŌS conserva su propio **Límite diario para automatizaciones y el asistente**, de 10 mL para empezar.

### Relleno temporizado {#reefato-timed}

Junto a **Iniciar reposición** y **Detener reposición** hay una reposición temporizada. Elige de 1 a 60 segundos (10 para empezar) y toca **Rellenar 10 segundos**. Cora pregunta **¿Iniciar un relleno temporizado?**: *El agua de ósmosis entra en el acuario durante 10 segundos y luego Cora Max para la bomba.* Después dice *Rellenando durante 10 segundos. Cora Max para la bomba cuando se acaba el tiempo.* Un relleno temporizado siempre pasa por el Cora Max del acuario y por internet, así que tiene que haber uno en línea. Si no lo hay, Cora dice *El relleno temporizado pasa por internet y Cora no pudo conectarse. No se inició nada.* Mientras uno está en marcha, un segundo dice *Ya hay un relleno temporizado en marcha en este ReefATO+. No se inició nada nuevo.* La actividad muestra **Relleno temporizado**.

La página también lista cada lectura que informa la unidad, y cada una se puede usar en una regla. La lectura bruta de fuga se llama **Valor bruto del sensor de fugas del ATO** y no se trata como un sensor de fugas.



## Jecod {#jecod}

La página de Jecod muestra el modo y la intensidad de la bomba, y puedes cambiar los dos. Todas las páginas de bombas de circulación en Cora Max (Jecod y Hydor) tienen la misma organización: el estado de la bomba en la fila del título, junto a su nombre, luego una barra superior con el interruptor y **Alimentación**, y luego dos tarjetas, **Manual** y **Horario**.

En una bomba Jecod, la barra superior tiene el interruptor, el patrón que se ejecuta ahora y **Alimentación** con cuatro botones: **5**, **10**, **15** y **30** min. Toca uno para pausar la bomba ese tiempo. Debajo de la barra están las dos tarjetas:

- **Manual**: toca un ajuste para ejecutarlo todo el día.
- **Horario**: el gráfico del día y la lista de planes, con **ahora** en el actual. **Editar** abre el editor y el menú ⋮ tiene **Copiar horario a…**, **Guardar horario como…**, **Horarios guardados…** y **Copiar de…**.

La tarjeta en marcha tiene un contorno y una etiqueta **En marcha**. Una bomba Jecod no tiene el botón **Terminar alimentación**. Toda bomba Jecod que puede pausarse para alimentar muestra los botones de **5**, **10**, **15** y **30** min. En una Jecod Pro, la tarjeta Alimentación de los patrones de ola hace lo mismo, durante 10 minutos. Por un Cora Max lejos del acuario, una bomba Jecod solo alimenta 10 minutos. Una bomba que ahora no puede alimentar muestra el motivo en una línea corta bajo los botones, y una pulsación larga muestra la frase completa. Una alimentación iniciada desde el teléfono también la termina Cora Max: cuando acaba el tiempo, la bomba vuelve a su programa.

Puedes crear horarios diarios de bombas Jecod en la pantalla de pared igual que en tu teléfono. El editor es el mismo, con un gráfico del día, el bloque elegido y una fila de botones. Los planes de la tarjeta Horario son solo de lectura: todo cambio en el horario pasa por el editor, y no se envía nada hasta que tocas **Aplicar** allí. Un horario elegido en **Horarios guardados…** o **Copiar de…** se abre en el editor de la misma forma. Si cierras el editor con cambios sin guardar, primero te pregunta. Más información en [Programar equipos](/help/mobile-schedules).

### Copiar un horario {#copying-a-schedule}

**Copiar de…** toma el horario de otra bomba de circulación de cualquier acuario que atienda este Cora Max: una bomba Jecod o Hydor. Cada plan recibe el modo más parecido que tenga esta bomba, las velocidades se ajustan a lo que puede dar, y **Qué cambia en esta bomba** muestra cada cambio. **Cargar en el editor** pone la copia en el editor de esta bomba. No se envía nada hasta que tocas **Aplicar** allí. Una bomba cuyo horario Cora aún no ha leído aparece en gris, con el motivo.

**Copiar horario a…** pasa este día a otras bombas de cualquier acuario que atiende este Cora Max (Jecod o Hydor), cada una con el formato *Acuario · Bomba*. Marca las bombas y toca **Revisar**. Todavía no se envía nada. **Revisar copias** muestra cada bomba con su estado, **Sin guardar**, **Guardado en la bomba** o **Error** con el motivo, y cuántos cambios recibe. **Abrir editor** abre el editor propio de esa bomba con el día copiado, y solo su propio guardado lo envía, y solo a esa bomba. Si un guardado falla, el borrador se conserva para que puedas intentarlo de nuevo. Si sales con bombas sin guardar, Cora pregunta primero *¿Descartar las copias sin guardar?*

### Funcionar en oposición a otra bomba {#jecod-anti-sync}

En el editor del horario, **Anti-sync desde** carga el día de otra bomba Jecod del mismo acuario en el editor de esta bomba, con cada velocidad invertida: el 30 % de allí pasa a ser 70 % aquí. Los periodos de parada y de alimentación se quedan como están. Elige la otra bomba en **¿En oposición a qué bomba?** No se envía nada a esta bomba hasta que toques **Aplicar**. Si ninguna otra bomba Jecod del acuario tiene un horario, Cora dice *Ninguna otra bomba Jecod de este acuario tiene un horario que invertir.*

La página de una dosificadora Jecod tiene la misma tarjeta **Consumo** que tu teléfono: **Usar la dosificadora para el consumo** para la dosificadora y el producto **Cuenta como** de cada cabezal. Consulta [Consumo](/help/mobile-dosing#consumption).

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


## EcoTech, Inkbird y cámaras {#ecotech-inkbird-and-cameras}

Se añaden aquí con **Añadir dispositivo** o en tu teléfono, y un Cora Max del acuario hace la lectura.

### EcoTech {#ecotech}

Las luces Radion y las dosificadoras Versa tienen cada una su propia página. Las alertas de suministro de una Versa están en **Alertas** en el menú de tres puntos; las alertas de una Radion están en **Ajustes** de ese menú. [Luces y dosificadoras EcoTech](/help/mobile-ecotech) tiene los detalles. La pestaña **Dispositivo** de una Versa tiene la misma tarjeta **Consumo** que en tu teléfono.

**Buscar ahora** pide a este Cora Max que busque el dispositivo enseguida, con los mismos mensajes que en tu teléfono. Si dice que no oye el dispositivo, **Reiniciar Bluetooth en Cora Max y buscar de nuevo** reinicia un momento el Bluetooth de este Cora Max y busca otra vez. Eso corta un momento todos los enlaces Bluetooth de este Cora Max. Los detalles están en [Luces, bombas y dosificadores EcoTech](/help/mobile-ecotech#look-for-it-now).


### Inkbird {#inkbird}

Un monitor de aire ambiente Inkbird tiene su propia página en Cora Max. Muestra las lecturas y nada más.

### Cámaras y vigilancia del skimmer {#cameras}

Para mostrar una cámara en la pared, añade una tarjeta **Cámara** en el [editor del panel](/help/max-dashboard-editing). Toca la tarjeta para abrir la cámara a pantalla completa. Sus botones desaparecen a los pocos segundos, y un toque los hace volver.

Con la vigilancia del skimmer activada, la tarjeta de la cámara y la vista a pantalla completa muestran el nivel del vaso y su antigüedad, por ejemplo *Vaso 42 % · hace 5 min*. Se pone ámbar a 10 puntos de tu nivel de alerta y roja al alcanzarlo. En la cámara a pantalla completa, **Aviso al 80 %** (o tu nivel) abre **Aviso del vaso del skimmer**, donde fijas el nivel. Recibes una notificación cuando el vaso de verdad está en ese nivel. La etiqueta también indica en cuántas horas se espera que el vaso esté lleno, por ejemplo *Lleno en ~6 h* como tercera línea en la tarjeta pequeña. El nivel mostrado es el valor central de las últimas cinco comprobaciones, así que una imagen rara no lo mueve. Un cambio real aparece tras unas tres comprobaciones (de 30 a 45 minutos), y un vaciado solo cuenta si el vaso estaba lleno al menos al 40 %.

Cómo configurar una cámara y la vigilancia del skimmer se explica en [Cámaras y vigilancia del skimmer](/help/mobile-cameras).

## GNC {#gnc}

Agregas una luz GNC BluRay X aquí con **Añadir dispositivo → GNC** o en tu teléfono, y el Cora Max que tiene al lado la lee por Bluetooth. Mantén ese Cora Max cerca de la luz. Tormenta y Colores se ejecutan en el Cora Max que lee los equipos del acuario (el [Cora Max principal](/help/max-devices#primary-cora-max)).

**Colores** también funciona desde un segundo Cora Max del hogar. La orden pasa por la nube hasta el Cora Max que lee la luz.

Una luz GNC aparece en **Dispositivos** en Cora Max, en su propio grupo **GNC**, con una fila por luz. Toca la fila para abrir la página de la luz. También puedes ponerla en el panel: agrega una tarjeta **Luz** en el [editor del panel](/help/max-dashboard-editing) y elige la luz por su nombre. La tarjeta muestra el nombre de la luz, la temperatura de su LED más caliente o su programa, y **Tormenta** mientras hay una en marcha. Hasta la primera lectura dice **Esperando la luz GNC**. Toca la tarjeta para abrir la página de la luz.

La página Luces y las herramientas del editor de horarios funcionan igual para las luces GNC que para las luces ATI (consulta [ATI Straton X](#ati-straton-x)). Los ajustes de **Atenuación**, **Foto** y **Peces** son compartidos por todas las luces GNC del acuario.

La página muestra las temperaturas de la luz con una advertencia cuando se calienta demasiado, sus efectos y los colores que muestra ahora. Con tu cuenta GNC vinculada en el teléfono, también muestra el programa de hoy como gráfico. El anillo **Brillo** es el canal más brillante del programa, como en una luz ATI: escala todo el programa para que su canal más brillante pase a ser el valor. **100 %** es tu programa tal como lo ajustaste. Cuando lo sueltas, Cora dice *Brillo ajustado al 60 %* y ofrece **Deshacer**. La barra inferior tiene **Horario**, **Tormenta**, **Atenuación**, **Foto**, **Peces** y **Colores**. **Atenuación**, **Foto** y **Peces** preguntan cada uno cuánto tiempo (1, 5, 15, 30 o 60 minutos); después la luz vuelve a su programa. Más en [Luces GNC](/help/mobile-gnc#brightness-and-modes). En la página de luces, **Todo el acuario** aplica el anillo, **Editar horario** y **Usar este programa** a cada luz seleccionada, porque las luces de un mismo acuario GNC comparten un programa. **Salida de luz actual** muestra solo una potencia estimada, calculada a partir de los 140 W nominales de la luz, sin PAR. Antes de cada cambio de programa, Cora guarda una copia del anterior, en **Antes de cada cambio** con **Restaurar**.

En **Ajustes** del menú de tres puntos, las **Alertas** de la luz tienen dos interruptores: **La luz deja de responder** y **Alerta de sobretemperatura**.

- **Tormenta** pregunta *¿Cuánto debe durar la tormenta?* Elige 1, 5, 15, 30 o 60 minutos. El botón cuenta atrás **Detener en 10 s** y luego pasa a **Detener tormenta**. Tras detenerla, la luz vuelve a su programa en unos 10 segundos.
- **Colores** abre siete barras. Arrastra una barra y la luz la sigue en unos segundos. Los colores manuales duran hasta 30 minutos, con una cuenta atrás. Toca **Volver al horario** para terminar antes.
- **Horario** (y **Editar horario** sobre el gráfico) abre el editor del programa que ejecuta la luz ahora. Cambia los puntos y guarda: una plantilla de GNC se copia y la luz recibe la copia. **Programas** abre los programas de tu cuenta GNC, con **Usar este programa**, **Editar programa**, **Duplicar**, **Eliminar programa**, **Nuevo programa** y **Restablecer al predeterminado de GNC**. Una plantilla no se puede cambiar (*Duplica una plantilla para editarla.*). En el editor también puedes cambiar el nombre del programa y añadir una descripción. Sin una cuenta vinculada, dice *Vincula tu cuenta de GNC en el teléfono para editar el horario de esta luz.*

Una escena también puede iniciar o detener una tormenta, con el paso **Controlar una luz GNC**. También puedes pedírselo a Cora por voz: *"Inicia una tormenta en la luz del acuario durante 10 minutos."* (Cora Max 0.28.192 o más reciente). Consulta [Escenas en Cora Max](/help/max-automation) y [Hablar con Cora](/help/max-voice). Las tormentas, los colores y lo demás aparecen en el [Registro de actividad](/help/max-activity).

**Ajustes** en el menú de tres puntos de la página abre los ajustes de la luz, donde **Leer las luces cada** fija cada cuánto lee Cora Max la luz (30 minutos al principio). **Cambiar Wi-Fi** pasa la luz a otra red Wi-Fi, pero está desactivado hasta que se haya probado (*Este control está desactivado hasta que haya sido probado*). Solo está en el Cora Max principal.

Todo lo demás, incluido vincular tu cuenta GNC, quitar la luz y la alerta de sobretemperatura (aviso a 57 °C, crítica a 60 °C, con un interruptor), está en tu teléfono. Consulta [Luces GNC](/help/mobile-gnc).

## ATI Straton X {#ati-straton-x}

Agregas una luz ATI Straton X aquí con **Añadir dispositivo → ATI**, o desde el teléfono (**Dispositivos**, **Agregar**, marca **ATI**), con la app ATI Reef Pilot cerrada. El Cora Max que tiene cerca la lee y la controla por Bluetooth, así que mantén ese Cora Max cerca de la luz.

En el Cora Max la luz aparece en la página Lights junto con las luces Radion y GNC. Muestra:

- El horario de hoy como gráfico, los seis canales (**UV**, **Azul 1**, **Azul 2**, **Blanco 1**, **Blanco 2**, **Rojo**) y el anillo de **Brillo**. El **Brillo** es el canal más brillante del horario: el anillo escala todo el horario para que su canal más brillante pase a ser el valor, y los puntos que editaste se conservan.
- **Editar horario** y **Horarios**. La luz no puede informar de su propio horario, así que Cora muestra el último que envió. Antes de cada cambio de horario, Cora guarda el horario anterior en **Antes de cada cambio** (se conservan los últimos 20), así que puedes volver a él. Puedes cambiar a un horario integrado o guardar el actual con un nombre.
- **Atenuación**, **Foto** y **Peces**: modos con temporizador, de 15 minutos por defecto, tras los cuales la luz vuelve a su horario. **Colores** ajusta los seis canales durante 15 minutos.

La página Luces tiene **Todo el acuario** y cada luz. **Todo el acuario** muestra el **PAR medio** y la **Potencia total**, contando solo las luces que están en línea. Cada luz aparece una sola vez.

El editor de horarios tiene **Desplazar** (en pasos de 15 minutos), **Fin** (alarga o acorta el final de la meseta en pasos de 15 minutos) y **Cargar desde otra luz** (también entre marcas, con los canales emparejados). Un horario guardado se puede usar en todas las luces ATI del acuario, y los ajustes de **Atenuación**, **Foto** y **Peces** son compartidos por todas las luces ATI o GNC del acuario.

El PAR (a 30 cm y a 60 cm) y los vatios que se muestran son estimaciones calculadas a partir de los niveles de los canales, no medidas por la luz.

Los ajustes incluyen una tarjeta **Modos** (el **nivel de atenuación**, del 5 al 100 %, y los colores de **Foto** y **Peces**, con el botón **Restablecer**), **Ajustar reloj** (la zona horaria solo se envía cuando difiere de la del acuario), el intervalo de lectura y las alertas, todas activadas por defecto: **La luz deja de responder**, **Alerta de sobretemperatura** (cuando **LED 1**, **LED 2** o el controlador llegan a 60 °C) y **Reloj desfasado más de 5 min** (puedes ajustar los minutos de 1 a 60).

Una escena puede cambiar a un horario integrado o guardado, iniciar **Atenuación**, **Foto** o **Peces** de 1 a 60 minutos o terminarlo, o ajustar el brillo, con el paso **Controlar una luz ATI Straton X**. Cora Assistant puede leer la luz y, después de que confirmes, iniciar o detener un modo, cambiar a un horario integrado o ajustar el brillo. Las acciones aparecen en el [Registro de actividad](/help/max-activity) bajo **ATI**.

**Cambiado fuera de Cora.** Si la luz ejecuta un horario distinto de la copia de Cora, por ejemplo porque lo cambiaste en ATI Reef Pilot, Cora Max toma el horario de la luz como horario de Cora y no envía nada a la luz. La página de la luz dice "Cambiado fuera de Cora 09:07: Cora muestra ahora el horario de la luz. El anterior está en Horarios." y [Registro de actividad](/help/max-activity) muestra "El horario de la luz se cambió fuera de Cora". Cora Max espera 10 minutos tras un guardado desde Cora antes de hacerlo, porque las luces aún pueden estar pasándose el horario.

**Guardar como horario.** En el editor de horarios ATI, el icono de marcador (**Guardar como horario**) pide un nombre (hasta 60 caracteres) y guarda los puntos que estás editando como un horario en **Horarios**. Un mensaje nombra el horario guardado. No se envía nada a las luces. Un horario guardado se puede usar en todas las luces ATI del acuario.

Para guardar el horario que estás editando como un horario con nombre:

1. En la página de la luz, toca **Editar horario**.
2. Toca el icono de marcador junto a **Cargar desde otra luz**.
3. Escribe un nombre (empieza con el nombre actual del horario) y toca **Listo**.

![Guardar como horario en el editor de horarios ATI de Cora Max](img/max-ati-save-as.webp "Guardar como horario pide un nombre. No se envía nada a las luces.")

**Luz de luna.** El icono de la luna (**Luz de luna y estaciones**) de la página Luces abre la hoja **Luz de luna**. Mientras Cora no tenga un ajuste de luz de luna para el acuario, el interruptor muestra lo que ejecutan las luces, así que una luz de luna activada en ATI Reef Pilot aparece como activada. Mostrarlo no escribe nada, y un ajuste que hagas en Cora prevalece desde entonces.

Cora no empareja la luz, no la restablece, no actualiza su firmware ni cambia sus ajustes de Wi-Fi. Si no responde, asegúrate de que Reef Pilot esté cerrada en todos los teléfonos, de que la luz tenga corriente y de que el Cora Max esté dentro del alcance Bluetooth. Más en [Luces ATI Straton X](/help/mobile-straton).

## Hydor {#hydor}

Las bombas Hydor Koralia Wi-Fi se agregan aquí con **Añadir dispositivo → Hydor** o en tu teléfono, y se quitan en tu teléfono. El Cora Max principal del acuario envía cada orden a las bombas por tu Wi-Fi, así que tiene que estar en la misma red que ellas. Las bombas solo reciben órdenes y no informan de vuelta, así que la página muestra lo último que Cora envió. **Sobre esta bomba** lo explica en la propia página.

Un segundo Cora Max del acuario que no esté en el Wi-Fi de las bombas también puede controlarlas: sus órdenes pasan por Cora Cloud hasta el Cora Max del Wi-Fi de las bombas.

Abre una bomba desde **Dispositivos**, donde su fila dice, por ejemplo, *Bomba de circulación · 60%*. Para ponerla en el panel, agrega una tarjeta **Bomba de circulación** en el [editor del panel](/help/max-dashboard-editing) y elige la bomba. La tarjeta muestra el flujo y lo que ejecuta la bomba.

Su estado está en la fila del título, junto al nombre de la bomba, por ejemplo *En línea · ajustado por Cora a las 08:53*.

La página de la bomba está organizada como la de [Jecod](#jecod):

- El interruptor y el patrón que se ejecuta ahora. La tarjeta de las dos de abajo que está en marcha, **Manual** u **Horario**, tiene un contorno y una etiqueta **En marcha**.
- **Alimentación**: **5 min**, **10 min**, **15 min** o **30 min**. La bomba se detiene durante la pausa y luego Cora restaura lo que estaba haciendo. Una bomba Hydor por sí sola solo mantiene una parada unos 10 a 20 minutos, así que Cora Max la sigue enviando mientras dura la alimentación, y la bomba se queda parada toda la pausa. Mientras dura, la barra superior cuenta atrás (*Alimentación · quedan 7:42*) y muestra **Terminar alimentación**, que la termina antes.
- **Manual**: toca un modo (**Ola**, **Suave**, **Constante**, **Aleatorio** o **Noche**) y ajusta **Flujo**, **Caudal bajo** y **Período de la ola**. Cora lo guarda en la bomba como un programa de un solo tramo, porque un ajuste en vivo por sí solo vuelve al programa guardado tras unos 10 a 20 minutos. Si la bomba puede estar ejecutando un horario de la app Hydor, la primera vez que la apagas o la configuras aquí, Cora pregunta: *¿Reemplazar el horario de la app Hydor?*
- **Horario**: toca su encabezado para ponerlo en marcha. Muestra el gráfico del día y la lista de planes, con **ahora** en el actual. **Crear** o **Editar** abre el editor del horario, donde agregas hasta 48 planes en punto o a la media hora y luego tocas **Aplicar**. No se envía nada antes. Los planes no pueden solaparse. Si una parte del día no tiene plan, Cora te avisa antes de guardar, y la bomba está apagada entonces. Si cierras el editor con cambios sin guardar, primero te pregunta.
- El menú del horario: **Copiar horario a…**, **Guardar horario como…**, **Horarios guardados…** y **Copiar de…**. Un horario guardado (**Cargar en el editor**) o uno copiado se abre en el editor del horario, y solo **Aplicar** lo envía. **Copiar horario a…** y **Copiar de…** funcionan como se explica en [Copiar un horario](#copying-a-schedule). Guardar un horario en la bomba reemplaza su día completo.

Si una orden falla, un mensaje te dice por qué, por ejemplo *La bomba no ha respondido. Comprueba que esté conectada al Wi-Fi.* Más en [Bombas Hydor Koralia Wi-Fi](/help/mobile-hydor).

Bajo las tarjetas hay una nota: *Esta bomba solo recibe órdenes y no informa de vuelta. Por eso, la app de Hydor no mostrará un horario configurado aquí.* El botón **(i)**, *Cómo se comunica Cora con esta bomba*, explica por qué.


Una regleta Meross funciona igual: Cora Max la encuentra en tu red doméstica y conmuta cada enchufe como un enchufe propio. Más en [Regletas Meross en Cora Max](/help/max-meross). Cora no está afiliada a Meross.

## Grupos de luces y mapa de luz {#light-groups-and-map}

### Grupos de luces {#max-light-groups}

Un grupo de luces es un conjunto con nombre de luces del acuario, de cualquier marca, que muestra una sola tarjeta del panel. Para crear uno, agrega o edita una tarjeta **Luz** en el [editor del panel](/help/max-dashboard-editing). En la lista de luces, toca **Nuevo grupo de luces**, escribe un **Nombre del grupo** (hasta 40 caracteres), marca las **Luces de este grupo** (al menos dos, hasta 24) y toca **Guardar grupo**. Con un grupo creado por ti seleccionado en la tarjeta, **Editar grupo** lo renombra o cambia sus luces, y **Eliminar grupo** lo elimina. Eliminar un grupo no toca sus luces.

Las luces ATI Straton X que Reef Pilot agrupó aparecen como **ATI Straton X, grupo 1**, **ATI Straton X, grupo 2** y así sucesivamente. Cora las lee de las luces, así que no puedes editarlas en Cora. Si un grupo que creaste contiene exactamente las luces de un grupo ATI, solo se lista el tuyo.

Toca una tarjeta de grupo para abrir la página Luces con solo las luces del grupo, de todas las marcas en una sola página. **Todo el acuario** actúa allí sobre las luces del grupo juntas. Más en [Grupos de luces](/help/mobile-lights#light-groups).

### El mapa de luz {#max-light-map}

Toca **Mapa de luz** (un cubo) en la página Luces. El **Mapa de luz** muestra el PAR y el espectro estimados de todo el acuario. Usa el horario de cada luz a la hora mostrada, dónde cuelgan las luces y el tamaño del acuario.

- El acuario en 3D, con el PAR como nube de puntos en el agua. **3D**, **Corte a lo largo**, **Corte transversal** y **Desde arriba** fijan la vista. Un corte pasa por el punto elegido. Arrastra para girar el acuario. Para acercar usa dos dedos, la rueda del ratón o los botones + y −. **Restablecer la vista**, o un doble toque, devuelve la vista.
- Una etiqueta arriba dice **Estimación · sin calibrar**, **Estimación · posiciones de las luces supuestas** o **Calibrado el** con una fecha. **Mostrar donde el PAR es al menos** (**Todo**, **Blandos**, **LPS**, **SPS** o **Alto**) oculta los puntos por debajo de ese PAR.
- **Punto.** Toca el acuario, o mueve los controles **Desde la izquierda**, **Desde el fondo** y **Profundidad** (los botones − y + mueven un centímetro). Cora muestra allí el PAR, cuánto aporta cada luz y el espectro.
- **Reproducir el día** recorre el mapa a lo largo del día según los horarios de todas las luces, con un control para la hora.
- Si las posiciones son solo una primera estimación, lo dice la etiqueta de arriba. Fíjalas con **Posiciones de las luces**.

La barra superior tiene **Calibrar con medidor PAR** y **Posiciones de las luces**. Funcionan como en el teléfono: mira [Posiciones de las luces](/help/mobile-lights#light-layout) y [Calibrar con un medidor PAR](/help/mobile-lights#light-calibration). El espacio libre entre luces se mide entre los bordes de sus caras, no entre sus centros. En **Luces sobre este acuario**, desactiva una luz que no ilumina el acuario.

![El mapa de luz en Cora Max, con la nube de PAR y el espectro en un punto](img/max-light-map.webp "El mapa de luz a las 13:55 (Reproducir el día): el PAR en el acuario y el espectro en el punto elegido.")

![Disposición de las luces en Cora Max, con dos luces sobre el acuario y el espacio entre ellas](img/max-light-layout.webp "Fijar la posición de las luces: marca las luces que están sobre este acuario y coloca cada una. Se muestra el espacio entre sus bordes.")

![Calibrar con un medidor PAR en Cora Max](img/max-light-calibration.webp "Para cada lectura, indica dónde pusiste el sensor y qué marcó, y toca Añadir lectura.")

### Cómo leer el espectro {#max-reading-the-spectrum}

El espectro de la página de una luz y del mapa de luz se **estima a partir de los ajustes de tu luz**. No se mide nada, así que no puede mostrar un LED averiado ni una luz envejecida. Una luz para la que Cora no tiene modelo no muestra espectro.

El gráfico muestra bandas de color con nombre. Toca una banda para leer qué hace.

- **El azul real y el cian** son los mejor respaldados e impulsan el color fluorescente, junto con suficiente intensidad.
- **El violeta** hace que algunos pigmentos brillen a tu vista. No hay buena evidencia de que cambie el propio coral.
- **El verde, el ámbar y el rojo** cambian sobre todo cómo ves el acuario.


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
- Puedes cambiar un horario de Jecod desde otro Cora Max solo si el Cora Max del acuario ha leído la bomba en la última hora, y nunca en una bomba que solo se comunica por Bluetooth. Un **Aplicar** desde ahí envía como mucho 12 cambios, así que envía una edición más grande por partes.

## Qué se cambió, y qué lo cambió {#what-was-changed-and-by-what}

Cada acción queda registrada junto con lo que la provocó. Más información en [Registro de actividad en Cora Max](/help/max-activity).

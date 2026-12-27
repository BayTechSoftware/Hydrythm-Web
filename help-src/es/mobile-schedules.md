---
title: Programar equipos
description: Crea un programa diario para una bomba Jecod en el editor, cópialo desde otras bombas o a ellas, guárdalo y compártelo, y comprueba que la bomba lo ha recibido.
section: Cora Mobile
reviewed: 2026-12-23
order: 14
group: Equipment
---

Usa esta página para darle a una bomba Jecod un **programa diario**: un conjunto de periodos, cada uno con su intensidad, que se repite todos los días. Ábrela desde **Dispositivos** → toca la bomba.

Las luces y bombas de otras marcas tienen sus horarios en sus propias páginas: [EcoTech](/help/mobile-ecotech), [Hydor](/help/mobile-hydor), y ReefDose de Red Sea en [Controlar tus equipos](/help/mobile-device-control#red-sea).

![La página de una bomba Jecod en Cora Mobile con su horario](img/mobile-schedules.webp "Modo alimentación y Modo manual, lo que hace la bomba ahora mismo y después su horario con el gráfico del día.")

## Manual, u Horario {#same-all-day-or-schedule}

La página de la bomba tiene dos botones arriba, **Modo alimentación** (*10 min*) y **Modo manual** (*elige ola y velocidad*). Debajo está la tarjeta **Ahora mismo**: el interruptor, un anillo de velocidad, lo que funciona ahora, hasta cuándo, qué viene después y **Ajustar velocidad**. Luego viene la tarjeta **Horario**: un estado como **En marcha**, un botón para actualizar, **Horarios** y **Editar horario**, el gráfico del día y una casilla por cada bloque.

Una bomba funciona en uno de dos modos:

- **Manual**, con una sola intensidad constante
- **Horario**, con un horario diario dividido en periodos

Para cambiar, toca **Modo manual** y elige **Manual** o **Horario** en la parte de arriba del panel. El que está en marcha lleva *· en marcha*. Los controles de ola y velocidad están en **Manual**. Mientras funciona el modo manual, la tarjeta Horario dice **Modo manual · horario en pausa**, y allí **Volver al horario** vuelve al horario.

Mientras funciona el horario, el anillo muestra la velocidad de su bloque más fuerte, y el texto de al lado el bloque que funciona ahora. En manual, el anillo muestra la velocidad de la bomba.

**Ajustar velocidad** cambia todo el horario, también mientras funciona el modo manual. Ajustas la velocidad del bloque más fuerte y los demás bloques se escalan en la misma proporción, dentro de lo que puede dar la bomba. Toca **Aplicar** y Cora escribe el nuevo horario en la bomba.

Cora envía tu elección directamente a la bomba cuando tu teléfono está en su red. Si no lo está, se envía a través del Cora Max del acuario. Una bomba Bluetooth tiene que estar a tu alcance. Mientras no lo esté, lo que elijas aquí solo cambia lo que ves en pantalla.

Una pausa de alimentación saca la bomba de su horario durante un rato, y en tu teléfono el horario solo vuelve mientras la página de la bomba sigue abierta. Consulta [Pausa de alimentación](/help/mobile-device-control#jecod-feeding).

## El editor de horarios

Para cambiar el horario de una bomba Jecod (Jebao), abre su página y toca **Editar horario** en la tarjeta Horario. Si tocas la casilla de un bloque, el editor se abre en ese bloque.

El editor tiene estas partes.

Arriba están el botón de cerrar, **Deshacer**, **Rehacer** y el menú ⋮.

El gráfico del día muestra el día entero, de 0 a 24 horas. La altura de un bloque es su intensidad, y puedes arrastrar sus bordes.

Debajo está el bloque elegido. Pasa al anterior o al siguiente, añade uno o elimínalo, y ajusta su inicio y su fin. Más abajo eliges su ola y sus ajustes.

Toca **Aplicar** abajo para enviar el horario a la bomba. Cora escribe todo el día de una vez. Si no puede, el editor dice por qué y conserva tus cambios. Si cierras el editor antes, Cora pregunta primero *¿Descartar estos cambios?*

El menú ⋮ tiene **Copiar de otra bomba**, **Anti-sync desde**, **Copiar a otras bombas**, **Cargar…** y **Guardar como…**.


Una bomba Hydor Koralia Wi-Fi usa el mismo editor, con planes a la hora en punto o y media que se repiten cada día. La bomba Hydor solo recibe órdenes, así que su página muestra el horario que Cora envió por última vez, no lo que la bomba informa. Mira [Bombas Hydor](/help/mobile-hydor#schedule).

:::warning Aplicar escribe el horario en el propio equipo
Al tocar **Aplicar** en el editor o en **Ajustar velocidad**, el programa se envía al equipo, que lo sigue con su propio reloj. Sigue funcionando aunque Cora no pueda conectarse con él.
:::

## Copiar un programa a otras bombas {#copying-a-program-between-pumps}

Si tienes varias bombas que deben funcionar igual, crea un programa y cópialo. Puedes copiar en los dos sentidos, y no se envía nada hasta que tocas **Aplicar**.

- **Copiar de…** (en **Horarios**; en el menú ⋮ del editor es **Copiar de otra bomba**) toma el horario de otra bomba de circulación de cualquiera de tus acuarios: una bomba Jecod o Hydor. Cada periodo recibe el modo más parecido que tenga esta bomba, las velocidades se ajustan a lo que puede dar, y **Qué cambia en esta bomba** muestra cada cambio. **Cargar en el editor** pone la copia en el editor de esta bomba, donde puedes ajustarla y luego tocar **Aplicar**. Una bomba cuyo horario Cora aún no ha leído aparece en gris, con el motivo.
- **Copiar horario a…** pasa el día de esta bomba a otras bombas de cualquiera de tus acuarios (Jecod o Hydor), cada una listada como *Acuario · Bomba*. Marca las bombas y toca **Revisar**. Todavía no se envía nada. **Revisar copias** muestra cada bomba con su estado, **Sin guardar**, **Guardado en la bomba** o **Error** con el motivo, y cuántos cambios recibe. **Abrir editor** abre el editor propio de esa bomba con el día copiado, con su propio **Aplicar**, que lo envía solo a esa bomba. Si un guardado falla, el borrador se conserva para que puedas intentarlo de nuevo. Si sales con bombas sin guardar, Cora pregunta primero *¿Descartar las copias sin guardar?*

## Guardar y compartir un horario

No tienes que volver a crear un horario que ya te funciona:

- **Guardar horario como…** lo guarda con un nombre, y con **Horarios guardados…** lo recuperas más tarde: **Cargar en el editor** lo abre en el editor, y **Aplicar** lo envía. En el menú ⋮ del editor estas dos opciones son **Guardar como…** y **Cargar…**.
- **Compartir este horario** lo convierte en un código corto, y **Pegar un código de horario…** carga en el editor uno que te hayan enviado, y no se envía nada hasta que tocas **Aplicar**. Es una función de Cora Mobile. El código contiene el horario, no da acceso a tu cuenta.

## Lejos de la red de la bomba

Cuando tu teléfono no está en la red de la bomba, Cora Mobile trabaja a través del Cora Max del acuario, con algunos límites:

- En el panel de **Modo manual**, **Manual** y **Horario** cambian el modo de la bomba a través de ese Cora Max.
- Un cambio de horario que envíes solo pasa por el Cora Max si este ha conectado con la bomba en la última hora. Si no, el horario te lo indica y no puedes cambiarlo desde donde estás.
- **Copiar horario a…**, **Guardar horario como…**, **Horarios guardados…**, **Compartir este horario**, **Pegar un código de horario…** y **Copiar de…** necesitan que tu teléfono esté en la red de la bomba. Mientras tanto aparecen en gris y el menú te explica por qué.

Sin un Cora Max en el acuario, solo puedes cambiar una bomba mientras tu teléfono está en su red. Más información en [Conectar tus equipos](/help/mobile-connections#local-only).

A una bomba Bluetooth solo se llega desde un teléfono que esté cerca. Acércate para cambiarle el modo, cambiar su horario o usar cualquiera de esas opciones.

## Aplicar un programa

Puedes darle a una bomba un horario guardado en un solo paso, sin volver a crear los periodos. Abre la bomba, toca **Horarios** en la tarjeta **Horario** y elige **Horarios guardados…**. La lista incluye todos los horarios guardados en este acuario, también los que creaste en otra bomba. Elige uno y toca **Cargar en el editor**. Revísalo en el editor y luego toca **Aplicar**. Sustituye el día completo de la bomba.

## Comprobar que se ha aplicado

Después de aplicar el horario, la página del dispositivo muestra el programa que el equipo está siguiendo de verdad. Si no coincide con el tuyo, el cambio no llegó. Comprueba que el dispositivo está conectado y vuelve a intentarlo.

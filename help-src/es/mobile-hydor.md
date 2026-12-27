---
title: Bombas Hydor Koralia Wi-Fi
description: Agrega una bomba de circulación Hydor Koralia Wi-Fi a Cora, ajusta su flujo o un horario diario, páusala para alimentar y contrólala con automatizaciones y por voz.
section: Cora Mobile
reviewed: 2026-12-23
order: 21
group: Equipment
twin: max-device-control
---

Usa esta página para agregar una bomba de circulación Hydor Koralia Wi-Fi a Cora y manejarla: un flujo para todo el día, un horario diario o una pausa de alimentación. Empieza en **Dispositivos → Agregar dispositivo → Hydor**.

## Qué necesitas {#what-you-need}

- Un Cora Max en el acuario, en la misma red Wi-Fi que la bomba. Tu teléfono nunca habla directamente con la bomba. Cada orden va a ese Cora Max, que la envía a la bomba por tu Wi-Fi de casa. Sin un Cora Max, la fila **Hydor** muestra **Requiere Cora Max** y se queda en gris.
- La bomba ya configurada en la app de Hydor y en tu Wi-Fi.
- El correo y la contraseña de tu cuenta Hydor, o el nombre de la bomba o su dirección MAC que muestra la app de Hydor.

## Cómo se comunica Cora con la bomba {#how-cora-talks-to-the-pump}

Las bombas Koralia Wi-Fi solo reciben órdenes. No informan de sus ajustes ni de su horario. Por eso la página de la bomba muestra lo último que Cora le envió, no lo que la bomba dice que está haciendo. El botón **(i)** de la página explica lo mismo.

Un horario ajustado en Cora tampoco aparece en la app de Hydor. Si guardas un horario en la app de Hydor, sustituye al horario de Cora en la bomba, y Cora no puede ver ese cambio.

El Cora Max en el Wi-Fi de la bomba envía las órdenes. En un acuario cuyo dispositivo principal no es un Cora Max, el Cora Max activo con el número más bajo del acuario hace el trabajo de Hydor, así que sigue funcionando. Un segundo Cora Max del acuario que no esté en ese Wi-Fi también puede controlarla: desde otro Cora Max o la app, las órdenes pasan por Cora Cloud hasta el Cora Max del Wi-Fi de la bomba. La voz y las automatizaciones siguen la misma ruta.

Bajo las tarjetas hay una nota: *Esta bomba solo recibe órdenes y no informa de vuelta. Por eso la app de Hydor no mostrará un horario configurado aquí.* El botón **(i)**, *Cómo se comunica Cora con esta bomba*, explica por qué.

## Agregar una bomba {#adding-a-pump}

1. Ve a **Dispositivos → Agregar dispositivo → Hydor**. Se abre la pantalla **Añadir bomba Hydor**.
2. Inicia sesión con el correo y la contraseña que usas en la app de Hydor y toca **Conectar**. Cora usa tu contraseña de Hydor una sola vez para leer tus bombas y nunca la guarda. Si creaste tu cuenta Hydor de otra forma y no tienes contraseña, define una con **Olvidé mi contraseña** en la app de Hydor, o toca **Introducir la dirección manualmente**.
3. Cora Max busca bombas Hydor en su red Wi-Fi. Tarda unos segundos. Una bomba que Cora Max no ve ahora mismo aparece marcada como **No visto en la Wi-Fi**. Aún puedes agregarla, pero comprueba que esté encendida y en la misma Wi-Fi.
4. Toca **Agregar** en tu bomba. En **Agregar esta bomba**, ponle un **Nombre**, elige el **Acuario** y toca **Agregar bomba**.

Hydor guarda los nombres de las bombas en su propia nube, así que el nombre que le pones aquí solo vale en Cora. Una bomba pertenece a un solo acuario a la vez.

Si tu bomba no está en la lista, abre la app de Hydor, toca **Sync** en su menú y luego toca **Intentar de nuevo**.

**Introducir la dirección manualmente.** Escribe en **Dirección de la bomba** el nombre de bomba que muestra la app de Hydor (tiene este aspecto: *Aqamai_KPM_a6:e5:7c:37:40:4d*) o la dirección MAC de la bomba. Si Cora no puede saber el modelo a partir de ahí, elige **Hydor Koralia Wi-Fi S** o **M** en **Modelo** y toca **Agregar**.

## La página de la bomba {#the-pumps-page}

Abre la bomba desde la pestaña **Dispositivos**. Arriba verás si está **En línea** o **Sin conexión**, y lo último que hizo Cora, por ejemplo **Ajustado por Cora a las 08:53**, **Ejecuta su programa guardado** o **Alimentando hasta las 12:30**. Una bomba nueva dice **Aún no ajustado por Cora**.

La página está organizada como todas las páginas de bombas de circulación en Cora Mobile. La tarjeta superior tiene el interruptor de encendido, el ajuste actual, como *Ola · 20-80%*, y **Alimentación**. Si la última orden no llegó a la bomba, aquí verás por qué.

Debajo, elige entre **Manual** y **Horario**, y cada uno tiene su propia tarjeta. El lado que está en marcha dice **En marcha**. Al elegir **Horario**, la bomba empieza su horario guardado. Al elegir **Manual**, vuelve al último ajuste de todo el día.

### Manual {#same-all-day}

Toca un modo para usarlo todo el día: **Ola**, **Suave**, **Constante**, **Aleatorio** o **Noche**. Luego ajusta:

- **Flujo**, de 0 a 100%.
- **Flujo bajo**, el flujo más bajo al que baja un patrón **Ola**, **Suave** o **Aleatorio**.
- **Período de la ola**, de 0,25 a 2,5 segundos, solo para **Ola**.

Un control deslizante envía su nuevo valor cuando lo sueltas.

Cora guarda **Manual** en la bomba como un programa de un solo tramo, y hace lo mismo cuando apagas la bomba. Un comando en vivo por sí solo aguanta unos 10 a 20 minutos antes de que la bomba vuelva a su programa guardado, así que guardarlo es lo que lo hace permanecer. Tu propio horario sigue guardado en Cora, y **Horario** lo devuelve.

Si la bomba puede estar ejecutando un horario configurado en la app Hydor, que Cora no puede leer, la primera vez que la apagas o configuras **Manual** desde aquí, Cora pregunta: *¿Reemplazar el horario de la app Hydor?* Toca **Continuar** para reemplazarlo o **Cancelar** para conservarlo. La voz y las automatizaciones no preguntan: siguen adelante.

### Pausa para alimentar {#feeding}

En **Alimentación**, toca **5**, **10**, **15** o **30** minutos. La bomba se detiene durante la pausa y la página cuenta atrás (*Alimentación · quedan 4:32*). Toca **Terminar alimentación** para acabar antes. Una bomba Hydor por sí sola solo mantiene una parada unos 10 a 20 minutos, así que el Cora Max la sigue enviando mientras dura la alimentación, y la bomba se queda parada toda la pausa. Cuando termina la pausa, el Cora Max restaura lo que la bomba estaba haciendo, así que no necesitas mantener la página abierta.

### Horario {#schedule}

Un horario es un conjunto de planes que se repite cada día. Cada plan tiene una hora de inicio y de fin, un modo y su flujo. Los planes empiezan y terminan en punto o y media, hasta 48 en un día. Un plan puede pasar la noche.

Todo cambio pasa por el editor del horario. **Editar**, tocar un plan y **Agregar al horario** abren el editor, con ese plan o uno nuevo listo para cambiar. No se envía nada a la bomba hasta que tocas **Aplicar**, que envía todo el día de una vez (*Programa guardado y en ejecución.*). Si la bomba puede estar ejecutando un horario configurado en la app Hydor, Cora pregunta en ese momento: *¿Reemplazar el horario de la app Hydor?* Si cierras el editor antes de guardar, Cora te pregunta primero. Las partes del día sin plan aparecen bajo el gráfico, y la bomba queda en reposo entonces. Un plan nuevo que se solapa con uno existente reemplaza esas medias horas.

El menú del horario tiene:

- **Copiar horario a…**: marca otras bombas del acuario (Hydor, Jecod) y toca **Revisar**. Cada bomba se abre en su propio editor con el día copiado y se guarda por separado. Consulta [Programar equipos](/help/mobile-schedules#copying-a-program-between-pumps).
- **Copiar de…**: toma el horario de otra bomba de circulación de cualquiera de tus acuarios. Cada plan recibe el modo Hydor más parecido, las horas se ajustan a medias horas, y la copia se abre en el editor con una lista de lo que cambió.
- **Guardar horario como…**: guarda este día con un nombre, de hasta 60 caracteres.
- **Horarios guardados…**: elige un horario guardado y toca **Cargar en el editor**. Reemplaza todo el día de la bomba cuando lo guardas. Los horarios guardados pertenecen al acuario, así que cualquier bomba Hydor del acuario puede usarlos.
- **Compartir este horario** y **Pegar un código de horario…**: un código pegado también se abre en el editor, y no se envía nada hasta que tocas **Aplicar**.

### Renombrar y quitar {#renaming-and-removing}

El menú de tres puntos arriba a la derecha tiene **Renombrar**, **Ajustes** y **Quitar dispositivo**. Al quitar una bomba, Cora deja de controlarla. La bomba mantiene lo que esté haciendo en ese momento y no se restablece nada en ella.

## En el panel {#on-the-dashboard}

Puedes agregar una tarjeta de Hydor en el teléfono y en Cora Max. En el teléfono, toca **Agregar tarjeta** en el editor del panel, elige **Bomba de circulación** (*Cualquier bomba de circulación o Gyre de este acuario*) y luego la bomba. En Cora Max, agrega una tarjeta **Bomba de circulación** en su editor del panel y elige la bomba. La tarjeta muestra el flujo y lo que ejecuta la bomba, y al tocarla se abre la página de la bomba. Más en [Controlar equipos desde Cora Max](/help/max-device-control#hydor).

## Automatizaciones {#automations}

En **Ajustes → Automatizaciones**, agrega la acción **Controlar una bomba de circulación Hydor**. Aparece en los acuarios con una bomba Hydor y funciona con cualquier disparador.

Elige la **Bomba** y luego la **Acción**:

- **Ajustar un modo**: elige el **Modo**, luego el **Flujo** y, para Ola, Suave o Aleatorio, el **Flujo bajo**. Ola también tiene **Período de la ola**.
- **Apagar**.
- **Ejecutar el programa guardado**.
- **Terminar la pausa de alimentación**.
- **Pausa para alimentar**: 5, 10, 15 o 30 minutos.

En la lista de bombas, cada bomba muestra el nombre que le diste en Cora o, si no se lo diste, su modelo y los últimos cuatro caracteres de su dirección MAC, por ejemplo *Hydor Koralia Wi-Fi M 404d*. La dirección MAC está en la sección **Conexión**, en **Ajustes** del menú de tres puntos de la página de la bomba. En la lista de automatizaciones, un paso de Hydor se describe con palabras, por ejemplo *Apagar la bomba Hydor* o *Pausar la bomba Hydor 10 min*. Más sobre las reglas en [Automatizaciones y escenas](/help/mobile-automation).

## Voz y Cora Assistant {#voice}

Puedes pedirle a Cora que ajuste un modo y un flujo, apague la bomba, ejecute su programa guardado o inicie o termine una pausa de alimentación, por ejemplo *"Pon la Hydor en ola al 70 por ciento."* Cora te dice lo que va a cambiar y espera tu sí. Si el acuario tiene más de una bomba Hydor, pregunta cuál. Cora dice que la orden se envió, porque la bomba no puede confirmar que la está ejecutando. La voz y las automatizaciones no pueden editar un horario. Más en [Preguntar a Cora](/help/mobile-assistant). Cora también puede apagar la bomba durante 1 a 120 minutos y volver a encenderla sola.

## Qué funciona fuera de casa {#away-from-home}

Todo lo de la página funciona desde cualquier lugar, porque cada orden pasa por el Cora Max de casa. Ese Cora Max tiene que estar encendido, en línea y en la misma Wi-Fi que la bomba. Una orden que el Cora Max no ha recogido en 45 segundos se descarta. No se envía nada con retraso, así que inténtalo de nuevo.

## Alertas {#alerts}

Cora Max comprueba cada bomba cada 30 minutos por defecto, igual que una bomba Jecod; puedes cambiarlo para cada bomba en **Comprobación de conexión** (5 o 15 minutos, 30 minutos, 1, 3 o 6 horas, o Desactivado). Cora Max también comprueba la bomba una vez cuando abres su página, y el botón de actualizar la comprueba en ese momento. Si una bomba no responde a una comprobación, simplemente se vuelve a comprobar en su siguiente intervalo. Tras tres comprobaciones fallidas (90 minutos por defecto) la página muestra la bomba como **Sin conexión** y recibes *ha dejado de informar*, y *vuelve a informar* cuando regresa. Una bomba que nunca ha respondido no lo activa. Más en [Alertas y umbrales](/help/mobile-alerts#stopped-reporting).

## En el Registro de actividad {#activity}

Los comandos de Hydor aparecen en el Registro de actividad, en el teléfono y en Cora Max, como filas **Bomba de circulación**: por ejemplo *Apagado*, *Ajustado a Suave 35-45%*, *Horario iniciado*, *Horario cambiado*, *Pausado para alimentar (10 min)*, *Alimentación finalizada*. Cada fila también dice qué los pidió.

## Solución de problemas {#troubleshooting}

- *Cora Max no ha respondido. Comprueba que esté encendido y en línea.* El Cora Max del acuario no recogió la orden. Comprueba que esté encendido y conectado.
- *La bomba no ha respondido. Comprueba que esté conectada al Wi-Fi.* La orden llegó a Cora Max, pero la bomba no respondió. Comprueba que la bomba tenga corriente y esté en la misma Wi-Fi que Cora Max.
- *Cora no pudo enviar esto a la bomba.* Inténtalo de nuevo. Si sigue pasando, revisa la bomba en la app de Hydor.
- *Hydor no aceptó ese correo y esa contraseña.* Usa el inicio de sesión de la app de Hydor, o introduce la dirección manualmente.
- *Esta bomba ya está vinculada a un acuario.* Quítala primero del otro acuario.
- La bomba no hace lo que muestra Cora. Es posible que alguien haya guardado un horario en la app de Hydor, que sustituye al de Cora. Elige **Horario** o un ajuste en Cora otra vez para enviarlo.

La misma bomba en la pantalla de pared se explica en [Controlar equipos desde Cora Max](/help/max-device-control#hydor).

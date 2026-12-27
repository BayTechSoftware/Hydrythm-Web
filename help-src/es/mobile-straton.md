---
title: Luces ATI Straton X
description: Agrega una ATI Straton X a Cora, mira el horario y los seis canales, inicia Atenuación, Foto o Peces, ajusta colores, guarda horarios y contrólala por voz.
section: Cora Mobile
reviewed: 2026-12-22
order: 20
group: Equipment
twin: max-device-control
---

La ATI Straton X es una luz de arrecife que funciona solo por Bluetooth. Cora la lee y la controla a través del Cora Max del acuario, así que hace falta un Cora Max cerca de la luz. Empieza en **Dispositivos → Agregar dispositivo → ATI**.

## Qué necesitas {#what-you-need}

- Un Cora Max en el acuario, cerca de la luz. El Cora Max lee la luz por Bluetooth y le envía tus comandos. Sin uno, la fila **ATI** muestra **Requiere Cora Max** y queda en gris.
- Tu teléfono cerca de la luz mientras la agregas, con el Bluetooth activado y el permiso de Bluetooth para Cora.
- La app ATI Reef Pilot cerrada en todos los teléfonos (mira abajo).

## Agregar una luz {#adding-a-light}

1. Cierra primero la app ATI Reef Pilot. La luz solo aparece mientras nada más esté conectado a ella.
2. Ve a **Dispositivos → Agregar dispositivo → ATI**.
3. Tu teléfono encuentra la luz por su nombre. Elígela.
4. Elige el acuario y ponle un nombre a la luz.

Una luz pertenece a un acuario. Cora no empareja la luz, no la restablece, no actualiza su firmware ni cambia sus ajustes de Wi-Fi.

Puedes agregar varias luces de una vez. Cora solo pide un nombre cuando agregas una sola luz.

## La página de la luz {#the-lights-page}

En el teléfono la luz tiene su propia página con las mismas acciones que en el Cora Max. Muestra:

- El horario de hoy como gráfico y los seis canales: **UV**, **Azul 1**, **Azul 2**, **Blanco 1**, **Blanco 2** y **Rojo**.
- El estado: si está en línea, cuándo la leyó el Cora Max por última vez, el modelo, el firmware y la **MAC**, y las temperaturas de **LED 1**, **LED 2** y el **Controlador**.
- El control deslizante de **Brillo**.
- **Editar horario** y **Horarios**.
- **Atenuación**, **Foto**, **Peces** y **Colores**.
- **PAR** y vatios estimados (mira [Brillo, PAR y vatios](#brightness-par-watts)).

En el Cora Max la luz aparece en la página Lights junto con las luces Radion y GNC. Mira [Controlar equipos desde el Cora Max](/help/max-device-control#ati-straton-x).

## Modos y colores {#modes-and-colours}

**Atenuación**, **Foto** y **Peces** son modos con temporizador. Por defecto duran 15 minutos y al final la luz vuelve a su horario. **Colores** ajusta a mano los seis canales durante 15 minutos.

Cuando tocas **Atenuación**, **Foto** o **Peces**, Cora pregunta cuánto tiempo: 1, 5, 15, 30 o 60 minutos. **Atenuación** usa el **nivel de atenuación** de los ajustes de la luz, y **Foto** y **Peces** usan los colores que se ajustan allí.

## Horarios {#schedules}

Cora muestra el último horario que envió. Cora Max también puede leer el horario que la luz ejecuta de verdad (consulta [Luz de luna, Estaciones y más](#moonlight-seasons-more)).

- **Editar horario** cambia el horario que ejecuta la luz.
- **Horarios** lista los horarios integrados: **Cora**, **SPS**, **LPS**, **Mixed**, **Deep Sea**, **Shallow Reef** y **Toms Korallen**. También puedes guardar el horario actual con un nombre.
- Antes de cada cambio de horario, Cora guarda el horario anterior en **Antes de cada cambio** dentro de **Horarios** (se conservan los últimos 20), así que puedes volver a él. Un cambio de brillo se deshace con **Deshacer**.
- Un horario guardado se puede renombrar o eliminar. Cora pregunta antes de eliminar uno.
- Un horario guardado se puede usar en todas las luces ATI del acuario.

## Herramientas del editor de horarios {#editor-tools}

El editor de horarios tiene estas herramientas, para todas las marcas de luces:

- **Desplazar** adelanta o atrasa el horario en pasos de 15 minutos.
- **Fin** alarga o acorta el final de la meseta en pasos de 15 minutos.
- **Cargar desde otra luz** copia en el editor el horario de otra luz. También funciona entre marcas: Cora hace coincidir los canales lo mejor posible.
- **Desde un código para compartir** y, en el teléfono, **Desde un archivo** son dos fuentes más en **Cargar desde otra luz**. Rellenan el editor de la misma forma, con la misma correspondencia de canales.

## Compartir un horario {#share-a-schedule}

Puedes compartir el horario de una luz con otro acuarista, para cualquier marca de luz.

- **Compartir** (en el horario actual de una luz y en un horario guardado) crea un código para compartir con este aspecto: `CORA-7K2M-9QXD`. Envía el código a la otra persona. Un código funciona durante un año. Puedes ver tus códigos y revocar cualquiera en cualquier momento, y un código revocado deja de funcionar al instante.
- En el teléfono, **Exportar archivo** guarda el mismo horario como un archivo que puedes enviar por chat o correo.
- La otra persona abre **Cargar desde otra luz** en el editor de horarios y elige **Desde un código para compartir** (escribe el código) o, en el teléfono, **Desde un archivo**. Cora también lee el archivo de horario que exporta ATI Reef Pilot. Cora hace corresponder los canales lo mejor que puede, y la luz no cambia hasta que la persona toque **Guardar**.
- Lo compartido contiene solo el horario: su nombre, la marca de la luz, los nombres de los canales y los puntos (hasta 48 puntos y 16 canales). No contiene datos del acuario ni datos personales. Puedes crear 20 códigos al día.

## Todas las luces ATI {#all-ati-lights}

Cuando el acuario tiene varias luces ATI, toca la fila del grupo **ATI** en **Dispositivos**, o el mosaico **Todas las luces ATI** del panel, para abrir la página **Todas las luces ATI**. Tiene las mismas acciones que la página de una sola luz. Arriba, el chip **Todo el acuario** y un chip por cada luz te permiten trabajar con todas las luces a la vez o con una sola.

## Brillo, PAR y vatios {#brightness-par-watts}

**Brillo** es el canal más brillante del horario, como control deslizante en la página de la luz. Al moverlo, Cora escala todo el horario para que su canal más brillante pase a ser el valor que ajustaste. Los puntos que editaste se conservan, solo se escalan. Después de un cambio, **Deshacer** en el mensaje de abajo vuelve a poner el brillo anterior.

El PAR (a las profundidades que elijas, consulta [Luz de luna, Estaciones y más](#moonlight-seasons-more)) y los vatios que se muestran son estimaciones calculadas a partir de los niveles de los canales. La luz no los mide.

## Luz de luna, Estaciones y más {#moonlight-seasons-more}

Usan las funciones propias de la luz, así que lo que puedes hacer depende de su firmware.

- **Luz de luna.** Por la noche la luz muestra la luna de tu arrecife: su fase, su salida y su puesta. Activa **Luz de luna** en los ajustes de la luz y elige el nivel máximo, de 0,2 a 0,5 %, el mismo rango que Reef Pilot. El ajuste es para todo el acuario. Cora Max lo escribe en cada luz que lo admite y lo vuelve a escribir si una luz se reinicia.
- **Estaciones.** La duración del día sigue la ubicación de un arrecife. Elige uno de nueve arrecifes (por ejemplo la Gran Barrera de Coral o el mar Rojo) o escribe tus propias coordenadas. También es un ajuste para todo el acuario.
- **PAR por profundidad.** Indica la altura del acuario y la distancia de la lámpara al agua, y elige hasta cuatro profundidades. Cora estima el PAR en cada profundidad para los colores que la luz muestra ahora, por lámpara, y lo valora para corales SPS, LPS o mixtos. Es una estimación a partir de los datos de referencia de ATI, no una medición.
- **Espectro.** Un gráfico de la emisión de la luz por longitud de onda con los colores actuales, con las bandas que usan los corales marcadas.
- **Vista previa del día.** Reproduce el día completo en la luz en 20 a 60 segundos y luego la luz vuelve a su horario.
- **Comprobación del horario.** Cora Max lee el horario que la luz ejecuta de verdad y te dice si es igual al que envió Cora. Si la luz ejecuta otro horario, por ejemplo porque lo cambiaste en ATI Reef Pilot, Cora Max lo toma (mira [Cambios hechos fuera de Cora](#changes-outside-cora)). Dentro de los 10 minutos siguientes a un guardado desde Cora no lo hace, y entonces puedes quedarte con el horario de la luz como horario de Cora, o restaurar el de Cora. Cora guarda antes el horario anterior. Reef Buddy usa el horario propio de la luz cuando es más reciente que el de Cora.
- **Voz.** Cora Assistant puede activar o desactivar **Luz de luna** y **Estaciones**, y leer la luna, el PAR y si la luz ejecuta el horario de Cora. Por voz, la luz de luna llega hasta el 0,5 %. Para una luna más brillante, usa la app.

**Firmware.** Una luz con firmware antiguo sigue funcionando como antes. **Luz de luna** y **Estaciones** necesitan el firmware 1.4 o posterior de la luz. Cora las muestra como no disponibles en una luz antigua, con el mensaje "Necesita el firmware 1.4 o posterior de la luz (actualiza en ATI Reef Pilot)". Cora nunca actualiza el firmware: usa ATI Reef Pilot para eso.

## Cambios hechos fuera de Cora {#changes-outside-cora}

Si cambias el horario de una luz fuera de Cora, por ejemplo en ATI Reef Pilot, Cora Max ve que la luz ejecuta un horario distinto de la copia de Cora y toma el horario de la luz como horario de Cora. No envía nada a la luz. Tu horario anterior se queda en **Horarios**, y [Registro de actividad](/help/mobile-activity) muestra "El horario de la luz se cambió fuera de Cora". Cora Max no lo hace dentro de los 10 minutos siguientes a un guardado desde Cora, porque las luces aún pueden estar pasándose ese horario. El teléfono muestra el horario que tomó Cora Max.

Tres cosas están solo en Cora Max: un aviso en la página de la luz ("Cambiado fuera de Cora 09:07: Cora muestra ahora el horario de la luz. El anterior está en Horarios."), **Guardar como horario** en el editor de horarios y un interruptor **Luz de luna** que muestra lo que ejecutan las luces mientras Cora no tiene un ajuste de luz de luna para el acuario. Mira [Controlar equipos desde Cora Max](/help/max-device-control#ati-straton-x).

## Mapa de luz y grupos de luces {#light-map-and-groups}

**Mapa de luz** (un cubo) en la página de una luz abre el mapa de todo el acuario. También puedes poner luces ATI en un grupo de luces, solas o junto con luces de otras marcas. Mira [Grupos de luces, mapa de luz y disposición](/help/mobile-lights).


## La hoja de Luz de luna {#moonlight-sheet}

Una hoja de **Luz de luna** enumera todas las luces del acuario, con el control que corresponde a cada marca:

- **ATI Straton X** (firmware 1.4 o posterior): activa o desactiva la **luz de luna** y elige el nivel máximo, como en [Luz de luna, Estaciones y más](#moonlight-seasons-more).
- **Radion**: la hoja muestra el ajuste lunar de la luz y lo cambia donde Cora puede hacerlo con seguridad. Si no, solo muestra el estado.
- **GNC**: que la luna siga la fase lunar es un ajuste del programa GNC, así que la hoja lo muestra solo de lectura y enlaza con el editor del programa.
- **Estaciones** solo está disponible para ATI Straton X. Las demás luces muestran "No disponible para esta luz".

## Ajustes y alertas {#settings-and-alerts}

**Ajustes** en el menú de tres puntos de la página de la luz abre los **Ajustes de la luz**:

- **Modos**: el **nivel de atenuación** (del 5 al 100 %, 30 % al principio) y los colores del **modo foto** y del **modo peces**. **Restablecer valores predeterminados** recupera los colores de Cora. Los ajustes de **Atenuación**, **Foto** y **Peces** son compartidos por todas las luces ATI del acuario.
- **Lectura**: cada cuánto lee el Cora Max la luz (5, 15, 30 o 60 minutos).
- **Alertas**, todas activadas por defecto:
  - **La luz deja de responder**. Mira [Alertas y umbrales](/help/mobile-alerts#stopped-reporting).
  - **Alerta de sobretemperatura**: cuando **LED 1**, **LED 2** o el controlador llegan a 60 °C.
  - **Reloj desfasado más de 5 min**: puedes ajustar los minutos de 1 a 60.
- **Renombrar** y **Quitar dispositivo** están en el menú de tres puntos de la página, y el acuario se cambia en **Ajustes de la luz**. Si quitas la luz, sus horarios guardados y sus ajustes se quedan con el acuario. Añade de nuevo la luz al mismo acuario y vuelven. Al moverla a otro acuario se copian allí sus horarios guardados, sus ajustes y su nombre.

**Poner hora** está en la página de la luz. Ajusta el reloj de la luz, y la página muestra la zona horaria de la luz. La zona horaria solo se envía cuando difiere de la del acuario.

Una regla o escena puede poner el reloj de la luz en la hora y la zona propias del Cora Max con el paso **ATI: ajustar su reloj** (**Ajustar su reloj** en el teléfono). Los problemas de dispositivo **ATI Straton demasiado caliente** y **Reloj del ATI Straton desfasado** también pueden iniciar una regla. Cómo juzga la pestaña Dispositivos a una luz que se ha quedado callada está explicado en [Dispositivos Bluetooth](/help/mobile-devices#devices-bluetooth).

## Automatizaciones, voz y Registro de actividad {#automations-voice-activity}

- **Automatizaciones.** Las automatizaciones del teléfono y las escenas del Cora Max pueden iniciar **Atenuación**, **Foto** o **Peces** de 1 a 60 minutos, terminarlo, cambiar a un horario integrado o guardado, o ajustar el brillo como % del horario. Mira [Automatizaciones](/help/mobile-automation).
- **Luz de luna y estaciones.** Una regla o escena también puede encender o apagar la Luz de luna y las Estaciones.
- **Voz.** Cora Assistant puede leer la luz. Después de que confirmes, puede iniciar o detener un modo, cambiar a un horario integrado o ajustar el brillo.
- **Reloj por voz.** Cora Assistant también puede poner el reloj de la luz en la hora del Cora Max, después de que lo confirmes.
- **Registro de actividad.** Las acciones aparecen en el [Registro de actividad](/help/mobile-activity) bajo **ATI**.

## Solución de problemas {#troubleshooting}

Si la luz no responde:

- Asegúrate de que la app Reef Pilot esté cerrada en todos los teléfonos.
- Asegúrate de que la luz tenga corriente.
- Asegúrate de que el Cora Max esté dentro del alcance Bluetooth de la luz.
- Si la luz no aparece al agregarla, cierra Reef Pilot y busca de nuevo.

La misma luz en la pantalla de pared se explica en [Controlar equipos desde el Cora Max](/help/max-device-control#ati-straton-x).

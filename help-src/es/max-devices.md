---
title: Dispositivos y estado de los dispositivos
description: Lee la página Dispositivos, de la línea de estado y los filtros a las secciones y filas, renombra un dispositivo, añade equipos y arregla un acuario sin lecturas.
section: Cora Max
reviewed: 2026-12-22
order: 7
group: Equipment
twin: mobile-devices
---

**Ajustes → Dispositivos** en Cora Max lista los equipos que puede ver y cómo está cada dispositivo. El icono de dispositivos de la barra superior abre la misma lista, filtrada por el acuario que hay en pantalla.

## La lista de dispositivos {#the-device-list}

![La lista de dispositivos en Cora Max, dividida en secciones](img/max-devices.webp "La línea de estado, los filtros Acuario, Marca y Mostrar, y una tarjeta cerrada por cada tipo de dispositivo.")

Cora Max ve los mismos equipos que tu teléfono, porque ambos leen la misma cuenta. La lista está dividida en secciones según lo que hace cada dispositivo, y cada sección empieza cerrada.

### La línea de estado {#devices-health-line}

Bajo el título, una línea resume tus equipos: **18 dispositivos · Todo funciona** en verde, o **18 dispositivos · 2 requieren atención** en naranja. Se pone roja cuando hay agua o un fallo de por medio. Toca la parte que habla de atención y **Mostrar** pasa a **Requiere atención**. La línea cuenta solo dispositivos, y los que llevan un tiempo inactivos no se cuentan. Se oculta mientras carga la lista y cuando no tienes dispositivos.

### Filtros {#devices-filters}

Tres selectores están bajo la línea de estado. Cora Max no recuerda tus elecciones.

- **Acuario**: **Todos los acuarios**, o un acuario. Solo aparece si tienes más de un acuario.
- **Marca**: **Todas las marcas**, o una marca. Todo lo que fabrica Cora cuenta como una sola marca, **Cora**, y el menú la pone primero, seguida de las demás marcas de la A a la Z. Solo aparece si tienes más de una marca.
- **Mostrar**: **Todos** o **Requiere atención**.

### Secciones {#devices-sections}

Una sección solo aparece si tienes un dispositivo de ese tipo. Siempre van en este orden:

| Sección | Qué contiene |
|---|---|
| **Hubs y controladores** | Cora Max y Neptune Apex |
| **Energía y enchufes** | Enchufes que puedes conmutar |
| **Sensores** | Sondas y sensores que dan una lectura, como temperatura, pH, salinidad o TDS, más los monitores de aire Inkbird |
| **Bombas y flujo** | Bombas de oleaje y bombas de retorno, como Jecod y ReefRun, más las bombas Hydor |
| **Luces** | Todas las luces que Cora controla |
| **Dosificación** | ReefDose, DŌS y comederos Jecod, más los dosificadores Versa |
| **Relleno (ATO)** | ReefATO+ |
| **Analizadores** | AquaWiz y Trident |
| **Cámaras** | Tus cámaras |

Cada sección es una tarjeta con un icono, su nombre, un contador, una nota de estado a la derecha y una flecha. Toca la tarjeta para abrirla. Una tarjeta cerrada muestra una línea de vista previa con nombres de dispositivos, los tres primeros y luego **+5** para el resto, por ejemplo *Bomba de retorno, Skimmer, Calentador +5*.

Una sección con agua detectada o un fallo se abre sola y sigue abierta hasta que la cierres. Con **Requiere atención** activado, todas las secciones con algún problema están abiertas.

La nota de estado dice **Todo bien** en verde cuando se sabe que al menos un dispositivo funciona. Si no, enumera los problemas, el más grave primero, hasta dos y luego **+2**: **Agua detectada** o **2 fugas**, **1 fallo**, **3 sin conexión**, **1 batería baja**. Al lado aparece, atenuado, **1 inactivo**.

Dentro de una sección va primero un dispositivo con agua o un fallo, luego los que requieren atención y después el resto de la A a la Z. Un dispositivo sin conexión desde hace más de una semana va al final y se ve atenuado.

### La fila de un dispositivo {#device-rows}

Una fila muestra el icono del dispositivo con una pequeña marca de estado en la esquina: verde si informa, naranja si requiere atención, roja si está sin conexión o en alarma, gris si Cora todavía no puede saberlo. Después vienen su nombre (hasta dos líneas), una línea en palabras sencillas, una insignia de acuario cuando hace falta y una flecha. Las filas no llevan lápiz ni interruptor.

La línea dice qué lee el dispositivo o qué está haciendo, por ejemplo *Temperatura 25,1 °C*, *Seco*, *Agua detectada*, *Batería 15 %* o *En línea*. Las lecturas usan palabras sencillas: **Temp. aire**, **Temperatura**, **Humedad**, **CO₂**, **TDS**, **pH**, **ORP**, **Salinidad**, **Sensor de fugas**. Las filas no muestran códigos de modelo ni números de serie. Un dispositivo que se ha quedado callado dice **Visto por última vez hace 3 h**, y pasada una semana **Sin conexión desde el 21 jul**.


La sección **Hubs y controladores** siempre lista este Cora Max como **Este dispositivo**. Una fila de Neptune Apex solo aparece si de verdad tienes uno.

### A qué acuario pertenece un dispositivo {#devices-tank-badge}

Con **Todos los acuarios**, cada dispositivo físico aparece una sola vez, aunque dé servicio a varios acuarios. Su insignia los nombra todos: **RS**, luego **RS · WB100**, luego **RS +2** a partir de dos. Dos dispositivos iguales se numeran en todo el hogar, por ejemplo Cora Max 1 y Cora Max 2.

Un dispositivo que no pertenece a ningún acuario muestra **Sin acuario**. Se queda en la lista con cualquier filtro de acuario, para que puedas encontrarlo y vincularlo.

### Dispositivos inactivos {#devices-inactive}

Un dispositivo sin conexión desde hace más de 7 días está inactivo. Se ve atenuado, va al final de su sección, dice **Sin conexión desde el 21 jul** y no cuenta como que requiere atención. La sección muestra en su lugar, atenuado, **1 inactivo**. Un sensor de fugas que avisó de agua o de un fallo sigue contando.

### Qué requiere atención {#devices-needs-attention}

Un dispositivo requiere atención cuando avisa de una fuga o un fallo, cuando está sin conexión o cuando tiene la batería baja. Un dispositivo que Cora no puede comprobar nunca cuenta como correcto, ni tampoco como un problema.

### Dispositivos Bluetooth {#devices-bluetooth}

Un Cora Max lee los dispositivos EcoTech, GNC, ATI Straton e Inkbird por Bluetooth según un calendario, así que no se juzgan como un dispositivo siempre conectado. Tras dos lecturas perdidas más 5 minutos (unos 65 minutos con la lectura habitual cada 30 minutos), la fila se pone naranja y dice **Sin noticias desde hace 1 h**. Todavía no cuenta como que requiere atención. A las 6 horas está sin conexión: roja, contada, y dice **Sin conexión desde las 14:20** (hoy) o **Sin conexión desde el 21 jul**. Un dosificador Versa es más estricto. Va con retraso tras una lectura perdida más 5 minutos (unos 35 minutos) y está sin conexión a las 2 horas. Cuando todos los Cora Max que leen el dispositivo están a su vez sin conexión, la fila es gris, dice **Desconocido, Cora Max está sin conexión** y no se cuenta. La fila de ese Cora Max dice qué pasa.

### Abrir un dispositivo {#device-sheet}

Toca una fila para abrir la hoja del dispositivo. Muestra su estado, el acuario o los acuarios a los que pertenece (o **No vinculado a un acuario**), sus propios controles y **Renombrar**. Un dispositivo al que Cora Max solo llega a través de una pasarela dice **a través de** y el nombre de la pasarela. **Abrir** aparece en los dispositivos que tienen página propia. Lo que puede hacer cada página está en [Controlar los equipos desde Cora Max](/help/max-device-control).

La hoja también tiene una línea que dice si puedes controlar el dispositivo a distancia, a través del Cora Max del acuario: **Control remoto: listo**, o **Control remoto: no disponible** con un motivo. Los motivos son *ningún dispositivo Cora de este acuario lo está ejecutando ahora* y *el dispositivo Cora que lo ejecuta lleva un rato sin conectarse*.

Si la lista dice **Todavía cargando algunos dispositivos: esta lista puede estar incompleta.**, dale un momento.



### Cambiar el nombre de un dispositivo {#renaming-a-device}

Toca la fila del dispositivo, luego **Renombrar** en su hoja, y escribe el nombre nuevo. La página del dispositivo tiene **Renombrar** en su menú de tres puntos, que hace lo mismo. Deja el nombre vacío para volver al nombre propio del dispositivo. El nombre se comparte con tu teléfono, así que allí también cambia.

### Añadir y quitar dispositivos {#adding-and-removing-devices}

Los dispositivos se añaden aquí o en tu teléfono. En el teléfono sigues moviendo o desvinculando un dispositivo que ya está en un acuario, y añadiendo los dispositivos para los que esta pantalla te remite al teléfono. Cora Max muestra y controla todos los dispositivos. **Añadir dispositivo**, arriba en esta pantalla, abre primero **Productos Cora**, y su última casilla, **Otras marcas**, lista todas las demás marcas. Cada marca se añade aquí como se explica a continuación. Para las luces ATI Straton X, toca **ATI**, deja la luz al alcance Bluetooth de este Cora Max y cierra Reef Pilot, y elige las luces encontradas y el acuario. Desde entonces Cora Max las lee y las controla. Una luz que ya está en un acuario se mueve desde tu teléfono. Las luces GNC funcionan igual: toca **GNC** y elige las luces encontradas y el acuario. Si ya vinculaste una cuenta GNC, Cora Max te la ofrece después para las luces nuevas, sin contraseña. Para vincular otra cuenta GNC, toca **Iniciar sesión en otra cuenta GNC** e introduce su correo y su contraseña. **Continuar sin cuenta GNC** deja la luz solo por Bluetooth. También las bombas Hydor Koralia Wi-Fi: toca **Hydor** e inicia sesión con el correo y la contraseña de tu cuenta de Hydor. Este Cora Max lee tus bombas en Hydor, usa la contraseña una sola vez y no guarda nada, y luego las busca en su Wi-Fi: una bomba que no ve muestra **No visto en la Wi-Fi**. Elige las bombas y el acuario. Si falta una bomba, abre la app de Hydor, toca Sync en su menú y vuelve a intentarlo. Una cuenta de Hydor sin contraseña y una bomba que ya está en un acuario se gestionan desde Cora Mobile en tu teléfono. Cora no está afiliada a Hydor. Los controladores KH de AquaWiz también se añaden aquí: toca **AquaWiz**, inicia sesión con el nombre de usuario y la contraseña de tu cuenta de AquaWiz y elige los controladores y el acuario. Cora usa la contraseña una sola vez y solo guarda el nombre de usuario. Un controlador que ya está en un acuario se mueve desde tu teléfono. Cora no está afiliada a AquaWiz. Los monitores de aire Inkbird también: toca **Inkbird** y elige los monitores encontrados y el acuario. Un monitor que dice **Acércalo a este Cora Max y vuelve a buscar** aún no ha comunicado su identidad. Un monitor que ya está en un acuario se mueve desde tu teléfono. Las luces EcoTech Radion y los dosificadores Versa también: toca **Mobius (EcoTech)** y elige los dispositivos encontrados, agrupados por red, y el acuario. Un dispositivo que no aparece (algunos nunca se anuncian) se añade desde Cora Mobile en tu teléfono, igual que uno que ya está en un acuario. Las bombas y bombas de flujo Jecod con Wi-Fi también se añaden aquí: toca **Jecod** y luego **Buscar**. Cora Max las busca en su red doméstica. Si falta alguna, vuelve a buscar: la lista conserva lo que ya encontró. Elige las bombas y el acuario. Una bomba solo con Bluetooth también se añade aquí: tenla cerca de este Cora Max y toca **Buscar por Bluetooth**. Cora Max la lee una vez por Bluetooth antes de añadirla. Cora no está afiliada a Jecod ni a Jebao. Los dispositivos Red Sea ReefBeat también se añaden aquí: toca **Red Sea** y luego **Buscar**. Cora Max los busca en su red doméstica, así que deben estar en la misma Wi-Fi. Elige los dispositivos encontrados y el acuario. Un dispositivo que ya está en un acuario se mueve desde tu teléfono. Cora no está afiliada a Red Sea. Un Neptune Apex también se añade aquí: toca **Neptune Apex**, escribe su dirección o toca **Buscar** y elígelo, introduce su acceso web y toca **Siguiente**. Cora Max prueba el acceso una vez antes de añadir nada y luego eliges el acuario. Un acuario que ya tiene un controlador se cambia desde Cora Mobile en tu teléfono. Cora no está afiliada a Neptune Systems. También las cámaras: toca **Cámara**, elige Wyze, Tapo u **Otra cámara (RTSP)**, escribe un nombre, la dirección de vídeo y el acceso de la cámara, y toca **Siguiente**. Cora Max comprueba que la cámara responde y luego eliges el acuario. A un acuario que ya tiene cuatro cámaras le añades más desde Cora Mobile en tu teléfono. Cora no está afiliada a Wyze, TP-Link ni Sonoff. Si todavía no hay dispositivos, esta pantalla dice **Toca Añadir dispositivo para añadir uno.** Más información en [Añadir, editar y eliminar dispositivos](/help/mobile-devices).

## Cora Max principal: qué dispositivo habla con tus equipos {#primary-cora-max}

El **Cora Max principal** es el Cora Max (u otro dispositivo Cora) que lee el controlador y el resto de equipos de un acuario para toda la cuenta. Cada acuario solo necesita un dispositivo que haga esto. Todas las demás pantallas muestran lo que lee.

Para verlo o cambiarlo, abre **Ajustes → [tu acuario] → Cora Max principal**. Tienes dos opciones.

- **Cualquiera activo (automático)** significa que todos los dispositivos Cora en línea que pueden llegar a los equipos de este acuario se reparten el trabajo, y vale la última escritura. Usa esta opción salvo que tengas un motivo para fijar un dispositivo.
- Fijar un dispositivo, para que solo ese dispositivo lea los equipos. Si se desconecta, ningún otro Cora Max lo sustituye. Solo Cora Mobile, abierta en el mismo Wi-Fi, lee los equipos hasta que fijes otro o vuelvas a **Cualquiera activo (automático)**.

Las bombas Hydor, las capturas de las cámaras, la vigilancia del skimmer y la revisión de cámaras funcionan de otra manera. En un acuario cuyo dispositivo principal no es un Cora Max, el Cora Max activo con el número más bajo del acuario hace este trabajo, así que siguen funcionando.

Esto se fija una vez para el acuario, y se aplica a todas las pantallas Cora. Puedes cambiarlo desde cualquier Cora Max que muestre el acuario, o desde Cora Mobile (**Hacer Cora Max principal** en la página del Cora Max). Más información en [Más de un dispositivo Cora](/help/mobile-multi-device).

:::note Cora Max principal y el dispositivo que responde son dos ajustes distintos
Cora Max principal decide qué dispositivo **lee tus equipos**. El **Dispositivo que responde** en Cora Mobile decide cuál **responde a "Hey Cora"**. Si tienes más de un Cora Max, puedes configurarlos por separado. Más información en [Hablar con Cora](/help/max-voice).
:::

## Si las lecturas de un acuario se detienen {#if-a-tanks-readings-stop}

Si las lecturas de un acuario se detienen mientras otro acuario de la misma pantalla se sigue actualizando, empieza por aquí.

1. Abre **Ajustes → [ese acuario] → Cora Max principal**. Comprueba que hay un dispositivo asignado y que está en línea.
2. Si otro Cora Max de este acuario muestra **Cora principal sin conexión** en su barra superior, el principal ha perdido la conexión. Qué significa la etiqueta de estado se explica en [La pantalla de inicio de Cora Max](/help/max-tour#what-the-status-pill-means).
3. **Ajustes → Esta pantalla → Wi-Fi y actualizaciones → Sondeo de dispositivos** muestra cada cuánto lee este Cora Max tus dispositivos. Aquí solo puedes verlo. Se configura desde Cora Mobile.
4. Revisa **Ajustes → Esta pantalla → Estado**. Muestra el estado de consulta, la hora de la última consulta y la última escritura en la nube de cada acuario, sin cambiar nada.

Si eso no ayuda, echa un vistazo a [Solución de problemas](/help/troubleshooting).

## Gestionar un Cora Max desde tu teléfono {#managing-a-cora-max-from-your-phone}

Abre la pestaña **Dispositivos** en tu teléfono y toca el Cora Max. La tarjeta de arriba muestra su variante, su firmware y cuándo se vio por última vez. Desde ahí puedes cambiarle el nombre y, cuando hay una versión nueva, tocar **Actualizar a v…** para instalarla ahora. La tarjeta **PIN de recuperación** está justo debajo.

![La página de un Cora Max en Cora Mobile, con Bloqueo infantil, Consulta del dispositivo, Zona horaria y Acuarios asignados](img/max-from-phone.webp "Los ajustes propios de un Cora Max en tu teléfono: Bloqueo infantil, Consulta del dispositivo y Zona horaria, y después sus acuarios.")

Estos ajustes solo afectan a **esa pantalla**, igual que si los cambiaras en la pared:

| Sección | Ajustes |
|---|---|
| **Pantalla** | **Brillo**, **Atenuar después de** |
| **Sonido y voz** | **Sonido de alerta** activa o desactiva el aviso sonoro de alerta en esa pantalla, y **Volumen de alerta** fija lo fuerte que suena. Las alertas se siguen mostrando en pantalla, y el historial de alertas y las notificaciones push no cambian |
| **Bloqueo infantil** | **Bloqueo infantil** bloquea la pantalla táctil de esa pantalla e impide que maneje equipos por voz |
| **Red y actualizaciones** | **Consulta del dispositivo** (cada cuánto lee tus equipos) y **Zona horaria** (se usa para la atenuación nocturna y la ventana de actualización) |

En **Acuarios**, cada acuario que muestra este Cora Max tiene una tarjeta con **Diseño del panel**, **Editar acuario** y su dispositivo de consulta. **Agregar acuario** y el icono de quitar cambian qué acuarios muestra, y esos cambios se aplican a toda la cuenta. Solo puedes hacerlos en tu teléfono. Los pasos están en [Configurar Cora Max](/help/max-setup#changing-which-tanks-it-shows). Qué dispositivo es el Cora Max principal de un acuario se puede cambiar desde tu teléfono o desde Cora Max.

En **Restablecer**, **Restablecer pantalla** devuelve la pantalla a su pantalla de emparejamiento. Se queda en tu Wi-Fi, así que puedes volver a emparejarla por Bluetooth, y los datos de tu acuario se conservan. **Quitar dispositivo**, en el menú de tres puntos de la página, la quita de tu cuenta. Las lecturas de tu acuario se conservan, y puedes volver a emparejarla más adelante.

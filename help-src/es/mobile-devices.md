---
title: Añadir, editar y eliminar dispositivos
description: Ve cada dispositivo según lo que hace, filtra por acuario, marca o problemas, comprueba su estado, añade equipos, asígnalos, renómbralos y quítalos.
section: Cora Mobile
reviewed: 2026-11-29
order: 11
group: Equipment
twin: max-devices
---

En la pestaña **Dispositivos** añades, asignas, renombras, compruebas y quitas cada equipo. Está dividida en secciones según lo que hace cada dispositivo, y cada sección empieza cerrada.

![La pestaña Dispositivos](img/mobile-devices.webp "La línea de estado, los filtros Acuario, Marca y Mostrar, y una tarjeta cerrada por cada tipo de dispositivo.")

## La página Dispositivos {#the-devices-page}

### La línea de estado {#devices-health-line}

Bajo el título, una línea resume tus equipos: **18 dispositivos · Todo funciona** en verde, o **18 dispositivos · 2 requieren atención** en naranja. Se pone roja cuando hay agua o un fallo de por medio. Toca la parte que habla de atención y **Mostrar** pasa a **Requiere atención**. La línea cuenta solo dispositivos, y los que llevan un tiempo inactivos no se cuentan. Se oculta mientras carga la lista y cuando no tienes dispositivos.

### Filtros {#devices-filters}

Tres selectores están bajo la línea de estado. Con texto grande pasan a una segunda línea.

- **Acuario**: **Todos**, o un acuario. Solo aparece si tienes más de un acuario.
- **Marca**: **Todas las marcas**, o una marca. Todo lo que fabrica Cora cuenta como una sola marca, **Cora**, y el menú la pone primero, seguida de las demás marcas de la A a la Z. Solo aparece si tienes más de una marca.
- **Mostrar**: **Todos** o **Requiere atención**.

El teléfono recuerda tus elecciones mientras Cora Mobile siga abierta.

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

Una fila muestra el icono del dispositivo con una pequeña marca de estado en la esquina, su nombre (hasta dos líneas), una línea en palabras sencillas, una insignia de acuario cuando hace falta y una flecha. Tócala para abrir la página del dispositivo.

La línea dice qué lee el dispositivo o qué está haciendo, por ejemplo *Temperatura 25,1 °C*, *Seco*, *Agua detectada*, *Batería 15 %* o *En línea*. Las lecturas usan palabras sencillas: **Temp. aire**, **Temperatura**, **Humedad**, **CO₂**, **TDS**, **pH**, **ORP**, **Salinidad**, **Sensor de fugas**. Las filas no muestran códigos de modelo ni números de serie. Un dispositivo que se ha quedado callado dice **Visto por última vez hace 3 h**, y pasada una semana **Sin conexión desde el 21 jul**.


La sección **Hubs y controladores** siempre lista el Cora Max del acuario como **Este dispositivo**. Una fila de Neptune Apex solo aparece si de verdad tienes uno.

### A qué acuario pertenece un dispositivo {#devices-tank-badge}

Con **Todos** los acuarios, cada dispositivo físico aparece una sola vez, aunque dé servicio a varios acuarios. Su insignia los nombra todos: **RS**, luego **RS · WB100**, luego **RS +2** a partir de dos. Dos dispositivos iguales se numeran en todo el hogar, por ejemplo Cora Max 1 y Cora Max 2.

Un dispositivo que no pertenece a ningún acuario muestra **Sin acuario**. Se queda en la lista con cualquier filtro de acuario, para que puedas encontrarlo y asignarlo.

### Dispositivos inactivos {#devices-inactive}

Un dispositivo sin conexión desde hace más de 7 días está inactivo. Se ve atenuado, va al final de su sección, dice **Sin conexión desde el 21 jul** y no cuenta como que requiere atención. La sección muestra en su lugar, atenuado, **1 inactivo**. Un sensor de fugas que avisó de agua o de un fallo sigue contando.

### Qué requiere atención {#devices-needs-attention}

Un dispositivo requiere atención cuando avisa de una fuga o un fallo, cuando está sin conexión o cuando tiene la batería baja. Un dispositivo que Cora no puede comprobar nunca cuenta como correcto, ni tampoco como un problema.

### Dispositivos Bluetooth {#devices-bluetooth}

Un Cora Max lee los dispositivos EcoTech, GNC, ATI Straton e Inkbird por Bluetooth según un calendario, así que no se juzgan como un dispositivo siempre conectado. Tras dos lecturas perdidas más 5 minutos (unos 65 minutos con la lectura habitual cada 30 minutos), la fila se pone naranja y dice **Sin noticias desde hace 1 h**. Todavía no cuenta como que requiere atención. A las 6 horas está sin conexión: roja, contada, y dice **Sin conexión desde las 14:20** (hoy) o **Sin conexión desde el 21 jul**. Un dosificador Versa es más estricto. Va con retraso tras una lectura perdida más 5 minutos (unos 35 minutos) y está sin conexión a las 2 horas. Cuando todos los Cora Max que leen el dispositivo están a su vez sin conexión, la fila es gris, dice **Desconocido, Cora Max está sin conexión** y no se cuenta. La fila de ese Cora Max dice qué pasa.

### Controlar un dispositivo a distancia {#remote-control}

La página de un dispositivo dice si puedes controlarlo a distancia, a través del Cora Max del acuario: **Control remoto: listo**, o **Control remoto: no disponible** con un motivo. Los motivos son *ningún dispositivo Cora de este acuario lo está ejecutando ahora* y *el dispositivo Cora que lo ejecuta lleva un rato sin conectarse*. Más detalles en [Más de un dispositivo Cora](/help/mobile-multi-device).


## Añadir equipos {#adding-equipment}

1. En la pestaña **Dispositivos**, toca **+** (**Agregar dispositivo**) arriba. Cuando todavía no hay nada en la lista, la página tiene además un botón **Agregar dispositivo**.
2. Elige **Productos Cora** para los dispositivos de Cora, u **Otras marcas** para el resto: **Neptune Apex**, **Red Sea**, **Jecod** o **AquaWiz**. En **Otras marcas** también están **Mobius (EcoTech)**, **GNC**, **ATI**, **Inkbird**, **Hydor**, **Meross** y **Cámara**.
3. Sigue los pasos de la marca. Según la marca, es un escaneo de red, una dirección IP, un inicio de sesión o una clave de dispositivo. [Conectar tus equipos](/help/mobile-connections) tiene los pasos de cada marca.
4. Elige el acuario al que pertenece.

![La lista de marcas de Agregar dispositivo](img/mobile-add-device-brands.webp "Elige la marca del equipo que vas a agregar.")


Una fila que necesita un Cora Max en el acuario (EcoTech, GNC, ATI, Inkbird, Hydor y Cámara) aparece en gris y dice **Requiere Cora Max** hasta que el acuario tiene uno.

:::note Sin un Cora Max, algunos equipos son solo locales
A los equipos Neptune Apex, Red Sea y Jecod se llega por tu red doméstica o por Bluetooth. Sin un Cora Max, la pantalla de añadir dice *Sin Cora Max, esta integración solo funciona localmente en la app Mobile.* Tu teléfono solo los lee y los controla mientras está en la misma red (o al alcance del Bluetooth). Fuera de casa ves las últimas lecturas que guardó tu teléfono y no puedes controlarlos. Un Cora Max en el acuario los lee a todas horas y transmite tus órdenes. Más información en [Conectar tus equipos](/help/mobile-connections#local-only).
:::

Cuando añades un equipo de tu red, tu teléfono tiene que estar en la misma red que el equipo.

### Capacidad de Bluetooth {#bluetooth-capacity}

Un Cora Max reparte su Bluetooth entre todos los equipos que lee, así que solo puede con una cantidad limitada. Cuando agregas una red EcoTech, una luz GNC, una luz ATI, un monitor Inkbird o una bomba Jecod que se conecta por Bluetooth, Cora comprueba antes cuánto trabajo tiene el Cora Max del acuario. Normalmente no ves nada. Si no, aparece uno de dos mensajes:

- **El Bluetooth se está saturando**: *Este Cora Max está cerca de su límite de Bluetooth. Más dispositivos podrían actualizarse con menos frecuencia. Añade un segundo Cora Max si piensas añadir más.* Toca **Continuar** para agregar el dispositivo de todos modos, o **Cancelar**.
- **Límite de Bluetooth alcanzado**: *Este Cora Max ha alcanzado su límite de Bluetooth. Añade un segundo Cora Max para estos dispositivos.* El dispositivo no se agrega. Toca **Aceptar**.

Cora comprueba el Cora Max principal del acuario o, si no hay ninguno elegido, el Cora Max con más margen. Más en [Más de un dispositivo Cora](/help/mobile-multi-device#primary-cora-max).

## Emparejar un Cora Max {#pairing-a-cora-max}

![La pantalla Añade tu Cora en Cora Mobile, buscando dispositivos](img/mobile-add-device.webp "Agregar dispositivo y luego Cora. Cora Mobile busca en tu Wi-Fi y por Bluetooth, con Introducir dirección IP manualmente debajo.")

**Cora** es como se empareja un Cora Max nuevo. Encuentra las unidades que ya están en tu Wi-Fi, o las que están cerca por Bluetooth. Si no encuentra la tuya, usa **Introducir dirección IP manualmente** en la misma pantalla. Todos los pasos están en [Configurar Cora Max](/help/max-setup).

## La página de un dispositivo {#a-devices-page}

Toca cualquier dispositivo de la lista para abrir su página. Sus controles están en la página. Un menú de tres puntos arriba a la derecha tiene **Renombrar**, **Alertas**, **Ajustes** y **Quitar dispositivo**, y muestra solo lo que admite el dispositivo.

- **Estado** muestra su estado, el **Modelo** y el **Firmware** y, cuando el dispositivo no funciona con normalidad, cuándo supo Cora de él por última vez (**Visto por última vez**). El número de serie y otros identificadores (ID del dispositivo, ID de hardware, dirección MAC) quedan ocultos hasta que tocas **Mostrar detalles**. Toca **Ocultar detalles** para cerrarlos de nuevo.
- **Acuarios**, en **Ajustes** del menú, muestra a qué acuario (o acuarios) está asignado, o **Ningún acuario asignado**. Toca **Cambiar** para reasignarlo.
- **Conexión**, también en **Ajustes**, es donde editas su dirección IP, su inicio de sesión o su clave de dispositivo.
- **Quitar dispositivo** está en el menú.

Cora Max y Neptune Apex pueden servir a más de un acuario, así que su selector de acuario es una lista de casillas. Cora Max se puede asignar hasta a cuatro. Consulta [Más de un dispositivo Cora](/help/mobile-multi-device). Todo lo demás sirve a un solo acuario a la vez. Elegir uno distinto mueve el dispositivo ahí y lo quita del anterior.

:::warning Asigna el acuario antes de fiarte de las lecturas
Un dispositivo sin acuario sigue informando, pero sus números no tienen dónde ir. Si un dispositivo que acabas de añadir no sale en ningún panel, revisa esto primero.
:::

Lo que hacen los controles de cada marca está en [Controlar tus equipos](/help/mobile-device-control). Qué parámetro alimenta cada lectura de un dispositivo se fija en [Asignación de parámetros](/help/mobile-probes).

## Cambiar el nombre {#renaming}

Abre el dispositivo y toca **Renombrar** en su menú de tres puntos. Ponle el que usas en el día a día, como "Retorno", "Gyre izquierdo" o "Calentador del sump". El nombre sale en los widgets, en las alertas y en todo lo que le preguntes a Cora.

Los nombres pueden tener hasta 40 caracteres. Deja el nombre vacío para volver al nombre propio del dispositivo. Si dos dispositivos del mismo tipo no tienen nombre, Cora los distingue con un código corto después del nombre. Cora nunca usa un número de serie como nombre. Allí donde se lista un dispositivo, por ejemplo en Asignación de parámetros o en el editor del panel de Cora Max, aparece con el nombre que le diste; su número de serie o ID solo están tras **Mostrar detalles** en su página.

El nombre nuevo solo se aplica en Cora. No cambia el nombre en la app del propio fabricante.

## Comprobar si un dispositivo está bien {#health}

Empieza por la parte de arriba de la pestaña Dispositivos. La línea de estado dice **Todo funciona** o cuántos dispositivos requieren atención, y la nota de cada sección te indica dónde mirar. Cada fila lleva una pequeña marca de estado sobre su icono:

| Marca | Qué significa |
|---|---|
| Gris | Cora todavía no lo sabe |
| Verde | Informa con normalidad |
| Naranja | Requiere atención, por ejemplo una batería baja o un dispositivo Bluetooth con retraso |
| Roja | Sin conexión, o una alarma como agua o un fallo |

Para ver más, abre el dispositivo. Su sección **Estado** muestra cuándo supo Cora de él por última vez. Lo que quieres ver es una hora reciente y ningún aviso.

| Lo que ves | Qué significa |
|---|---|
| Una hora de actualización reciente | Funciona con normalidad |
| "Actualizado hace 3 h" en algo que solo informa cada pocas horas | Todo bien |
| "No se pudo contactar…" | Un problema de red, o el dispositivo está apagado |
| "…rechazó el inicio de sesión" | Hay que volver a conectar la cuenta del fabricante. Abre el dispositivo e inicia sesión otra vez |
| "Esperando a Cora Max" | Un monitor Inkbird que acabas de añadir: aparece en cuanto un Cora Max lo haya leído |
| Lecturas más antiguas cuando estás fuera | Normal en Apex, Red Sea y Jecod sin un Cora Max en el acuario (mira más arriba) |
| Nada | Nunca ha informado. Revisa el acuario asignado y la conexión |

Cuando un dispositivo deja de informar, Cora puede avisarte. Los tiempos están en [Alertas y umbrales](/help/mobile-alerts). Para cualquier otra cosa, consulta [Solución de problemas](/help/troubleshooting).

## Quitar un dispositivo {#removing-a-device}

Abre el dispositivo y toca **Quitar dispositivo** en su menú de tres puntos, o desliza su fila hacia la izquierda en la pestaña Dispositivos. Cora te pide que confirmes: *"{name} se quitará de Cora. El dispositivo en sí no se restablece ni se modifica."*

**Tus lecturas se conservan.** Al quitar un dispositivo, Cora deja de recoger datos nuevos de él. El historial que ya había reunido se queda en el acuario, y los widgets que lo usaban conservan sus lecturas pasadas.

Pierdes la conexión en directo. Si el dispositivo se conectaba con una cuenta del fabricante, también pierdes el inicio de sesión guardado, así que tendrás que iniciar sesión otra vez si lo vuelves a añadir.

:::tip Silencia un dispositivo ruidoso sin quitarlo
Si un dispositivo funciona bien pero avisa demasiado, cambia sus umbrales o sus ajustes de notificación en [Alertas y umbrales](/help/mobile-alerts). Mantienes la conexión y los datos, y se acaba el ruido.
:::

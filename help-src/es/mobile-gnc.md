---
title: Luces GNC
description: Agrega una luz GNC (BluRay X) a Cora, mira su salida, sus temperaturas y su horario, inicia una tormenta o ajusta colores a mano, y automatiza o controla por voz una tormenta.
section: Cora Mobile
reviewed: 2026-12-22
order: 19
group: Equipment
twin: max-device-control
---

Usa esta página para agregar una luz GNC a Cora (el modelo es la **BluRay X**), ver lo que está haciendo e iniciar una tormenta o ajustar los colores a mano. Empieza en **Dispositivos → Agregar dispositivo → GNC**.

## Qué necesitas {#what-you-need}

- Un Cora Max en el acuario, cerca de la luz. Cora Max lee la luz por Bluetooth y le envía tus órdenes. Sin uno, la fila **GNC** muestra **Requiere Cora Max** y se queda en gris.
- Tu teléfono cerca de la luz mientras la agregas, con el Bluetooth activado y el permiso de Bluetooth para Cora. Tu teléfono hace la primera búsqueda.
- Para ver y editar el horario y los programas de la luz, tu cuenta GNC (la que usas en la app GNC Neeos). Esta parte es opcional.

## Agregar una luz {#adding-a-light}

1. Ve a **Dispositivos → Agregar dispositivo → GNC**.
2. Tu teléfono busca luces cercanas por Bluetooth, igual que con una Radion. Cada luz encontrada muestra su nombre y la intensidad de su señal. Si no aparece nada, verás *No se encontró ninguna luz GNC. Acércate y vuelve a buscar.* Toca **Buscar de nuevo**.
3. Elige tu luz y toca **Vincular a…**, y luego elige el acuario en la hoja que se abre.
4. Después viene el paso de la cuenta GNC. Si ya vinculaste una cuenta antes, puedes tocar **Usar** con su correo, o **Iniciar sesión con otra cuenta GNC**. O toca **Continuar sin cuenta GNC**: entonces usas solo Bluetooth, y la luz sigue funcionando con Cora Max.
5. Ponle nombre en **Pon nombre a la luz** (el nombre es opcional) y toca **Añadir**.

Una luz pertenece a un solo acuario. Si la agregas a otro acuario, deja de estar en el primero. Agregar una luz no escribe nada en la propia luz.

Antes de guardar la luz, Cora puede comprobar cuánto trabajo tiene el Bluetooth del Cora Max. Mira [Capacidad de Bluetooth](/help/mobile-devices#bluetooth-capacity).

## Vincular tu cuenta GNC {#linking-your-gnc-account}

Al vincular tu cuenta GNC, Cora puede mostrar el horario de la luz y el nombre del programa, incluso sin un Cora Max cerca. Lo haces en el paso de la cuenta al agregar una luz, o más tarde con **Vincular cuenta GNC** en la página de la luz.

1. Inicia sesión con el correo y la contraseña que usas en la app GNC Neeos y toca **Conectar**.
2. En *Elige a qué acuario pertenece cada luz.*, elige un **Acuario** para cada luz de la cuenta.
3. Decide sobre **Mantener la sesión**. Viene activado. Con él activado, Cora guarda tu contraseña de GNC cifrada y vuelve a iniciar sesión sola. Con él desactivado, Cora guarda solo un inicio de sesión temporal y te envía una notificación cuando tengas que iniciar sesión de nuevo.
4. Toca **Vincular a Cora**.

Cora revisa tu cuenta GNC cada 15 minutos. Si GNC deja de aceptar el inicio de sesión, recibes una notificación **Volver a conectar GNC** y la sección **Cuenta GNC** de la luz dice **Hay que iniciar sesión**. Toca **Volver a conectar** para iniciar sesión de nuevo.

**Desvincular cuenta** en la página de la luz hace que Cora deje de leer el horario de esa luz desde GNC y olvide el inicio de sesión guardado para ella.

## La página de la luz {#the-lights-page}

Abre la luz desde la pestaña **Dispositivos**, o toca su tarjeta en el panel (mira [En el panel](#on-the-dashboard)). De arriba abajo, la página muestra:

- **Estado**: el modelo, el firmware y cuándo supo Cora de la luz por última vez.
- **Controles**: **Tormenta** y **Colores** (más abajo). Solo aparecen cuando un Cora Max lee la luz.
- **Horario**: el programa que ejecuta la luz y un gráfico de su día, con **Editar horario** y **Programas** al lado (mira [Programas](#programs)). Sin una cuenta GNC vinculada dice *Vincula tu cuenta GNC para editar programas.* y muestra **Vincular cuenta GNC**.
- **Salida de luz actual**: lo que hace ahora cada uno de los siete canales, y la potencia estimada de la luz en vatios, calculada a partir de sus 140 W nominales. GNC no muestra valor de PAR.
- **Temperatura**: **LED 1**, **LED 2** y **Controlador**, con una advertencia cuando la luz se calienta demasiado.
- **Efectos**: **Probabilidad de nubes**, **La luna sigue la fase lunar**, la **Luna** de hoy y, cuando está activado, el **Modo manual**.
- **Conexión**: el estado del **Wi-Fi** de la luz y de la **Nube GNC**, y cuándo se vio por última vez.
- **Cuenta GNC**: **Vinculada**, **Hay que iniciar sesión**, **Actualización necesaria** o **No vinculada**.
- **Quitar dispositivo**, en el menú de tres puntos de la página. Es el único lugar para quitar una luz, tanto para el teléfono como para Cora Max: Cora Max deja de leerla y el historial se conserva.

## En el panel {#on-the-dashboard}

Una luz GNC puede estar en el panel del teléfono como una tarjeta. En el editor del panel, toca **Agregar tarjeta**, elige **Luz** (*Cualquier luz de este acuario*) y luego la luz por su nombre. Al tocar la tarjeta se abre la página de la luz GNC. Más información en [Referencia de widgets](/help/mobile-widgets). Con dos o más luces GNC en el acuario, el editor también ofrece un mosaico **Todas las luces GNC** que abre la página **Todas las luces GNC** (consulta [Todas las luces GNC](#all-gnc-lights)).

## Todas las luces GNC {#all-gnc-lights}

Cuando el acuario tiene varias luces GNC, toca la fila del grupo **GNC** en **Dispositivos**, o el mosaico **Todas las luces GNC** del panel, para abrir la página **Todas las luces GNC**. Tiene las mismas acciones que la página de una sola luz. Arriba, el chip **Todo el acuario** y un chip por cada luz te permiten trabajar con todas las luces a la vez o con una sola. Con **Todo el acuario** seleccionado, el anillo **Brillo**, **Editar horario** y **Usar este programa** se aplican a cada luz seleccionada, porque las luces de un mismo acuario GNC comparten un programa.

## Brillo y modos {#brightness-and-modes}

**Brillo** es un anillo en la página de la luz, como el anillo de intensidad de una Radion. Es el canal más brillante del programa, como en una luz ATI: el anillo escala todo el programa para que su canal más brillante pase a ser el valor que ajustas. **100 %** es tu programa tal como está. Arrástralo y la luz sigue al instante, a través del Cora Max que tiene al lado. Un momento después de soltar, Cora escribe el programa escalado en tu cuenta GNC y la luz lo ejecuta. Cora dice *Brillo ajustado al 60 %* y ofrece **Deshacer**. Hace falta que tu cuenta GNC esté vinculada. Sin ella, el anillo te lo dice. Con **Todo el acuario** seleccionado se aplica a cada luz seleccionada.

El **Historial de brillo** en **Ajustes de la luz** (**Ajustes** en el menú de tres puntos) lista cada cambio. **Restaurar** deja la luz como estaba en ese momento. Antes de cada cambio de programa, Cora también guarda una copia del programa anterior. La encuentras en **Antes de cada cambio** dentro de **Programas**; toca **Restaurar** para volver a ella.

**Atenuación**, **Foto** y **Peces** son modos. Elige uno y cuánto dura (1, 5, 15, 30 o 60 minutos). Después la luz vuelve a su programa, unos 5 segundos después de **Detener Atenuación** (o Foto, o Peces) si lo terminas antes. En **Ajustes de la luz → Modos**, **Nivel de atenuación** fija cuánto baja la luz. Foto y Peces fijan cada uno una parte de cada color. **Guardar** conserva tus valores y **Restablecer valores** devuelve los estándar. Los ajustes de **Atenuación**, **Foto** y **Peces** son compartidos por todas las luces GNC del acuario.

El brillo y los modos esperan mientras corre una tormenta u otro modo: *Espera a que termine la tormenta o el modo*.

## Tormenta y Colores {#storm-and-colours}

Están en Cora Max y en tu teléfono. Desde tu teléfono van al Cora Max que está junto a la luz, así que funcionan también fuera de casa, siempre que ese Cora Max esté encendido y en línea.

**Tormenta** pregunta *¿Cuánto debe durar la tormenta?* Elige 1, 5, 15, 30 o 60 minutos. Mientras dura, la página muestra cuándo termina. Justo después de iniciar una, el botón cuenta atrás **Detener en 10 s** y luego pasa a **Detener tormenta**. Tras detenerla, la luz vuelve a su programa en unos 10 segundos.

**Colores** abre siete barras: UV 405, UV 420, Blue, White, Red, Moon W y Moon B. Arrastra una barra y la luz la sigue. Los colores manuales duran hasta 30 minutos, con una cuenta atrás (*Vuelta al horario en 29:41*). Toca **Volver al horario** para terminar antes. Cerrar la hoja o salir de Cora Mobile también lo termina. No puedes ajustar colores durante una tormenta: Colores se vuelve a abrir cuando termina la tormenta.

Si una orden no puede enviarse, Cora te dice por qué, por ejemplo *Un Cora Max cerca de esta luz GNC debe estar en línea para enviar esto.* o *Cora Max no pudo conectar con la luz GNC por Bluetooth. Inténtalo de nuevo.*

## Programas {#programs}

Con tu cuenta GNC vinculada, lees y cambias los programas de la luz desde la parte **Horario** de su página. Sin una cuenta vinculada, toca primero **Vincular cuenta GNC** (*Vincula tu cuenta GNC para editar programas.*). La luz aplica un cambio en unos minutos (*Guardado. La luz lo aplicará en unos minutos.*).

- **Editar horario** abre el editor del programa que ejecuta la luz ahora. Cambia los puntos del gráfico y toca **Guardar programa**. Una plantilla de GNC nunca se cambia: al guardar se crea tu propia copia (al nombre se le añade " (Cora)") y se la das a la luz.
- **Programas** abre la lista de programas de tu cuenta GNC. El que ejecuta la luz está marcado como **En uso**, las plantillas propias de GNC como **Plantilla GNC**, y cada fila muestra su descripción y cuántos puntos tiene. Toca una fila para **Usar este programa**, **Editar programa**, **Duplicar** o **Eliminar programa**. Una plantilla solo se puede duplicar (*Duplícala y edita la copia.*), y el programa en uso no se puede eliminar hasta que uses otro. **Eliminar programa** pide confirmación, y **Duplicar** pide un nombre y una descripción opcional para la copia.
- **Nuevo programa**, el botón al final de la lista, empieza un programa nuevo en el editor.
- El menú de arriba a la derecha tiene **Restablecer al predeterminado de GNC**, que tras tu confirmación devuelve el horario de la luz a los ajustes de fábrica de GNC.

Al final del editor, **Ajustes del programa** incluye: **Nombre del programa** (de 1 a 60 caracteres), **Descripción (opcional)** (hasta 1000 caracteres), **Probabilidad de nubes**, **Luz de luna** (con **Luna azul** y **Luna blanca**) y **La luna sigue la fase lunar**, que necesita la luz de luna encendida. Un programa tiene de 3 a 48 puntos. El editor tiene el mismo anillo **Brillo** que el de la Radion (mira [EcoTech](/help/mobile-ecotech#radion)). Si GNC no acepta un cambio, Cora lo dice y no se cambia nada. El editor también tiene **Desplazar**, **Fin** y **Cargar desde otra luz** (consulta [Herramientas del editor de horarios](/help/mobile-straton#editor-tools)).

## Mapa de luz y grupos de luces {#light-map-and-groups}

**Mapa de luz** (un cubo) en la página de la luz abre el mapa de todo el acuario. En el mapa, el PAR es una estimación a partir del horario de la luz, igual que en las otras marcas. Una luz GNC también puede formar parte de un grupo de luces, con otras luces GNC o con luces de otras marcas. Mira [Grupos de luces, mapa de luz y disposición](/help/mobile-lights).

## Alertas {#alerts}

- **Alerta de sobretemperatura**, un interruptor en la página de la luz, viene activada. Te avisa cuando la luz indica sobrecalentamiento o llega a 60 °C, y otra vez cuando todo vuelve a estar bien. La propia página muestra una advertencia desde 57 °C y una crítica desde 60 °C.
- Una luz aparece en línea mientras Cora haya tenido noticias de ella dentro del mayor de estos plazos: 60 minutos o tres intervalos de lectura (unos 90 minutos con el intervalo habitual de 30 minutos). Si se queda en silencio más tiempo, recibes *ha dejado de informar*. Cuenta que la luz informa si el Cora Max o tu cuenta GNC vinculada tuvo noticias de ella. Revisa su alimentación eléctrica, el alcance del Bluetooth y que el Cora Max esté encendido. Más en [Alertas y umbrales](/help/mobile-alerts#stopped-reporting).

El interruptor **La luz deja de responder** en la página de la luz está activado al principio. Si lo apagas, Cora ya no envía la alerta *ha dejado de informar* para esa luz y borra la que esté abierta. **Cambiar efectos** en **Efectos** abre los ajustes del programa, como la luz lunar y seguir la fase lunar.

## Automatizaciones, voz y Registro de actividad {#automations-voice-activity}

- **Automatizaciones.** En tu teléfono, la acción **Controlar un dispositivo EcoTech, GNC o ATI** lista tus luces GNC. Una luz GNC tiene dos pasos: **Iniciar una tormenta** (con **Duración de la tormenta**, de 1 a 60 minutos) y **Detener la tormenta**. Las escenas de Cora Max tienen los mismos dos pasos en **Controlar una luz GNC**. Mira [Automatizaciones](/help/mobile-automation).
- **Voz.** Pídeselo a Cora Assistant o a Cora Max: *"Inicia una tormenta en la luz del acuario durante 10 minutos."* o *"Detén la tormenta."* Cora te pide un sí antes de hacerlo. Esto necesita Cora Max 0.28.192 o más reciente, o un Cora Mobile reciente. Los colores y los programas no se pueden ajustar por voz.
- **Registro de actividad.** Los inicios y paradas de tormenta y los colores manuales aparecen en el [Registro de actividad](/help/mobile-activity), en el teléfono y en Cora Max.
- **Más reglas.** El problema de dispositivo **Luz GNC demasiado caliente** puede iniciar una regla. Cómo juzga la pestaña Dispositivos a una luz que se ha quedado callada está explicado en [Dispositivos Bluetooth](/help/mobile-devices#devices-bluetooth).

## Qué funciona fuera de casa {#away-from-home}

- Con tu cuenta GNC vinculada: el horario, el nombre del programa, si GNC ve la luz, las alertas de temperatura y la edición de programas.
- Con un Cora Max junto a la luz y en línea: **Tormenta**, **Colores**, y las tormentas iniciadas por una automatización o por voz.
- Solo lectura, siempre: la salida en vivo, los efectos y el estado del Wi-Fi.

Cambiar el Wi-Fi de la luz desde Cora Mobile no es posible, así que allí no hay botón para ello. Usa la app GNC Neeos. Cora Max muestra **Cambiar Wi-Fi** en los ajustes de la luz, pero está desactivado hasta que se haya probado.

## Solución de problemas {#troubleshooting}

- **No se encuentra ninguna luz.** Acércate más a la luz, comprueba que el Bluetooth esté activado y que Cora tenga permiso, y toca **Buscar de nuevo**.
- **No aparecen Tormenta ni Colores en la página.** Ningún Cora Max lee todavía la luz. Acerca un Cora Max a la luz y comprueba que esté encendido.
- *Ningún Cora Max lee todavía esta luz GNC. Coloca un Cora Max cerca y vuelve a intentarlo. No se envió nada.* Misma solución.
- *Demasiados cambios en poco tiempo, así que este no se envió.* Espera un momento e inténtalo de nuevo.
- *GNC no aceptó ese correo y esa contraseña.* Usa el inicio de sesión de la app GNC Neeos. Si la página dice *Activa tu cuenta de GNC en la app Neeos y luego vuelve a conectar.*, hazlo primero.

La misma luz en la pantalla de pared se explica en [Controlar equipos desde Cora Max](/help/max-device-control#gnc).

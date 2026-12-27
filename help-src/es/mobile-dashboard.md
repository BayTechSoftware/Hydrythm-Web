---
title: Leer tu panel
description: Cómo leer el panel de Cora, desde las acciones rápidas y las tarjetas de hoy hasta la antigüedad de las lecturas, los colores y todo lo del acuario.
section: Cora Mobile
reviewed: 2026-12-22
order: 6
group: Your dashboard
---

El panel muestra un acuario. Arriba están el nombre del acuario y cuatro botones, y después tus secciones: las tarjetas de hoy, tus **widgets** y todo lo demás del acuario. Cada widget es una tarjeta. Tú decides qué va en él, como se explica en [Editar tu panel](/help/mobile-dashboard-editing).

![Un panel de Cora Mobile](img/mobile-dashboard.webp "La cabecera del acuario y la tarjeta de Reef Buddy, y después medidores, valores, gráficos y tarjetas de dispositivos.")

## La cabecera del acuario {#the-tank-header}

El nombre del acuario está arriba. Tócalo para abrir el menú del acuario:

- Tus acuarios, en **Cambiar de acuario**.
- **Cambiar nombre**, para cambiar el nombre del acuario.
- **Editar acuario**, que abre [el perfil del acuario](/help/mobile-tank-profile).

Si tienes más de un acuario, también puedes deslizar hacia los lados para pasar de uno a otro. Consulta [Gestionar tus acuarios](/help/mobile-tanks).

Debajo del nombre hay cuatro botones:

- **Registrar test**, para anotar a mano las lecturas de tus kits de pruebas.
- **Alimentar** abre el menú Alimentar, en todos los acuarios. Muestra tus escenas vinculadas como **Iniciar comida** y **Terminar comida**, después, en un acuario con un Neptune Apex, los ciclos de alimentación de **A** a **D** de tu Apex, y luego **Registro de alimentación**. Donde no hay ninguna escena vinculada, **Crear escena** crea una. **Editar** abre una escena vinculada, y una escena temporizada en marcha muestra el tiempo que le queda y **Detener**. En los ciclos del Apex, tu Apex decide qué se pausa y cuándo vuelve, según lo configuraste allí. Mientras un ciclo está en marcha, el botón muestra cuál, por ejemplo **Feed A**. Tócalo y elige **Cancelar alimentación** para terminarlo antes. Fuera de casa, un Cora Max del acuario envía la orden del Apex por ti. **Registro de alimentación** anota una comida que se sale de tu rutina. Consulta [El diario](/help/mobile-journal) y [Pausar todo para dar de comer](/help/mobile-automation#pause-for-feeding).
- **Mantenimiento**, para las tareas del acuario.
- **Preguntarle a Cora**, que abre el [Asistente](/help/mobile-assistant).

Mientras un modo alimentación, una escena o una dosis está en marcha, encima de los botones aparece una barra con su nombre y un botón **Detener**. Toca la barra para ver **En curso**, con una fila por cada cosa en curso y su reloj. **Detener** está donde Cora puede detener ese tipo de cosa. Después la fila dice **Detenido**, o **Sin confirmar** si el dispositivo no lo confirmó. Una alimentación iniciada fuera de Cora no muestra barra.

## Hoy {#today}

**Hoy** tiene hasta tres tarjetas. El encabezado solo aparece cuando hay una tarjeta.

- **Alertas.** Dice cuántas alertas hay activas y las nombra. Tócala para abrir **Umbrales de alerta**. Si no hay ninguna, una línea dice **Sin alertas**.
- **Para hoy.** La tarea de mantenimiento pendiente o atrasada más antigua, con el número de las demás. Toca **Listo** para completarla. Puedes deshacerlo justo después.
- **Reef Buddy.** El resumen de hoy, que se explica abajo.

Toca **×** para quitar una tarjeta. Las tarjetas de alertas y de **Para hoy** vuelven después de medianoche, o antes si aparece una alerta o tarea nueva. Quitar una tarjeta no borra la alerta ni termina la tarea. Puedes ocultar toda la sección **Hoy** en **Editar panel**.

## La tarjeta de Reef Buddy {#the-reef-buddy-card}

Esta línea de **Hoy** muestra el titular del último resumen. También dice si hay lecturas que revisar, y da la fecha cuando el resumen no es de hoy. Tócala para abrir el resumen completo, o ciérrala con **×** por ese día. Aún puedes abrirlo desde **Reef Buddy** en **Más para este acuario**. Más información en [Reef Buddy](/help/mobile-reef-buddy).

## Cómo leer un widget de parámetro {#how-to-read-a-parameter-widget}

Un widget de un **parámetro medido** muestra la lectura bajo el nombre del parámetro. Las tarjetas de dispositivos y controles, como una toma, una unidad de dosificación o una bomba, muestran su propio estado.

La antigüedad, como `1h` o `2d`, aparece cuando una lectura tiene más de 15 minutos. Indica cuánto hace que la fuente confirmó ese valor por última vez, no cuándo se actualizó la pantalla. En una sonda, es cuándo se comunicó su dispositivo por última vez, así que una lectura estable de una sonda que funciona sigue reciente aunque el número no cambie. En un resultado de kit de pruebas o de ICP, es cuándo hiciste la prueba. Una antigüedad que no para de crecer en una sonda significa que su dispositivo ha dejado de informar.

En las tarjetas **Medidor**, **Gráfico** y **Estado**, una pequeña marca de fuente acompaña a la antigüedad. Toca cualquier widget de parámetro para ver de dónde viene el número: una sonda, un controlador, un resultado de laboratorio o tú con un kit de pruebas.

Bajo el encabezado **Parámetros**, una línea dice cuándo se actualizaron las lecturas. Si termina en **vía Cora + Cora Cloud**, tócala para ver cómo llegaron a tu teléfono.

:::note Por qué importa la antigüedad
Una lectura de alcalinidad perfecta de hace cuatro días no es tu alcalinidad de hoy. Mira la antigüedad antes de actuar según un número.
:::

## Colores {#colours}

Una tarjeta cuya lectura está dentro del rango no lleva ningún aviso. Cuando algo necesita atención, toda la tarjeta cambia de color, muestra un pequeño signo de advertencia y, si hay sitio, dice por qué.

| Lo que ves | Significado |
|---|---|
| Una tarjeta normal | Dentro del rango de este parámetro, o no hay rango con el que valorarla |
| Tarjeta ámbar: **Cerca del límite** | **Aún dentro del rango**, en su última décima parte |
| Tarjeta ámbar: **Por encima del objetivo** o **Por debajo del objetivo** | Justo fuera de un rango **que propone Cora** |
| Tarjeta roja: **Por encima del objetivo**, **Por debajo del objetivo** o **Fuera de rango** | Fuera de tu rango, o bastante fuera del de Cora, y conviene hacer algo |

Las palabras exactas dependen de la tarjeta. La marca de un medidor también está en verde mientras la lectura está dentro del rango.

:::note Ámbar suele querer decir "bien por ahora, pero desviándose"
Hay dos matices.

**Un rango que fijas tú es un límite firme.** Si lo cruzas, la tarjeta pasa directamente a rojo. Un rango **que propone Cora** es más flexible. Al cruzarlo se muestra en ámbar durante el primer 10 % fuera del límite, y en rojo a partir de ahí.

**Un límite de un solo lado**, como un máximo para un contaminante o un mínimo para un nutriente, solo se valora por ese lado.
:::

Para cambiar un rango, mantén pulsado el widget. Más información en [Alertas y umbrales](/help/mobile-alerts).

## Tarjetas que aparecen y desaparecen {#cards-that-come-and-go}

Algunas tarjetas solo aparecen cuando hay algo que decir. La mayoría están debajo de los cuatro botones, encima de tus secciones.

| Tarjeta | Cuándo aparece | Qué tocar |
|---|---|---|
| **Nueva versión** | Hay una versión más reciente de Cora en el App Store o en Google Play. La línea está debajo del logotipo, en todos los acuarios | **Actualizar**. En iPhone se abre el App Store. En Android la actualización se descarga en segundo plano y después tocas **Reiniciar**. La **X** oculta la línea durante una semana |
| **Registra tu primera prueba de agua** | Sin lecturas y sin equipos vinculados | La tarjeta. Consulta [Configurar Cora Mobile](/help/mobile-setup#the-first-test-card) |
| **¿Estás empezando un acuario nuevo?** | En un acuario sin ninguna lectura. Cuando empiezas, pasa a ser **Continuar el ciclado** | La tarjeta, para empezar el ciclado guiado. Consulta [Itinerarios guiados](/help/mobile-journeys) |
| **Un resultado de laboratorio de {lab} te está esperando.** | Un laboratorio envió un resultado y Cora necesita saber de qué acuario es | **Elegir acuario**. Consulta [ICP e informes de salud](/help/mobile-icp-health) |
| Aviso del perfil (**Desbloquea perspectivas más inteligentes**) | El perfil del acuario está completo en menos de un 80 % | La tarjeta, para seguir con el perfil |
| **Prueba de Cora Advanced: quedan 9 días** | Los últimos días de tu prueba gratuita | La tarjeta, o **Mantener Advanced**. Consulta [Planes y suscripciones](/help/mobile-plans) |
| **¿Cómo alimentas normalmente?** | No has configurado una rutina de alimentación | **Configurar rutina** |
| *Las lecturas de Red Sea han dejado de actualizarse.* | Nada está leyendo los equipos Red Sea de este acuario | Consulta [Alertas y umbrales](/help/mobile-alerts) |
| *Aún no hay lecturas* (bajo **Parámetros**) | El acuario todavía no tiene lecturas | **Configurar acuario** |
| *No se pudo acceder a tus lecturas: mostrando lo que hay en caché.* (bajo **Parámetros**) | Cora no puede cargar las últimas lecturas, a menudo por falta de conexión | **Reintentar** |

Un acuario con una cámara tiene además una sección **Cámaras**. Toca **Ver en vivo** para ver la imagen.

## Más para este acuario {#below-the-widgets}

![El final del panel en Cora Mobile](img/mobile-dashboard-foot.webp)

Esta sección lleva al resto de pantallas del acuario, en cuatro grupos:

- **Control**: **Escenas**, **Automatizaciones** y **Registro de actividad**.
- **Cuidado**: **Mantenimiento**, **Registro de alimentación** y **Fauna**.
- **Registros**: **Diario**, **Historial**, **Umbrales de alerta** y **Reef Buddy**. **Historial** abre el historial de cualquier parámetro que tenga datos, aunque no tenga widget. Consulta [Ver un parámetro a fondo](/help/mobile-metric-detail).
- **Acuario**: **Dispositivos** (los de este acuario), **Editar acuario**, **Unidades** y **Compartir instantánea**. Consulta [Compartir tu acuario](/help/mobile-sharing).

Puedes mover **Más para este acuario** en **Editar panel**, pero no desactivarlo.

## Tocar y mantener pulsado {#tapping-through}

Toca cualquier widget de parámetro para abrir su detalle. Verás todo el historial en un gráfico, cada fuente que lo ha informado y tu banda de alerta. Desde ahí puedes comparar fuentes, excluir una lectura errónea o registrar el cuidado de una sonda. Consulta [Ver un parámetro a fondo](/help/mobile-metric-detail).

**Mantén pulsado** un widget de parámetro para fijar su rango de alerta directamente desde el panel.

## Si un widget no muestra ningún valor {#if-a-widget-has-no-value}

Un widget muestra un valor en cuanto recibe uno. Si está vacío, suele ser por una de estas razones:

- El dispositivo está desconectado. Revisa la pestaña **Dispositivos**.
- El parámetro todavía no tiene fuente. Regístralo a mano o conecta un equipo que lo informe.
- Nunca se ha informado ni registrado nada de ese parámetro.

Una lectura antigua no desaparece solo porque sea más antigua que la ventana del gráfico. Se queda en el widget con su antigüedad, así que un valor viejo parece viejo y no parece que falte.

Para cualquier otra cosa, consulta [Solución de problemas](/help/troubleshooting#a-widget-shows-no-value).

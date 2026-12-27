---
title: Referencia de widgets
description: Todos los widgets del panel de Cora Mobile, desde estilos de número, medidores y gráficos hasta tarjetas combinadas, de dosificación y de dispositivos.
section: Cora Mobile
reviewed: 2026-12-22
order: 9
group: Your dashboard
---

Un widget es una tarjeta de tu panel, y muestra una sola cosa. Esta página repasa cada tipo y lo que puedes configurar en él.

Los widgets se añaden y se colocan en [el editor del panel](/help/mobile-dashboard-editing). Toca ahí un widget para abrir sus ajustes: **Tipo** y **Parámetro** en un widget de parámetro, la toma o el dispositivo en los demás, después **Ancho** y **Alto**, y **Rango de tiempo** en un gráfico.

![La hoja de ajustes de un widget en Cora Mobile](img/mobile-widget-config.webp "La mitad inferior de los ajustes de un widget: el parámetro, el ancho, el alto y el rango de tiempo, y después Quitar y Listo.")

## Los tipos de widget {#the-widget-types}

| Tipo | Muestra |
|---|---|
| **Esencial**, **Rango**, **Tendencia**, **Cambio**, **Detallado** | Una lectura como número, en cinco estilos |
| **Medidor** | La lectura sobre una escala |
| **Gráfico** | La tendencia en el rango de tiempo que elijas |
| **Estado** | La lectura en texto |
| **Combinado** | Varias lecturas en una tarjeta |
| **Dosificación** | Tus cabezales dosificadores en una tarjeta |
| **Toma** | Un control de tres posiciones: Auto, Apagado, Encendido |
| **Meross** | Una toma Meross: Encendido o Apagado y su próxima programación |
| **ReefBeat** | Un equipo Red Sea, con su propio resumen |
| **Módulo del Apex** | Un módulo Apex instalado, como un Trident o un DŌS |
| **Jecod** | Una bomba Jecod, con su modo y su intensidad |
| **Hydor** | Una bomba Hydor Koralia, con lo último que Cora fijó |
| **Radion** | Una luz EcoTech Radion, una malla de Radion vinculada, una luz GNC o una luz ATI Straton X |
| **Versa** | Una dosificadora EcoTech Versa, con sus cabezales |
| **Cámara** | Una vista en directo de una de tus cámaras, de hasta tres columnas de ancho y dos filas de alto |

Las tarjetas que van después de **Toma** son tarjetas de **dispositivo**. Cada una pertenece a un equipo en lugar de a un parámetro, y muestra lo que ese equipo informe. Cora Max también tiene una tarjeta de **Escena**, que se añade en Cora Max. Consulta [Editar el panel de Cora Max](/help/max-dashboard-editing).

Solo ves estas tarjetas cuando ya tienes el dispositivo. Las tarjetas de Radion, Versa, Hydor, GNC y ATI se agregan en el editor del panel desde **Luz**, **Bomba de circulación**, **Bomba**, **Skimmer** o **Dosificadora**. Una toma Meross se añade con **Toma**.

## Tamaño {#sizing}

**Ancho** y **Alto** pueden ser **1×** o **2×**, así que un widget ocupa una o dos celdas de ancho y una o dos de alto. Las tarjetas **Combinado** y **Dosificación** pueden ser tan anchas como el panel. Una cámara puede llegar a **3×** de ancho. Las tarjetas de gráfico y combinadas ocupan al menos dos celdas de ancho.

## Qué muestra un widget de parámetro {#what-a-parameter-widget-shows}

Una tarjeta de parámetro muestra el nombre del parámetro y el último valor. Una lectura dentro del rango no lleva ningún aviso. Si necesita atención, la tarjeta se pone ámbar o roja y dice por qué, como **Cerca del límite** o **Por encima del objetivo**. Consulta [Colores](/help/mobile-dashboard#colours).

Cuando una lectura tiene más de 15 minutos, la tarjeta también muestra su antigüedad, como `1h` o `2d`. Más información en [Leer tu panel](/help/mobile-dashboard#how-to-read-a-parameter-widget).

Un widget de parámetro no tiene ajuste propio de rango ni de fuente. El rango sale de los umbrales de alerta del acuario (mantén pulsado el widget en el panel), y la fuente de [Asignación de parámetros](/help/mobile-probes). Toca el widget en el panel para ver todo su historial, cada fuente que lo informa y tu banda de alerta.

## Tarjetas de número {#value}

Una tarjeta de número muestra la lectura en grande. Elige un estilo:

| Estilo | Añade al número |
|---|---|
| **Esencial** | Nada. Solo el valor y el aviso, si lo hay |
| **Rango** | Una barra que muestra dónde está el valor respecto a tu objetivo |
| **Tendencia** | Cuánto ha variado y un pequeño gráfico |
| **Cambio** | La variación en grande y el valor desde el que partió |
| **Detallado** | Un gráfico más grande con el mínimo, el máximo, la media y el objetivo |

Los resultados de kit de pruebas y de laboratorio se comparan con la prueba anterior. Las sondas y los medidores automáticos se comparan con hace 24 horas.

Una tarjeta pequeña muestra menos. **Detallado** necesita una tarjeta de dos celdas de ancho y dos de alto, y se ve como **Tendencia** donde no hay sitio. **Rango** también se ve como **Tendencia** cuando no hay rango. En una tarjeta estrecha, como en un panel de 4 columnas, puede que solo veas el nombre, el valor y la unidad.

## Medidor {#gauge}

Un medidor muestra dónde está el valor en una escala. Una tarjeta grande dibuja un arco con el valor en el centro. Una pequeña muestra el valor con una barra fina debajo. Las marcas rojas aparecen en el extremo de la escala cuando el valor está cerca de ese límite o lo ha pasado. Sin rango no hay marcador.

Úsalo para los parámetros que controlas de cerca, como la alcalinidad, el pH, la salinidad o la temperatura.

## Gráfico {#graph}

Un gráfico es una línea de tendencia en el rango de tiempo que elijas: 1h, 6h, 24h, 7d, 30d o 1y. Marca el máximo y el mínimo y destaca el valor actual.

En un parámetro que mides con pruebas (con un Trident o un kit), la línea une tus pruebas reales. Si en el periodo solo hay una prueba, la línea llega desde la prueba anterior y no hay máximo ni mínimo. Si no hay ninguna prueba en el periodo, o no hay nada anterior con lo que unir una sola prueba, la tarjeta muestra **Recopilando…** en lugar de una línea.

Úsalo para todo lo que se mueve, como el pH a lo largo del día, la temperatura en una ola de calor o la alcalinidad entre dosis.

Un gráfico siempre ocupa **al menos dos celdas de ancho**. Una línea de tendencia apretada en una sola celda no dice nada, así que el editor no te deja hacerlo.

:::note Elige el rango que encaje con el parámetro
El pH sube y baja en un ciclo diario, así que con 24 horas ves el patrón. La alcalinidad cambia a lo largo de días, así que con 7 o 30 días ves mucho más.
:::

## Estado {#status}

Muestra la lectura en texto. Cuando necesita atención dice **Cerca del límite** o **Fuera de rango**. Úsalo para un parámetro que no tiene un rango útil para un medidor.

## Combinado {#combined}

Una tarjeta para varias lecturas. Toca una lectura para abrir su historial.

- **Química**: alcalinidad, calcio y magnesio.
- **Nutrientes**: nitrato y fosfato.
- **Temperatura**: las últimas 24 horas, con una fila bajo el gráfico que muestra cuándo estuvo encendido tu calentador, enfriador o ventilador. Comprueba en **Calefacción y refrigeración**, en los ajustes de la tarjeta, que cada toma tiene el nombre correcto.
- **pH y CO₂ ambiental**: los dos en un mismo gráfico. Se ofrece cuando el acuario mide el CO₂ ambiental.

## Dosificación {#dosing-tile}

Una tarjeta para los cabezales dosificadores del acuario, de tus dosificadoras Apex DŌS, ReefDose o Jecod.

- Una barra llena es lo que la bomba informa que ha suministrado.
- Una marca negra muestra dónde debería estar ya el horario.
- Una barra vacía y discontinua significa que la dosificadora no informa de las dosis suministradas. Una dosis prevista nunca se muestra como suministrada.

Azul es según el horario, ámbar es que queda poco, y rojo significa una dosis no dada, un depósito vacío o un fallo. La tarjeta escribe el motivo. También muestra la próxima dosis y lo que queda cuando la dosificadora lo informa.

La tarjeta solo muestra lo que informa la dosificadora. No puede saber si el líquido llegó de verdad al acuario, así que revisa los depósitos y analiza el agua como siempre.

En los ajustes de la tarjeta puedes ordenar los cabezales y ocultar algunos.

## Toma {#outlet}

Es un interruptor de tres posiciones para una toma, por ejemplo una toma del Apex: **Auto**, **Apagado** y **Encendido**. Tú eliges qué toma controla.

- **Auto** devuelve la toma a lo que la controla normalmente. Puede ser un horario, una regla o el controlador al que pertenece.
- **Apagado** y **Encendido** son cambios manuales. Se mantienen hasta que los vuelvas a cambiar.

:::warning Un cambio manual no caduca
Apagado significa apagado hasta que vuelvas a ponerla en Auto. Si apagas la bomba de retorno para trabajar en el acuario, vuelve a ponerla en Auto al terminar. Cora no lo hace por ti.
:::

## ReefBeat {#reefbeat}

Es una tarjeta para un equipo completo. Muestra el resumen propio del equipo en lugar de un solo parámetro, por ejemplo el estado y el depósito de un ATO, los cabezales de una dosificadora o los días que le quedan a un rollo de fieltro. Tú eliges qué dispositivo muestra.

Qué dispositivos pueden tener tarjeta depende de lo que hayas conectado. Consulta [Conectar tus equipos](/help/mobile-connections).

## Tarjetas de dosificadora {#doser-tiles}

La tarjeta de una dosificadora (un DŌS de Apex, una Versa de EcoTech o una ReefDose) muestra una fila por cabezal. El nombre de un cabezal nunca se reduce por debajo de un tamaño legible. En una tarjeta alta, la fila ocupa dos líneas, con el nombre en la primera y lo que queda en la segunda, por ejemplo *40d* y *2,8 L*. En una tarjeta baja se quita la línea de detalle y el nombre se mantiene legible.

Elige qué va primero con **Mostrar lo restante como**: **Días** o **Mililitros (mL)**. Un cabezal ReefDose sin nombre propio se muestra como el nombre del dispositivo seguido de "head" y su número. La tarjeta de una dosificadora Jecod es de solo lectura y muestra el plan diario, porque Jecod no informa de cuánto queda en la botella.

Una base Versa con más de un cabezal, como una VX-4, puede ser una sola tarjeta, como una ReefDose. En el editor, en **Dosificadora**, elige la entrada con el nombre de la base y su número de cabezales, por ejemplo *Base Versa (4 cabezales)*. La tarjeta muestra el nombre de la base y una fila por cabezal: lo que queda, y lo que el cabezal ha dosificado hoy frente a su objetivo, por ejemplo *5 / 12 mL*. El objetivo es la programación del día del propio cabezal. Una insignia junto al nombre cuenta los cabezales que conviene revisar. Toca un cabezal para abrir su página.

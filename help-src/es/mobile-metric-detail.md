---
title: Ver un parámetro a fondo
description: Toca un widget para ver todo el historial de un parámetro, comparar fuentes y parámetros, excluir una lectura errónea y registrar el cuidado de una sonda.
section: Cora Mobile
reviewed: 2026-12-27
order: 7
group: Your dashboard
---

Un widget te da un número. Tócalo para ver la historia que hay detrás de ese número.

Hay dos formas de entrar. Toca un widget del panel, o toca **Historial** en **Más para este acuario → Registros** y elige un parámetro. **Historial** lista todos los parámetros que tienen datos, aunque no tengan widget en el panel.

## Qué encuentras {#what-you-get}

![Ver un parámetro a fondo](img/mobile-metric-detail.webp "Arriba los desplegables y luego el gráfico con tu franja de alerta sombreada.")

- Un gráfico de historial. La fila de encima fija lo que muestra. **Parámetro** pasa a cualquier otro parámetro que tenga datos y conserva tu periodo. **Periodo** va de 1h, pasando por 6h, 12h, 24h, 3d, 7d, 15d, 30d, 90d, 180d y 360d, hasta Todo. **Fuente** empieza en **Todas las fuentes** y lista las fuentes que informan de este parámetro en este acuario, como *Apex*, *Cora*, *Red Sea* o *Manual*. Elige una para ver solo sus lecturas.
- **Comparar**, al final de la misma fila, dibuja un segundo parámetro en el gráfico, como alcalinidad con calcio o pH con temperatura. El botón pasa a decir **vs** y el nombre del otro parámetro. Vuelve a tocarlo para quitar la segunda línea.
- Una fila con **Más reciente**, **Mín**, **Prom** y **Máx** del periodo que tienes en pantalla.
- Iconos en la barra superior: **Lecturas** abre la lista de lecturas sin procesar, y **Registrar cuidado de sonda** anota una calibración o una limpieza. Para la alcalinidad, el calcio y el magnesio también está la calculadora de dosis, que usa el volumen del acuario de tu [perfil del acuario](/help/mobile-tank-profile) y las concentraciones de [Dosificación](/help/mobile-dosing).

La pantalla siempre se abre en 24h y **Todas las fuentes**. No recuerda lo que elegiste la última vez.

La gravedad específica (SG) siempre muestra tres o cuatro decimales, así que 1,022 no se convierte en 1,02. Es igual en Cora Mobile y Cora Max, en el panel, en el gráfico y en la lista de lecturas.

## Leer el gráfico {#reading-the-chart}

- La franja verde es tu rango de alerta, así que ves cada lectura junto a él. Para cambiar el rango, mantén pulsado el widget en el panel. Más información en [Alertas y umbrales](/help/mobile-alerts).
- Una línea discontinua marca una dosis registrada, para que puedas relacionar un cambio con lo que dosificaste.
- **Máximo 30 d** y **Mínimo 30 d** son líneas discontinuas con los extremos de los últimos 30 días.
- Un punto hueco es una lectura que excluiste.
- Con **Comparar** activado, el segundo parámetro usa el eje de la derecha.
- En **pH** con **24h**, las horas en que tus luces están encendidas aparecen sombreadas como **Luces encendidas**. Cora las toma del perfil del acuario y, si no, del programa de tus luces.

## Elegir un periodo {#choosing-a-range}

Elige el periodo que encaje con el ritmo del parámetro.

| Parámetro | Periodo útil |
|---|---|
| pH | 24 horas, porque sube y baja en un ciclo diario |
| Temperatura | 24 horas o 7 días |
| Alcalinidad | 7 o 30 días |
| Oligoelementos | 30 días o un año |

:::note ¿Línea plana? Mira la antigüedad de la lectura
Una línea que no se ha movido puede significar que el parámetro es estable. También puede significar que la fuente ha dejado de informar. La antigüedad junto al valor en el widget te dice cuál de las dos es.
:::

## Comparar fuentes {#comparing-sources}

Cuando varias fuentes informan de un parámetro, Cora las mantiene separadas y no hace la media. Usa el desplegable **Fuente** para mirar cada una. Es la forma más rápida de comparar una sonda con un kit de pruebas.

La que sale en el panel es la más reciente. Un valor en directo solo lo reemplaza una lectura con una hora de medición posterior, de cualquier fuente. Una lectura más antigua va al historial y no sobrescribe lo que hay en el widget. Si elegiste un dispositivo en **Asignación de parámetros**, Cora sigue ese dispositivo.

Si una sonda y tus pruebas anotadas a mano se mantienen separadas por la misma cantidad, normalmente hay que calibrar la sonda.

Un [resultado de ICP](/help/mobile-icp-health) es una tercera opinión útil, pero no zanja la cuestión. Los laboratorios difieren entre sí, y la forma de manipular, guardar y enviar la muestra cambia el resultado. Toma un solo ICP como un indicio. Dos análisis que coinciden valen mucho más que uno.

## Elegir qué fuente sigue una lectura {#choosing-which-source-a-widget-trusts}

La fuente se elige para cada acuario y cada parámetro, no para cada widget. Ve a **Ajustes**, toca el acuario y después **Asignación de parámetros**. Cuando más de un dispositivo informa de un parámetro, un aviso arriba de la lista, como *pH recibe lecturas de 2 dispositivos*, te permite tocar **Elegir una**. Elige un dispositivo, o **Lectura más reciente**. La elección se aplica a ese parámetro en todo el acuario. Para mantener una lectura aparte como parámetro propio, por ejemplo una segunda sonda en el sump, usa **Mostrar una por separado** o **Nuevo parámetro…**. Más información en [Asignación de parámetros](/help/mobile-probes#multiple-probes).

## Excluir una lectura errónea {#excluding-a-bad-reading}

Puede que una sonda diera un pico, que leyeras mal una prueba o que tomaras la muestra en pleno cambio de agua. Una sola lectura errónea deforma el gráfico, las medias y todo lo que se calcula a partir de ellas.

![La lista de lecturas de pH en Cora Mobile](img/mobile-readings.webp "Cada lectura que forma la línea, con su hora y su fuente. Toca una para excluirla.")

Toca **Lecturas** en la barra superior y después toca una lectura. Cora pregunta **¿Excluir esta lectura?** y explica que se queda en tu registro pero deja de contar para las medias, las tendencias, los análisis y el asistente. Toca **Excluir**. No se borra nada, y puedes recuperarla de la misma forma.

Las lecturas de hace más de 90 días no se pueden excluir ni recuperar.

:::warning Excluye lecturas erróneas, no lecturas que no te gustan
Excluye solo una lectura que sepas que no es válida. Si una lectura no te gusta pero no le encuentras nada raro, es un dato real. Quitarla hace que todas las comparaciones posteriores sean menos honestas.
:::

## ¿Adónde va mi alcalinidad? {#alkalinity-use}

Con un plan de pago o la prueba gratuita, la tarjeta **Consumo diario** de la alcalinidad tiene el botón **¿Adónde va mi alcalinidad?**. La página de la alcalinidad en [Química del agua](/help/mobile-library#elements) también lleva allí.

La página muestra cuánto baja o sube tu alcalinidad al día, cuánto repone la dosificación y tus últimos días en un gráfico. En **Adónde va** dice dónde se consume: en los esqueletos, en calentadores y bombas y por las bacterias. Cora mide el total y no puede repartirlo entre los tres.

En Cora Max, ábrela desde la tarjeta **Consumo diario** del historial de alcalinidad.

## Registrar el cuidado de una sonda {#recording-probe-care}

Toca **Registrar cuidado de sonda** (el icono del sensor en la barra superior) y elige lo que hiciste: calibrar, limpiar, cambiar, mover o comparar. Cora pone la fecha en esa fuente, para que una calibración reciente no se confunda con una desviación. Más adelante, si la sonda no coincide con algo, puedes ver cuándo se revisó por última vez. Más información en [Asignación de parámetros](/help/mobile-probes).

## Registrar una lectura a mano {#logging-a-reading-by-hand}

Las lecturas se registran desde el panel, no desde esta pantalla. Toca **Registrar test**, debajo del nombre del acuario, e introduce lo que marca tu kit de pruebas. La lista está agrupada, y el grupo **Oligoelementos** incluye yodo, hierro y cobre en µg/L, y potasio en mg/L. Las lecturas a mano cuentan igual que las demás. Tienen su propia fuente y su hora, aparecen en el gráfico y Reef Buddy las usa. También son con lo que Cora compara tus equipos. Si quieres que el resultado de un kit de pruebas se muestre como parámetro propio, aparte del de una sonda, elígelo en **Pruebas y resultados de laboratorio** en [Asignación de parámetros](/help/mobile-probes#tests-and-lab-results).

:::note Cora revisa los valores que parecen raros
Si un valor está muy lejos de lo que viene marcando el acuario, Cora te pide que lo confirmes antes de guardarlo. Así se detecta una coma decimal fuera de sitio o una lectura puesta en el parámetro equivocado. Cuando la confirmas, la lectura se guarda con normalidad.
:::

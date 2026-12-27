---
title: Grupos de luces, mapa de luz y disposición
description: Agrupa luces de cualquier marca, mira el PAR y el espectro de todo el acuario en el mapa de luz, indica dónde cuelga cada luz y calibra la estimación con un medidor PAR.
section: Cora Mobile
reviewed: 2026-11-29
order: 23
group: Equipment
twin: max-device-control
---

Esta página trata cuatro cosas para las luces de un acuario: los grupos de luces, el mapa de luz, la disposición de las luces y la calibración con un medidor PAR. Cada marca tiene su propia página: [EcoTech](/help/mobile-ecotech#radion), [GNC](/help/mobile-gnc) y [ATI Straton X](/help/mobile-straton). Las mismas funciones en la pantalla de pared están en [Controlar equipos desde Cora Max](/help/max-device-control#light-groups-and-map).

## Grupos de luces {#light-groups}

Un grupo de luces es un conjunto con nombre de luces de un acuario. Las luces pueden ser de cualquier marca y el grupo aparece en el panel como una sola tarjeta. Creas un grupo donde eliges una luz para una tarjeta.

### Crear un grupo {#make-a-light-group}

1. En el editor del panel, toca **Agregar tarjeta** y luego **Luz** (mira [Editar tu panel](/help/mobile-dashboard-editing)).
2. Al principio de la lista, toca **Nuevo grupo de luces**.
3. Escribe un **Nombre del grupo**. Puede tener hasta 40 caracteres.
4. En **Luces de este grupo**, marca las luces. Un grupo necesita al menos dos luces y admite hasta 24. Mientras no hayas marcado dos, Cora dice *Elige al menos dos luces.* Una red Radion es una sola entrada de la lista.
5. Toca **Guardar grupo**. La tarjeta muestra entonces el grupo.

Si el guardado falla, Cora dice que no pudo guardar el grupo y te pide que compruebes la conexión y lo intentes de nuevo.

### Renombrar, cambiar o eliminar un grupo {#edit-a-light-group}

Cuando eliges una luz para una tarjeta, los grupos aparecen primero, cada uno con su número de luces, por ejemplo *Luces del arrecife (4)*. Toca el lápiz (**Editar grupo**) junto a un grupo que hayas creado para renombrarlo o para marcar y desmarcar sus luces. **Eliminar grupo** está en la misma ventana. Eliminar un grupo no toca sus luces. Una tarjeta que aún muestra un grupo eliminado dice *Este grupo de luces se eliminó.* Quita esa tarjeta o elige otra luz para ella.

En Cora Max, borrar un grupo pide primero confirmación, igual que en el teléfono.

### Grupos ATI leídos de las luces {#ati-light-groups}

Reef Pilot puede agrupar luces ATI Straton X. Cuando dos o más luces del acuario indican el mismo grupo, Cora las lista como **ATI Straton X, grupo 1**, **ATI Straton X, grupo 2** y así sucesivamente. Cora lee estos grupos de las luces, así que no tienen lápiz: en Cora no puedes renombrarlos ni eliminarlos. Una luz con firmware antiguo puede no indicar su grupo. Crea entonces un grupo propio. Si un grupo que creaste contiene exactamente las luces de un grupo ATI, solo se lista el tuyo.

### Qué abre una tarjeta de grupo {#light-group-tile}

La tarjeta muestra el nombre del grupo y su número de luces. Tócala para abrir la página del grupo.

- Un grupo de una sola marca abre la página Luces de esa marca con solo las luces del grupo. **Todo el acuario** actúa allí solo sobre el grupo.
- Un grupo con varias marcas abre una página con el nombre del grupo y una fila por marca, por ejemplo *ATI en este grupo (2)*, *GNC en este grupo (1)*. Una fila abre la página Luces de esa marca con solo las luces del grupo de esa marca, y **Todo el acuario** actúa allí sobre esas luces juntas. Cada red Radion del grupo conserva su propia fila.

## El mapa de luz {#light-map}

El mapa de luz estima el PAR y el espectro en cualquier punto del acuario. Usa el horario de cada luz a la hora mostrada, dónde cuelga cada luz y el tamaño del acuario.

**Ábrelo** con **Mapa de luz** (un cubo) en la página de una luz Radion, GNC, ATI. En el teléfono ves el acuario en 3D.

Para abrir el mapa de luz:

1. Abre **Dispositivos** y luego una luz Radion, GNC, ATI, o un grupo de luces. En un grupo de varias marcas, toca la fila de una marca.
2. Toca **Mapa de luz**.
3. Toca un lugar del acuario, o usa los controles de **Punto**: **Desde la izquierda**, **Desde el fondo** y **Profundidad**.
4. Para ver el día, toca el botón de reproducir (**Reproducir el día**) o arrastra el control de la hora. **Ahora** vuelve a la hora actual.

**Qué muestra:**

- Una etiqueta arriba: **Estimación · sin calibrar**, **Estimación · posiciones de las luces supuestas**, **Estimación · cambiado desde la calibración**, **Estimación · una luz en aclimatación**, o **Calibrado el** con una fecha (ver [Calibrar con un medidor PAR](#light-calibration)).
- **Acuario** muestra el tamaño y el cristal según los ajustes de tu acuario. Tócalo para cambiarlos allí. Debajo están **Posiciones de las luces** y **Calibrar con medidor PAR**.
- El acuario en 3D, con el PAR como nube de puntos en el agua y las luces encima. Elige **3D**, **Corte a lo largo**, **Corte transversal** o **Desde arriba**. Un corte pasa por el punto elegido. Arrastra para girar el acuario. Para acercar, pellizca o toca + y −. **Restablecer la vista**, o un doble toque, devuelve la vista.
- **Intensidad.** Mueve el control para ver el mapa con otra intensidad. El botón **Programa** vuelve. No se envía nada a las luces.
- **El punto.** El PAR allí, para qué sirve (**Poca luz** por debajo de 50, **Bueno para corales blandos** desde 50, **Bueno para corales blandos y LPS** desde 75, **Bueno para LPS** desde 150, **Bueno para SPS** desde 200), cuánto aporta cada luz y un gráfico del espectro. Toca **Bandas** bajo el gráfico para leer qué hace cada banda de color. Si una luz no tiene datos de espectro, Cora dice *Sin datos de espectro para ...: solo PAR.*
- **Mostrar donde el PAR es al menos.** Elige **Todo**, **Blandos** (50), **LPS** (75), **SPS** (200) o **Alto** (350). Los puntos por debajo de ese PAR se ocultan.
- **Tus corales.** Los corales que marcaste en el [mapa de corales](/help/mobile-stocking#coral-map) aparecen aquí con su nombre y su PAR.

Los valores son estimaciones a partir de los datos publicados de las luces y de la disposición, no medidas. Si ninguna luz está vinculada al acuario, ves *Aún no hay luces vinculadas a este acuario.* Hasta que indiques dónde cuelgan las luces, Cora supone las posiciones y muestra **Estimación · posiciones de las luces supuestas**. Solo cuentan las luces que están sobre el acuario (ver **Luces sobre este acuario** más abajo).

![El mapa de luz en Cora Mobile, con un punto elegido y la vista lateral debajo](img/mobile-light-map.webp "El mapa de luz a las 14:16: el PAR estimado en el acuario, con el PAR en el punto elegido.")

## Cómo leer el espectro {#reading-the-spectrum}

El espectro de la página de una luz y del mapa de luz se **estima a partir de los ajustes de tu luz**. No se mide nada, así que no puede mostrar un LED averiado ni una luz envejecida. Una luz para la que Cora no tiene modelo no muestra espectro.

El gráfico muestra bandas de color con nombre. Toca una banda para leer qué hace.

- **El azul real y el cian** son los mejor respaldados e impulsan el color fluorescente, junto con suficiente intensidad.
- **El violeta** hace que algunos pigmentos brillen a tu vista. No hay buena evidencia de que cambie el propio coral.
- **El verde, el ámbar y el rojo** cambian sobre todo cómo ves el acuario.


## Posiciones de las luces {#light-layout}

Toca **Posiciones de las luces** en el mapa de luz. Las posiciones no cambian nada en las luces. Toca **Aplicar** arriba cuando termines. Si falla, Cora dice *No se pudo guardar la disposición. Comprueba la conexión e inténtalo de nuevo.*

De arriba abajo:

- **Acuario.** El tamaño y el cristal según los ajustes de tu acuario. Tócalo para cambiarlos allí.
- **El acuario visto desde arriba**, con el cristal trasero arriba. Cada luz es una caja con su nombre. Arrastra una caja para mover la luz, o tócala para seleccionarla. Las distancias entre luces vecinas y hasta los cristales aparecen en cm. Toca una pared para cambiar entre **Cristal** y **Oscura**. El cristal refleja la luz hacia el acuario. Una pared pintada, negra o tapada (el fondo de una península, por ejemplo) no lo hace. Una pared que no has ajustado cuenta como cristal.
- **Luces sobre este acuario.** Una etiqueta por cada luz vinculada al acuario. Desactiva una luz que no ilumina este acuario, como la del sump o la del refugio. El mapa la deja fuera. Una luz que vuelves a activar y aún no tiene sitio empieza en el centro del acuario.
- **La luz seleccionada.** Su modelo y tamaño (eliges un modelo solo cuando Cora no reconoce la luz), **Desde la izquierda** y **Desde el fondo** (el centro de la luz, en cm), **Sobre el agua** (de 0 a 60 cm) y **Rotación**, en pasos de 5 grados. Los controles tienen botones − y +.
- **Entre luces.** El espacio libre entre los bordes de las luces vecinas. Al moverlo, las luces se reparten por igual a lo largo, en su orden. Aparece cuando dos o más luces cuelgan en fila. **Centrar y espaciar por igual** las ordena en un paso.

Una disposición admite hasta 12 luces.

## Calibrar con un medidor PAR {#light-calibration}

El mapa empieza como una estimación. Con un medidor PAR puedes ajustarlo a tu acuario. Toca **Calibrar con medidor PAR** en el mapa de luz.

1. Mide el PAR en el agua en algunos puntos. Los círculos del plano muestran los mejores sitios.
2. En **Dónde mides**, toca en el plano el lugar donde pusiste el sensor.
3. **Tomada a las** es la hora de la lectura. Deja **Ahora**, o ajústala con − y +. Cora usa los colores que tenían tus luces a esa hora.
4. Ajusta la **Profundidad del sensor** y, en **Tu medidor marca**, el número (con − y +, o tócalo para escribirlo). Al lado Cora muestra **Estimación de Cora aquí**.
5. Toca **Añadir lectura**. Cada lectura se guarda al añadirla. En **Lecturas**, las columnas **Medidor**, **Antes**, **Después**, **De las demás** y **Error** la comparan con el ajuste. La papelera quita una lectura del ajuste.
6. Revisa **Resultado**: cuánto se desvía el ajuste y cuánto da cada luz comparada con su cifra publicada. Con 4 o más lecturas repartidas a los lados, Cora ajusta también la forma del haz. Si ves *Este ajuste todavía no es fiable*, revisa tus lecturas.
7. Toca **Aplicar**. Cora dice *Calibración guardada.* y el mapa pasa a decir **Calibrado el** con la fecha.

**Quitar calibración** vuelve a la estimación propia de Cora.

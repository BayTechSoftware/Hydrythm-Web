---
title: Regletas Meross en Cora Max
description: Agrega una regleta Meross desde Cora Max, conmuta cada toma desde su mosaico, crea horarios con automatizaciones y arregla una regleta sin conexión.
section: Cora Max
reviewed: 2026-12-22
order: 8
group: Equipment
twin: mobile-meross
---

Tu Cora Max es el único dispositivo que habla con una regleta Meross. Guarda el vínculo con la regleta, la encuentra en tu red doméstica y conmuta cada enchufe. Cada enchufe de la regleta es un enchufe propio en Cora, los puertos USB son un solo enchufe. **Apagar todos** y **Encender todos** conmutan cada enchufe, uno tras otro, y antes piden confirmación. Todo lo que hay en [Regletas Meross](/help/mobile-meross) vale también en Cora Max. Cora no está afiliada a Meross.

## Agregar una regleta {#adding}

1. Ve a **Dispositivos → Agregar dispositivo → Otras marcas → Meross**.
2. Inicia sesión con tu cuenta Meross. Cora lo necesita una sola vez, para obtener la clave que permite a Cora Max hablar con la regleta. Tu contraseña no se guarda. Si Meross pide un código, escríbelo.
3. Elige la regleta que Cora Max encuentra en tu red. No hay ninguna dirección que escribir. Si no está en la lista, toca **Buscar de nuevo**.
4. Indica qué hay conectado a cada enchufe (**Bomba de retorno**, **Calentador**, **Luz**, **Skimmer** u **Otro**) y ponle un nombre. Los enchufes son **Switch 1** a **Switch 6**, más **USB**. Elige el acuario una sola vez para toda la regleta.
5. Cuando dice que la regleta está lista, cada enchufe está en la lista de enchufes del acuario.

Si no se encuentra la regleta, configúrala primero en la app Meross y comprueba que está en la misma red de 2.4 GHz que Cora Max.

## Conmutarla y leerla {#switching}

Cada enchufe es una toma. Su mosaico en el panel muestra **Encendido** o **Apagado**, no vatios, con su próxima programación debajo (o el nombre de la regleta si no tiene ninguna). El botón de encendido la conmuta, tocar el mosaico abre la página de la toma y el botón de horario abre sus horarios. En un mosaico pequeño, toca la línea bajo **Encendido** o **Apagado**. Para añadir un mosaico, mira [Editar el panel de Cora Max](/help/max-dashboard-editing#meross-tile).

En el Cora Max que gestiona la regleta, la orden va directa por tu red doméstica, así que puede seguir funcionando sin internet. Tu teléfono, otras pantallas Cora Max, los horarios, las escenas y las automatizaciones necesitan internet. **Pausar para alimentar** (solo bomba de retorno o skimmer) apaga la toma durante 10 minutos, y Cora la vuelve a encender. La página de la regleta muestra **En línea**, **Modelo**, **Firmware** y **Dirección IP**, con la lista de sus tomas. En **Dispositivos**, una regleta es una fila bajo **Energía y enchufes**. Debajo de cada toma la página muestra su próxima programación, por ejemplo *Encendido a las 10:00*.

## Programaciones {#schedules}

La página de un enchufe tiene una tarjeta **Programaciones**. Una programación ahí es una automatización de Cora con un disparador horario que **enciende** o **apaga** ese enchufe a la hora y los días que elijas. También aparece en **Automatizaciones**, y puedes editarla en cualquiera de los dos sitios. Se ejecuta desde Cora Cloud, así que debe haber internet a la hora programada. La regleta no tiene ninguna programación propia que Cora use.

## Lo que esta regleta no ofrece {#not-available}

- Sin lecturas de potencia: ni vatios, ni tensión, ni corriente, ni energía.
- Sin protección contra sobrecorriente, ni de la regleta ni de Cora. Si hay un calentador conectado a un enchufe, dale un termostato propio.
- Sin ajuste **Tras un corte de luz**. Lo que hace un enchufe cuando vuelve la corriente lo decide la regleta.
- Sin ajustes para el botón o la luz de la regleta, y sin programaciones guardadas en la regleta.

## Cuando la regleta está sin conexión {#offline}

Tu Cora Max pregunta a la regleta su estado con regularidad. Si la regleta no informa durante 15 minutos, Cora la muestra sin conexión y genera *dejó de informar*. Mientras está sin conexión, sus controles aparecen atenuados y un comando se rechaza sin enviar nada. Si tu router le da a la regleta una dirección nueva, Cora Max la vuelve a encontrar solo y guarda la nueva dirección. No tienes que hacer nada.

## Automatizaciones y escenas {#automations}

Cada enchufe es un enchufe propio, así que puedes usarlo en reglas, escenas y Cora Assistant, en **Encendido** o **Apagado**. No hay modo automático. Puedes usar [que una toma se encienda o se apague](/help/mobile-automation#triggers) como disparador, y una regleta que deja de informar genera una alerta. Mira [Automatizaciones y escenas](/help/mobile-automation). Cada comando aparece en el Registro de actividad.

## Solución de problemas {#troubleshooting}

- *No se encuentra la regleta.* Comprueba que está encendida, que se configuró primero en la app Meross y que está en la misma red de 2.4 GHz que tu Cora Max. Luego toca **Buscar de nuevo**.
- *Falla el inicio de sesión.* Comprueba el correo y la contraseña iniciando sesión en la app Meross. Si Meross pide un código, escríbelo. Cora no guarda tu contraseña, así que puedes volver a iniciar sesión cuando quieras.
- *Se rechaza un comando mientras la regleta está sin conexión.* No se envió nada. Comprueba que la regleta tiene corriente y Wi-Fi, y que tu Cora Max está encendido y en línea. La regleta vuelve sola cuando informa de nuevo.
- *La regleta cambió de dirección.* No tienes que hacer nada. Cora Max la vuelve a encontrar.

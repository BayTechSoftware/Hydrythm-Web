---
title: Regletas Meross
description: Agrega una regleta Meross, pon nombre a cada enchufe, conmútala desde Cora, programa con automatizaciones y mira lo que una regleta Meross no ofrece.
section: Cora Mobile
reviewed: 2026-12-22
order: 22
group: Equipment
twin: max-meross
---

Una regleta Meross es una regleta Wi-Fi que funciona con tu Cora Max en tu red doméstica. Cada enchufe se convierte en un enchufe propio en Cora. Los puertos USB cuentan como un solo enchufe, porque la regleta los conmuta juntos. **Apagar todos** y **Encender todos** conmutan cada enchufe, uno tras otro, y antes piden confirmación, así que una sola pulsación no puede apagarlo todo por error. Tu teléfono nunca habla con la regleta: cada comando desde tu teléfono pasa por Cora Cloud hasta el Cora Max que la gestiona, que la conmuta en tu red. Cora no está afiliada a Meross.

## Qué necesitas {#what-you-need}

- Un Cora Max en el acuario, encendido y en línea.
- La regleta configurada primero en la app Meross, en Wi-Fi de 2.4 GHz, la misma red que usa tu Cora Max. Un modelo que también funciona con Apple Home puede estar además en Apple Home. No pasa nada.
- El correo y la contraseña de tu cuenta Meross.

## Agregar una regleta {#adding}

1. Ve a **Dispositivos → Agregar dispositivo → Otras marcas → Meross**.
2. Inicia sesión con tu cuenta Meross. Cora lo necesita una sola vez, para obtener la clave que permite a tu Cora Max hablar con la regleta. Tu contraseña no se guarda. Si Meross pide un código, escríbelo.
3. Elige la regleta que Cora encuentra. Tu Cora Max la busca solo en tu red, así que no hay ninguna dirección que escribir. Si no está en la lista, toca **Buscar de nuevo**.
4. Indica qué hay conectado a cada enchufe (**Bomba de retorno**, **Calentador**, **Luz**, **Skimmer** u **Otro**) y ponle un nombre. Los enchufes son **Switch 1** a **Switch 6**, más **USB**. Elige el acuario una sola vez para toda la regleta.
5. Cuando dice que la regleta está lista, cada enchufe está en la lista de enchufes del acuario.

## Conmutarla y leerla {#switching}

La página de la regleta muestra su **Estado**: **En línea**, **Modelo**, **Firmware** y **Dirección IP**, y una lista de sus enchufes con un interruptor de encendido y apagado para cada uno. Toca un enchufe para abrir su página: **Encender** o **Apagar**, **Pausar para alimentar** (solo bomba de retorno o skimmer, el enchufe se apaga durante 10 minutos y Cora lo vuelve a encender) y **¿Qué hay conectado?**. El menú de tres puntos tiene **Renombrar**, **Ajustes** (donde la mueves a otro acuario) y **Quitar dispositivo** (la regleta entera). En el panel cada enchufe tiene su propio mosaico **Enchufe** que muestra **Encendido** o **Apagado**, no vatios. En **Dispositivos**, una regleta es una fila bajo **Energía y enchufes**. Debajo de cada enchufe la página muestra su próxima programación, por ejemplo *Encendido a las 10:00*.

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

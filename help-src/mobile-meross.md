---
title: Meross power strips
description: Add a Meross power strip, name each socket, switch it from Cora, set schedules with automations, and see what a Meross strip does not offer.
section: Cora Mobile
reviewed: 2026-12-22
order: 22
group: Equipment
twin: max-meross
---

A Meross power strip is a Wi-Fi power strip that works with your Cora Max on your home network. Each socket becomes its own outlet in Cora. The USB ports count as one outlet, because the strip switches them together. **Turn all off** and **Turn all on** switch every socket, one after another, and ask first, so one tap cannot turn everything off by mistake. Your phone never talks to the strip: every command from your phone goes through Cora Cloud to the Cora Max that holds it, which switches it over your network. Cora is not affiliated with Meross.

## What you need {#what-you-need}

- A Cora Max on the tank, switched on and online.
- The strip set up in the Meross app first, on 2.4 GHz Wi-Fi, the same network your Cora Max uses. A model that also works with Apple Home may be in Apple Home as well. That is fine.
- Your Meross account email and password.

## Adding a strip {#adding}

1. Go to **Devices → Add device → Other brands → Meross**.
2. Sign in with your Meross account. Cora needs this once, to get the key that lets your Cora Max talk to the strip. Your password is not stored. If Meross asks for a code, type it.
3. Pick the strip Cora finds. Your Cora Max looks for it on your network by itself, so there is no address to type. If it is not in the list, tap **Search again**.
4. Say what is plugged into each socket (**Return pump**, **Heater**, **Light**, **Skimmer** or **Other**) and give it a name. The sockets are **Switch 1** to **Switch 6**, plus **USB**. Choose the tank once for the whole strip.
5. When it says the strip is ready, every socket is on the tank's outlet list.

## Switching and reading it {#switching}

The strip's page shows its **Status**: **Online**, **Model**, **Firmware** and **IP address**, and a list of its sockets with an on and off switch for each. Tap a socket to open its page: **Turn on** or **Turn off**, **Pause for feeding** (return pump or skimmer only, the socket switches off for 10 minutes and Cora switches it back on) and **What is plugged in?**. The three-dot menu has **Rename**, **Settings** (where you move it to another tank) and **Remove device** (the whole strip). On the dashboard each socket has its own outlet tile that shows **On** or **Off**, not watts. In **Devices**, a strip is one row under **Power & outlets**. Under each socket the page shows its next schedule, for example *On at 10:00 AM*.

## Schedules {#schedules}

A socket's page has a **Schedules** card. A schedule there is a Cora automation with a time trigger that switches that socket **On** or **Off** at a time you pick, on the days you pick. It also shows in **Automations**, and you can edit it in either place. It runs from Cora Cloud, so the internet must be up at the scheduled time. The strip keeps no schedule of its own that Cora uses.

## What is not available on this strip {#not-available}

- No power readings: no watts, voltage, current or energy.
- No over-current protection from the strip or from Cora. If a heater is plugged into a socket, give it a thermostat of its own.
- No **After a power cut** setting. What a socket does when power comes back is up to the strip.
- No settings for the strip's button or light, and no schedules stored on the strip.

## When the strip is offline {#offline}

Your Cora Max asks the strip for its state regularly. If the strip does not report for 15 minutes, Cora shows it as offline and raises a *stopped reporting* alert. While it is offline its controls are greyed out and a command is refused with nothing sent. If your router gives the strip a new address, Cora Max finds it again by itself and keeps the new address. You do not need to do anything.

## Automations and scenes {#automations}

Each socket is an outlet, so you can use it in rules, scenes and Cora Assistant, set to **On** or **Off**. There is no automatic mode. You can use [a socket turning on or off](/help/mobile-automation#triggers) as a trigger, and a strip that stops reporting raises an alert. See [Automations and scenes](/help/mobile-automation). Every command shows in the Activity Log.

## Troubleshooting {#troubleshooting}

- *The strip is not found.* Check that the strip is on, was set up in the Meross app first, and is on the same 2.4 GHz network as your Cora Max. Then tap **Search again**.
- *Sign-in fails.* Check the email and password by signing in to the Meross app. If Meross asks for a code, type it. Cora does not keep your password, so you can sign in again at any time.
- *A switch is refused while the strip is offline.* Nothing was sent. Check the strip has power and Wi-Fi, and that your Cora Max is on and online. The strip comes back by itself when it reports again.
- *The strip changed its address.* You do not need to do anything. Cora Max finds it again.

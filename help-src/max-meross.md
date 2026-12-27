---
title: Meross power strips on Cora Max
description: Add a Meross power strip from Cora Max, switch each socket from its dashboard tile, set schedules with automations, and fix a strip that goes offline.
section: Cora Max
reviewed: 2026-12-22
order: 8
group: Equipment
twin: mobile-meross
---

Your Cora Max is the one device that talks to a Meross power strip. It holds the link to the strip, finds it on your home network and switches each socket. Each socket is its own outlet in Cora, the USB ports are one outlet. **Turn all off** and **Turn all on** switch every socket, one after another, and ask first. Everything in [Meross power strips](/help/mobile-meross) is on Cora Max too. Cora is not affiliated with Meross.

## Adding a strip {#adding}

1. Go to **Devices → Add device → Other brands → Meross**.
2. Sign in with your Meross account. Cora needs this once, to get the key that lets Cora Max talk to the strip. Your password is not stored. If Meross asks for a code, type it.
3. Pick the strip Cora Max finds on your network. There is no address to type. If it is not in the list, tap **Search again**.
4. Say what is plugged into each socket (**Return pump**, **Heater**, **Light**, **Skimmer** or **Other**) and give it a name. The sockets are **Switch 1** to **Switch 6**, plus **USB**. Choose the tank once for the whole strip.
5. When it says the strip is ready, every socket is on the tank's outlet list.

If the strip is not found, set it up in the Meross app first, and check it is on the same 2.4 GHz network as Cora Max.

## Switching and reading it {#switching}

Each socket is an outlet. Its dashboard tile shows **On** or **Off**, not watts, with its next schedule underneath (or the strip's name when it has none). The power button switches it, a tap on the tile opens the socket's page, and the schedule button opens its schedules. In a small tile, tap the line under **On** or **Off** instead. To add a tile, see [Editing the Cora Max dashboard](/help/max-dashboard-editing#meross-tile).

On the Cora Max that runs the strip, a switch goes straight over your home network, so it can still work while your internet is down. Your phone, other Cora Max screens, schedules, scenes and automations need the internet. **Pause for feeding** (return pump or skimmer only) switches the socket off for 10 minutes, and Cora switches it back on. The strip's page shows **Online**, **Model**, **Firmware** and **IP address**, with its sockets listed. In **Devices**, a strip is one row under **Power & outlets**. Under each socket the page shows its next schedule, for example *On at 10:00 AM*.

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

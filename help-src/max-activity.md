---
title: Activity Log on Cora Max
description: Check on Cora Max whether a command really reached your equipment, who or what asked for it, and why one was refused.
section: Cora Max
reviewed: 2026-12-22
order: 14
group: Records
twin: mobile-activity
---

The Activity Log is the log of attempts to change something on your equipment, such as outlet switches, doses, pump and light settings, schedules, and what happened to each. It's the same log your phone shows. Look here first when something you asked for doesn't seem to have happened.

Open it from the **tank menu** (tap the tank name in the top bar), or go to **Settings → [your tank] → Activity Log**. The **Activity Log** tile on the Settings screen shows the same log for all tanks, with a filter for **All**, **Home** and each tank.

![The activity log on Cora Max](img/max-activity.webp "The legend at the top explains each outcome.")

## What each entry tells you {#what-each-entry-tells-you}

Each row shows the equipment and what was asked, for example *Return: Turned off*, and the time. Where there's a value, a head or a port, the row shows it. It also tells you two more things.

Hydor commands show in the Activity Log, on your phone and on Cora Max, as **Wavemaker** rows: for example *Switched off*, *Set Smooth 35-45%*, *Ran the schedule*, *Changed the schedule*, *Paused for feeding (10 min)*, *Ended feeding*. Each row also says what asked for it.

GNC light actions show in the Activity Log too, on your phone and on Cora Max: starting or stopping a storm (with its length) and starting or ending manual colours. Each row also says what asked for it, for example you, an automation or Cora by voice.
ATI Straton X light actions show in the Activity Log too, under **ATI**, on your phone and on Cora Max. Each row also says what asked for it.


To see what a scene or an automation did, tap **Home** (or **All**).

**Tank, Home or All.** Three chips sit at the top: your tank's name, **Home** and **All**. **Home** lists actions that belong to no tank. A scene or automation that touches no tank, or more than one, files its **Scene** row (*Ran the scene*) here. **All** shows the tank and Home together, newest first.

**What asked for it.** For example **Tapped on this Cora**, **Voice on this Cora**, **Cora app**, **Voice in the Cora app**, **Automation rule**, **Sent from Cora Cloud** or **Changed at the device**.


**How it travelled.** **LAN** means it went over your own network. **VIA CLOUD** means it went through Cora Cloud. If you have more than one Cora Max, the entry also says which one carried it out.

## Changes made outside Cora {#outside-changes}

A Neptune Apex outlet or a Red Sea ReefRun pump switched on the device or in its maker's app shows as **Changed at the device**. An Apex outlet counts when it's switched to On or Off by hand. What the Apex program does in Auto isn't logged.
The same goes for Meross sockets.

Only on and off are logged, not speeds or modes. Cora notices the change at its next reading, so the time on the row can be a few minutes late. Jecod pumps are logged too. They are read less often, every 30 minutes unless you change it, so their row can be that late. Nothing is logged for a switch made while Cora wasn't reading the device, for example while this Cora Max was off. When Cora can't tell who switched it, it leaves the row out.

## The four outcomes

The legend at the top of the screen repeats these.

| Outcome | Means |
|---|---|
| **Confirmed** | The equipment reported back that it did it |
| **Unconfirmed** | Sent, but nothing reported back. We don't know whether it worked |
| **Refused** | Didn't run. A safety rule, a lock or the equipment itself turned it down |
| **No change** | It was already in the state you asked for |

Under a **Refused** or **Unconfirmed** entry, a line says why, and what to check before you try again. For example: *No device answered in time, so it MAY still have run. Check the equipment before repeating this.*

A ReefATO+ timed top-off shows as **Timed top-off**. If Cora Max couldn't confirm that a DŌS head stopped after a manual dose, the entry says so and tells you to open Apex Fusion and set the head back to Auto.

## When something didn't happen

On a touchscreen, a command that was sent but never acknowledged looks the same as one that worked. This screen shows you the difference.

1. Find the entry for what you asked.
2. If it's **Refused**, read the reason under it. Nothing ran.
3. If it's **Unconfirmed**, check the equipment itself before you try again, so you don't do it twice.

If it still doesn't add up, see [Establishing why something changed](/help/troubleshooting#establishing-why-something-changed).

## Reading it alongside the journal

The Activity Log shows what the system did. The [journal](/help/max-records#journal) shows what you did by hand. Between them, they explain most surprises.

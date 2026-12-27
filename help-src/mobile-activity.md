---
title: Activity Log and timeline
description: See every change sent to your equipment, who or what asked for it and whether it worked, and read the tank's timeline around a date.
section: Cora Mobile
reviewed: 2026-12-22
order: 32
group: Records
twin: max-activity
---

The Activity Log lists attempts to change something on your equipment: outlet switches, feed cycles, doses, pump and light settings, schedules, and anything a scene or automation did. Each row shows what asked for it and what happened next, including the requests that didn't work. Where there's a value, a head or a port, the row shows it.

Hydor commands show in the Activity Log, on your phone and on Cora Max, as **Wavemaker** rows: for example *Switched off*, *Set Smooth 35-45%*, *Ran the schedule*, *Changed the schedule*, *Paused for feeding (10 min)*, *Ended feeding*. Each row also says what asked for it.

GNC light actions show in the Activity Log too, on your phone and on Cora Max: starting or stopping a storm (with its length) and starting or ending manual colours. Each row also says what asked for it, for example you, an automation or Cora by voice.
ATI Straton X light actions show in the Activity Log too, under **ATI**, on your phone and on Cora Max. Each row also says what asked for it.


Go to **Settings** and tap the **Activity Log** tile, or open the dashboard and tap **Activity Log** under **More for this tank → Control**. From the dashboard it opens on that tank. Pick what to show with the chips at the top: **All**, **Home** or one of your tanks (see [All, Home and tanks](#scopes)).

A ReefATO+ timed top-off shows as **Timed top-off**. If Cora Max couldn't confirm that a DŌS head stopped after a manual dose, the row's detail says so and tells you to open Apex Fusion and set the head back to Auto.

![The Activity Log in Cora Mobile](img/mobile-activity.webp "The outcome key at the top, then each action with its outcome, cause and route.")

## All, Home and tanks {#scopes}

To see what a scene or an automation did, open the **Activity Log** and tap **Home** (or **All**).

- **A tank chip** lists what happened on that tank.
- **Home** lists actions that belong to no tank. A scene or automation that touches no tank, or more than one, files its **Scene** row here.
- **All** shows every tank and Home together, newest first. Each row's caption starts with the tank's name, or **Home**.

With no tank at all, Home is the only list and the chips are not shown.


## Changes made outside Cora {#outside-changes}

Some equipment can also be switched on the device itself or in its maker's app. For Neptune Apex outlets and Red Sea ReefRun pumps, Cora logs that too, as **Changed at the device**. An Apex outlet counts when it's switched to On or Off by hand. What the Apex program does in Auto isn't logged.
The same goes for Meross sockets.

Only on and off are logged, not speeds or modes. Cora notices the change at its next reading, so the time on the row can be a few minutes late. Jecod pumps are logged too. They are read less often, every 30 minutes unless you change it, so their row can be that late. Nothing is logged for a switch made while Cora wasn't reading the device, for example while the Cora Max was off. When Cora can't tell who switched it, it leaves the row out.

## What the outcomes mean {#outcomes}

Each row carries an outcome. The same key is at the top of the screen under **WHAT THE OUTCOMES MEAN**.

| Outcome | Means |
|---|---|
| **Confirmed** | The device said it did it |
| **Unconfirmed** | It was sent, but nothing reported back. It may or may not have reached the device |
| **Refused** | It was turned down and didn't run. Read the row to see why |
| **No change** | The equipment was already in that state, so nothing was sent |

One refusal is different. *No device answered in time* means the request may still have run. Check the equipment before you try again.

A command that quietly did nothing is exactly what you want to find here, so failed and unchanged requests are kept along with the ones that worked.

## What caused it {#causes}

Each row names its cause:

| Cause | Means |
|---|---|
| **This app** | You tapped it in Cora Mobile |
| **Voice in this app** | You asked by voice, on this phone |
| **Tapped on a Cora** | Someone used a Cora Max screen. The row says which one |
| **Voice on a Cora Max** | Someone spoke to a Cora Max |
| **Cora Assistant** | You asked Cora Assistant to do it in a chat |
| **Automation rule** | An [automation or scene](/help/mobile-automation) did it. A scene or automation run shows as one **Scene** row, *Ran the scene*, with its name |
| **Sent from Cora Cloud** | It came from your account through Cora Cloud |
| **Changed at the device** | Switched outside Cora. See [Changes made outside Cora](#outside-changes) |
| **Unknown source** | Recorded before Cora could tell where it came from |

## How it travelled {#route}

Each row also has a route chip. When something goes wrong, how the request reached your equipment often explains why.

| Chip | Means |
|---|---|
| **LAN** | Sent over your own network, straight to the equipment |
| **VIA CLOUD** | Sent through your account, for equipment Cora can't reach directly |
| **ROUTE ?** | Recorded before routes were tracked, so the route is unknown |

If you have more than one Cora Max, the row also says which one carried out the request.

## The tank timeline {#tank-timeline}

The Activity Log is about equipment. The tank timeline, called **Tank Story** on screen, is about the tank. It lays out journal entries, maintenance, livestock changes, water tests and alerts in date order, with milestones along the way.

To open it, go to the [journal](/help/mobile-journal) and tap the **Tank timeline** icon at the top. Use the chips at the top to show only **Journal**, **Maintenance**, **Livestock**, **Water tests** or **Alerts**, or **All**. **Load older story** goes further back. You can add a **New Entry** or dictate one from here too.

Use the Activity Log when you want to know *"what did something do?"* Use the timeline when you want to know *"what was happening around this date?"*

:::note Use the timeline with the journal
The timeline gathers what Cora recorded. The journal holds what you did and why. Read them side by side to see cause and effect around a date.
:::

### What happened in [your tank] {#tank-story}

This card is at the top of the timeline. It covers the last 32 days: a curve of a water value, such as alkalinity or calcium, and what was recorded in those days, such as journal entries, equipment commands, animals, dosing and maintenance. Close in time doesn't prove the cause.

On Cora Max, open the **Journal** and tap **What happened in [your tank]** at the top.


---
title: Scheduling equipment
description: Build a daily schedule for a Jecod pump in the editor, copy a program from or to other pumps, save and share it, and check that the pump took it.
section: Cora Mobile
reviewed: 2026-12-23
order: 14
group: Equipment
---

Use this page to give a Jecod pump a **schedule**: a set of periods, each with its own intensity, that repeats every day. Open it from **Devices** → tap the pump.

Lights and pumps from other brands keep their schedules in their own pages: [EcoTech](/help/mobile-ecotech), [Hydor](/help/mobile-hydor), and Red Sea's ReefDose in [Controlling your equipment](/help/mobile-device-control#red-sea).

![A Jecod pump page in Cora Mobile with its schedule](img/mobile-schedules.webp "Feed Mode and Manual Mode, what the pump does right now, then its schedule with the day graph.")

## Manual, or Schedule {#same-all-day-or-schedule}

The pump page has two buttons on top, **Feed Mode** (*10 min*) and **Manual Mode** (*pick a wave and speed*). Under them is the **Right now** card: the power switch, a speed ring, what runs now, until when, what comes next, and **Set speed**. Then comes the **Schedule** card: a status such as **Running**, a refresh button, **Schedules** and **Edit schedule**, the day graph and a tile for each block.

A pump runs in one of two modes:

- **Manual** runs at one intensity the whole time.
- **Schedule** follows a set of periods.

To switch, tap **Manual Mode** and pick **Manual** or **Schedule** at the top of the sheet. The one that is running is marked *· running*. The wave and speed controls are under **Manual**. While Manual runs, the Schedule card says **Manual Mode · schedule paused**, and **Back to schedule** there returns to the schedule.

While the schedule runs, the ring shows the speed of its strongest block, and the text beside it shows the block that runs now. In Manual, the ring shows the speed the pump is running.

**Set speed** changes the whole schedule, also while Manual runs. You set the speed of the strongest block, and the other blocks are scaled by the same factor, within what the pump can run. Tap **Apply** and Cora writes the new schedule to the pump.

Cora sends your choice straight to the pump when your phone is on its network. If your phone isn't, it goes through the Cora Max at the tank. A Bluetooth pump has to be in range. Until it is, your choice only changes what you see on screen.

A feeding pause takes the pump off its schedule for a while, and on your phone the schedule comes back only while the pump's page stays open. See [Feeding pause](/help/mobile-device-control#jecod-feeding).

## The schedule editor

To change a Jecod (Jebao) pump's schedule, open its page and tap **Edit schedule** on the Schedule card. You can also tap a block tile to open the editor on that block.

The editor has these parts.

At the top are the close button, **Undo**, **Redo** and the ⋮ menu.

The day graph shows the whole day from 0 to 24 hours. Each block's height is its intensity, and you can drag a block's edges.

Below it is the selected block. Move to the previous or next block, add one or delete it, and set its start and end. Under that you pick its wave and settings.

Tap **Apply** at the bottom to send the schedule to the pump. Cora writes the whole day in one go. If it can't, the editor says why and keeps your changes. If you close the editor before that, Cora asks *Discard these changes?* first.

The ⋮ menu has **Copy from another pump**, **Anti-sync from**, **Copy to other pumps**, **Load…** and **Save As…**.


A Hydor Koralia Wi-Fi pump uses the same editor, with plans on the hour or half hour that repeat every day. The pump only receives commands, so its page shows the schedule Cora last sent, not what the pump reports. See [Hydor pumps](/help/mobile-hydor#schedule).

:::warning Apply writes the schedule to the device
When you tap **Apply** in the editor or in **Set speed**, Cora sends the program to the equipment, and the equipment runs it on its own clock. It keeps running whether Cora can reach it or not.
:::

## Copying a program between pumps {#copying-a-program-between-pumps}

If you have several pumps that should behave the same way, build one program and copy it. You can copy in either direction, and nothing is sent until you tap **Apply**.

- **Copy from…** (under **Schedules**; in the editor's ⋮ menu it is **Copy from another pump**) takes the schedule of another wavemaker on any of your tanks: a Jecod or Hydor pump. Each period gets the closest mode this pump has, speeds are kept to what it can run, and **What changes on this pump** lists every change. **Load in editor** puts the copy in this pump's editor, where you can adjust it and then tap **Apply**. A pump whose schedule Cora hasn't read yet is greyed out, with the reason.
- **Copy schedule to…** gives this pump's day to other pumps on any of your tanks (Jecod or Hydor), each listed as *Tank · Pump*. Tick the pumps and tap **Review**. Nothing is sent yet. **Review copies** lists each pump with its state, **Not saved**, **Saved to pump** or **Failed** with the reason, and how many changes it gets. **Open editor** opens that pump's own editor on the copied day, with its own **Apply**, which sends it to that pump only. If a save fails, the draft is kept so you can try again. If you leave while some pumps are not saved, Cora asks *Discard unsaved copies?* first.

## Keeping and sharing a schedule

Once you have a schedule you like, you don't have to build it again.

- **Save schedule as…** keeps it under a name. **Saved schedules…** brings it back later: **Load in editor** opens it in the editor, and **Apply** sends it. In the editor's ⋮ menu these two are **Save As…** and **Load…**.
- **Share this schedule** turns it into a short code. **Paste a schedule code…** loads a code someone sent you into the editor, and nothing is sent until you tap **Apply**. This is a Cora Mobile feature. The code only carries the schedule. It gives no one access to your account.

## Away from the pump's network

When your phone isn't on the pump's network, Cora Mobile goes through the Cora Max at the tank. A few things work differently.

- In the **Manual Mode** sheet, **Manual** and **Schedule** switch the pump through that Cora Max.
- A schedule change you send only goes through if that Cora Max has reached the pump in the last hour. If it hasn't, the schedule tells you, and you can't change it from where you are.
- **Copy schedule to…**, **Save schedule as…**, **Saved schedules…**, **Share this schedule**, **Paste a schedule code…** and **Copy from…** need your phone on the pump's network. Until it is, they're greyed out and the menu tells you why.

Without a Cora Max at the tank, you can only change a pump while your phone is on its network. More in [Connecting your equipment](/help/mobile-connections#local-only).

You can only reach a Bluetooth pump from a phone close to it. Stand in range to switch it, change its schedule or use any of those menu items.

## Applying a program

You can give a pump a saved schedule in one step, without building the periods again. Open the pump, tap **Schedules** on the **Schedule** card and choose **Saved schedules…**. The list holds every schedule saved on this tank, including ones you built on another pump. Pick one and tap **Load in editor**. Check it in the editor, then tap **Apply**. It replaces the pump's whole day.

## Checking it took

After you apply a schedule, the device page shows the program the pump is running. If it doesn't match what you saved, the change didn't get through. Check that the device is reachable and try again.

---
title: EcoTech lights and dosers
description: Link EcoTech Radion lights and Versa dosers to Cora over Bluetooth through a Cora Max, and see what you can do with them.
section: Cora Mobile
reviewed: 2026-12-23
order: 18
group: Equipment
---

Use this page to link EcoTech Radion lights and Versa dosers to Cora and control them. Start from **Devices → Add device → Mobius (EcoTech)**. 

## What you need {#what-you-need}

- A Cora Max in the tank. It does the reading and sends your commands to the equipment over Bluetooth. Without one, the **Mobius (EcoTech)** row shows **Requires Cora Max** and stays greyed out.
- Your phone's Bluetooth turned on, with Bluetooth permission for Cora. Cora asks for it when you scan.
- Equipment that's powered on and in range of the Cora Max.

## Linking it {#linking-it}

1. Go to **Devices → Add device → Mobius (EcoTech)**.
2. Cora scans for nearby lights, pumps and dosers. Lights already connected to EcoTech's own Mobius app may not show.
3. Equipment on the same Bluetooth network is grouped as one **Mobius tank**. Tap **Link to…** and pick the Cora tank it belongs to.
4. Name the group when Cora asks, and it's linked.

A device marked **Read-only** shows its readings, but Cora can't control it yet. Control for that model comes after it's been tested.

If the same Bluetooth network also has lights on another tank, and the two tanks are read by different Cora Max units, Cora says **Read by one Cora Max**. One Cora Max then reads the whole network for both tanks.


If nothing is found, check Bluetooth is on and the equipment is powered, then tap **Scan again**.

### Look for it now {#look-for-it-now}

On the page of a Radion or a Versa, and on the EcoTech card on your phone, **Look for it now** asks the Cora Max to look for the device straight away. Cora says *Cora Max is looking for Reef pump. This usually takes about 30 seconds.* Then you get one of three answers:

- *Cora Max found Reef pump and read it.*
- *Cora Max hears Reef pump but could not read it. It tries again in 5 minutes.*
- *Cora Max cannot hear Reef pump right now. It may be out of range, unplugged, or connected to the Mobius app.* Tap **Restart Bluetooth on Cora Max and look again** to restart the Bluetooth of that Cora Max and search again. That cuts every Bluetooth link of that Cora Max for a moment.

A device's page holds its Bluetooth link while the screen is awake, lets go when the screen dims and connects again when you touch it. An automation can also do a look-now step, and Cora Assistant can restart the Bluetooth of a Cora Max after you say yes. A plain "look for it" only reads.

## Radion lights {#radion}

![A Radion page in Cora Mobile](img/mobile-radion.webp "Status, the lights on this network (all of them or one), then intensity and each colour channel.")

The light's page has a schedule editor and quick scenes (**Schedule**, **Storm**, **Clouds**, **Colours**, **Feed**, **Off**). You can also set acclimation, the fan, the lunar cycle and the clock.

Where Cora writes the schedule, the page shows **Schedule managed by Cora**. See [Schedules Cora manages](/help/mobile-ecotech#managed-by-cora).

In the schedule editor, **Preview day** plays the day through at speed so you can see it without waiting. **Stop preview** puts the lights back. **Undo** and **Redo** step through your edits. The **Brightness** ring turns every lit colour of the whole schedule up or down together and leaves moonlight as it is. **100 %** is the schedule as it was when you first dragged the ring, and after any other edit the schedule as it is then counts as the new 100 %. Nothing reaches the light until you save, and one drag of the ring is one step of **Undo**.

Cora reads the lights every so often. In **Radion settings** (**Settings** in the light page's three-dot menu), under **Reading**, **Read the lights every** sets how often. Less often is gentler on the lights. Opening the page and every command still read the lights immediately.

**Radion settings** also has:

- **Set clock**, to set the light's clock.
- **Acclimation**, for new corals: the whole schedule ramps up over the days you set. Turning it on starts it again from the lower level.
- **Alerts**: **Light stops answering**, **Fault: heat, fan or LED**, **Clock off by 5 min** and **LED temperature**. Turn on the ones you want.

**Dim** sets a timed dim on the whole network from your phone. Pick 1, 5, 15, 30 or 60 minutes. The Cora Max next to the lights dims them and puts the brightness back when the time is up. **Stop Dim** ends it early.

A rule or scene can switch a Radion's moonlight on or off with the step **Radion: moonlight on or off**, and Cora Assistant can do it after your yes.

On Cora Max, the Radion schedule editor has **Redo** next to **Undo** and the same **Brightness** ring.

**Light map** (a cube) on a Radion page opens the map of the whole tank. A Radion network can also be one entry in a light group. See [Light groups, light map and layout](/help/mobile-lights).


## Versa dosers {#versa}

A Versa page shows its container, doses and limits. You can set the container size, tap **Mark as refilled**, run **Dose now**, **Pause** dosing until midnight, and edit the schedule. Cora keeps a dose history for each head. **Alerts** in the page's three-dot menu sets refill alerts in days left or how full the container is, as described in [Consumables](/help/mobile-consumables).

The **Consumption** card on a Versa's **Device** tab works like a ReefDose's: **Use doser for consumption** is one switch for the whole unit, a VX-4 too, and each head has its own **Counts as** product. Reef Buddy counts the daily volume of the schedule the head runs, not what it has dosed so far today. See [Consumption](/help/mobile-dosing#consumption).

On the dashboard, a Versa base with more than one head, such as a VX-4, can be one tile that shows every head, like a ReefDose tile. See [Doser tiles](/help/mobile-widgets#doser-tiles).

Two steps in rules, scenes and the Assistant look after the container. **Versa: container refilled** sets the amount left to the full container and doses nothing, so use it on the day you refill. **Versa: set the container size** (**Container size (mL)**) sets the size and the amount left to the same number. A Versa has a **Maximum daily dose** too, 500 mL a day to start with, as described in [Controlling your equipment](/help/mobile-device-control#reefdose).

In the Versa schedule editor, each block has **Catch Up**. It finishes the block's dose if the dose is interrupted. A block with it on shows a **Catch Up** tag in the list, and **Catch Up on every block** above the list turns it on or off for all blocks at once.

**Copy schedule to…**, in the top bar menu of the schedule editor: pick one or more other heads of the same base, confirm, and Cora writes this schedule to them. Each head keeps its own additive. Nothing is sent until you confirm.

A Versa head also has:

- **Colour:** in the head's **Device** tab, **Change** opens a list of colours; **Additive colour** goes back to the additive's own colour. The colour is the head's colour in Cora and in the EcoTech app.
- **Pause during Feed**: when a Feed runs on the tank, the Cora Max of the tank pauses this head and starts it again when the Feed ends.
- **Tube reminder:** **Remind me every** 30, 60, 90 (default), 120 or 180 days; **Tube changed today** records the change. The page shows when the tube was last changed and when the next change is due. The reminder is also a task in **Maintenance**, so you get its push like any maintenance reminder.

:::warning Not proven on hardware yet
Commands to Versa dosers haven't been proven on real hardware yet. Reading works. Check the equipment itself the first few times you change something, and tell us what you see from [Reporting a problem](/help/mobile-support).
:::

### Schedules Cora manages {#managed-by-cora}

Radion and Versa pages show **Schedule managed by Cora** where Cora writes the schedule; tap it to open the details. The EcoTech app keeps its own older copy of the schedule and shows that one, not what the device runs. In the EcoTech app:

- Do not press **Save** on the schedule screen.
- Do not use **Settings → Troubleshoot → Verify Settings → Resolve**. Both write the old copy back over Cora's schedule.
- **Verify Settings** followed by **Cancel** is safe.
- Never use **Remove from tank** there: it resets the device to factory settings.

## Alerts {#alerts}

Cora treats an EcoTech device as quiet after three missed readings of its own reading interval. A light-only network reads every 30 minutes by default, so that takes at least 90 minutes. See [Alerts and thresholds](/help/mobile-alerts). Radion lights also have their own alerts in **Radion settings**, described above.

How the Devices tab judges a Bluetooth device that went quiet is in [Bluetooth devices](/help/mobile-devices#devices-bluetooth).

## On Cora Max {#on-cora-max}

The same equipment has its own pages on the wall screen. More in [Controlling equipment from Cora Max](/help/max-device-control).

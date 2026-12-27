---
title: Adding, editing and removing devices
description: See every device by what it does, filter by tank, brand or problems, check its health, add equipment, assign a tank, rename and remove it.
section: Cora Mobile
reviewed: 2026-11-29
order: 11
group: Equipment
twin: max-devices
---

The **Devices** tab is where you add, assign, rename, check and remove every piece of equipment. It's split into sections by what a device does, and every section starts closed.

![The Devices tab](img/mobile-devices.webp "The health line, the Tank, Brand and Show filters, then one closed card for each kind of device.")

## The Devices page {#the-devices-page}

### The health line {#devices-health-line}

Under the title, one line sums up your equipment: **18 devices · All working** in green, or **18 devices · 2 need attention** in amber. It turns red when water or a fault is involved. Tap the part about attention and **Show** switches to **Needs attention**. The line counts devices only, and devices that have been inactive for a while aren't counted. It stays hidden while the list loads, and when you have no devices.

### Filters {#devices-filters}

Three pills sit under the health line. On a big text size they wrap onto a second line.

- **Tank**: **All**, or one tank. It only shows when you have more than one tank.
- **Brand**: **All brands**, or one brand. Everything Cora makes counts as one brand, **Cora**, and the menu lists it first, then the other brands from A to Z. It only shows when you have more than one brand.
- **Show**: **All**, or **Needs attention**.

The phone keeps your choices while Cora Mobile is open.

### Sections {#devices-sections}

A section only shows up when you have a device of that kind. They always come in this order:

| Section | What's in it |
|---|---|
| **Hubs & controllers** | Cora Max and Neptune Apex |
| **Power & outlets** | Outlets you can switch |
| **Sensors** | Probes and sensors that report a reading, such as temperature, pH, salinity or TDS, plus Inkbird air monitors |
| **Pumps & flow** | Wavemakers and return pumps, such as Jecod and ReefRun, plus Hydor pumps |

| **Lights** | Every light Cora controls |

| **Dosing** | ReefDose, DŌS and Jecod feeders, plus Versa dosers |
| **Top-off (ATO)** | ReefATO+ |
| **Testers** | AquaWiz and Trident |

| **Cameras** | Your cameras |


Each section is a card with an icon, its name, a count, a status note on the right and an arrow. Tap the card to open it. A closed card shows a preview line of device names, the first three and then **+5** for the rest, for example *Return pump, Skimmer, Heater +5*.

A section with water detected or a fault opens by itself and stays open until you close it. With **Needs attention** on, every section with a problem is open.

The status note says **All OK** in green when at least one device is known to be working. Otherwise it lists the problems, the most serious first, up to two and then **+2**: **Water detected** or **2 leaks**, **1 fault**, **3 offline**, **1 low battery**. A muted **1 inactive** sits beside it.

Inside a section, a device with water or a fault comes first, then devices that need attention, then the rest from A to Z. A device that has been offline for over a week goes last and is dimmed.

### A device row {#device-rows}

A row has the device's icon with a small status mark in its corner, its name (up to two lines), one line in plain words, a tank badge when it matters, and an arrow. Tap it to open the device's page.

The line says what the device reads or what it's doing, for example *Temperature 25.1 °C*, *Dry*, *Water detected*, *Battery 15 %* or *Online*. Readings use plain words: **Air temp**, **Temperature**, **Humidity**, **CO₂**, **TDS**, **pH**, **ORP**, **Salinity**, **Leak sensor**. Rows don't show model codes or serial numbers. A device that went quiet says **Last seen 3 h ago**, and after a week **Offline since 21 Jul**.


The **Hubs & controllers** section always lists the tank's own Cora Max as **This Cora Max**. A Neptune Apex row only appears when you really have one.

### Which tank a device is on {#devices-tank-badge}

With **All** tanks, each physical device is listed once, even when it serves several tanks. Its badge lists them: **RS**, then **RS · WB100**, then **RS +2** past two. Two identical devices are numbered across your whole household, such as Cora Max 1 and Cora Max 2.

A device that belongs to no tank shows **No tank**. It stays in the list under every tank filter, so you can find it and assign it.

### Inactive devices {#devices-inactive}

A device that's been offline for more than 7 days is inactive. It's dimmed, sits last in its section, says **Offline since 21 Jul**, and doesn't count as needing attention. The section shows a muted **1 inactive** instead. A leak sensor that reported water or a fault still counts.

### What needs attention {#devices-needs-attention}

A device needs attention when it reports a leak or a fault, when it's offline, or when its battery is low. A device Cora has no way to check is never counted as fine, and never as a problem.

### Bluetooth devices {#devices-bluetooth}

A Cora Max reads EcoTech, GNC, ATI Straton and Inkbird devices over Bluetooth on a schedule, so they aren't judged like a device that's always connected. After two missed reads plus 5 minutes (about 65 minutes at the usual 30-minute read), the row turns amber and says **Not heard for 1 h**. It isn't counted as needing attention yet. After 6 hours it's offline: red, counted, and it says **Offline since 14:20** (today) or **Offline since 21 Jul**. A Versa doser is stricter. It's late after one missed read plus 5 minutes (about 35 minutes) and offline after 2 hours. When every Cora Max that reads the device is offline itself, the row is grey and says **Unknown, Cora Max is offline**, and isn't counted. That Cora Max's own row says what's wrong.

### Controlling a device from away {#remote-control}

A device's page says whether you can control it from away, through the tank's Cora Max: **Remote control: ready**, or **Remote control: not available** with a reason. The reasons are *no Cora device on this tank is running it right now* and *the Cora device that runs it has not reported in for a while*. More in [More than one Cora device](/help/mobile-multi-device).

## Adding equipment {#adding-equipment}

1. On the **Devices** tab, tap **+** (**Add device**) at the top. With nothing listed yet, the page also has an **Add device** button.
2. Pick **Cora products** for Cora's own devices, or **Other brands** for the rest: **Neptune Apex**, **Red Sea**, **Jecod** or **AquaWiz**. **Other brands** also has **Mobius (EcoTech)**, **GNC**, **ATI**, **Inkbird**, **Hydor**, **Meross** and **Camera**.
3. Follow the brand's steps. Depending on the brand that's a network scan, an IP address, a sign-in or a device key. [Connecting your equipment](/help/mobile-connections) has the steps for each brand.
4. Choose the tank it belongs to.

![The Add device brand list](img/mobile-add-device-brands.webp "Pick the brand of the equipment you are adding.")


A row that needs a Cora Max in the tank (EcoTech, GNC, ATI, Inkbird, Hydor and Camera) is greyed out and says **Requires Cora Max** until the tank has one.

:::note Without a Cora Max, some equipment is local only
Neptune Apex, Red Sea and Jecod equipment is reached over your home network or Bluetooth. Without a Cora Max, the add screen says *This integration works only locally on the Mobile app without Cora Max.* Your phone reads and controls it only while it's on the same network (or in Bluetooth range). Away from home you see the last readings your phone saved and can't control it. A Cora Max at the tank reads it around the clock and passes your commands on. More in [Connecting your equipment](/help/mobile-connections#local-only).
:::

When you add equipment from your network, your phone has to be on the same network as the equipment.

### Bluetooth capacity {#bluetooth-capacity}

A Cora Max shares its Bluetooth between all the equipment it reads, so it can only keep up with so much. When you add an EcoTech network, a GNC light, an ATI light, an Inkbird monitor, or a Jecod pump that connects over Bluetooth, Cora checks how busy the tank's Cora Max is first. Usually you see nothing. Otherwise one of two messages appears:

- **Bluetooth is getting busy**: *This Cora Max is close to its Bluetooth limit. More devices may update less often. Add a second Cora Max if you plan to add more.* Tap **Continue** to add the device anyway, or **Cancel**.
- **Bluetooth limit reached**: *This Cora Max is at its Bluetooth limit. Add a second Cora Max for these devices.* The device isn't added. Tap **OK**.

Cora checks the tank's primary Cora Max or, if none is chosen, the Cora Max with the most room. More in [More than one Cora device](/help/mobile-multi-device#primary-cora-max).

## Pairing a Cora Max {#pairing-a-cora-max}

![The Add Your Cora screen in Cora Mobile, scanning for devices](img/mobile-add-device.webp "Add device, then Cora. Cora Mobile looks on your Wi-Fi and over Bluetooth, with Enter IP Address Manually below.")

**Cora** is how you pair a new Cora Max. It finds units already on your Wi-Fi, or nearby ones over Bluetooth. If it can't find yours, use **Enter IP Address Manually** on the same screen. The full walk-through is in [Setting up Cora Max](/help/max-setup).

## A device's page {#a-devices-page}

Tap any device in the list to open its page. Its controls are on the page. A three-dot menu at the top right has **Rename**, **Alerts**, **Settings** and **Remove device**, showing only what the device supports.

- **Status** shows its state, its **Model** and **Firmware** and, when the device isn't working normally, when Cora last heard from it (**Last seen**). Its serial number and other identifiers (device ID, hardware ID, MAC address) are hidden until you tap **Show details**. Tap **Hide details** to close them again.
- **Tanks**, under **Settings** in the menu, shows which tank (or tanks) it's assigned to, or **No tank assigned**. Tap **Change** to reassign it.
- **Connection**, also under **Settings**, is where you edit its IP address, sign-in or device key.
- **Remove device** is in the menu.

Cora Max and Neptune Apex can serve more than one tank, so their tank picker is a checklist. Cora Max can be assigned up to four. See [More than one Cora device](/help/mobile-multi-device). Everything else serves one tank at a time. Picking a different one moves the device there and takes it off the old one.

:::warning Assign the tank before you rely on the readings
A device without a tank still reports, but its numbers have nowhere to go. If a device you just added isn't showing on a dashboard, check this first.
:::

What each brand's controls do is in [Controlling your equipment](/help/mobile-device-control). Which parameter each of a device's readings feeds is set in [Parameter Mapping](/help/mobile-probes).

## Renaming {#renaming}

Open the device and tap **Rename** in its three-dot menu. Use what you call it day to day, like "Return", "Left gyre" or "Sump heater". The name shows up on widgets, in alerts and in anything you ask Cora.

Names can be up to 40 characters. Leave the name empty to go back to the device's own name. If two devices of the same kind have no name, Cora tells them apart with a short code after the name. Cora never uses a serial number as a name. Wherever a device is listed, such as in Parameter Mapping or in the Cora Max dashboard editor, it appears under the name you gave it; its serial number or ID is only behind **Show details** on its page.

The new name only applies in Cora. It doesn't change the name in the manufacturer's own app.

## Checking whether a device is healthy {#health}

Start at the top of the Devices tab. The health line says **All working** or how many devices need attention, and each section's note tells you where to look. Every row has a small status mark on its icon:

| Mark | What it means |
|---|---|
| Grey | Cora doesn't know yet |
| Green | Reporting normally |
| Amber | It needs attention, such as a low battery or a Bluetooth device that's late |
| Red | Offline, or an alarm such as water or a fault |

For more, open the device. Its **Status** section shows when Cora last heard from it. You want a recent time and no warning.

| What you see | What it means |
|---|---|
| A recent update time | Working normally |
| "Updated 3 h ago" on something that only reports every few hours | Fine |
| "Could not reach…" | A network problem, or the device is off |
| "…refused the sign-in" | The manufacturer's account needs reconnecting. Open the device and sign in again |
| "Waiting for Cora Max" | An Inkbird monitor you just added: it shows up once a Cora Max has read it |
| Older readings while you're away | Normal for Apex, Red Sea and Jecod without a Cora Max at the tank (see above) |
| Nothing at all | It's never reported. Check the tank assignment and the connection |

When a device stops reporting, Cora can alert you. The timings are in [Alerts and thresholds](/help/mobile-alerts). For anything else, see [Troubleshooting](/help/troubleshooting).

## Removing a device {#removing-a-device}

Open the device and tap **Remove device** in its three-dot menu, or swipe its row to the left on the Devices tab. Cora asks you to confirm: *"{name} will be removed from Cora. It is not reset or changed on the device itself."*

**Your readings are kept.** Removing a device stops Cora collecting new data from it. The history it already gathered stays on the tank, and any widget that used it keeps its past readings.

You lose the live link. If the device connected through a manufacturer account, you also lose the saved sign-in, so you'll need to sign in again if you add it back.

:::tip Quieten a noisy device without removing it
If a device works fine but alerts too often, change its thresholds or notification settings in [Alerts and thresholds](/help/mobile-alerts). You keep the connection and the data, and the noise stops.
:::

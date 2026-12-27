---
title: Devices and device health
description: Read the Devices page, from its health line and filters to each section and row, rename a device, add equipment, and fix a tank whose readings stopped.
section: Cora Max
reviewed: 2026-12-22
order: 7
group: Equipment
twin: mobile-devices
---

**Settings → Devices** on Cora Max lists the equipment it can see and how each device is doing. The devices icon in the top bar opens the same list, filtered to the tank on screen. Settings opens it for every tank.

## The device list {#the-device-list}

![The device list on Cora Max, split into sections](img/max-devices.webp "The health line, the Tank, Brand and Show filters, then one closed card for each kind of device.")

Cora Max sees the same equipment as your phone, because they both read the same account. The list is split into sections by what a device does, and every section starts closed.

### The health line {#devices-health-line}

Under the title, one line sums up your equipment: **18 devices · All working** in green, or **18 devices · 2 need attention** in amber. It turns red when water or a fault is involved. Tap the part about attention and **Show** switches to **Needs attention**. The line counts devices only, and devices that have been inactive for a while aren't counted. It stays hidden while the list loads, and when you have no devices.

### Filters {#devices-filters}

Three pills sit under the health line. Cora Max doesn't remember your choices.

- **Tank**: **All tanks**, or one tank. It only shows when you have more than one tank.
- **Brand**: **All brands**, or one brand. Everything Cora makes counts as one brand, **Cora**, and the menu lists it first, then the other brands from A to Z. It only shows when you have more than one brand.
- **Show**: **All**, or **Needs attention**.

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

A row has the device's icon with a small status mark in its corner: green when it's reporting, amber when it needs attention, red when it's offline or sounding an alarm, grey when Cora has no way to know yet. Next come its name (up to two lines), one line in plain words, a tank badge when it matters, and an arrow. Rows have no pencil and no switch.

The line says what the device reads or what it's doing, for example *Temperature 25.1 °C*, *Dry*, *Water detected*, *Battery 15 %* or *Online*. Readings use plain words: **Air temp**, **Temperature**, **Humidity**, **CO₂**, **TDS**, **pH**, **ORP**, **Salinity**, **Leak sensor**. Rows don't show model codes or serial numbers. A device that went quiet says **Last seen 3 h ago**, and after a week **Offline since 21 Jul**.


The **Hubs & controllers** section always lists this Cora Max as **This Cora Max**. A Neptune Apex row only appears when you really have one.

### Which tank a device is on {#devices-tank-badge}

With **All tanks**, each physical device is listed once, even when it serves several tanks. Its badge lists them: **RS**, then **RS · WB100**, then **RS +2** past two. Two identical devices are numbered across your whole household, such as Cora Max 1 and Cora Max 2.

A device that belongs to no tank shows **No tank**. It stays in the list under every tank filter, so you can find it and link it.

### Inactive devices {#devices-inactive}

A device that's been offline for more than 7 days is inactive. It's dimmed, sits last in its section, says **Offline since 21 Jul**, and doesn't count as needing attention. The section shows a muted **1 inactive** instead. A leak sensor that reported water or a fault still counts.

### What needs attention {#devices-needs-attention}

A device needs attention when it reports a leak or a fault, when it's offline, or when its battery is low. A device Cora has no way to check is never counted as fine, and never as a problem.

### Bluetooth devices {#devices-bluetooth}

A Cora Max reads EcoTech, GNC, ATI Straton and Inkbird devices over Bluetooth on a schedule, so they aren't judged like a device that's always connected. After two missed reads plus 5 minutes (about 65 minutes at the usual 30-minute read), the row turns amber and says **Not heard for 1 h**. It isn't counted as needing attention yet. After 6 hours it's offline: red, counted, and it says **Offline since 14:20** (today) or **Offline since 21 Jul**. A Versa doser is stricter. It's late after one missed read plus 5 minutes (about 35 minutes) and offline after 2 hours. When every Cora Max that reads the device is offline itself, the row is grey and says **Unknown, Cora Max is offline**, and isn't counted. That Cora Max's own row says what's wrong.

### Opening a device {#device-sheet}

Tap a row to open the device's sheet. It shows the device's status, the tank or tanks it's on (or **Not linked to a tank**), its own controls and **Rename**. A device that only reaches Cora Max through a gateway says **via** and the gateway's name. **Open** appears for devices that have a full page of their own. What each page can do is in [Controlling equipment from Cora Max](/help/max-device-control).

The sheet also has a line saying whether you can control the device from away, through the tank's Cora Max: **Remote control: ready**, or **Remote control: not available** with a reason. The reasons are *no Cora device on this tank is running it right now* and *the Cora device that runs it has not reported in for a while*.

If the list says **Still loading some devices: this list may be incomplete.**, give it a moment.


### Renaming a device {#renaming-a-device}

Tap the device's row, tap **Rename** in its sheet, and type the new name. A device's own page has **Rename** in its three-dot menu, which does the same. Leave the name empty to go back to the device's own name. The name is shared with your phone, so it changes there too.

### Adding and removing devices {#adding-and-removing-devices}

You add devices here or on your phone. Your phone is still where you move or unlink a device that is already on a tank, and where you add the devices this screen sends you to the phone for. Cora Max shows and controls every device. **Add device** at the top of this screen opens **Cora products** first, and its last tile, **Other brands**, lists every other brand. Each brand is added here as described below. For ATI Straton X lights, tap **ATI**, keep the light within Bluetooth range of this Cora Max and close Reef Pilot, then pick the lights it finds and the tank. Cora Max reads and controls them from then on. A light that is already on a tank is moved from your phone. GNC lights work the same way: tap **GNC**, then pick the lights it finds and the tank. If you already linked a GNC account, Cora Max then offers it for the new lights, with no password. To link another GNC account, tap **Sign in to another GNC account** and enter its email and password. **Continue without a GNC account** keeps the light on Bluetooth only. Hydor Koralia Wi-Fi pumps too: tap **Hydor** and sign in with the email and password of your Hydor account. This Cora Max reads your pumps from Hydor, uses the password once and keeps nothing, then looks for them on its Wi-Fi: a pump it does not see says **Not seen on Wi-Fi**. Pick the pumps and the tank. If a pump is missing, open the Hydor app, tap Sync in its menu, then try again. A Hydor account without a password, and a pump that is already on a tank, are handled from Cora Mobile on your phone. Cora is not affiliated with Hydor. AquaWiz KH controllers are added here too: tap **AquaWiz** and sign in with your AquaWiz username and password, then pick the controllers and the tank. Cora uses the password once and keeps only the username. A controller that is already on a tank is moved from your phone. Cora is not affiliated with AquaWiz. Inkbird air monitors too: tap **Inkbird**, then pick the monitors it finds and the tank. A monitor that says **Move it closer to this Cora Max and scan again** has not sent its identity yet. A monitor that is already on a tank is moved from your phone. EcoTech Radion lights and Versa dosers too: tap **Mobius (EcoTech)**, then pick the devices it finds, listed by network, and the tank. A device that does not show (some never advertise) is added from Cora Mobile on your phone, and so is a device that is already on a tank. Jecod pumps and wavemakers on Wi-Fi are added here too: tap **Jecod**, then **Search**. Cora Max looks for them on its home network. If one is missing, search again: the list keeps what it already found. Pick the pumps and the tank. A pump on Bluetooth only is added here too: keep it near this Cora Max and tap **Search Bluetooth**. Cora Max reads it once over Bluetooth before it is added. Cora is not affiliated with Jecod or Jebao. Red Sea ReefBeat devices are added here too: tap **Red Sea**, then **Search**. Cora Max looks for them on its home network, so keep them on the same Wi-Fi. Pick the devices it finds and the tank. A device that is already on a tank is moved from your phone. Cora is not affiliated with Red Sea. A Neptune Apex is added here too: tap **Neptune Apex**, type its address or tap **Search** and pick it, enter its web login and tap **Next**. Cora Max tries the login once before it adds anything, then you pick the tank. A tank that already has a controller is changed from Cora Mobile on your phone. Cora is not affiliated with Neptune Systems. Cameras too: tap **Camera**, pick Wyze, Tapo or **Other camera (RTSP)**, then type a name, the stream address and the camera's login, and tap **Next**. Cora Max checks that the camera answers, then you pick the tank. A tank with four cameras already gets more from Cora Mobile on your phone. Cora is not affiliated with Wyze, TP-Link or Sonoff. With no devices yet, this screen says **Tap Add device to add one.** More in [Adding, editing and removing devices](/help/mobile-devices).

## Primary Cora Max: which device talks to your equipment {#primary-cora-max}

The **Primary Cora Max** is the Cora Max (or other Cora device) that reads a tank's controller and other equipment for the whole account. Each tank only needs one device doing this. Every other screen shows what it reads.

To see or change it, open **Settings → [your tank] → Primary Cora Max**. You have two options.

- **Any active (automatic)** means every online Cora device that can reach this tank's equipment shares the work, and the latest write wins. Use this unless you have a reason to pin one device.
- Pin one device, so only that device reads the equipment. If it goes offline, no other Cora Max takes over. Only Cora Mobile, open on the same Wi-Fi, reads the equipment until you pin a different one or switch back to **Any active (automatic)**.

Hydor pumps, camera snapshots, Skimmer Watch and the camera check work differently. On a tank whose main device is not a Cora Max, the lowest live Cora Max on the tank does this work, so they keep working.

You set this once for the tank, and it applies to every Cora screen. You can change it from any Cora Max that shows the tank, or from Cora Mobile (**Make Primary Cora Max** on the Cora Max's page). More in [More than one Cora device](/help/mobile-multi-device).

:::note Primary Cora Max and the Answering device are two separate settings
Primary Cora Max decides which device **reads your equipment**. The **Answering device** in Cora Mobile decides which one **answers "Hey Cora"**. If you have more than one Cora Max, you can set them separately. More in [Talking to Cora](/help/max-voice).
:::

## If a tank's readings stop {#if-a-tanks-readings-stop}

If one tank's readings stop while another tank on the same screen keeps updating, start here.

1. Open **Settings → [that tank] → Primary Cora Max**. Check that a device is assigned and that it's online.
2. If another Cora Max for this tank shows **Main Cora offline** in its top bar, the primary has lost its connection. What the status tag means is explained in [The Cora Max home screen](/help/max-tour#what-the-status-pill-means).
3. **Settings → This screen → Wi-Fi and updates → Device polling** shows how often this Cora Max reads your devices. You can only view it here. It's set from Cora Mobile.
4. Check **Settings → This screen → Status**. It shows polling status, last poll time and last cloud write for each tank, without changing anything.

If that doesn't help, have a look at [Troubleshooting](/help/troubleshooting).

## Managing a Cora Max from your phone {#managing-a-cora-max-from-your-phone}

Open the **Devices** tab on your phone and tap the Cora Max. The top card shows its variant, firmware and when it was last seen. From there you can rename it, and when there's a new version, tap **Update to v…** to install it now. The **Recovery PIN** card sits just below.

![A Cora Max's page in Cora Mobile, showing Child lock, Device Polling, Time zone and Assigned Tanks](img/max-from-phone.webp "One Cora Max's own settings on your phone: Child lock, Device Polling and Time zone, then its tanks.")

These settings only affect **that one screen**, just as if you'd changed them at the wall:

| Section | Settings |
|---|---|
| **Display** | **Brightness**, **Dim after** |
| **Sound & Voice** | **Alert sound** turns the alert chime on that screen on or off, and **Alert volume** sets how loud it is. Alerts still show on screen, and alert history and push notifications don't change |
| **Child Lock** | **Child lock** locks that screen's touchscreen and stops it switching equipment by voice |
| **Network & Updates** | **Device Polling** (how often it reads your equipment) and **Time zone** (used for night dimming and the update window) |

Under **Tanks**, each tank this Cora Max shows has a card with **Dashboard layout**, **Edit tank** and its polling device. **Add Tank** and the remove icon change which tanks it shows, and those changes apply to the whole account. You can only make them on your phone. The steps are in [Setting up Cora Max](/help/max-setup#changing-which-tanks-it-shows). Which device is the Primary Cora Max for a tank can be changed from either your phone or Cora Max.

Under **Reset**, **Reset display** sends the screen back to its pairing screen. It stays on your Wi-Fi, so you can pair it again over Bluetooth, and your tank data is kept. **Remove device**, in the page's three-dot menu, takes it off your account. Your tank readings are kept, and you can pair it again later.

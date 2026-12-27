---
title: Controlling equipment from Cora Max
description: Device pages on Cora Max for Neptune Apex, Trident and DŌS, Red Sea ReefBeat, Jecod and AquaWiz, by brand.
section: Cora Max
reviewed: 2026-12-27
order: 6
group: Equipment
twin: mobile-device-control
---

This page covers what you can see and do on each device's page on Cora Max, brand by brand. Cora Max reaches the same equipment as your phone. Open a device page from the devices icon in the top bar, from **Settings → Devices**, or by tapping a device tile on the dashboard.

![An Apex page on Cora Max with its feed buttons and outlets](img/max-device-control.webp "Feed A to D and Cancel, then the outlets, laid out for a wall screen.")

:::warning These controls act on live equipment
There's no preview and no undo. A command goes out the moment you tap, but sending it doesn't mean it's done. It comes back **Confirmed**, **Unconfirmed**, **Refused** or **No change**, and you can see which in the [Activity Log](/help/max-activity).
:::

You add equipment on Cora Max (**Add device** in **Settings → Devices**) or on your phone. Moving it to another tank and removing it are done on your phone. Cora Max shows it once your account has it. See [Adding and removing devices](/help/max-devices#adding-and-removing-devices) and [Connecting your equipment](/help/mobile-connections).

## What has a page {#what-has-a-page}

| Device | Shows |
|---|---|
| **Neptune Apex** | Probes and outlets, and you can switch each outlet |
| **Trident** | Test state, reagent and waste levels, and a button to start a test |
| **DŌS**, including the DŌS QD | Each head's dosing, schedule, runway and container volume (with pause, fill, dose now and a one-time twenty-second measure) |
| **Red Sea ReefBeat** | Whatever the unit has: dosing heads, reservoir, roller days, pump mode |
| **Jecod** | Pump mode and intensity, and its schedule |
| **AquaWiz** | Its readings and pump, **Read now**, and the switch **Also read its pH** |
| **EcoTech** | Radion lights and Versa dosers, each with its own page. Commands to Versa aren't proven on hardware yet |
| **GNC** | A BluRay X light's temperatures and colours, **Storm**, **Dim**, **Photo**, **Fish** and **Colours**, brightness and, with a linked GNC account, its programs, which you can edit. Opened from its row in **Devices** or its dashboard tile |
| **ATI** | An ATI Straton X light: today's schedule, the six channels, brightness, **Edit schedule**, **Schedules**, **Dim**, **Photo**, **Fish** and **Colours**. Opened from the Lights page |
| **Inkbird** | Room air readings, read only |
| **Hydor** | A Koralia Wi-Fi pump's power, feeding pause, **Manual** setting and day schedule |
| **Camera** | A picture from your camera, as a tile on the dashboard or on its own page, with Skimmer Watch |


Most device pages have a three-dot menu at the top right with **Rename**, **Alerts**, **Settings**, **Move to another tank** and **Remove**, showing only what the device supports. The Apex page has none. For lights, pick one light or group before **Rename**. A new name shows on your phone too. More in [Devices and device health](/help/max-devices).

## When the internet is down {#internet-down}

This Cora Max switches some equipment straight over your home network, for example your Neptune Apex outlets on the Cora Max at the tank. A tap there can still work while your internet is down. Commands from your phone, scenes, automations and commands from a second Cora Max go through Cora Cloud, so they need the internet.
The same is true for Meross sockets on the Cora Max that runs them.

## Running now {#running-now}

While something is running, a **Running now** pill sits in the header: a feed mode, a timed scene, a dose, an update download or a calibration. Tap it to open a card with a row for each running job and its clock. A row has a **Stop** button where Cora has a way to stop that kind of job, and a button that opens the device's page. After you tap **Stop**, it turns to **Stopped**, or to **Not confirmed** in amber if the device didn't confirm. A feed you started outside Cora doesn't show.

## Neptune Apex {#neptune-apex}

The Apex page lists your probes and outlets, with your feed cycles at the top. Each outlet switches between **Auto**, **Off** and **On**, and padlocked outlets ask you to confirm. How the three states and feed mode work is in [Outlets and controls](/help/max-controls).

You can also reach outlets from the **Feed and outlets** panel, which you swipe up from the bottom of the dashboard. It lists the outlets turned on for this dashboard (or all of them, if you haven't picked any).

A large Apex with several modules shows all of its outlets and probes. DŌS heads never show up in the outlet list, so you can't switch one on there and leave it running. Dose from the head's own page.

An outlet's sheet also has **Off for 30 min**. It switches the outlet off now, and Cora turns it back on when the time is up. Pick 1, 5, 10, 15, 20, 30, 45, 60, 90 or 120 minutes with **Shorter** and **Longer**. Cora says *Off. Cora turns it back on in 30 min.* If it couldn't set the timer or no Cora Max is online to switch the outlet back on, it says so, and you switch it on yourself. The button isn't offered when the outlet is already off, and any later command to the outlet cancels the timer.

If a different Neptune Apex answers at your tank's address, with another serial number, Cora Max shows a card that says **Another Neptune Apex answers here**. If you replaced or reset your Apex, tap **This is my new Neptune Apex**, then **Use it** in the **Use this Neptune Apex?** window: *Cora will use the new Neptune Apex from the next read.* Otherwise tap **Keep looking**.

### Trident {#trident}

The Trident page shows the test state and the reagent and waste levels. You can start a test from here, and set a refill alert with **Alerts** in the page's three-dot menu.

## DŌS heads {#dos-heads}

You have to measure a DŌS head once before Cora will dose with it by hand. **Measure to dose** runs the head for twenty seconds into a measuring container, and you enter how much came out. Cora keeps one measurement per head and uses the newest, whichever Cora Max took it. The head's page shows where and when it was measured.

After a manual dose, a head you'd set to Off in Apex Fusion stays Off. Any other head goes back to Auto.

A DŌS has no level sensor and keeps dosing from an empty container. Set a refill alert with **Alerts** in the DŌS page's three-dot menu. More in [Doser alerts](/help/mobile-device-control#doser-alerts).

The **Consumption** button at the top of the DŌS page opens **Use doser for consumption**, one switch for the whole DŌS, and each head's **Counts as** product, the same as on your phone. See [Consumption](/help/mobile-dosing#consumption).

### If a head may still be dosing {#dos-held-head}

After a manual dose, Cora Max stops the head and checks that it stopped. If it can't confirm that, a red banner says so: *Cora could not confirm that Iodine stopped after a manual dose, so it may still be dosing. Open Apex Fusion now and set the head back to Auto. Cora keeps trying to stop it.* You also get one critical notification, *Iodine: may still be dosing*, and your phone shows the same banner. Open Apex Fusion and set the head back to Auto. When it's no longer at Manual On, use the banner's button to clear the warning and confirm **Clear the warning for Iodine?** Cora then stops trying, and nothing is sent to the Apex.

### What a head is used for {#what-a-head-is-used-for}

In a head's settings sheet (**Settings** in the three-dot menu) you can set what it is **Used for**. The options are **Supplement**, **Water change: new saltwater in**, **Water change: old water out**, **Kalkwasser**, **Calcium reactor**, **Food** or **Top-off**, and **Other**. The use type changes two things.

- How big a container it can track. Every use type can track a container of up to 1,000 litres. Above the Apex's own 150 litre counter, Cora tracks the volume itself, and Cora resets the Apex counter every 100 litres.
- Whether it can take a large dose by hand. Supplement and Food heads keep today's small, careful ceiling. Every other use type can have its own **Largest dose by hand** limit, up to a hard ceiling of 10 litres, and its own **daily limit for automations and the Assistant**.

You can link a water-change pair (new saltwater in, old water out) as a **Paired head** and set a **Balance warning above** amount. If the two heads' totals for the day drift apart by more than that, Cora warns you. A pair that's out of balance usually means one side isn't pumping as it should.


## Red Sea ReefBeat {#red-sea}

Each Red Sea unit has a page that fits what it does: ReefDose heads and containers, the ReefATO+ reservoir, ReefMat roll days and ReefRun pump speeds. Supply alerts for ReefDose heads, the ReefATO+ reservoir and the ReefMat roll are set with **Alerts** in the three-dot menu of the unit's page. On a ReefDose page, the **Dosing** button holds **Dosing queue**.

On a ReefDose page, **Use doser for consumption** and each head's **Counts as** product can be set here too, the same as on your phone. Cora Max lists the built-in products; a custom product made on your phone shows as **Custom product**. See [Consumption](/help/mobile-dosing#consumption). Under the heads, **In the Supplement Library** shows what a head's product adds and opens its page. It needs a product set under **Counts as** or a head name Cora knows.

If a Red Sea unit stops itself, its page tells you what's wrong and puts the fix right next to it. That's **Resume**, **Clear emergency**, **Sensor cleaned**, **I already loaded a new roll**, or **Reset** for a dosing head.

### Maximum daily dose {#reefdose-max-daily}

Each head has a **Maximum daily dose**, 300 mL a day to start with. It limits what automations, the Assistant, voice and the daily dose you set may dose in a day. Tap the **Maximum daily dose** tile, enter mL per day (more than 0, up to 10,000) and save, or tap **Use the default**. Past the limit Cora says *40 mL is above this head's maximum daily dose of 30 mL. Raise the maximum daily dose in this head's settings first.* Other dosers share this setting. A Versa starts at 500 mL. A Neptune DŌS keeps its own **Daily limit for automations and the Assistant**, 10 mL to start with.

### Timed top-off {#reefato-timed}

Next to **Start top-off** and **Stop top-off** there's a timed top-off. Slide to 1 to 60 seconds (10 to start with) and tap **Top off for 10 seconds**. Cora asks **Start a timed top-off?**: *RO/DI water runs into the tank for 10 seconds, then Cora Max stops the pump.* Then it says *Topping off for 10 seconds. Cora Max stops the pump when the time is up.* A timed top-off always runs through the tank's Cora Max over the internet, so one has to be online. If none is, Cora says *A timed top-off runs over the internet, and Cora could not reach it. Nothing was started.* While one runs, another says *A timed top-off is already running on this ReefATO+. Nothing new was started.* The Activity Log shows **Timed top-off**.

The page also lists every reading the unit reports, and each one can be used in a rule. The raw leak read is named **ATO leak sensor raw read**, and it isn't treated as a leak sensor.



## Jecod {#jecod}

The Jecod page shows the pump's mode and intensity, and you can change both. Every wavemaker page on Cora Max (Jecod and Hydor) has the same layout: the pump's status in the title row, next to its name, then a top bar with the power switch and **Feeding**, then two cards, **Manual** and **Schedule**.

On a Jecod pump the top bar holds the power switch, the pattern running now and **Feeding** with four pills: **5**, **10**, **15** and **30** min. Tap a pill to pause the pump for that long. Below the bar are the two cards:

- **Manual**: tap a setting to run it all day.
- **Schedule**: the day graph and the list of plans, with **now** on the current one. **Edit** opens the editor, and the ⋮ menu holds **Copy schedule to…**, **Save schedule as…**, **Saved schedules…** and **Copy from…**.

The card that is running has an outline and a **Running** chip. A Jecod pump has no **End feed** button. Every Jecod pump that can pause for feeding shows the **5**, **10**, **15** and **30** min pills. On a Jecod Pro the Feeding tile in the wave patterns does the same, for 10 minutes. Through a Cora Max that is away from the tank, a Jecod pump feeds for 10 minutes only. A pump that cannot feed right now shows the reason in one short line under the pills, and a long press shows the full sentence. A feed started from your phone is ended by Cora Max too: when the time is up, the pump returns to its program.

You can write Jecod pump schedules at the wall as well as on your phone. The editor is the same, with a day graph, the selected block and a row of buttons. The plans on the Schedule card are only for reading: every change to the schedule goes through the editor, and nothing is sent until you tap **Apply** there. A schedule picked in **Saved schedules…** or **Copy from…** opens in the editor the same way. If you close the editor with unsaved changes, it asks first. More in [Scheduling equipment](/help/mobile-schedules).

### Copying a schedule {#copying-a-schedule}

**Copy from…** takes the schedule of another wavemaker on any tank this Cora Max serves: a Jecod or Hydor pump. Each plan gets the closest mode this pump has, speeds are kept to what it can run, and **What changes on this pump** lists every change. **Load in editor** puts the copy in this pump's editor. Nothing is sent until you tap **Apply** there. A pump whose schedule Cora hasn't read yet is greyed out, with the reason.

**Copy schedule to…** gives this day to other pumps on any tank this Cora Max serves (Jecod or Hydor), each listed as *Tank · Pump*. Tick the pumps and tap **Review**. Nothing is sent yet. **Review copies** lists each pump with its state, **Not saved**, **Saved to pump** or **Failed** with the reason, and how many changes it gets. **Open editor** opens that pump's own editor on the copied day, and only its own save sends it, to that pump alone. If a save fails, the draft is kept so you can try again. If you leave while some pumps are not saved, Cora asks *Discard unsaved copies?* first.

### Run opposite to another pump {#jecod-anti-sync}

In the schedule editor, **Anti-sync from** loads the day of another Jecod pump on the same tank into this pump's editor with every running speed reversed: 30 % there becomes 70 % here. Stop and feed periods stay as they are. Pick the other pump in **Run opposite to which pump?** Nothing is sent to this pump until you tap **Apply**. If no other Jecod pump on the tank has a schedule, Cora says *No other Jecod pump on this tank has a schedule to run opposite to.*

A Jecod doser's page has the same **Consumption** card as on your phone: **Use doser for consumption** for the doser and each head's **Counts as** product. See [Consumption](/help/mobile-dosing#consumption).

## AquaWiz {#aquawiz}

An AquaWiz KH Controller has its own page on Cora Max. Open it from its row in **Devices**. **Read now** asks the controller for a fresh reading, at most once every 15 minutes per controller. Cora says *Updated*, or *Updated recently, next refresh available at 14:20*, or *Could not reach AquaWiz. Try again shortly.* The switch **Also read its pH** adds the controller's pH probe alongside your other pH sources. You can rename it from its row in **Devices**. Add it with **Add device → AquaWiz** or on your phone. See [Connecting your equipment](/help/mobile-connections). A rule or scene can read it too, with the step **Read the AquaWiz now**.

### Hourly reading from Cora Max {#aquawiz-hourly}

AquaWiz lets Cora read its cloud only every 12 hours. To keep alkalinity current, the tank's main Cora Max also reads the controller directly, once an hour at ten to the hour:

- It joins the controller's own Wi-Fi for a few seconds, reads the latest result, and goes straight back to your home Wi-Fi. Cora Max is offline for about 4 seconds while it does this.
- Your home Wi-Fi password is never saved or sent anywhere by this.
- Only the tank's main Cora Max does it. A second Cora Max on the same tank doesn't.
- It waits while Cora Max is busy (talking to you, updating, pairing or changing Wi-Fi) and tries again every minute or two until the end of that hour. After that it waits for the next hour.
- The controller must be within Wi-Fi range of the Cora Max, and its firmware must offer local access. If two reads in a row fail, Cora Max stops trying for the rest of the day and the 12-hour cloud reading carries on.

A reading from Cora Max shows **Hourly from your Cora Max** on the phone's AquaWiz card. It also brings the water box level alerts described in [Alerts](/help/mobile-alerts#equipment-faults). Pump and pH probe alerts don't need a Cora Max.


## EcoTech, Inkbird and cameras {#ecotech-inkbird-and-cameras}

You add these here with **Add device** or on your phone, and a Cora Max on the tank does the reading.

### EcoTech {#ecotech}

Radion lights and Versa dosers each have their own page. A Versa's supply alerts are under **Alerts** in the three-dot menu; a Radion's alerts are under **Settings** in that menu. [EcoTech lights and dosers](/help/mobile-ecotech) has the detail. A Versa's **Device** tab has the same **Consumption** card as on your phone.

**Look for it now** asks this Cora Max to look for the device straight away, with the same messages as on your phone. If it says it can't hear the device, **Restart Bluetooth on Cora Max and look again** cuts every Bluetooth link of this Cora Max for a moment and tries again. The details are in [EcoTech lights and dosers](/help/mobile-ecotech#look-for-it-now).


### Inkbird {#inkbird}

An Inkbird room air monitor has its own page on Cora Max. It shows the readings and nothing more.

### Cameras and Skimmer Watch {#cameras}

To show a camera on the wall, add a **Camera** tile in the [dashboard editor](/help/max-dashboard-editing). Tap the tile to open the camera full screen. Its buttons fade after a few seconds, and a tap brings them back.

With Skimmer Watch on, the camera tile and the full-screen view show the cup level and how old it is, for example *Cup 42% · 5 min ago*. It turns amber within 10 points of your alert level and red at it. On the full-screen camera, **Alert at 80%** (or your level) opens **Skimmer cup alert**, where you set the level. You get one notification when the cup really is at that level. The chip also shows how many hours until the cup is expected to be full, for example *Full in ~6 h* as a third line on the small tile. The level shown is the middle one of the last five checks, so one odd picture does not move it. A real change shows after about three checks (30 to 45 minutes), and an emptying only counts from a cup that was at least 40 % full.

Setting up a camera and Skimmer Watch is covered in [Cameras and Skimmer Watch](/help/mobile-cameras).

## GNC {#gnc}

You add a GNC BluRay X light here with **Add device → GNC** or on your phone, and the Cora Max next to it reads it over Bluetooth. Keep that Cora Max close to the light. Storm and Colours run on the Cora Max that reads the tank's equipment (the [primary Cora Max](/help/max-devices#primary-cora-max)).

**Colours** also works from a second Cora Max in the household. The command goes through the cloud to the Cora Max that reads the light.

A GNC light is listed in **Devices** on Cora Max, in its own **GNC** group with one row per light. Tap the row to open the light's page. You can also put it on the dashboard: add a **Light** tile in the [dashboard editor](/help/max-dashboard-editing) and pick the light by name. The tile shows the light's name, its hottest LED temperature or its program, and **Storm** while one runs. Until the first reading it says **Waiting for the GNC light**. Tap the tile to open the light's page.

The Lights page and the schedule editor tools work the same for GNC lights as for ATI lights (see [ATI Straton X](#ati-straton-x)). The settings for **Dim**, **Photo** and **Fish** are shared by every GNC light on the tank.

The page shows the light's temperatures with a warning when it runs hot, its effects and the colours it's showing now. With your GNC account linked on the phone, it also shows today's program as a chart. The **Brightness** ring is the brightest channel of the program, as on an ATI light: it scales the whole program so its brightest channel becomes the value. **100 %** is your program as set. After you let go, Cora says *Brightness set to 60 %* and offers **Undo**. The dock at the bottom has **Schedule**, **Storm**, **Dim**, **Photo**, **Fish** and **Colours**. **Dim**, **Photo** and **Fish** each ask how long (1, 5, 15, 30 or 60 minutes), then the light goes back to its program. More in [GNC lights](/help/mobile-gnc#brightness-and-modes). On the Lights page, **Whole tank** applies the ring, **Edit schedule** and **Use this program** to every selected light, because the lights in one GNC aquarium share a program. **Light output now** shows an estimated power only, worked out from the light's rated 140 W, with no PAR. Before each program change Cora keeps a copy of the previous one, under **Before each change** with **Restore**.

Under **Settings** in the three-dot menu, the light's **Alerts** has two switches: **Light stops answering** and **Over-temperature alert**.

- **Storm** asks *How long should the storm last?* Pick 1, 5, 15, 30 or 60 minutes. The button counts down **Stop in 10 s**, then becomes **Stop storm**. After a stop, the light goes back to its program in about 10 seconds.
- **Colours** opens seven bars. Drag a bar and the light follows within a few seconds. Manual colours last up to 30 minutes, with a countdown. Tap **Back to schedule** to end them sooner.
- **Schedule** (and **Edit schedule** above the chart) opens the editor for the program the light runs now. Change the points and save: a GNC template is copied and the light gets the copy. **Programs** opens the programs on your GNC account, with **Use this program**, **Edit program**, **Duplicate**, **Delete program**, **New program** and **Reset to GNC default**. A template can't be changed (*Duplicate a template to edit it.*). In the editor you can also rename the program and add a description. Without a linked account, it says *Link your GNC account on the phone to edit this light's schedule.*

A scene can start or stop a storm too, with the step **Control a GNC light**. You can also ask Cora by voice: *"Start a storm on the reef light for 10 minutes."* (Cora Max 0.28.192 or newer). See [Scenes on Cora Max](/help/max-automation) and [Talking to Cora](/help/max-voice). Storms, colours and the rest show in the [Activity Log](/help/max-activity).

**Settings** in the page's three-dot menu opens the light's settings, where **Read the lights every** sets how often Cora Max reads the light (30 minutes to begin with). **Change Wi-Fi** moves the light to another Wi-Fi network, but it is switched off until it has been tested (*This control is switched off until it has been tested*). It is only on the primary Cora Max.

Everything else, including linking your GNC account, removing the light and the over-temperature alert (warning at 57 °C, critical at 60 °C, with an on/off switch), is on your phone. See [GNC lights](/help/mobile-gnc).

## ATI Straton X {#ati-straton-x}

You add an ATI Straton X light here with **Add device → ATI**, or on your phone (**Devices**, **Add**, brand **ATI**), with the ATI Reef Pilot app closed. The Cora Max near it reads and controls it over Bluetooth, so keep that Cora Max close to the light.

On Cora Max the light appears on the Lights page with Radion and GNC lights. It shows:

- Today's schedule as a chart, the six channels (**UV**, **Blue 1**, **Blue 2**, **White 1**, **White 2**, **Red**) and the **Brightness** ring. **Brightness** is the brightest channel of the schedule: the ring scales the whole schedule so its brightest channel becomes the value, and your edited points are kept.
- **Edit schedule** and **Schedules**. The light cannot report its own schedule, so Cora shows the one it last sent. Before every schedule change Cora saves the previous schedule under **Before each change** (the last 20 are kept), so you can go back to it. You can switch to a built-in schedule or save the current one under a name.
- **Dim**, **Photo** and **Fish**: timed modes, 15 minutes by default, after which the light goes back to its schedule. **Colours** sets the six channels for 15 minutes.

The Lights page has **Whole tank** and each light. **Whole tank** shows **Average PAR** and **Total power**, counting only the lights that are online. Each light is listed once.

The schedule editor has **Shift** (15 minutes at a time), **End** (extends or shrinks the end of the plateau, 15 minutes at a time) and **Load from another light** (also across brands, with the channels matched). A saved schedule can be used on every ATI light on the tank, and the settings for **Dim**, **Photo** and **Fish** are shared by every ATI or GNC light on the tank.

The PAR (at 30 cm and 60 cm) and watts shown are estimates calculated from the channel levels, not measured by the light.

The settings include a **Modes** card (the **Dim level**, 5 to 100 %, and the colours of **Photo** and **Fish**, with **Reset to defaults**), **Set clock** (the time zone is sent only when it differs from the tank's), the read interval and the alerts, all on by default: **Light stops answering**, **Over-temperature alert** (when **LED 1**, **LED 2** or the controller reaches 60 °C) and **Clock off by more than 5 min** (you can set the minutes from 1 to 60).

A scene can switch to a built-in or saved schedule, start **Dim**, **Photo** or **Fish** for 1 to 60 minutes or end it, or set the brightness, with the step **Control an ATI Straton X light**. Cora Assistant can read the light and, after you confirm, start or stop a mode, switch to a built-in schedule or set the brightness. Actions show in the [Activity Log](/help/max-activity) under **ATI**.

**Changed outside Cora.** If the light runs another schedule than Cora's copy, for example because you changed it in ATI Reef Pilot, Cora Max takes the light's schedule as Cora's and sends nothing to the light. The light's page says "Changed outside Cora 09:07: Cora now shows the light's schedule. Your previous one is in Schedules.", and [Activity Log](/help/max-activity) lists "The light's schedule was changed outside Cora". Cora Max waits 10 minutes after a save from Cora before it does this, because the lights may still be passing the schedule on.

**Save as a schedule.** In the ATI schedule editor, the bookmark icon (**Save as a schedule**) asks for a name (up to 60 characters) and saves the points you are editing as a schedule in **Schedules**. A message names the saved schedule. Nothing is sent to the lights. A saved schedule can be used on every ATI light on the tank.

To save the schedule you are editing as a named schedule:

1. On the light's page, tap **Edit schedule**.
2. Tap the bookmark icon next to **Load from another light**.
3. Type a name (it starts with the schedule's current name), then tap **Done**.

![Save as a schedule in the ATI schedule editor on Cora Max](img/max-ati-save-as.webp "Save as a schedule asks for a name. Nothing is sent to the lights.")

**Moonlight.** The moon icon (**Moonlight and seasons**) on the Lights page opens the **Moonlight** sheet. While Cora has no moonlight setting for the tank, the switch shows what the lights run, so moonlight turned on in ATI Reef Pilot reads as on. Showing it writes nothing, and a setting you make in Cora wins from then on.

Cora does not pair, reset, update the firmware or change the Wi-Fi settings of the light. If it does not answer, make sure Reef Pilot is closed on every phone, the light has power and the Cora Max is within Bluetooth range. More in [ATI Straton X lights](/help/mobile-straton).

## Hydor {#hydor}

Hydor Koralia Wi-Fi pumps are added here with **Add device → Hydor** or on your phone, and removed on your phone. The tank's primary Cora Max sends every command to the pumps over your Wi-Fi, so it has to be on the same network as them. The pumps only receive commands and don't report back, so the page shows what Cora last sent. **About this pump** explains this on the page.

A second Cora Max in the tank that isn't on the pumps' Wi-Fi can control them too: its commands go through Cora Cloud to the Cora Max on the pumps' Wi-Fi.

Open a pump from **Devices**, where its row reads, for example, *Wavemaker · 60%*. To put one on the dashboard, add a **Wavemaker** tile in the [dashboard editor](/help/max-dashboard-editing) and pick the pump. The tile shows the flow and what the pump is running.

Its status sits in the title row, next to the pump's name, for example *Online · set by Cora 08:53*.

The pump's page is laid out like the [Jecod](#jecod) page:

- The power switch and the pattern running now. Whichever of the two cards below, **Manual** or **Schedule**, is running has an outline and a **Running** chip.
- **Feeding**: **5 min**, **10 min**, **15 min** or **30 min**. The pump stops for the pause, then Cora puts back what it was doing. A Hydor pump on its own only holds a stop for about 10 to 20 minutes, so Cora Max keeps sending it while the feed lasts, and the pump stays stopped for the whole pause. While it runs, the top bar counts down (*Feeding · 7:42 left*) and shows **End feed**, which ends it early.
- **Manual**: tap a mode (**Wave**, **Smooth**, **Constant**, **Random** or **Night**) and set **Flow**, **Low flow** and **Wave period**. Cora saves it on the pump as a one-plan program, because a live setting alone goes back to the saved program after about 10 to 20 minutes. If the pump may be running a schedule from the Hydor app, the first time you turn it off or set it here, Cora asks *Replace the Hydor app schedule?*
- **Schedule**: tap its header to run it. It shows the day graph and the list of plans, with **now** on the current one. **Create** or **Edit** opens the schedule editor, where you add up to 48 plans on the hour or half hour, then tap **Apply**. Nothing is sent before that. Plans can't overlap. If part of the day has no plan, Cora tells you before saving, and the pump is off then. If you close the editor with unsaved changes, it asks first.
- The schedule's menu: **Copy schedule to…**, **Save schedule as…**, **Saved schedules…** and **Copy from…**. A saved schedule (**Load in editor**) or a copied one opens in the schedule editor, and only **Apply** sends it. **Copy schedule to…** and **Copy from…** work as described in [Copying a schedule](#copying-a-schedule). Saving a schedule to the pump replaces its whole day.

If a command fails, a message tells you why, for example *The pump did not answer. Check it is on Wi-Fi.* More in [Hydor Koralia Wi-Fi pumps](/help/mobile-hydor).

Under the cards a note reads *This pump only receives commands and does not report back. So, the Hydor app will not show a schedule set here.* The **(i)** button, *How Cora talks to this pump*, explains why.


A Meross power strip works the same way: Cora Max finds it on your home network and switches each socket as an outlet. More in [Meross power strips on Cora Max](/help/max-meross). Cora is not affiliated with Meross.

## Light groups and the light map {#light-groups-and-map}

### Light groups {#max-light-groups}

A light group is a named set of lights of the tank, of any brand, shown by one dashboard tile. To make one, add or edit a **Light** tile in the [dashboard editor](/help/max-dashboard-editing). In the list of lights, tap **New light group**, type a **Group name** (up to 40 characters), tick the **Lights in this group** (at least two, up to 24) and tap **Save group**. With a group you made selected on the tile, **Edit group** renames it or changes its lights, and **Delete group** deletes it. Deleting a group does not touch its lights.

ATI Straton X lights that Reef Pilot grouped are listed as **ATI Straton X group 1**, **ATI Straton X group 2** and so on. Cora reads them from the lights, so you can't edit them in Cora. If a group you made holds exactly the lights of an ATI group, only yours is listed.

Tap a group tile to open the Lights page with only the group's lights, of all brands on one page. **Whole tank** there acts on the group's lights together. More in [Light groups](/help/mobile-lights#light-groups).

### The light map {#max-light-map}

Tap **Light map** (a cube) on the Lights page. **Light map** shows the estimated PAR and spectrum of the whole tank. It uses every light's schedule at the time shown, where the lights hang and the size of the tank.

- The tank in 3D, with the PAR as a cloud of dots through the water. **3D**, **Cut along**, **Cut across** and **From above** set the view. A cut goes through the point you picked. Drag to turn the tank. Use two fingers, the mouse wheel or the + and − buttons to zoom. **Reset the view**, or a double tap, brings the view back.
- A label at the top says **Estimate · not calibrated**, **Estimate · light positions guessed**, or **Calibrated** with a date. **Show where PAR is at least** (**All**, **Soft**, **LPS**, **SPS** or **High**) hides the dots below that PAR.
- **Point.** Tap the tank, or move the sliders **From the left**, **From the back** and **Depth** (the − and + buttons move one centimetre). Cora shows the PAR there, what each light adds and the spectrum.
- **Play the day** runs the map through the day from every light's schedule, with a slider for the time.
- If the positions are a first guess, the label at the top says so. Set them with **Light positions**.

The top bar has **Calibrate with PAR meter** and **Light positions**. They work as on the phone: see [Light positions](/help/mobile-lights#light-layout) and [Calibrate with a PAR meter](/help/mobile-lights#light-calibration). The clear space between lights is measured between the edges of their faces, not their centres. Under **Lights over this tank**, turn off a light that does not shine into the tank.

![The light map on Cora Max, with the PAR cloud and the spectrum at a point](img/max-light-map.webp "The light map at 13:55 (Play the day): the PAR through the tank and the spectrum at the chosen point.")

![Light layout on Cora Max, with two lights over the tank and the gap between them](img/max-light-layout.webp "Set the light positions: tick the lights over this tank, then place each one. The gap between their edges is shown.")

![Calibrate with a PAR meter on Cora Max](img/max-light-calibration.webp "For each reading, set where you held the sensor and what it showed, then tap Add reading.")

### Reading the spectrum {#max-reading-the-spectrum}

The spectrum on a light's page and on the light map is **estimated from your light's settings**. Nothing is measured, so it cannot show a failed LED or an aged light. A light Cora has no model for shows no spectrum.

The chart shows named colour bands. Tap a band to read what it does.

- **Royal blue and cyan** have the best support and drive fluorescent colour, together with enough intensity.
- **Violet** makes some pigments glow to your eye. There is no good evidence that it changes the coral itself.
- **Green, amber and red** mostly change how the tank looks to you.


## If Bluetooth stops working {#bluetooth-stopped}

Cora Max reads lights, pumps and sensors over Bluetooth. If its Bluetooth stops and only a restart brings it back, a card appears over the screen: **Bluetooth stopped working**, with **Restart now** and **Later**. The steps are in [Cora Max says "Bluetooth stopped working"](/help/troubleshooting#bluetooth-stopped-working).

## Consumables {#consumables}

You set refill thresholds (reagent, containers, reservoirs) on the device's own page here, the same as on your phone. More in [Consumables](/help/mobile-consumables).

## Logging and calculating at the tank {#logging-and-calculating-at-the-tank}

Two things are often easier at the wall than on a phone.

- **Log parameters** lets you type test results on the on-screen keyboard. It's in the tank menu.
- **Dose calculator** works out a correction from the tank's volume and your product strengths. Open it from a parameter's page. It uses the same volume and product strengths as your phone, so a dose worked out here matches one worked out there. More in [Dosing](/help/mobile-dosing).

## On a second Cora Max {#on-a-second-cora-max}

When more than one Cora Max shows a tank, one of them reads that tank's equipment. The device pages call it the Cora Max at the tank. The others can still open the device pages, and a status tag reading **Cloud** means you're on one of them. They show what the Cora Max at the tank last read and how long ago. Each command goes through Cora Cloud to the Cora Max at the tank, which carries it out.

A few things only work on the Cora Max at the tank.

- **Measure to dose** and **Re-measure** only show up there. Once a head is measured, **Dose now** works from any Cora Max.
- You can change a Jecod schedule from another Cora Max only if the Cora Max at the tank has read the pump in the last hour, and never for a pump that only talks over Bluetooth. One **Apply** from there sends at most 12 changes, so send a bigger edit in parts.

## What was changed, and by what {#what-was-changed-and-by-what}

Every action is logged along with what caused it. More in [Activity Log on Cora Max](/help/max-activity).

---
title: Controlling equipment from Cora Max
description: Device pages on Cora Max for Neptune Apex, Trident and DŌS, Red Sea ReefBeat, Jecod and AquaWiz, by brand.
section: Cora Max
reviewed: 2026-12-22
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

Most device pages have a three-dot menu at the top right with **Rename**, **Alerts**, **Settings**, **Move to another tank** and **Remove**, showing only what the device supports. The Apex page has none. For lights, pick one light or group before **Rename**. A new name shows on your phone too. More in [Devices and device health](/help/max-devices).

## When the internet is down {#internet-down}

This Cora Max switches some equipment straight over your home network, for example your Neptune Apex outlets on the Cora Max at the tank. A tap there can still work while your internet is down. Commands from your phone, scenes, automations and commands from a second Cora Max go through Cora Cloud, so they need the internet.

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

On a ReefDose page, **Use doser for consumption** and each head's **Counts as** product can be set here too, the same as on your phone. Cora Max lists the built-in products; a custom product made on your phone shows as **Custom product**. See [Consumption](/help/mobile-dosing#consumption).

If a Red Sea unit stops itself, its page tells you what's wrong and puts the fix right next to it. That's **Resume**, **Clear emergency**, **Sensor cleaned**, **I already loaded a new roll**, or **Reset** for a dosing head.

### Maximum daily dose {#reefdose-max-daily}

Each head has a **Maximum daily dose**, 300 mL a day to start with. It limits what automations, the Assistant, voice and the daily dose you set may dose in a day. Tap the **Maximum daily dose** tile, enter mL per day (more than 0, up to 10,000) and save, or tap **Use the default**. Past the limit Cora says *40 mL is above this head's maximum daily dose of 30 mL. Raise the maximum daily dose in this head's settings first.* A Neptune DŌS keeps its own **Daily limit for automations and the Assistant**, 10 mL to start with.

### Timed top-off {#reefato-timed}

Next to **Start top-off** and **Stop top-off** there's a timed top-off. Slide to 1 to 60 seconds (10 to start with) and tap **Top off for 10 seconds**. Cora asks **Start a timed top-off?**: *RO/DI water runs into the tank for 10 seconds, then Cora Max stops the pump.* Then it says *Topping off for 10 seconds. Cora Max stops the pump when the time is up.* A timed top-off always runs through the tank's Cora Max over the internet, so one has to be online. If none is, Cora says *A timed top-off runs over the internet, and Cora could not reach it. Nothing was started.* While one runs, another says *A timed top-off is already running on this ReefATO+. Nothing new was started.* The Activity Log shows **Timed top-off**.

The page also lists every reading the unit reports, and each one can be used in a rule. The raw leak read is named **ATO leak sensor raw read**, and it isn't treated as a leak sensor.



## Jecod {#jecod}

The Jecod page shows the pump's mode and intensity, and you can change both. Every wavemaker page on Cora Max (Jecod) has the same layout: the pump's status in the title row, next to its name, then a top bar with the power switch and **Feeding**, then two cards, **Manual** and **Schedule**.

On a Jecod pump the top bar holds the power switch, the pattern running now and **Feeding** with four pills: **5**, **10**, **15** and **30** min. Tap a pill to pause the pump for that long. Below the bar are the two cards:

- **Manual**: tap a setting to run it all day.
- **Schedule**: the day graph and the list of plans, with **now** on the current one. **Edit** opens the editor, and the ⋮ menu holds **Copy schedule to…**, **Save schedule as…**, **Saved schedules…** and **Copy from…**.

The card that is running has an outline and a **Running** chip. A Jecod pump has no **End feed** button. Every Jecod pump that can pause for feeding shows the **5**, **10**, **15** and **30** min pills. On a Jecod Pro the Feeding tile in the wave patterns does the same, for 10 minutes. Through a Cora Max that is away from the tank, a Jecod pump feeds for 10 minutes only. A pump that cannot feed right now shows the reason in one short line under the pills, and a long press shows the full sentence. A feed started from your phone is ended by Cora Max too: when the time is up, the pump returns to its program.

You can write Jecod pump schedules at the wall as well as on your phone. The editor is the same, with a day graph, a list of periods and a row of actions. The plans on the Schedule card are only for reading: every change to the schedule goes through the editor, and nothing is sent until you tap **Save to pump** there. A schedule picked in **Saved schedules…** or **Copy from…** opens in the editor the same way. If you close the editor with unsaved changes, it asks first. More in [Scheduling equipment](/help/mobile-schedules).

### Copying a schedule {#copying-a-schedule}

**Copy from…** takes the schedule of another wavemaker on any tank this Cora Max serves. Each plan gets the closest mode this pump has, speeds are kept to what it can run, and **What changes on this pump** lists every change. **Load in editor** puts the copy in this pump's editor. Nothing is sent until you tap **Save to pump** there. A pump whose schedule Cora hasn't read yet is greyed out, with the reason.

**Copy schedule to…** gives this day to other pumps on any tank this Cora Max serves, each listed as *Tank · Pump*. Tick the pumps and tap **Review**. Nothing is sent yet. **Review copies** lists each pump with its state, **Not saved**, **Saved to pump** or **Failed** with the reason, and how many changes it gets. **Open editor** opens that pump's own editor on the copied day, and only its own save sends it, to that pump alone. If a save fails, the draft is kept so you can try again. If you leave while some pumps are not saved, Cora asks *Discard unsaved copies?* first.

### Run opposite to another pump {#jecod-anti-sync}

In the schedule editor, **Anti-sync from** loads the day of another Jecod pump on the same tank into this pump's editor with every running speed reversed: 30 % there becomes 70 % here. Stop and feed periods stay as they are. Pick the other pump in **Run opposite to which pump?** Nothing is sent to this pump until you tap **Save to pump**. If no other Jecod pump on the tank has a schedule, Cora says *No other Jecod pump on this tank has a schedule to run opposite to.*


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
- You can change a Jecod schedule from another Cora Max only if the Cora Max at the tank has read the pump in the last hour, and never for a pump that only talks over Bluetooth. One **Save to pump** from there sends at most 12 changes, so send a bigger edit in parts.

## What was changed, and by what {#what-was-changed-and-by-what}

Every action is logged along with what caused it. More in [Activity Log on Cora Max](/help/max-activity).

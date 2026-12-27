---
title: Hydor Koralia Wi-Fi pumps
description: Add a Hydor Koralia Wi-Fi wavemaker to Cora, set its flow or a day schedule, pause it for feeding, and control it from automations and by voice.
section: Cora Mobile
reviewed: 2026-12-23
order: 21
group: Equipment
twin: max-device-control
---

Use this page to add a Hydor Koralia Wi-Fi wavemaker to Cora and run it: a flow for the whole day, a day schedule, or a feeding pause. Start from **Devices → Add device → Hydor**.

## What you need {#what-you-need}

- A Cora Max in the tank, on the same Wi-Fi network as the pump. Your phone never talks to the pump directly. Every command goes to that Cora Max, which sends it to the pump over your home Wi-Fi. Without a Cora Max, the **Hydor** row shows **Requires Cora Max** and stays greyed out.
- The pump already set up in the Hydor app and on your Wi-Fi.
- Your Hydor account email and password, or the pump's name or MAC address from the Hydor app.

## How Cora talks to the pump {#how-cora-talks-to-the-pump}

Koralia Wi-Fi pumps only receive commands. They don't report their settings or their schedule back. So the pump's page shows what Cora last sent to it, not what the pump says it's doing. The **(i)** button on the page explains the same thing.

A schedule set in Cora doesn't show in the Hydor app either. If you save a schedule in the Hydor app, it replaces Cora's schedule on the pump, and Cora can't see that change.

The Cora Max on the pump's Wi-Fi sends the commands. On a tank whose main device is not a Cora Max, the lowest live Cora Max on the tank does the Hydor work, so it keeps working. A second Cora Max in the tank that isn't on that Wi-Fi can still control the pump: from another Cora Max or the app, commands go through Cora Cloud to the Cora Max on the pump's Wi-Fi. Voice and automations take the same route.

Under the cards a note reads *This pump only receives commands and does not report back. So, the Hydor app will not show a schedule set here.* The **(i)** button, *How Cora talks to this pump*, explains why.

## Adding a pump {#adding-a-pump}

1. Go to **Devices → Add device → Hydor**. The **Add Hydor pump** screen opens.
2. Sign in with the email and password you use in the Hydor app and tap **Connect**. Cora uses your Hydor password once to read your pumps and never saves it. If you created your Hydor account another way and have no password, set one with **Forgot password** in the Hydor app, or tap **Enter the address manually**.
3. Cora Max looks for Hydor pumps on its Wi-Fi network. This takes a few seconds. A pump Cora Max can't see right now is marked **Not seen on Wi-Fi**. You can still add it, but check it's on and on the same Wi-Fi.
4. Tap **Add** on your pump. In **Add this pump**, give it a **Name**, pick the **Tank** and tap **Add pump**.

Hydor keeps pump names in its own cloud, so the name you give it here only applies in Cora. A pump belongs to one tank at a time.

If your pump isn't in the list, open the Hydor app, tap **Sync** in its menu, then tap **Try again**.

**Entering the address manually.** Type the pump name the Hydor app shows (it looks like *Aqamai_KPM_a6:e5:7c:37:40:4d*) or the pump's MAC address into **Pump address**. If Cora can't tell the model from it, pick **Hydor Koralia Wi-Fi S** or **M** under **Model**, then tap **Add**.

## The pump's page {#the-pumps-page}

Open the pump from the **Devices** tab. At the top you'll see whether it's **Online** or **Offline**, and what Cora last did, for example **Set by Cora at 08:53**, **Running its saved program** or **Feeding until 12:30**. A new pump says **Not set by Cora yet**.

The page is laid out like every wavemaker page in Cora Mobile. The top card has the power switch, the current setting, such as *Wave · 20-80%*, and **Feeding**. If the last command didn't reach the pump, you'll see why here.

Below it, choose between **Manual** and **Schedule**, and each has its own card. The side that's running says **running**. Picking **Schedule** starts the pump's saved schedule. Picking **Manual** goes back to the last all-day setting.

### Manual {#same-all-day}

Tap a mode to run it all day: **Wave**, **Smooth**, **Constant**, **Random** or **Night**. Then set:

- **Flow**, from 0 to 100%.
- **Low flow**, the lower flow a **Wave**, **Smooth** or **Random** pattern swings down to.
- **Wave period**, from 0.25 to 2.5 seconds, for **Wave** only.

A slider sends its new value when you let go.

Cora saves **Manual** on the pump as a one-plan program, and does the same when you turn the pump off. A live command on its own only holds for about 10 to 20 minutes before the pump goes back to its saved program, so saving it is what makes it stay. Your own schedule stays stored in Cora, and **Schedule** puts it back.

If the pump may be running a schedule you set in the Hydor app, which Cora can't read, the first time you turn it off or set **Manual** here Cora asks *Replace the Hydor app schedule?* Tap **Continue** to replace it, or **Cancel** to keep it. Voice and automations don't ask: they go ahead.

### Feeding pause {#feeding}

Under **Feeding**, tap **5**, **10**, **15** or **30** minutes. The pump stops for the pause, and the page counts down (*Feeding · 4:32 left*). Tap **End feed** to finish early. A Hydor pump on its own only holds a stop for about 10 to 20 minutes, so the Cora Max keeps sending it while the feed lasts, and the pump stays stopped for the whole pause. When the pause ends, the Cora Max puts back what the pump was doing, so you don't need to keep the page open.

### Schedule {#schedule}

A schedule is a set of plans that repeats every day. Each plan has a start and end time, a mode and its flow. Plans start and end on the hour or half hour, up to 48 in a day. A plan can run overnight.

Every change goes through the schedule editor. **Edit**, tapping a plan and **Add to schedule** all open the editor, with that plan or a new one ready to change. Nothing is sent to the pump until you tap **Apply**, which sends the whole day at once (*Program saved and running.*). If the pump may be running a schedule you set in the Hydor app, Cora asks *Replace the Hydor app schedule?* at that point. If you close the editor before saving, Cora asks first. Parts of the day with no plan are shown under the graph, and the pump idles then. A new plan that overlaps an existing one replaces those half hours.

The schedule's menu has:

- **Copy schedule to…**: tick other pumps on the tank (Hydor, Jecod) and tap **Review**. Each pump opens in its own editor with the copied day and is saved on its own. See [Scheduling equipment](/help/mobile-schedules#copying-a-program-between-pumps).
- **Copy from…**: take the schedule of another wavemaker on any of your tanks. Each plan gets the closest Hydor mode, the times move to half hours, and the copy opens in the editor with a list of what changed.
- **Save schedule as…**: keep this day under a name, up to 60 characters.
- **Saved schedules…**: pick a saved schedule and tap **Load in editor**. It replaces the pump's whole day once you save it. Saved schedules belong to the tank, so any Hydor pump on it can use them.
- **Share this schedule** and **Paste a schedule code…**: a pasted code opens in the editor too, and nothing is sent until you tap **Apply**.

### Renaming and removing {#renaming-and-removing}

The three-dot menu at the top right has **Rename**, **Settings** and **Remove device**. Removing a pump stops Cora controlling it. The pump keeps doing whatever it's doing at that moment, and nothing is reset on the pump.

## On the dashboard {#on-the-dashboard}

You can add a Hydor tile on your phone and on Cora Max. On your phone, tap **Add tile** in the dashboard editor, pick **Wavemaker** (*Any wavemaker or gyre on this tank*) and then the pump. On Cora Max, add a **Wavemaker** tile in its dashboard editor and pick the pump. The tile shows the flow and what the pump is running, and tapping it opens the pump's page. More in [Controlling equipment from Cora Max](/help/max-device-control#hydor).

## Automations {#automations}

In **Settings → Automations**, add the action **Control a Hydor Wavemaker**. It shows up on tanks with a Hydor pump, and works with any trigger.

Pick the **Pump**, then the **Action**:

- **Set a mode**: choose the **Mode**, then **Flow**, and for Wave, Smooth or Random the **Low flow**. Wave also has **Wave period**.
- **Turn off**.
- **Run the saved program**.
- **End the feeding pause**.
- **Pause for feeding**: 5, 10, 15 or 30 minutes.

In the pump list, a pump shows the name you gave it in Cora or, if you haven't named it, its model and the last four characters of its MAC address, for example *Hydor Koralia Wi-Fi M 404d*. The MAC address is in the **Connection** section, under **Settings** in the pump page's three-dot menu. In the automation list, a Hydor step is described in words, for example *Turn off the Hydor pump* or *Pause the Hydor pump for 10 min*. More about rules in [Automations and scenes](/help/mobile-automation).

## Voice and Cora Assistant {#voice}

You can ask Cora to set a mode and flow, turn the pump off, run its saved program, or start or end a feeding pause, for example *"Set the Hydor to wave at 70 percent."* Cora tells you what it's about to change and waits for your yes. If the tank has more than one Hydor pump, it asks which one. Cora says the command was sent, because the pump can't confirm it's running. Voice and automations can't edit a schedule. More in [Asking Cora](/help/mobile-assistant). Cora can also turn the pump off for 1 to 120 minutes and bring it back by itself.

## What works away from home {#away-from-home}

Everything on the page works from anywhere, because every command goes through the Cora Max at home. That Cora Max has to be on, online and on the same Wi-Fi as the pump. A command the Cora Max hasn't picked up within 45 seconds is dropped. Nothing is sent late, so try again.

## Alerts {#alerts}

Cora Max checks each pump every 30 minutes by default, the same as a Jecod pump; change it per pump under **Connection check** (5 or 15 minutes, 30 minutes, 1, 3 or 6 hours, or Off). Cora Max also checks the pump once when you open its page, and the refresh button checks it now. A pump that misses a check is simply checked again at its next interval. After three missed checks (90 minutes at the default) the pump shows as **Offline** and you get *stopped reporting*, and *reporting again* when it's back. A pump that has never answered doesn't raise it. More in [Alerts and thresholds](/help/mobile-alerts#stopped-reporting).

## In the Activity Log {#activity}

Hydor commands show in the Activity Log, on your phone and on Cora Max, as **Wavemaker** rows: for example *Switched off*, *Set Smooth 35-45%*, *Ran the schedule*, *Changed the schedule*, *Paused for feeding (10 min)*, *Ended feeding*. Each row also says what asked for it.

## Troubleshooting {#troubleshooting}

- *Cora Max did not answer. Check it is on and online.* The Cora Max on the tank didn't pick up the command. Check it's switched on and connected.
- *The pump did not answer. Check it is on Wi-Fi.* The command reached Cora Max, but the pump didn't respond. Check the pump has power and is on the same Wi-Fi as Cora Max.
- *Cora could not send this to the pump.* Try again. If it keeps happening, check the pump in the Hydor app.
- *Hydor did not accept that email and password.* Use the sign-in from the Hydor app, or enter the address manually.
- *This pump is already linked to a tank.* Remove it from the other tank first.
- The pump isn't doing what Cora shows. Someone may have saved a schedule in the Hydor app, which replaces Cora's. Pick **Schedule** or a setting in Cora again to send it.

The same pump on the wall screen is covered in [Controlling equipment from Cora Max](/help/max-device-control#hydor).

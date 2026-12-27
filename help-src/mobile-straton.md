---
title: ATI Straton X lights
description: Add an ATI Straton X light to Cora, see today's schedule and six channels, start Dim, Photo or Fish, set colours, save schedules, and automate or voice-control it.
section: Cora Mobile
reviewed: 2026-12-22
order: 20
group: Equipment
twin: max-device-control
---

The ATI Straton X is a Bluetooth-only reef light. Cora reads and controls it through the tank's Cora Max, so a Cora Max has to be near the light. Start from **Devices → Add device → ATI**.

## What you need {#what-you-need}

- A Cora Max in the tank, near the light. Cora Max reads the light over Bluetooth and sends your commands to it. Without one, the **ATI** row shows **Requires Cora Max** and stays greyed out.
- Your phone near the light while you add it, with Bluetooth on and Bluetooth permission for Cora.
- The ATI Reef Pilot app closed on every phone (see below).

## Adding a light {#adding-a-light}

1. Close the ATI Reef Pilot app first. The light only shows up while nothing else is connected to it.
2. Go to **Devices → Add device → ATI**.
3. Your phone finds the light by its name. Pick it.
4. Choose the tank and give the light a name.

A light belongs to one tank. Cora does not pair the light, reset it, update its firmware or change its Wi-Fi settings.

You can add several lights in one go. Cora asks for a name only when you add one light.

## The light's page {#the-lights-page}

On the phone the light has its own page with the same actions as on Cora Max. It shows:

- Today's schedule as a chart, and the six channels: **UV**, **Blue 1**, **Blue 2**, **White 1**, **White 2** and **Red**.
- The status: online or not, when Cora Max last read it, the model, firmware and **MAC**, and the temperatures of **LED 1**, **LED 2** and the **Controller**.
- The **Brightness** slider.
- **Edit schedule** and **Schedules**.
- **Dim**, **Photo**, **Fish** and **Colours**.
- Estimated **PAR** and watts (see [Brightness, PAR and watts](#brightness-par-watts)).

On Cora Max the light appears on the Lights page with Radion and GNC lights. See [Controlling equipment from Cora Max](/help/max-device-control#ati-straton-x).

## Modes and colours {#modes-and-colours}

**Dim**, **Photo** and **Fish** are timed modes. The default is 15 minutes, and at the end the light goes back to its schedule. **Colours** sets the six channels by hand for 15 minutes.

When you tap **Dim**, **Photo** or **Fish**, Cora asks how long: 1, 5, 15, 30 or 60 minutes. **Dim** uses the **Dim level** from the light settings, and **Photo** and **Fish** use the colours set there.

## Schedules {#schedules}

Cora shows the schedule it last sent. Cora Max can also read the schedule the light really runs (see [Moonlight, Seasons and more](#moonlight-seasons-more)).

- **Edit schedule** changes the schedule the light runs.
- **Schedules** lists the built-in schedules: **Cora**, **SPS**, **LPS**, **Mixed**, **Deep Sea**, **Shallow Reef** and **Toms Korallen**. You can also save the current schedule under a name.
- Before every schedule change, Cora saves the previous schedule under **Before each change** in **Schedules** (the last 20 are kept), so you can go back to it. A brightness change is undone with **Undo** instead.
- A saved schedule can be renamed or deleted. Cora asks before it deletes one.
- A saved schedule can be used on every ATI light on the tank.

## Schedule editor tools {#editor-tools}

The schedule editor has these tools, for every light brand:

- **Shift** moves the schedule earlier or later, 15 minutes at a time.
- **End** extends or shrinks the end of the plateau, 15 minutes at a time.
- **Load from another light** copies the schedule of another light into the editor. It also works across brands: Cora matches the channels as well as it can.
- **From a share code** and, on the phone, **From a file** are two more sources in **Load from another light**. They fill the editor the same way, with the same channel matching.

## Share a schedule {#share-a-schedule}

You can share the schedule of a light with another reef keeper, for every light brand.

- **Share** (on a light's current schedule and on a saved schedule) creates a share code that looks like `CORA-7K2M-9QXD`. Send the code to the other person. A code works for a year. You can see your codes and revoke one at any time, and a revoked code stops working at once.
- On the phone, **Export file** saves the same schedule as a file you can send by chat or email.
- The other person opens **Load from another light** in the schedule editor and picks **From a share code** (type the code) or, on the phone, **From a file**. Cora also reads the schedule file that ATI Reef Pilot exports. Cora matches the channels as well as it can, and nothing changes on the light until they tap **Save**.
- A share holds only the schedule: its name, the light brand, the channel names and the points (up to 48 points and 16 channels). It holds no tank data and no personal data. You can create 20 codes a day.

## All ATI lights {#all-ati-lights}

When the tank has several ATI lights, tap the **ATI** group row in **Devices**, or the **All ATI lights** tile on the dashboard, to open the **All ATI lights** page. It has the same actions as a single light's page. At the top, the **Whole tank** chip and one chip for each light let you work on all the lights together or on one light.

## Brightness, PAR and watts {#brightness-par-watts}

**Brightness** is the brightest channel of the schedule, as a slider on the light's page. Move it and Cora scales the whole schedule so its brightest channel becomes the value you set. The points you edited are kept, only scaled. After a change, **Undo** in the message at the bottom puts the previous brightness back.

The PAR (at the depths you choose, see [Moonlight, Seasons and more](#moonlight-seasons-more)) and the watts shown are estimates calculated from the channel levels. The light does not measure them.

## Moonlight, Seasons and more {#moonlight-seasons-more}

They use the light's own functions, so what you can do depends on its firmware.

- **Moonlight.** At night the light shows the moon for your reef: its phase, rise and set. Turn **Moonlight** on in the light's settings and choose the brightest level, 0.2 to 0.5 %, the same range as Reef Pilot. The setting is for the whole tank. Cora Max writes it to every light that supports it, and writes it again if a light resets.
- **Seasons.** The length of the day follows a reef location. Choose one of nine reefs (such as the Great Barrier Reef or the Red Sea) or enter your own coordinates. This is also a tank-wide setting.
- **PAR by depth.** Enter the tank height and the distance from the lamp to the water, then choose up to four depths. Cora estimates the PAR at each depth for the colours the light shows right now, per lamp, and rates it for SPS, LPS or mixed corals. It is an estimate from ATI's reference data, not a reading.
- **Spectrum.** A chart of the light's output across the wavelengths for the current colours, with the bands that corals use marked.
- **Preview day.** Plays the whole day on the light in 20 to 60 seconds, then the light goes back to its schedule.
- **Light schedule check.** Cora Max reads the schedule the light really runs and tells you if it is the same as the one Cora sent. If the light runs another schedule, for example because you changed it in ATI Reef Pilot, Cora Max takes it over (see [Changes made outside Cora](#changes-outside-cora)). Within 10 minutes of a save from Cora it does not, and then you can keep the light's schedule as Cora's, or restore Cora's schedule. Cora saves the previous schedule first. Reef Buddy uses the light's own schedule when it is newer than Cora's.
- **Voice.** Cora Assistant can turn **Moonlight** and **Seasons** on or off and read the moon, the PAR and whether the light runs Cora's schedule. By voice, Moonlight goes up to 0.5 %. For a brighter moon, use the app.

**Firmware.** A light with older firmware keeps working as before. **Moonlight** and **Seasons** need light firmware 1.4 or later. Cora shows them as unavailable on an older light, with the message "Needs light firmware 1.4 or later (update in ATI Reef Pilot)". Cora never updates the firmware: use ATI Reef Pilot for that.

## Changes made outside Cora {#changes-outside-cora}

If you change the schedule of a light outside Cora, for example in ATI Reef Pilot, Cora Max sees that the light runs another schedule than Cora's copy and takes the light's schedule as Cora's. It sends nothing to the light. Your previous schedule stays in **Schedules**, and [Activity Log](/help/mobile-activity) lists "The light's schedule was changed outside Cora". Cora Max does not do this within 10 minutes of a save from Cora, because the lights may still be passing that schedule on. The phone shows the schedule Cora Max took.

Three things are on Cora Max only: a notice on the light's page ("Changed outside Cora 09:07: Cora now shows the light's schedule. Your previous one is in Schedules."), **Save as a schedule** in the schedule editor, and a **Moonlight** switch that shows what the lights run while Cora has no moonlight setting for the tank. See [Controlling equipment from Cora Max](/help/max-device-control#ati-straton-x).

## Light map and light groups {#light-map-and-groups}

**Light map** (a cube) on a light's page opens the map of the whole tank. You can also put ATI lights in a light group, alone or together with lights of other brands. See [Light groups, light map and layout](/help/mobile-lights).


## The Moonlight sheet {#moonlight-sheet}

One **Moonlight** sheet lists every light of the tank, with the control that fits each brand:

- **ATI Straton X** (firmware 1.4 or later): turn **Moonlight** on or off and choose the brightest level, as in [Moonlight, Seasons and more](#moonlight-seasons-more).
- **Radion**: the sheet shows the light's lunar setting, and changes it where Cora can do that safely. Otherwise it only shows the state.
- **GNC**: whether the moon follows the lunar phase is a setting of the GNC program, so the sheet shows it read-only and links to the program editor.
- **Seasons** is only available for ATI Straton X. The other lights show "Not available for this light".

## Settings and alerts {#settings-and-alerts}

**Settings** in the three-dot menu of the light's page opens **Light settings**:

- **Modes**: the **Dim level** (5 to 100 %, 30 % to start) and the colours of **Photo mode** and **Fish mode**. **Reset to defaults** brings back Cora's colours. The settings for **Dim**, **Photo** and **Fish** are shared by every ATI light on the tank.
- **Reading**: how often Cora Max reads the light (5, 15, 30 or 60 minutes).
- **Alerts**, all on by default:
  - **Light stops answering**. See [Alerts and thresholds](/help/mobile-alerts#stopped-reporting).
  - **Over-temperature alert**: when **LED 1**, **LED 2** or the controller reaches 60 °C.
  - **Clock off by more than 5 min**: you can set the minutes from 1 to 60.
- **Rename** and **Remove device** are in the page's three-dot menu, and the tank is changed in **Light settings**. Removing the light keeps its saved schedules and settings with the tank. Add the light to the same tank again and they come back. Moving it to another tank copies its saved schedules, settings and name there.

**Set clock** is on the light's page. It sets the light's clock, and the page shows the light's time zone. The time zone is sent only when it differs from the tank's.

A rule or scene can set the light's clock to the Cora Max's own time and zone with the step **ATI: set its clock** (**Set its clock** on the phone). The device problems **ATI Straton too hot** and **ATI Straton clock is wrong** can start a rule too. How the Devices tab judges a light that went quiet is in [Bluetooth devices](/help/mobile-devices#devices-bluetooth).

## Automations, voice and the Activity Log {#automations-voice-activity}

- **Automations.** Phone automations and Cora Max scenes can start **Dim**, **Photo** or **Fish** for 1 to 60 minutes, end it, switch to a built-in or saved schedule, or set the brightness as a % of the schedule. See [Automations](/help/mobile-automation).
- **Moonlight and Seasons.** A rule or scene can also turn Moonlight and Seasons on or off.
- **Voice.** Cora Assistant can read the light. After you confirm, it can start or stop a mode, switch to a built-in schedule or set the brightness.
- **Clock by voice.** Cora Assistant can also set the light's clock to the Cora Max's time, after you confirm.
- **Activity Log.** Actions show in the [Activity Log](/help/mobile-activity) under **ATI**.

## Troubleshooting {#troubleshooting}

If the light does not answer:

- Make sure the Reef Pilot app is closed on every phone.
- Make sure the light has power.
- Make sure the Cora Max is within Bluetooth range of the light.
- If the light does not show up when you add it, close Reef Pilot and scan again.

The same light on the wall screen is covered in [Controlling equipment from Cora Max](/help/max-device-control#ati-straton-x).

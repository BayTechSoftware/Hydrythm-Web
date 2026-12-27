---
title: GNC lights
description: Add a GNC light (BluRay X) to Cora, see its output, temperatures and schedule, start a storm or set manual colours, and automate or voice-control a storm.
section: Cora Mobile
reviewed: 2026-12-22
order: 19
group: Equipment
twin: max-device-control
---

Use this page to add a GNC light to Cora (the model is the **BluRay X**), read what it's doing, and start a storm or set the colours by hand. Start from **Devices → Add device → GNC**.

## What you need {#what-you-need}

- A Cora Max in the tank, close to the light. Cora Max reads the light over Bluetooth and sends your commands to it. Without one, the **GNC** row shows **Requires Cora Max** and stays greyed out.
- Your phone near the light while you add it, with Bluetooth on and Bluetooth permission for Cora. Your phone does the first scan.
- To see and edit the light's schedule and programs, your GNC account (the one you use in the GNC Neeos app). This part is optional.

## Adding a light {#adding-a-light}

1. Go to **Devices → Add device → GNC**.
2. Your phone scans for nearby lights over Bluetooth, the same way it does for a Radion. Each light found shows its name and signal strength. If nothing turns up, you'll see *No GNC light found. Move closer and scan again.* Tap **Scan again**.
3. Pick your light and tap **Link to…**, then choose the tank in the sheet that opens.
4. Next comes the GNC account step. If you have linked an account before, you can tap **Use** with its email, or **Sign in with another GNC account**. Or tap **Continue without a GNC account**: you then use Bluetooth only, and the light still works through Cora Max.
5. Name it in **Name this light** (the name is optional) and tap **Add**.

A light belongs to one tank. Adding it to another tank takes it off the first one. Adding a light writes nothing to the light itself.

Before the light is saved, Cora may check how busy the Cora Max's Bluetooth is. See [Bluetooth capacity](/help/mobile-devices#bluetooth-capacity).

## Linking your GNC account {#linking-your-gnc-account}

Linking your GNC account lets Cora show the light's schedule and program name, even when no Cora Max is nearby. You do it in the account step of adding a light, or later with **Link GNC account** on the light's page.

1. Sign in with the email and password you use in the GNC Neeos app, then tap **Connect**.
2. Under *Choose which tank each light belongs to.*, pick a **Tank** for each light on the account.
3. Decide on **Stay signed in**. It's on to begin with. With it on, Cora keeps your GNC password, encrypted, and signs in again by itself. With it off, Cora keeps only a temporary sign-in and sends you a notification when you need to sign in again.
4. Tap **Link to Cora**.

Cora checks your GNC account every 15 minutes. If GNC stops accepting the sign-in, you get a **Reconnect GNC** notification, and the light's **GNC account** section says **Sign-in needed**. Tap **Reconnect** to sign in again.

**Unlink account** on the light's page stops Cora reading that light's schedule from GNC and forgets the stored sign-in for it.

## The light's page {#the-lights-page}

Open the light from the **Devices** tab, or tap its tile on the dashboard (see [On the dashboard](#on-the-dashboard)). From the top, the page shows:

- **Status**: the model, firmware and when Cora last heard from the light.
- **Controls**: **Storm** and **Colours** (below). They only show once a Cora Max reads the light.
- **Schedule**: the program the light runs and a chart of its day, with **Edit schedule** and **Programs** beside it (see [Programs](#programs)). Without a linked GNC account it says *Link your GNC account to edit programs.* and shows **Link GNC account**.
- **Light output now**: what each of the seven channels is doing right now, and the light's estimated power in watts, worked out from its rated 140 W. GNC shows no PAR figure.
- **Temperature**: **LED 1**, **LED 2** and **Controller**, with a warning when the light runs hot.
- **Effects**: **Cloud probability**, **Moon follows lunar phase**, today's **Moon** and, when it's on, **Manual mode**.
- **Connection**: the light's **Wi-Fi** and **GNC cloud** state and when it was last seen.
- **GNC account**: **Linked**, **Sign-in needed**, **Update needed** or **Not linked**.
- **Remove device**, in the page's three-dot menu. It is the one place to remove a light, for both the phone and Cora Max: Cora Max stops reading it and the history stays.

## On the dashboard {#on-the-dashboard}

A GNC light can sit on the phone dashboard as a tile. In the dashboard editor, tap **Add tile**, pick **Light** (*Any light on this tank*) and then the light by name. Tapping the tile opens the GNC light's page. More in [Widget reference](/help/mobile-widgets). With two or more GNC lights on the tank, the editor also offers an **All GNC lights** tile that opens the **All GNC lights** page (see [All GNC lights](#all-gnc-lights)).

## All GNC lights {#all-gnc-lights}

When the tank has several GNC lights, tap the **GNC** group row in **Devices**, or the **All GNC lights** tile on the dashboard, to open the **All GNC lights** page. It has the same actions as a single light's page. At the top, the **Whole tank** chip and one chip for each light let you work on all the lights together or on one light. With **Whole tank** selected, the **Brightness** ring, **Edit schedule** and **Use this program** apply to every selected light, because the lights in one GNC aquarium share a program.

## Brightness and modes {#brightness-and-modes}

**Brightness** is a ring on the light's page, like the intensity ring on a Radion. It is the brightest channel of the program, as on an ATI light: the ring scales the whole program so its brightest channel becomes the value you set. **100 %** is your program as set. Drag it and the light follows at once, through the Cora Max next to it. A moment after you let go, Cora writes the scaled program to your GNC account and the light then runs it. Cora says *Brightness set to 60 %* and offers **Undo**. It needs your GNC account to be linked. Without it, the ring says so. With **Whole tank** selected it applies to every selected light.

The **Brightness history** in **Light settings** (**Settings** in the three-dot menu) lists each change. **Restore** puts the light back as it was at that time. Before each program change, Cora also keeps a copy of the previous program. Find it under **Before each change** in **Programs** and tap **Restore** to go back to it.

**Dim**, **Photo** and **Fish** are modes. Pick one and choose how long it lasts (1, 5, 15, 30 or 60 minutes). Then the light goes back to its program, in about 5 seconds after **Stop Dim** (or Photo, or Fish) if you end it early. In **Light settings → Modes**, **Dim level** sets how dim the light goes. Photo and Fish each set a share of every colour. **Save** keeps your values and **Reset to defaults** brings the standard ones back. The settings for **Dim**, **Photo** and **Fish** are shared by every GNC light on the tank.

Brightness and the modes wait while a storm or another mode runs: *Wait for the storm or mode to end*.

## Storm and Colours {#storm-and-colours}

These are on Cora Max and on your phone. From your phone they go to the Cora Max next to the light, so they work away from home too, as long as that Cora Max is on and online.

**Storm** asks *How long should the storm last?* Pick 1, 5, 15, 30 or 60 minutes. While it runs, the page shows when it ends. Right after you start one, the button counts down **Stop in 10 s**, then becomes **Stop storm**. After a stop, the light goes back to its program in about 10 seconds.

**Colours** opens seven bars: UV 405, UV 420, Blue, White, Red, Moon W and Moon B. Drag a bar and the light follows. Manual colours last up to 30 minutes, with a countdown (*Back to schedule in 29:41*). Tap **Back to schedule** to end it sooner. Closing the sheet or leaving Cora Mobile also ends it. You can't set colours during a storm: Colours opens again when the storm ends.

If a command can't go through, Cora says why, for example *A Cora Max near this GNC light must be online to send this.* or *Cora Max could not reach the GNC light over Bluetooth. Try again.*

## Programs {#programs}

With your GNC account linked, you read and change the light's programs from the **Schedule** part of its page. Without a linked account, tap **Link GNC account** first (*Link your GNC account to edit programs.*). The light picks up a change within a few minutes (*Saved. The light picks it up within a few minutes.*).

- **Edit schedule** opens the editor for the program the light runs now. Change the points on the chart, then tap **Save program**. A GNC template is never changed: saving makes your own copy (" (Cora)" is added to its name) and gives it to the light.
- **Programs** opens the list of programs on your GNC account. The one the light runs is marked **In use**, GNC's own templates are marked **GNC template**, and each row shows its description and how many points it has. Tap a row to **Use this program**, **Edit program**, **Duplicate** or **Delete program**. A template can only be duplicated (*Duplicate it, then edit the copy.*), and the program in use can't be deleted until you use another one. **Delete program** asks you to confirm, and **Duplicate** asks for a name and an optional description for the copy.
- **New program**, the button at the bottom of the list, starts a new program in the editor.
- The menu at the top right has **Reset to GNC default**, which puts the light's schedule back to GNC's factory settings after you confirm.

At the bottom of the editor, **Program settings** has: **Program name** (1 to 60 characters), **Description (optional)** (up to 1000 characters), **Cloud probability**, **Moon light** (with **Moon blue** and **Moon white**) and **Moon follows lunar phase**, which needs the moon light on. A program has 3 to 48 points. The editor has the same **Brightness** ring as the Radion's (see [EcoTech](/help/mobile-ecotech#radion)). If GNC doesn't accept a change, Cora says so and nothing is changed. The editor also has **Shift**, **End** and **Load from another light** (see [Schedule editor tools](/help/mobile-straton#editor-tools)).

## Light map and light groups {#light-map-and-groups}

**Light map** (a cube) on the light's page opens the map of the whole tank. On the map, PAR is an estimate from the light's schedule, as for the other brands. A GNC light can also be part of a light group, with other GNC lights or with lights of other brands. See [Light groups, light map and layout](/help/mobile-lights).

## Alerts {#alerts}

- **Over-temperature alert**, a switch on the light's page, is on to begin with. It notifies you when the light reports overheating or reaches 60 °C, and again when it's OK. The page itself shows a warning from 57 °C and a critical one from 60 °C.
- A light shows as online while Cora has heard from it within the longer of 60 minutes or three read intervals (about 90 minutes at the usual 30-minute interval). If it goes quiet for longer, you get a *stopped reporting* alert. It counts a light as reporting if either Cora Max or your linked GNC account heard from it. Check its power, the Bluetooth range and that the Cora Max is on. More in [Alerts and thresholds](/help/mobile-alerts#stopped-reporting).

The **Light stops answering** switch on the light's page is on to begin with. Turn it off and Cora no longer sends the *stopped reporting* alert for that light, and clears one that's open. **Change effects** under **Effects** opens the program's settings, such as the moon light and following the lunar phase.

## Automations, voice and the Activity Log {#automations-voice-activity}

- **Automations.** On your phone, the action **Control an EcoTech, GNC or ATI device** lists your GNC lights. A GNC light has two steps: **Start a storm** (with **Storm length**, 1 to 60 minutes) and **Stop the storm**. Cora Max scenes have the same two steps under **Control a GNC light**. See [Automations](/help/mobile-automation).
- **Voice.** Ask Cora Assistant or Cora Max: *"Start a storm on the reef light for 10 minutes."* or *"Stop the storm."* Cora asks for your yes before it does it. This needs Cora Max 0.28.192 or newer, or a recent Cora Mobile. Colours and programs can't be set by voice.
- **Activity Log.** Storm starts and stops and manual colours show in the [Activity Log](/help/mobile-activity), on your phone and on Cora Max.
- **More rules.** The device problem **GNC light too hot** can start a rule. How the Devices tab judges a light that went quiet is in [Bluetooth devices](/help/mobile-devices#devices-bluetooth).

## What works away from home {#away-from-home}

- With your GNC account linked: the schedule, the program name, whether GNC can see the light, the temperature alerts, and editing programs.
- With a Cora Max next to the light online: **Storm**, **Colours**, and storms started by an automation or by voice.
- Read only, always: the live output, effects and Wi-Fi state.

Changing the light's Wi-Fi from Cora Mobile isn't available, so there is no button for it there. Use the GNC Neeos app. Cora Max shows **Change Wi-Fi** in the light's settings, but it is switched off until it has been tested.

## Troubleshooting {#troubleshooting}

- **No light found.** Stand closer to the light, check Bluetooth is on and Cora has permission, then tap **Scan again**.
- **No Storm or Colours on the page.** No Cora Max reads the light yet. Move a Cora Max closer to the light and check it's on.
- *No Cora Max reads this GNC light yet. Place a Cora Max near it, then try again. Nothing was sent.* Same fix.
- *Too many changes in a short time, so this one was not sent.* Wait a moment and try again.
- *GNC did not accept that email and password.* Use the sign-in from the GNC Neeos app. If the page says *Activate your GNC account in the Neeos app, then reconnect.*, do that first.

The same light on the wall screen is covered in [Controlling equipment from Cora Max](/help/max-device-control#gnc).

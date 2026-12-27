---
title: Scenes on Cora Max
description: Build, run, edit and delete scenes on Cora Max, from Settings, Scenes or a scene tile on the dashboard, with every kind of step a scene can hold.
section: Cora Max
reviewed: 2026-12-23
order: 11
group: Alerts and automation
twin: mobile-automation
---

A **scene** is a saved set of equipment actions that run together, either for a set time or until you stop it. You can build, run and edit scenes on Cora Max. Scenes made on your phone and on Cora Max are the same scenes.

A scene has no trigger: you run it yourself, or an automation runs it. The "when this happens, do that" kind of rule is an **automation**, and you can build those on Cora Max too. They are in [Automations on Cora Max](/help/max-rules). The phone page covers both: [Automations and scenes](/help/mobile-automation).

![The Scenes list on Cora Max, with a filter chip for each tank and a New scene button](img/max-automation.webp "The Scenes list, filtered by tank. With no scenes yet, it says so and offers New scene.")

## Where to find scenes {#where-to-find-scenes}

**Settings → Scenes** opens the list of every scene for all your tanks. If you have more than one tank, there's a filter chip for each, plus **All tanks**. Next to it is the **Automations** tile, which is the list of automations, not scenes.

Tap a scene to edit it, or tap **New scene** to build one. If you have more than one tank and no filter is picked, Cora Max asks **Which tank is this scene for?**

## Building a scene {#building-a-scene}

**How do I start Cora Assistant from an automation?** Add the step **Start Cora Assistant** to the scene or automation: it starts a voice session on your Cora Max.

![An empty New scene form on Cora Max](img/max-scene-builder.webp "A new scene: a name, Permanent or Timed, Ask before running, then Add Step.")

1. Type a **Scene name**.
2. Tap **Add Step** and pick what the step does. You see the kinds of equipment that any tank on this Cora Max has. For a device step you pick the device from all those tanks, listed under each tank's name, so one scene can use several tanks. If a tank can't be read, Cora Max says *Could not check <tank>.* and shows **Retry**. The kinds of step are:
   - **Control Apex equipment**: switch a Neptune Apex outlet to **ON**, **OFF** or **AUTO**.
   - **Control Red Sea equipment**: pick a **Red Sea device** and what to **Do**. See the list below.
   - **Control a Jecod pump or wavemaker**: set a Jecod pump's flow, wave mode or frequency, turn it on or off, or **Pause for feeding**. The Cora Max at the tank puts the pump back when the feed ends. A pump that only talks over Bluetooth can't be used from a scene or automation.
   - **Start or end an Apex feed cycle**: pick the **Cycle** (Feed A, B and so on) and **Start the feed cycle**, or **End the feed cycle now**. The Apex runs the feed timer and resumes by itself.
   - **Run a Trident test**: alkalinity, combined or nutrients. Each run uses reagent.
   - **Dose a DŌS head**: pick the **DŌS head** and **Do what**: **Dose now** (with an amount), **Pause the head's schedule**, **Resume the head's schedule**, or **Set the container volume** (the volume in the container now, and optionally its size).
   - **Wait before the next step**: pause for up to 60 seconds. A scene may wait 60 seconds in total.
   - **Send me a notification**: a push to you, with an optional **Title** and **Message**.
   - **Start Cora Assistant**: starts a voice session on **Every Cora Max on this tank** or on **This Cora Max**. It is offered only on a tank that has a Cora Max, and the Cora Max starts it only if the request is under 2 minutes old.
   - **Read the AquaWiz now**: asks the AquaWiz KH Controller for a fresh reading, the same as **Read now** on its page. It reads at most once every 15 minutes per AquaWiz. A scene or automation that runs sooner skips the read.
   - **Run a scene**: run another scene from inside this one.
   - **Turn an automation or scene on or off**: switch another automation or scene on or off.
   - **Create a maintenance task**: put a job on the tank's maintenance list. Give it a **Task name**, or make an existing task due.
   - **Control a Meross socket**: pick the **Socket** and set it **On** or **Off**. It has no automatic mode.
   - **Control a Hydor wavemaker**: set a mode and flow, turn off, run the saved program, or pause for feeding.
   - **Control an EcoTech device**: a Radion's intensity or scene, **Radion: moonlight on or off**, a Versa dose, **Versa: container refilled** (sets the amount left to the full container and doses nothing, so use it on the day you refill), **Versa: set the container size**, or back to schedule.
   - **Control a GNC light**: **GNC: start a storm** (1 to 60 minutes) or **GNC: stop the storm**.
   - **Control an ATI Straton X light**: pick the light, then **ATI: start Dim, Photo or Fish** (1 to 60 minutes), **ATI: back to its schedule**, **ATI: use a schedule** (a built-in or saved one), **ATI: set the brightness** or **ATI: set its clock** (Cora Max sets the light to its own time and zone).
3. Add more steps the same way. You can reorder or remove them. A step this screen can't edit says **Not editable here**. Edit that one on your phone.
4. Choose how long it runs. **Timed** runs for the minutes you set in **Run for (minutes)**, from 1 to 1440. **Permanent** runs until you stop it. When a timed scene ends, Cora switches its outlets back to how they were. *Only outlet steps are restored at the end.*
5. Leave **Ask before running** on unless you're sure the scene never touches anything that needs a second look.
6. Tap **Save**.

**What a Red Sea step can do.** Only what the devices on your tank have is listed:

- **ReefDose:** **dose now**, **set daily dose**, **schedule on/off**, **set bottle volume**, **reset head** (a rule does it at most once every 30 minutes).
- **ReefRun:** **pump on/off**, **set pump speed** (5 to 100 %), **sensor control**, **Over-Skim and Full Cup**, **reset pump after a fault**, and **clear emergency stop** (this restarts the pump, and a rule clears it at most once every 30 minutes).
- **ReefMat:** **advance the roll**, **auto advance**, **resume after a jam**, **sensor cleaned**, **scheduled advance**. A rule resumes the ReefMat at most once every 30 minutes.
- **ReefATO+:** **ATO: start a manual fill**, **stop filling**, **auto fill**, **set reservoir volume**, **clear fault / resume**, and **top off for a set time** (1 to 60 seconds, and Cora Max stops the pump when the time is up).


:::note Doses in a scene
A Neptune DŌS head is a scene step: use **Dose a DŌS head**. A **ReefDose: dose now** step is one too, and it has its own **Max per dose (mL)**. Leave it empty for 10 mL. A dose above that ceiling is refused, never made smaller.

Every dosing head also has its own daily limit for scenes, automations and Cora Assistant, which is applied when the scene runs: **Daily limit for automations and the Assistant** on a DŌS head (10 mL a day unless you change it in the head's settings) and **Maximum daily dose** on a ReefDose head. A step that would go over its head's limit is refused. Keep **Ask before running** on for any scene that doses.
:::


### Pause everything for feeding {#pause-for-feeding}

**How do I pause everything while I feed?** Make two scenes and link them to Feed.

1. Make a scene for the start of feeding. Make it **Timed**, a few minutes longer than you usually need.
2. Add the steps: set your pumps to feed, switch the skimmer and other outlets you don't want running to **Off**, and start an Apex feed cycle if you have an Apex.
3. Under **Show in Feed menu**, pick **Feed start**.
4. Make a second scene that turns everything back, and pick **Feed stop** for it.
5. Swipe up on the dashboard and tap your start scene. Tap your stop scene when you're done.

A scene can start and end a ReefRun pause (pump off and on) and an Apex feed cycle. It can do the same for EcoTech and Hydor. A Jecod feed ends by itself after its set time.

:::warning Turn the return pump and heater back on
If **Feed start** turns off the return pump or the heater, **Feed stop** must turn them back on. For an Apex outlet, set it back to **Auto**. Keep the **Feed start** scene **Timed**: when the time is up, Cora puts outlets back by itself. Other equipment stays as the scene left it, so **Feed stop** still has to restart it.
:::

## Running a scene {#running-a-scene}

Scenes show up as tiles on the dashboard. Tap **Run** to start one.

If the scene asks before running, Cora Max first lists what it's about to do, one line per step. Read it, then run it or cancel.

While a timed scene runs, its tile counts down to the end and shows **Stop** if you want to end it early. A permanent scene's tile shows it as running until you tap **Stop**. When a scene ends or you stop it, the tile shows **Restoring…** while Cora puts the equipment back.

Running or stopping a scene goes through Cora Cloud, like any other command. You'll find the result in the [Activity Log](/help/max-activity).

You can also run a scene by voice: *"Run the water change scene."* Child lock blocks it like any other control. Otherwise use the tile, **Settings → Scenes**, or your phone.

If a scene won't run or won't stop, have a look at [Troubleshooting](/help/troubleshooting).

:::note Child lock covers scenes too
While [Child lock](/help/max-settings#child-lock) has locked the screen, you can't run, stop or edit a scene from it, just like every other control.
:::

A step that fails or has to wait does not stay pending. It expires at once, the run is recorded as failed, and you get a notification that names the automation, the step and why. A step fails when, for example, its device is offline, no Cora Max is available to carry it out, the device refuses it or doesn't answer, or a heater or chiller was switched a moment ago. A step on a removed tank doesn't notify you.

## Editing or deleting a scene {#editing-or-deleting-a-scene}

To change a scene, open it from **Settings → Scenes** or long-press its tile on the dashboard. Change what you need and tap **Save**. To remove it, tap **Delete Scene**. This can't be undone.

:::note An older Cora Max can run a scene but not edit it
Older Cora Max versions still show and run every scene, but can't change one. Update Cora Max ([Updates and recovery](/help/max-updates)), or edit the scene on your phone.
:::

---
title: Automations and scenes
description: Make Cora act on its own when a reading, an alert, a feed, a time or a device goes offline, and group actions into scenes you run with one tap.
section: Cora Mobile
reviewed: 2026-12-23
order: 26
group: Alerts and automation
twin: max-automation
---

An automation is a rule Cora runs for you: *when this happens, check that, then do this.* A scene groups several actions into one thing you run when you want.

Go to **Settings** and tap the **Automations** tile. Scenes have their own page: tap the **Scenes** tile. Both are also on the dashboard, under **More for this tank → Control**.

![The Automations screen in Cora Mobile](img/mobile-automation.webp "Each rule has its own switch.")

**Automations** and **Scenes** are two separate pages, with a **New automation** or **New scene** button. Each rule shows a one-line summary, an enable switch and a menu to **Edit** or **Delete** it. A rule that hasn't run yet says so.

:::warning Rules act on real equipment
If a rule switches a pump, the pump switches even when you aren't watching. Build one rule at a time and check it does what you expect before you add the next.
:::

## The shape of a rule {#shape}

Every automation has three parts.

- The trigger wakes it up.
- The conditions must also be true.
- The actions are what it then does, in order.

![An empty New automation form in Cora Mobile](img/mobile-rule-builder.webp "A new automation: triggers, If conditions, Then actions, Else-if and Else, then the cooldown and time window.")

## What can wake a rule {#triggers}

Add one or more triggers under **When: any trigger**. Any one of them starts the rule.

| Trigger | Fires when |
|---|---|
| **When a metric changes** | A parameter crosses a value you set. Pick the **Direction**: **Rising**, **Falling** or **Any change** |
| **When an alert fires** | An alert is **Raised**, **Cleared**, or either. Pick which alert in **Alert type**, as the next list shows |
| **At a time of day** | A time of day, in your own timezone |
| **When a device goes offline** | A Cora device (your Cora Max, for example) goes **Offline**, comes back **Online**, or either way |
| **When a socket turns on or off** | An outlet switches, whatever switched it. Pick the **Socket** (outlets of all your tanks are listed) and **When it**: **turns on**, **turns off** or **turns on or off** |
| **When a feed starts** | A feed begins on the tank. Pick **Feed from**: **Any feed**, **Neptune Apex feed cycle**, **Jecod pump feed** or **A feed Cora started** (from Cora Mobile, an automation or Cora Assistant). Use it to switch a pump or skimmer off for every feed |

**When a socket turns on or off** runs when Cora sees the outlet change, so it can follow the switch by a little. An outlet going between auto and manual without switching doesn't count. A rule that switches the same outlet it watches waits at least 2 minutes before it can run again. With nothing to pick, it says *No socket found on your tanks yet.*
It also works for Meross sockets. Apex outlets are open to everyone.

With **When an alert fires**, **Alert type** offers:

- **Any alert**, **Leak**, **Threshold** and **Rate of change**
- **A device stops reporting**: a device went quiet. Pick the kind of device, for example Neptune Apex, Red Sea or AquaWiz. It uses the same *stopped reporting* alert as in [Alerts](/help/mobile-alerts#stopped-reporting), so the wait before it fires is your own alert setting
- **Any device problem**, or **A specific device problem** and then the one you want, from the list below
- **An alert on one reading**, for a single reading you pick
- **Skimmer cup full** and **Skimmer output changed** (Skimmer Watch). For **A device stops reporting**, you also see EcoTech (network, light, doser), Camera, Inkbird, Hydor, GNC and ATI.

The device problems you can pick:

- **Trident fault** and **Trident NP fault**
- **DŌS head on hold**, **DŌS missed dose**, **DŌS dosing fault** and **DŌS water change in and out apart**
- A Jecod wavemaker fault
- **AquaWiz pump fault**, **AquaWiz water level**, **AquaWiz pH probe failed** and **AquaWiz pH probe near end of life**
- **ReefATO+ fault**, **ReefMat fault**, **ReefDose fault** and **ReefRun fault**
- **EcoTech device fault**, **EcoTech light too hot** and **EcoTech clock is off**
- **GNC light too hot**
- **ATI Straton too hot** and **ATI Straton clock is wrong**
- **Versa still paused after a feed**

:::tip Hear about it when your Cora Max drops off
A rule with **When a device goes offline** and **Send me a notification** tells you when the Cora Max that reads your equipment loses power or Wi-Fi. For another brand's equipment, use **When an alert fires** and then **A device stops reporting**.
:::

## Conditions {#conditions}

Conditions decide whether the actions run. Tap **Add condition** and choose a type. For a device or an outlet you pick the device itself, from all your tanks, grouped under each tank's name. You don't pick a tank first. Readings, alerts and time of day still ask for the **Tank** where it matters.

If Cora can't read one tank's devices, it says *Could not check <tank>.* and shows **Retry**. The other tanks' devices are still listed.

The types are:

- **Metric compare**, a reading above, below or equal to a value
- **Metric inside / outside a range**
- **Alert active**
- **Outlet is on / off**, for an Apex outlet
- **A Meross socket is on or off**
- **Device is online / offline**: pick the **Kind of device**, **Cora device** or **Another brand on a tank**, then the device
- **Device is running, filling, feeding, paused or in a mode**: pick a **Device and state**, then whether it is in that state or not. The states are **Running**, **Filling**, **Feed mode on** and **Paused**, each with its opposite. A device that has not reported recently counts as unknown, and the condition is then not met. If no device on the tank reports what it is doing, the list says *No device on this tank reports what it is doing yet.*
- **Time of day**, a window such as 22:00 to 06:00
- **How an earlier step went**, which checks whether an earlier step went **OK** or was **Skipped**. Use it for "try this, and if it didn't work, do that instead"
- **Presence sensor light**: **Dark** or **Bright**. The sensor updates its light only while it sees someone, so until it has one the condition is not met
- **Someone at a presence sensor**: **Right now**, the sensor sees someone or sees no one
- **Appliance is on / off**, for an IR device, with a **Mode**. Cora checks the last command it sent, not the appliance itself
- The device-state list also holds an ATI Straton controller in a timed mode (**In a timed mode**, or **In Dim mode**, **In Photo mode** and so on)

With several conditions, set **Match** to **All (AND)** or **Any (OR)**.

## Branches and per-step checks {#branches}

An automation can do different things in different cases. Its first block is **If**. Tap **Else-if** to add another case, or add an **Else** block for everything else. Cora runs the first block whose conditions hold.

When a block should always run, pick **Anytime**: *No condition: the actions run every time the trigger fires.* Adding an **Else-if** after it turns it back into an **If**.

You can also gate a single action. Tap **Only if…** on that step and give it its own condition. With no condition, the step always runs.

## When it may run {#when-it-may-run}

- **Cooldown between runs** stops a rule firing again too soon. It starts at 10 min.
- **Only run between** limits the rule to a time window, for example daytime only.
- **Test against live values** checks the rule against your tank's readings right now, without doing anything. It tells you what *would run*, or why nothing would.

## What a rule can do {#actions}

**How do I start Cora Assistant from an automation?** Add the action **Start Cora Assistant** to the rule or scene: it starts a voice session on your Cora Max.

An action that needs equipment shows up when one of your tanks has it. You pick the device, and Cora takes the tank from it. One scene or automation can use devices from several tanks. If there's a single thing to pick that isn't a device, such as a feed cycle or a maintenance task, Cora asks for the **Tank** when more than one fits.

| Action | What it does |
|---|---|
| **Control Apex equipment** | Switch an outlet |
| **Start or end an Apex feed cycle** | **Start the feed cycle**, or **End the feed cycle now**. The Apex runs the feed timer and resumes on its own |
| **Run a Trident test** | Start a test. Each run uses reagent |
| **Dose a DŌS head** | Run a measured dose on a DŌS head, pause or resume its schedule, or set its container volume |
| **Control Red Sea equipment** | Drive a ReefBeat unit. See the list below |
| **Control a Jecod pump or wavemaker** | Set a Jecod pump's flow, wave mode or power, or **Pause for feeding**. The Cora Max at the tank puts the pump back when the feed ends. A pump that only talks over Bluetooth can't be used: *Bluetooth only: Cora cannot reach it from automations* |
| **Read the AquaWiz now** | Ask the AquaWiz KH Controller for a fresh reading. At most once every 15 minutes per AquaWiz. A rule that runs sooner skips the read |
| **Start Cora Assistant** | Start a voice session on every Cora Max on this tank, or on one. Offered only on a tank that has a Cora Max. The Cora Max starts it only if the request is under 2 minutes old |
| **Control a Meross socket** | Switch a Meross strip socket **On** or **Off**. It has no automatic mode |
| **Control a Hydor wavemaker** | Set a Hydor pump's mode and flow, turn it off, run its saved program, or pause it for feeding. See [Hydor](/help/mobile-hydor#automations) |
| **Control an EcoTech, GNC or ATI device** | Set a Radion's intensity or scene, or **Moonlight on or off**. Dose from a Versa, mark its **container refilled** (it sets the amount left to the full container and doses nothing, so use it on the day you refill), or **set the container size**. Return any of them to schedule. For a GNC light: **Start a storm** (1 to 60 minutes) or **Stop the storm**. For an ATI Straton X light, pick the light in the step: switch to a built-in or saved schedule, start **Dim**, **Photo** or **Fish** for 1 to 60 minutes or end it, set the brightness as a % of the schedule, or **Set its clock**. See [ATI Straton X lights](/help/mobile-straton#automations-voice-activity) |
| **Send me a notification** | Send yourself a push with your own **Title** and **Message** |
| **Wait before the next step** | Pause before carrying on |
| **Run a scene** | Run a scene from inside this rule |
| **Turn an automation or scene on or off** | Turn another rule or scene on or off |
| **Create a maintenance task** | Put a job on the tank's [maintenance](/help/mobile-maintenance) list, for example change the CO2 scrubber media when pH drops below a value |

**What a Red Sea step can do.** Only what the devices on your tank have is listed:

- **ReefDose:** **dose now**, **set daily dose**, **schedule on/off**, **set bottle volume**, **reset head** (a rule does it at most once every 30 minutes).
- **ReefRun:** **pump on/off**, **set pump speed** (5 to 100 %), **sensor control**, **Over-Skim and Full Cup**, **reset pump after a fault**, and **clear emergency stop** (this restarts the pump, and a rule clears it at most once every 30 minutes).
- **ReefMat:** **advance the roll**, **auto advance**, **resume after a jam**, **sensor cleaned**, **scheduled advance**. A rule resumes the ReefMat at most once every 30 minutes.
- **ReefATO+:** **ATO: start a manual fill**, **stop filling**, **auto fill**, **set reservoir volume**, **clear fault / resume**, and **top off for a set time** (1 to 60 seconds, and Cora Max stops the pump when the time is up).




:::warning A dose can't be undone, and it's capped
You can't take a dose back out of the tank. A rule can only dose from a head that has been measured with **Measure to dose** on a Cora Max. The dose runs on a Cora Max at the tank. Each head has its own daily limit for rules, scenes and Cora Assistant: the **Daily limit for automations and the Assistant** on a Neptune DŌS head (10 mL a day unless you change it in the head's settings) and the **Maximum daily dose** on a ReefDose head. The builder shows the limit as you add the step, and a step that would go over it is refused when it runs. Nobody is there to confirm it.
:::

:::note What Create a Maintenance Task does
Pick the tank, then **Existing task** (an existing task becomes due now) or **New task** (give it a **Task name**). A new task is a one-off, due right away, and the rule doesn't raise it again while it's still open. You get one notification, and the one-off task leaves the list when you complete it.
:::

:::note Wait is short
**Wait before the next step** pauses for up to 60 seconds, and a branch can wait 60 seconds in total. After the pause, the next step sees fresh readings. For a longer hold, like a return pump off for 30 minutes during a water change, use a scene with **Run for** (below).
:::


## Scenes {#scenes}

A scene is a named group of actions, like "Water change", "Photo mode" or "Night". Open the **Scenes** page and tap **New scene**. A scene has no trigger. You run it with **Run now** in the list, from inside a rule with **Run a scene**, or on a timetable through a rule with **At a time of day**.

**Run for** sets how long a scene lasts: a number of minutes or hours, or **Until I change it**. When the time is up, Cora switches the scene's outlets back to how they were. Other equipment stays as the scene left it. While a timed scene is running, the list shows a countdown and a **Stop** button that ends it early.

If a scene switches an outlet that matters, such as a heater, chiller, return pump or top-off, Cora asks before running it and lists those steps. You can turn this off with **Ask before running** on the scene.

A scene can call another scene, up to 3 deep. Cora won't run a scene that calls itself, because it could loop and keep acting on the tank.

After a scene runs, you see what happened step by step, including anything that failed or didn't run.

### Pause everything for feeding {#pause-for-feeding}

**How do I pause everything while I feed?** Make two scenes and link them to Feed.

1. Make a scene for the start of feeding. Set **Run for** to a few minutes more than you usually need.
2. Add the steps: set your pumps to feed, switch the skimmer and other outlets you don't want running to **Off**, and start an Apex feed cycle if you have an Apex.
3. Under **Show in Feed menu**, pick **Feed start**.
4. Make a second scene that turns everything back, and pick **Feed stop** for it.
5. Tap **Feed** on the dashboard, then your start scene. Tap your stop scene when you're done.

A scene can start and end a ReefRun pause (pump off and on) and an Apex feed cycle. It can do the same for EcoTech and Hydor. A Jecod feed ends by itself after its set time.

:::warning Turn the return pump and heater back on
If **Feed start** turns off the return pump or the heater, **Feed stop** must turn them back on. For an Apex outlet, set it back to **Auto**. Also set **Run for** on the **Feed start** scene: when it is up, Cora puts outlets back by itself. Other equipment stays as the scene left it, so **Feed stop** still has to restart it.
:::

## Scenes and automations made on Cora Max {#scenes-on-cora-max}

You can also build and edit scenes and automations on a Cora Max. On Cora Max, **Settings → Scenes** is the list of scenes and **Settings → Automations** is the list of automations, each with a switch, an editor and a **Run history**. They are the same scenes and automations as on your phone, shared across the account. An older Cora Max can still run a scene made on the phone. Editing on the device is newer, though, so an older Cora Max may show a scene without letting you change it. Edit it from the phone instead. More in [Scenes on Cora Max](/help/max-automation) and [Automations on Cora Max](/help/max-rules).

## Turning a rule off {#turning-a-rule-off}

Every rule has an enable switch. Turning a rule off keeps its settings, which helps when you want it back next season.

## Seeing what a rule did {#seeing-what-a-rule-did}

Every action a rule takes is recorded with **Automation rule** as its cause. You'll find it in the [Activity Log](/help/mobile-activity). On Cora Max, the **Run history** of each automation lists its runs and how many steps worked, failed or were skipped. See [Automations on Cora Max](/help/max-rules#run-history).

A step that fails or has to wait does not stay pending. It expires at once, the run is recorded as failed, and you get a notification that names the automation, the step and why. A step fails when, for example, its device is offline, no Cora Max is available to carry it out, the device refuses it or doesn't answer, or a heater or chiller was switched a moment ago. A step on a removed tank doesn't notify you.

---
title: Automations on Cora Max
description: Build, switch on, edit and delete automations on Cora Max under Settings, Automations: triggers, conditions, If and Anytime branches, steps, hours and the Run history.
section: Cora Max
reviewed: 2026-12-22
order: 12
group: Alerts and automation
twin: mobile-automation
---

An **automation** is a rule Cora runs for you: *when this happens, check that, then do this.* You can build and edit automations on Cora Max as well as on your phone. They are the same automations, shared across your account: one you make on Cora Max shows up in Cora Mobile, and the other way round.

Automations are not the same as scenes. A scene is a saved set of actions you run on demand or on a timetable, and it has no trigger. An automation has triggers and can run a scene as one of its steps. Scenes are in [Scenes on Cora Max](/help/max-automation). The phone page covers both: [Automations and scenes](/help/mobile-automation).

:::warning Rules act on real equipment
If an automation switches a pump, the pump switches even when nobody is looking at the screen. Build one automation at a time and check what it did in the **Run history** before you add the next.
:::

## Where to find them {#where-to-find-them}

Open **Settings** and tap the **Automations** tile. The **Scenes** tile next to it is the separate list of scenes.

The list shows every automation of every tank on your account. If you have more than one tank, there is a filter chip for each tank, plus **All tanks**.

Each row shows:

- the automation's name
- a one-line summary of its first trigger, with **+2 more** (for example) when it has others
- **Last ran** with the time, or **Has not run yet**
- a switch that turns it on or off without opening it

Tap a row to edit it. With nothing yet, the list says *No automations yet. An automation runs its steps on its own when one of its triggers fires.*

Tap **New automation** to build one. If you have more than one tank and no tank filter is picked, Cora Max first asks **Which tank are the steps for?** A step for a device still follows that device's own tank, so you can use devices from every tank on this Cora Max.

## Building an automation {#building}

The editor is titled **New automation**, or **Edit Automation** for an existing one. From the top down it has:

1. **Name.** Tap the name field (**Name this automation**) and type a name. It is required.
2. **On.** A switch. Turn it off to keep the automation without running it.
3. **When.** One or more triggers. *Any one of these starts the automation.* Tap **Add trigger**.
4. **If.** The first block of conditions and steps. Tap **Add else if** to add another block below it.
5. **Wait between runs** and **Active hours**.

Tap **Save** at the bottom. Cora Max says **Automation saved.** and goes back to the list. **Cancel** leaves without saving. If something is missing, Cora Max tells you what: *Give the automation a name.*, *Add at least one trigger.* or *Add at least one step.*

## What can wake an automation {#triggers}

Tap **Add trigger**. Pick a **Type**, fill in its fields, and tap **Add**. You can add several triggers. If you have more than one tank, a trigger that reads a tank also asks for the **Tank**.

| Trigger | Fires when |
|---|---|
| **When a reading changes** | A **Reading** crosses a value you set. Pick the **Direction**: **Rising**, **Falling** or **Any change** |
| **When an alert fires** | An alert is **Raised**, **Cleared**, or either, set in **When it is**. Pick which alert in **Alert**, as the next table shows |
| **At a time of day** | A **Time** of day, on the **Days** you pick (none picked is every day). It runs in your own timezone |
| **When a Cora device goes offline or online** | A Cora device (pick it in **Device**) goes **Offline**, comes back **Online**, or either way, set in **When it goes** |
| **When a socket turns on or off** | An outlet switches, whatever switched it. Pick the **Socket** (from every tank on this Cora Max) and the **Change**: **Turns on**, **Turns off** or **Turns on or off** |
| **When a feed starts** | A feed begins on the tank. Pick **Feed from**: **Any feed**, **Neptune Apex feed cycle**, **Jecod pump feed** or **A feed Cora started** (from Cora Mobile, an automation or Cora Assistant). Use it to switch a pump or skimmer off for every feed |

**When a socket turns on or off** runs when Cora sees the outlet change, so it can follow the switch by a little. An outlet going between auto and manual without switching doesn't count. An automation that switches the same outlet it watches waits at least 2 minutes before it can run again. With nothing to pick, it says *No socket to watch yet.*
It also works for Meross sockets. Apex outlets are open to everyone.

:::tip Hear about it when a Cora device drops off
An automation with **When a Cora device goes offline or online** and the step **Send me a notification** tells you when the Cora Max that reads your equipment loses power or Wi-Fi. For another brand's equipment (Neptune Apex, Red Sea and so on), choose **When an alert fires** and then **A device stops reporting**.
:::

### Which alert {#which-alert}

With **When an alert fires**, the **Alert** list offers:

| Choice | What it covers |
|---|---|
| **Any alert** | Every alert on the tank |
| **Leak** | A leak alert |
| **Threshold** | A reading outside its healthy range |
| **Rate of change** | A reading moving faster than you allow |
| **A device stops reporting** | A device went quiet. Pick the kind of device, for example Neptune Apex, Red Sea or AquaWiz. Cora uses the same *stopped reporting* alert as in [Alerts](/help/mobile-alerts#stopped-reporting), so the wait before it fires is your own alert setting |
| **Any device problem** | Any of the problems in the next list |
| **A specific device problem** | One problem you pick from the next list |
| **An alert on one reading** | An alert on a single reading you pick |

Skimmer Watch adds two more choices: **Skimmer cup full** and **Skimmer output changed**. For **A device stops reporting**, you also see EcoTech (network, light, doser), Camera, Inkbird, Hydor, GNC and ATI.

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

## Conditions {#conditions}

Conditions decide whether a block's steps run. Under **If** (or **Else if**), tap **Add condition**, pick a **Type** and fill it in. For a device or an outlet you pick the device itself, from every tank on this Cora Max, listed under each tank's name. If a tank can't be read, Cora Max says *Could not check <tank>.* and shows **Retry**.

| Condition | Checks |
|---|---|
| **Reading above or below a value** | A **Reading**, with **Compare** and a **Value** |
| **Reading inside or outside a range** | A **Reading** against a **Min** and a **Max**. Turn on **Inside the range** for "between", off for "outside". Min must be lower than Max |
| **Alert active or clear** | Whether an **Alert** is active right now (**Is active**) or not |
| **Apex outlet is on or off** | An Apex **Outlet**, **Is on** or off |
| **A Meross socket is on or off** | That socket, on or off |
| **Cora device is online or offline** | A **Device**, **Is online** or offline |
| **Device is running, filling, feeding, paused or in a mode** | Pick a **Device and state**, then whether it is in that state or not. The states are **Running**, **Filling**, **Feed mode on** and **Paused**, each with its opposite. A device that has not reported recently counts as unknown, and the condition is then not met. If no device on the tank reports what it is doing, the list says *No device on this tank reports what it is doing yet.* |
| **Time of day** | A window, **From** and **To**. The two times must differ |

When a block has more than one condition, choose how they combine: **All of these** or **Any of these**.

A device-state condition also covers an ATI Straton controller in a timed mode (**In a timed mode**, or **In Dim mode**, **In Photo mode** and so on).

## If, Else if and Anytime {#branches}

An automation can do different things in different cases. Its first block is **If**. Tap **Add else if** to add another block under it. Cora runs the first block whose conditions hold, and no more.

- **Add else if** is greyed out until **If** has a condition: *Add a condition to If before adding another branch.*
- The last block may have no condition. It is called **Otherwise**, and it runs when no block above it matched. Only the last block can be without a condition: *Only the last branch can have no condition. Add a condition to it or remove the branches after it.*
- Tap the trash can on a block to remove it (**Remove this branch**). The **If** block cannot be removed.
- Every block that has conditions needs at least one step: *Every branch with conditions needs a step. Add one or remove the branch.*

### Anytime {#anytime}

When an automation has only one block, **If** shows an **Anytime** chip. Choose it and the block has no condition: *The steps run every time the trigger fires.* If the block already had conditions, Cora Max asks **Remove this branch's conditions?** first, and the button **Remove conditions** confirms it. Tap **Add condition** to go back to a normal **If**.

## Steps {#steps}

Under **Then**, tap **Add step** to pick what the automation does. A step does one thing, and they run in order. The steps are the same as in a scene, and only the kinds of equipment your tanks on this Cora Max have are offered. All of them are listed in [Scenes on Cora Max](/help/max-automation#building-a-scene).

On each step:

- The arrows move it up or down, and the cross removes it.
- The filter icon is **Only if**. Tap it to give that one step its own condition. The step then shows **Only if** and the condition. With no condition, it says **Always runs**. In a step's **Only if**, you can also check how an earlier step went (**How an earlier step went**, with **Worked**, **Failed** or **Skipped**): "try this, and if it didn't work, do that instead".

A step made on your phone that Cora Max can't edit says **Not editable here**. It still runs. Edit it on your phone.

:::warning A dose can't be undone, and it's capped
You can't take a dose back out of the tank. Each dosing head has its own daily limit for automations, scenes and Cora Assistant: **Daily limit for automations and the Assistant** on a Neptune DŌS head (10 mL a day unless you change it in the head's settings) and **Maximum daily dose** on a ReefDose head. A step that would go over its head's limit is refused when it runs. Nobody is there to confirm it, so check the limit before you build a dosing automation.
:::

## When it may run {#when-it-may-run}

- **Wait between runs** stops an automation from firing again too soon. Tap it and enter the minutes between runs, from 0 to 1440. It starts at 10 minutes.
- **Active hours** limits it to a window, for example daytime only. Tap it, then pick the start and the end (**From** and **To**). They must be different. The default is **All day**. The cross next to it puts it back to **All day**.

A trigger that fires during the wait, or outside the active hours, doesn't run the steps. The Run history records it as *Did not run: Cora held it back*.

## Run history {#run-history}

Open an automation and tap the clock icon in the top bar (**Run history**) to see what it did. Each run shows:

- the time it started
- the result: **3 done, 0 failed, 1 skipped**, or **Running now** while it is still going
- **Branch 2** and so on, when the automation has more than one block, to tell you which block ran
- for a skipped step, which step and why (for example *its condition wasn't met*)

A run that was held back shows **Did not run: Cora held it back**. With no runs yet, it says **No runs yet.** If it can't load, you see **Could not load the run history.** and **Try again**.

A step that fails or has to wait does not stay pending. It expires at once, the run is recorded as failed, and you get a notification that names the automation, the step and why. A step fails when, for example, its device is offline, no Cora Max is available to carry it out, the device refuses it or doesn't answer, or a heater or chiller was switched a moment ago. Every action an automation takes is recorded in the [Activity Log](/help/max-activity) with **Automation rule** as its cause.

## Turning an automation off, or deleting it {#turning-off-or-deleting}

To pause one, turn off its switch in the list, or **On** in the editor. Its settings are kept. To remove it, open it and tap the trash can (**Delete Automation**). Cora Max asks **Delete this automation?** and says *It stops running everywhere. This cannot be undone.*

## Automations, scenes and child lock {#scenes-and-child-lock}

- An automation can run a scene with the step **Run a scene**, and switch another automation or scene on or off with **Turn an automation or scene on or off**. A scene can also contain those two steps. Cora won't run a scene that calls itself.
- While [Child lock](/help/max-settings#child-lock) has locked the screen, every tap is ignored, so you can't open, change or switch an automation from it, like every other control. Unlock it first. Automations keep running while the screen is locked.

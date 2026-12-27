---
title: Reading your dashboard
description: How to read Cora's dashboard, from the quick actions and today's cards to reading age, colours and everything for the tank.
section: Cora Mobile
reviewed: 2026-12-22
order: 6
group: Your dashboard
---

The dashboard shows one tank. At the top are the tank's name and four buttons, then your sections: today's cards, your **widgets** and everything else for the tank. Each widget is one tile. You decide what goes on it, as described in [Editing your dashboard](/help/mobile-dashboard-editing).

![A Cora Mobile dashboard](img/mobile-dashboard.webp "The tank header and the Reef Buddy card, then gauges, values, graphs and device tiles.")

## The tank header {#the-tank-header}

The tank name is at the top. Tap it to open the tank menu:

- Your tanks, under **Switch tank**.
- **Rename**, to change the tank's name.
- **Edit tank**, which opens [the tank profile](/help/mobile-tank-profile).

If you have more than one tank, you can also swipe sideways to move between them. See [Managing your tanks](/help/mobile-tanks).

Four buttons sit under the name:

- **Log test**, for entering test-kit readings by hand.
- **Feed** opens the Feed menu, on every tank. It shows your scenes linked as **Feed start** and **Feed stop**, then, on a tank with a Neptune Apex, your Apex's feed cycles **A** to **D**, then **Feeding log**. Where no scene is linked, **Create scene** makes one. **Edit** opens a linked scene, and a running timed scene shows its remaining time and **Stop**. For the Apex cycles, your Apex decides what pauses and when it comes back, as you set it up there. While a cycle runs, the button shows which one, for example **Feed A**. Tap it and choose **Cancel feed** to end it early. Away from home, a Cora Max on the tank sends the Apex command for you. **Feeding log** records a feeding that differs from your routine. See [The journal](/help/mobile-journal) and [Pause everything for feeding](/help/mobile-automation#pause-for-feeding).
- **Maintenance**, for the tank's tasks.
- **Ask Cora**, which opens the [Assistant](/help/mobile-assistant).

While a feed mode, a scene or a dose is running, a banner with its name and a **Stop** button shows above the buttons. Tap the banner to see **Running now**, with one row for each running thing and its clock. **Stop** is there where Cora can stop that kind of thing. Afterwards the row says **Stopped**, or **Not confirmed** if the device didn't confirm. A feed started outside Cora shows no banner.

## Today {#today}

**Today** holds up to three cards. The heading only shows when there is a card.

- **Alerts.** It says how many alerts are active and names them. Tap it to open **Alert thresholds**. With nothing active, a line says **No alerts**.
- **Due today.** The oldest maintenance task that is due or overdue, with the number of others. Tap **Done** to complete it. You can undo that right away.
- **Reef Buddy.** Today's briefing, described below.

Tap **×** to put a card away. The alerts and **Due today** cards come back after midnight, or sooner if a new alert or task appears. Putting a card away doesn't clear the alert or finish the task. You can hide the whole **Today** section in **Edit dashboard**.

## The Reef Buddy card {#the-reef-buddy-card}

This line in **Today** shows the headline of the latest briefing. It also says if there are readings to review, and gives the date when the briefing isn't from today. Tap it to open the full briefing, or close it with **×** for that day. You can still open it from **Reef Buddy** under **More for this tank**. More in [Reef Buddy](/help/mobile-reef-buddy).

## How to read a parameter widget {#how-to-read-a-parameter-widget}

A widget for a **measured parameter** shows the reading under the parameter's name. Device and control tiles, like an outlet, a dosing unit or a pump, show their own state instead.

The age, such as `1h` or `2d`, appears once a reading is more than 15 minutes old. It's how long ago the source last confirmed that value, not when the screen last refreshed. For a probe, that's when its device last checked in, so a steady reading from a working probe stays fresh even when the number doesn't change. For a test-kit or ICP result, it's when you took the test. An age that keeps growing on a probe means its device has stopped reporting.

On **Gauge**, **Graph** and **Status** tiles a small source mark sits beside the age. Tap any parameter widget to see where the number came from: a probe, a controller, a lab result, or you with a test kit.

Under the **Parameters** heading, a line says when the readings were last updated. If it ends in **via Cora + Cora Cloud**, tap it to see how they reached your phone.

:::note Why the age matters
A perfect alkalinity reading from four days ago isn't your alkalinity today. Check the age before you act on a number.
:::

## Colours {#colours}

A tile whose reading is in range carries no warning. When something needs a look, the whole tile changes colour, shows a small warning sign and, where there's room, says why.

| What you see | Meaning |
|---|---|
| A plain tile | Inside the range for this parameter, or no range to judge it by |
| Amber tile: **Near limit** | **Still inside the range**, in the last tenth of it |
| Amber tile: **Above target** or **Below target** | Just past a range **Cora supplied** |
| Red tile: **Above target**, **Below target** or **Out of range** | Past your range, or well past Cora's, and worth acting on |

The exact words depend on the tile. The marker on a gauge is also green while the reading is in range.

:::note Amber usually means "fine for now, but drifting"
There are two refinements.

**A range you set yourself is a hard line.** Cross it and the tile goes straight to red. A range **Cora supplied** is softer. Crossing it shows amber for the first 10% past the edge, then red beyond that.

**A one-sided limit**, such as a ceiling for a contaminant or a floor for a nutrient, is graded on that side only.
:::

To change a range, long-press the widget. More in [Alerts and thresholds](/help/mobile-alerts).

## Cards that come and go {#cards-that-come-and-go}

Some cards only show when there's something to say. Most of them sit under the four buttons, above your sections.

| Card | When it shows | What to tap |
|---|---|---|
| **New version** | A newer version of Cora is in the App Store or on Google Play. It sits under the logo, on every tank | **Update**. On iPhone it opens the App Store. On Android the update downloads in the background, then tap **Restart**. The **X** hides the line for a week |
| **Log your first water test** | No readings and no linked equipment | The card. See [Setting up Cora Mobile](/help/mobile-setup#the-first-test-card) |
| **Starting a new tank?** | On a tank with no readings at all. Once you've started, it becomes **Continue cycling** | The card, to start guided cycling. See [Guided journeys](/help/mobile-journeys) |
| **Lab result from {lab} is waiting.** | A lab sent a result and Cora needs to know which tank it's for | **Choose tank**. See [ICP and health reports](/help/mobile-icp-health) |
| Profile prompt (**Unlock smarter insights**) | The tank profile is under 80% complete | The card, to carry on with the profile |
| **Cora Advanced trial: 9 days left** | The last days of your trial | The card, or **Keep Advanced**. See [Plans and subscriptions](/help/mobile-plans) |
| **How do you usually feed?** | You haven't set a feeding routine | **Set up routine** |
| *Red Sea readings have stopped updating.* | Nothing is reading this tank's Red Sea devices | See [Alerts and thresholds](/help/mobile-alerts) |
| *No readings yet* (under **Parameters**) | The tank has no readings yet | **Configure tank** |
| *Couldn't reach your readings: showing what's cached.* (under **Parameters**) | Cora can't load the latest readings, often with no connection | **Retry** |

A tank with a camera also has a **Cameras** section. Tap **Watch live** to see the picture.

## More for this tank {#below-the-widgets}

![The foot of the dashboard in Cora Mobile](img/mobile-dashboard-foot.webp)

This section reaches the rest of the tank's screens, in four groups:

- **Control**: **Scenes**, **Automations** and **Activity Log**.
- **Care**: **Maintenance**, **Feeding log** and **Livestock**.
- **Records**: **Journal**, **History**, **Alert thresholds** and **Reef Buddy**. **History** opens the history of any parameter that has data, even one with no widget. See [Looking into a parameter](/help/mobile-metric-detail).
- **Tank**: **Devices** (this tank's devices), **Edit tank**, **Units** and **Share snapshot**. See [Sharing your tank](/help/mobile-sharing).

You can move **More for this tank** in **Edit dashboard**, but you can't switch it off.

## Tapping and long-pressing {#tapping-through}

Tap any parameter widget to open its detail. You'll see the full history as a chart, every source that has reported it and your alert band. From there you can compare sources, exclude a bad reading or record probe care. See [Looking into a parameter](/help/mobile-metric-detail).

**Long-press** a single parameter widget to set its alert range straight from the dashboard.

## If a widget has no value {#if-a-widget-has-no-value}

A widget shows a value once it gets one. If it's blank, it's usually one of these:

- The device is offline. Check the **Devices** tab.
- The parameter has no source yet. Log it by hand, or connect equipment that reports it.
- Nothing has ever been reported or logged for the parameter.

An old reading doesn't disappear just because it's older than the chart window. It stays on the widget with its age, so a stale value looks stale and doesn't look missing.

For anything else, see [Troubleshooting](/help/troubleshooting#a-widget-shows-no-value).

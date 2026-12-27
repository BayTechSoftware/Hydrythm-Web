---
title: Widget reference
description: Every widget on the Cora Mobile dashboard, from number styles, gauges and graphs to combined, dosing, outlet and device tiles.
section: Cora Mobile
reviewed: 2026-12-22
order: 9
group: Your dashboard
---

A widget is one tile on your dashboard, and it shows one thing. This page goes through each type and what you can set on it.

You add and arrange widgets in [the dashboard editor](/help/mobile-dashboard-editing). Tap a widget there to open its settings: **Type** and **Parameter** for a metric, the outlet or device for the others, then **Width** and **Height**, and **Time range** for a graph.

![A widget's settings sheet in Cora Mobile](img/mobile-widget-config.webp "The lower half of a widget's settings: the parameter, width, height and time range, then Remove and Done.")

## The widget types {#the-widget-types}

| Type | Shows |
|---|---|
| **Essential**, **Range**, **Trend**, **Change**, **Detailed** | One reading as a number, in five styles |
| **Gauge** | The reading on a scale |
| **Graph** | A trend over a time range you choose |
| **Status** | The reading as plain text |
| **Combined** | Several readings in one tile |
| **Dosing** | Your dosing heads in one tile |
| **Outlet** | A three-way control: Auto, Off, On |
| **Meross** | One Meross socket: On or Off and its next schedule |
| **ReefBeat** | One Red Sea unit, with its own summary |
| **Apex module** | One fitted Apex module, such as a Trident or DŌS |
| **Jecod** | One Jecod pump, with its mode and intensity |
| **Hydor** | One Hydor Koralia pump, with what Cora last set |
| **Radion** | One EcoTech Radion light, a linked Radion mesh, a GNC light or an ATI Straton X light |
| **Versa** | One EcoTech Versa doser, with its heads |
| **Camera** | A live view from one of your cameras, up to three columns wide and two rows tall |

The tiles listed after **Outlet** are **device** tiles. Each one belongs to a piece of equipment instead of a parameter, and shows whatever that unit reports. Cora Max also has a **Scene** tile, which you add on Cora Max. See [Editing the Cora Max dashboard](/help/max-dashboard-editing).

You only see these tiles once you have the device. You add Radion, Versa, Hydor, GNC and ATI tiles from **Light**, **Wavemaker**, **Pump**, **Skimmer** or **Doser** in the dashboard editor. A Meross socket is added with **Outlet**.

## Sizing {#sizing}

**Width** and **Height** can each be **1×** or **2×**, so a widget is one or two cells wide and one or two cells tall. **Combined** and **Dosing** tiles can be as wide as the dashboard. A camera can be up to **3×** wide. Graph and combined tiles are at least two cells wide.

## What a parameter widget shows {#what-a-parameter-widget-shows}

A parameter tile shows the parameter's name and the latest value. A reading in range carries no warning. One that needs a look turns the tile amber or red and says why, such as **Near limit** or **Above target**. See [Colours](/help/mobile-dashboard#colours).

Once a reading is more than 15 minutes old, the tile also shows its age, such as `1h` or `2d`. More in [Reading your dashboard](/help/mobile-dashboard#how-to-read-a-parameter-widget).

A parameter widget has no range or source setting of its own. The range comes from the tank's alert thresholds (long-press the widget on the dashboard), and the source from [Parameter Mapping](/help/mobile-probes). Tap the widget on the dashboard to see its full history, every source that reports it and your alert band.

## Number tiles {#value}

A number tile shows the reading in large type. Pick a style:

| Style | Adds to the number |
|---|---|
| **Essential** | Nothing. Just the value and any warning |
| **Range** | A bar showing where the value sits against your target |
| **Trend** | How far it moved and a small graph |
| **Change** | The change in large type, and the value it moved from |
| **Detailed** | A bigger graph with the lowest, highest, average and target |

Test-kit and lab results are compared with the test before. Probes and automatic testers are compared with 24 hours ago.

A small tile shows less. **Detailed** needs a tile two cells wide and two tall, and shows as **Trend** where there isn't room. **Range** also shows as **Trend** when there's no range. On a narrow tile, such as a 4-column dashboard, you may only see the name, value and unit.

## Gauge {#gauge}

A gauge shows where the value sits on a scale. A large tile draws an arc with the value in the middle. A small tile shows the value with a slim bar under it. Red marks show at the end of the scale when the value is near or past that limit. With no range there's no marker.

Use it for the parameters you actively manage, like alkalinity, pH, salinity or temperature.

## Graph {#graph}

A graph is a sparkline over a time range you choose: 1h, 6h, 24h, 7d, 30d or 1y. It marks the high and low and labels the current value.

For a parameter you test (with a Trident or a test kit), the line joins up your real tests. If there's only one test in the window, the line comes in from the test before it, and there's no high or low. If there's no test in the window, or nothing earlier to join a single test to, the tile shows **Collecting…** in place of a line.

Use it for anything that moves, like pH through the day, temperature in a heatwave or alkalinity between doses.

A graph is always **at least two cells wide**. A sparkline squeezed into one cell tells you nothing, so the editor won't let you make one.

:::note Pick the range that fits the parameter
pH swings on a daily cycle, so 24 hours shows you the pattern. Alkalinity moves over days, so 7 or 30 days tells you much more.
:::

## Status {#status}

This shows the reading as plain text. When it needs a look it says **Near limit** or **Out of range**. Use it for a parameter that has no useful gauge range.

## Combined {#combined}

One tile for several readings. Tap a reading to open its history.

- **Chemistry**: alkalinity, calcium and magnesium.
- **Nutrients**: nitrate and phosphate.
- **Temperature**: the last 24 hours, with a row under the graph showing when your heater, chiller or fan was on. Check under **Heating and cooling** in the tile's settings that each outlet is named correctly.
- **pH and room CO₂**: both on one graph. It's offered when the tank measures room CO₂.

## Dosing {#dosing-tile}

One tile for the dosing heads on the tank, from your Apex DŌS, ReefDose or Jecod dosers.

- A solid bar is what the pump reports it has delivered.
- A black mark shows where the schedule should be by now.
- A dashed empty bar means the doser doesn't report deliveries. A planned dose is never shown as delivered.

Blue is on schedule, amber is running low, and red means a missed dose, an empty container or a fault. The tile writes the reason. It also shows the next dose and what's left where the doser reports them.

The tile only shows what the doser reports. It can't tell whether liquid actually reached the tank, so check your containers and test your water as usual.

In the tile's settings you can put the heads in order and hide some.

## Outlet {#outlet}

This is a three-way switch for an outlet, such as an Apex outlet: **Auto**, **Off** and **On**. You pick which outlet it controls.

- **Auto** gives the outlet back to whatever normally runs it. That might be a schedule, a rule or the controller it belongs to.
- **Off** and **On** are manual overrides. They stay until you change them back.

:::warning Manual overrides don't wear off
Off means off until you set it back to Auto. If you switch a return pump off to work in the tank, put it back to Auto when you're done. Cora won't do it for you.
:::

## ReefBeat {#reefbeat}

This is one tile for a whole piece of equipment. It shows the unit's own summary instead of a single parameter, for example an ATO's status and reservoir, a doser's heads or how many days a mat roller has left. You pick which device it shows.

Which devices can have a tile depends on what you've connected. See [Connecting your equipment](/help/mobile-connections).

## Doser tiles {#doser-tiles}

A tile for a doser (an Apex DŌS, an EcoTech Versa or a ReefDose) shows one row per head. A head name is never shrunk below a readable size. On a tall tile the row takes two lines, with the name on the first and what's left on the second, for example *40d* and *2.8 L*. On a short tile the detail line is dropped and the name stays readable.

Set what comes first with **Show remaining as**: **Days** or **Milliliters (mL)**. A ReefDose head with no name of its own is shown as the device name followed by "head" and its number. A Jecod doser tile is read only and shows the daily plan, because Jecod doesn't report how much is left in the bottle.

A Versa base with more than one head, such as a VX-4, can be one tile, like a ReefDose. In the editor, under **Doser**, pick the entry with the base's name and its number of heads, for example *Versa base (4 heads)*. The tile shows the base's name and one row per head: what's left, and what the head has dosed today against its target, for example *5 / 12 mL*. The target is the head's own schedule for the day. A badge next to the name counts the heads that need a look. Tap a head to open its page.

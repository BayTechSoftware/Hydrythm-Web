---
title: Editing your dashboard
description: Add, move, resize and remove widgets, pick tile styles and starter layouts, order the sections, and edit a Cora Max dashboard from your phone.
section: Cora Mobile
reviewed: 2026-12-22
order: 8
group: Your dashboard
twin: max-dashboard-editing
---

The dashboard editor sets which widgets appear on a tank's dashboard and how they're arranged. Each tank has its own layout, and it follows your account to any phone you sign in on.

## Opening the editor {#opening-the-editor}

Tap **Edit dashboard**, beside the **Parameters** heading. If you've hidden **Parameters**, the button is at the foot of the dashboard. The editor opens as **Edit Dashboard**, with the hint **Long-press a tile to move it. Tap to configure.**

![The Edit Dashboard screen in Cora Mobile](img/mobile-edit.webp "Columns at the top, then the sections, then each tile with its name and type. Tap a red cross to remove it.")

## Setting the column count {#setting-the-column-count}

Pick **2**, **3** or **4** next to **COLUMNS** at the top of the editor. The grid grows downward as you add widgets, and the dashboard scrolls.

| Columns | Use when |
|---|---|
| 2 | You watch a few parameters and want big tiles |
| 3 | The default. Works for most tanks |
| 4 | You want a dense view, or you have a big phone |

## Adding a widget {#adding-a-widget}

1. Tap **Add tile** under the grid, or tap an empty cell.
2. In **Add a tile**, pick what kind it is. The table below lists them.
3. Pick the parameter, outlet or device.
4. For a metric, pick how it looks: **Essential**, **Range**, **Trend**, **Change**, **Detailed**, **Gauge**, **Graph** or **Status**. The [Widget reference](/help/mobile-widgets) describes each one.

| In **Add a tile** | What you get |
|---|---|
| **Metric** | One parameter |
| **Combined** | Several readings in one tile |
| **Dosing** | Your dosing heads in one tile, when the tank has any |
| **Outlet** | An outlet, such as an Apex outlet |
| **ReefBeat**, **Trident**, **DŌS**, **Jecod** | A tile for that equipment |
| **Light**, **Wavemaker**, **Pump**, **Skimmer**, **Doser** | Every device of that kind on the tank, whatever the brand. A ReefDose or a Jecod doser is under **Doser** |

Most equipment rows only appear when the tank has that equipment.

You only see parameters the tank has. A parameter with no source shows up once you connect equipment that reports it, or log a reading by hand.

The grid holds up to 20 rows. When it's full, Cora says **Dashboard is full: remove a tile first.** A graph needs two free cells side by side.

A Meross socket is added with **Outlet**. It gets its own tile with the socket's name, **On** or **Off**, its next schedule and a power button. Tap the tile to open the socket's page. The power button really switches the socket, so check which one it is first.

With two or more lights of the same brand on the tank, **Add a tile** also offers group tiles: **All ATI lights**, **All GNC lights**. A group tile opens the page for that group.

When you remove a device from a tank, its tiles leave the dashboard by themselves, on your phone and on every Cora Max of that tank. A tile whose device has gone says **This device is no longer on this tank** and opens nothing.

## Arranging widgets {#arranging-widgets}

- To move a widget, press and hold it, then drag. The others move around it.
- To remove a widget, tap the red cross in its corner, or tap the widget and then **Remove**. Tap **Undo** in the message to get it back.
- To change a widget's settings, tap it.

## Widget settings {#widget-settings}

Tap a widget in the editor to open its settings. Depending on the widget, you can set:

| Setting | Applies to |
|---|---|
| **Type** | Metric widgets: one of the five number styles, **Gauge**, **Graph** or **Status**. **Combined** tiles: which readings |
| **Heating and cooling** | The **Temperature** combined tile: what each outlet is, or **Not shown** |
| Dosing heads | The **Dosing** tile: drag to order, switch a head off to hide it |
| **Parameter** | Metric widgets: which parameter it shows |
| The outlet or device | Outlet and equipment tiles: which one it shows |
| **Show remaining as** | Doser tiles: **Days** or **Milliliters (mL)** |
| **Width** | **1×** or **2×**. **Combined** and **Dosing** tiles can be as wide as the dashboard, and a camera up to **3×**. Graph and combined tiles are at least 2 wide |
| **Height** | Every widget: **1×** or **2×** |
| **Time range** | Graph: 1h, 6h, 24h, 7d, 30d or 1y |

Tap **Done** to keep the settings, or **Remove** to take the widget off.

A widget has no label, source or range of its own. Its alert range comes from the tank's alert thresholds: long-press the widget on the dashboard, or see [Alerts and thresholds](/help/mobile-alerts). Which source a parameter follows is set per tank in [Parameter Mapping](/help/mobile-probes).

## Starter layouts {#starter-layouts}

Tap **Starter layouts** under the grid, pick **Overview**, **Chemistry** or **Minimal**, then tap **Use this layout**.

It replaces your reading tiles and sets the dashboard to 2 columns. Your device and outlet tiles stay, below the new ones. Nothing is kept until you tap **Save**.

## Sections {#dashboard-sections}

Under **Sections**, at the top of the editor, you can drag **Today**, **Parameters** and **More for this tank** into another order, and switch a part off to hide it. **Cameras** is in the list too. **More for this tank** can be moved, but it can't be switched off. It's the way to your journal, livestock, maintenance and more.

## Saving {#saving}

Tap **Save** to keep the layout. To throw your changes away, tap the close icon. If you changed anything, Cora asks **Discard changes?** Tap **Discard**, or **Keep editing** to go back.

A dashboard needs at least one tile to be saved. The phone editor has no saved designs. Readings, history and journal entries are stored apart from the layout, so editing a dashboard can never lose them.

## Editing the Cora Max dashboard {#editing-the-cora-max-dashboard}

You edit the Cora Max dashboard separately, from **Devices →** your Cora Max **→ Dashboard layout**, on the tank's card. It uses a fixed grid that doesn't scroll, and nothing reaches Cora Max until you tap **Save & Publish**.

That editor also lists your Meross sockets by name. On Cora Max the tile shows the name, **On** or **Off**, the next schedule and a button for the socket's schedules. See [Editing the Cora Max dashboard](/help/max-dashboard-editing).

That editor has three extras the phone dashboard doesn't:

- **My dashboards** keeps up to 30 saved designs on your account. Any Cora Max on the account can load one. Tiles the target can't fill are listed under **Left behind:** before you load.
- **Templates** opens **Dashboard templates**: **Overview**, **Equipment**, **Camera** (when the tank has a camera) and **Parameters**. It's open on every plan and doesn't use AI.

- **Design with AI**, on a paid plan or during the trial, proposes a whole layout from what the tank reports and has linked. You can make 5 designs per tank per day.

How each one works is in [Editing the Cora Max dashboard](/help/max-dashboard-editing).

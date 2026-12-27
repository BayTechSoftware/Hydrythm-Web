---
title: Light groups, light map and layout
description: Group lights of any brand, see the whole tank's PAR and spectrum on the light map, set where each light hangs, and calibrate the estimate with a PAR meter.
section: Cora Mobile
reviewed: 2026-11-29
order: 23
group: Equipment
twin: max-device-control
---

This page covers four things for the lights of a tank: light groups, the light map, the light layout and calibration with a PAR meter. Each brand has its own page: [EcoTech](/help/mobile-ecotech#radion), [GNC](/help/mobile-gnc) and [ATI Straton X](/help/mobile-straton). The same features on the wall screen are in [Controlling equipment from Cora Max](/help/max-device-control#light-groups-and-map).

## Light groups {#light-groups}

A light group is a named set of lights of one tank. The lights can be of any brand, and the group shows on the dashboard as one tile. You make a group where you pick a light for a tile.

### Make a group {#make-a-light-group}

1. In the dashboard editor, tap **Add tile**, then **Light** (see [Editing your dashboard](/help/mobile-dashboard-editing)).
2. At the top of the list, tap **New light group**.
3. Type a **Group name**. It can have up to 40 characters.
4. Under **Lights in this group**, tick the lights. A group needs at least two lights and holds up to 24. Until you have ticked two, Cora says *Pick at least two lights.* A Radion network is one entry in the list.
5. Tap **Save group**. The tile then shows the group.

If the save fails, Cora says *Could not save the group. Check the connection and try again.*

### Rename, change or delete a group {#edit-a-light-group}

When you pick a light for a tile, the groups are listed first, each with its number of lights, for example *Reef lights (4)*. Tap the pencil (**Edit group**) next to a group you made to rename it or to tick and untick its lights. **Delete group** is in the same window. Deleting a group does not touch its lights. A tile that still shows a deleted group says *This light group was deleted.* Remove that tile or choose another light for it.

On Cora Max, deleting a group asks you to confirm first, the same as on your phone.

### ATI groups read from the lights {#ati-light-groups}

Reef Pilot can group ATI Straton X lights. When two or more lights of the tank report the same group, Cora lists them as **ATI Straton X group 1**, **ATI Straton X group 2** and so on. Cora reads these groups from the lights, so they have no pencil: you can't rename or delete them in Cora. A light on older firmware may not report its group. Make a group of your own then. If a group you made holds exactly the lights of an ATI group, only yours is listed.

### What a group tile opens {#light-group-tile}

The tile shows the group's name and its number of lights. Tap it to open the group's page.

- A group of one brand opens that brand's Lights page with only the group's lights. **Whole tank** there acts on the group alone.
- A group with several brands opens a page with the group's name and one row for each brand, for example *ATI in this group (2)*, *GNC in this group (1)*. A row opens that brand's Lights page with only the group's lights of that brand, and **Whole tank** there acts on those lights together. Each Radion network in the group keeps its own row.

## The light map {#light-map}

The light map estimates the PAR and the spectrum at any point of the tank. It uses every light's schedule at the time shown, where each light hangs and the size of the tank.

**Open it** with **Light map** (a cube) on the page of a Radion, GNC, ATI light. On the phone you see the tank in 3D.

To open the light map:

1. Open **Devices**, then a Radion, GNC, ATI light, or a light group. In a group of several brands, tap a brand's row.
2. Tap **Light map**.
3. Tap a place in the tank, or use the sliders under **Point**: **From the left**, **From the back** and **Depth**.
4. To see the day, tap the play button (**Play the day**) or drag the time slider. **Now** goes back to the present time.

**What it shows:**

- A label at the top: **Estimate · not calibrated**, **Estimate · light positions guessed**, **Estimate · changed since calibration**, **Estimate · a light is acclimating**, or **Calibrated** with a date (see [Calibrate with a PAR meter](#light-calibration)).
- **Tank** shows the size and glass from your tank settings. Tap it to change them there. Below it are **Light positions** and **Calibrate with PAR meter**.
- The tank in 3D, with the PAR as a cloud of dots through the water and the lights above it. Choose **3D**, **Cut along**, **Cut across** or **From above**. A cut goes through the point you picked. Drag to turn the tank. Pinch, or tap + and −, to zoom. **Reset the view**, or a double tap, brings the view back.
- **Intensity.** Move the slider to see the map at another intensity. The **Schedule** button goes back. Nothing is sent to the lights.
- **The point.** The PAR there, what it suits (**Low light** below 50, **Good for soft corals** from 50, **Good for soft corals and LPS** from 75, **Good for LPS** from 150, **Good for SPS** from 200), what each light adds and a spectrum chart. Tap **Bands** under the chart to read what each colour band does. If a light has no spectrum data, Cora says *No spectrum data for ...: PAR only.*
- **Show where PAR is at least.** Choose **All**, **Soft** (50), **LPS** (75), **SPS** (200) or **High** (350). The dots below that PAR are hidden.
- **Your corals.** Corals you marked on the [coral map](/help/mobile-stocking#coral-map) show here with their name and PAR.

The values are estimates from the lights' published data and the layout, not measurements. If no light is linked to the tank, you see *No lights linked to this tank yet.* Until you set where the lights hang, Cora guesses and the label says **Estimate · light positions guessed**. Only lights that are over the tank count (see **Lights over this tank** below).

![The light map in Cora Mobile, with a point picked and the side view below](img/mobile-light-map.webp "The light map at 14:16: the estimated PAR through the tank, with the PAR at the chosen point.")

## Reading the spectrum {#reading-the-spectrum}

The spectrum on a light's page and on the light map is **estimated from your light's settings**. Nothing is measured, so it cannot show a failed LED or an aged light. A light Cora has no model for shows no spectrum.

The chart shows named colour bands. Tap a band to read what it does.

- **Royal blue and cyan** have the best support and drive fluorescent colour, together with enough intensity.
- **Violet** makes some pigments glow to your eye. There is no good evidence that it changes the coral itself.
- **Green, amber and red** mostly change how the tank looks to you.


## Light positions {#light-layout}

Tap **Light positions** on the light map. The positions change nothing on the lights. Tap **Apply** at the top when you are done. If it fails, Cora says *Could not save the layout. Check the connection and try again.*

From top to bottom:

- **Tank.** The size and glass from your tank settings. Tap it to change them there.
- **The tank from above**, with the back glass at the top. Each light is a box with its name. Drag a box to move the light, or tap it to select it. The distances between neighbouring lights and to the glass are drawn in cm. Tap a wall to switch it between **Bare glass** and **Dark**. Bare glass reflects light back into the tank. A painted, black or covered wall (a peninsula's back, for example) does not. A wall you have not set counts as bare glass.
- **Lights over this tank.** One chip for each light linked to the tank. Turn off a light that does not shine into this tank, such as a sump or refugium light. The map then leaves it out. A light you turn on again that has no place yet starts in the middle of the tank.
- **The selected light.** Its model and size (you pick a model only when Cora does not recognise the light), **From the left** and **From the back** (the centre of the light, in cm), **Above water** (0 to 60 cm) and **Rotation**, in steps of 5 degrees. The sliders have − and + buttons.
- **Between lights.** The clear space between the edges of neighbouring lights. Moving it spaces the lights evenly along the length, in their order. It shows when two or more lights hang in a row. **Centre and space evenly** puts them in order in one step.

A layout holds up to 12 lights.

## Calibrate with a PAR meter {#light-calibration}

The map starts as an estimate. With a PAR meter you can make it fit your tank. Tap **Calibrate with PAR meter** on the light map.

1. Measure PAR in the water at a few points. The rings on the plan show the best spots.
2. Under **Where you measure**, tap the plan where you held the sensor.
3. **Taken at** is the time of the reading. Leave it at **Now**, or set it with − and +. Cora uses the colours your lights had at that time.
4. Set the **Sensor depth** and, under **Your meter shows**, the number (use − and +, or tap it to type). Cora shows **Cora's estimate here** beside it.
5. Tap **Add reading**. Each reading is saved as you add it. Under **Readings**, the columns **Meter**, **Before**, **After**, **From others** and **Error** compare it with the fit. The bin removes a reading from the fit.
6. Check **Result**: how far off the fit is, and what each light gives compared with its published figure. With 4 or more readings spread to the side, Cora also fits the beam shape. If you see *This fit is not reliable yet*, check your readings.
7. Tap **Apply**. Cora says *Calibration saved.* and the map now says **Calibrated** with the date.

**Remove calibration** goes back to Cora's own estimate.

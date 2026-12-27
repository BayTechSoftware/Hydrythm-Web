---
title: Cameras and Skimmer Watch
description: Add a Wyze, Tapo, Sonoff or other RTSP camera to Cora, watch your tank on a tile or full screen, and let Skimmer Watch warn you before the skimmer cup overflows.
section: Cora Mobile
reviewed: 2026-11-29
order: 17
group: Equipment
---

Add a camera to see your tank from Cora, on your phone and on Cora Max, and to let Skimmer Watch keep an eye on the skimmer cup. Start from **Devices → Add device → Camera**. A camera needs a Cora Max in the tank, so the **Camera** row shows **Requires Cora Max** until the tank has one. On a tank whose main device is not a Cora Max, the lowest live Cora Max on the tank does the camera work (snapshots, Skimmer Watch and the camera check), so it keeps working.

## Adding a camera {#adding-a-camera}

1. Go to **Devices → Add device → Camera**, then **Add a camera**.
2. Pick the type: Wyze, Tapo, Sonoff or **Other camera (RTSP)**.
3. Follow the steps Cora shows for that type. They tell you what to switch on in the camera's own app first.
4. Fill in the name, stream address, username, password and tank, then tap **Test connection**. When the camera answers, tap **Add camera**.

Your phone must be on the same Wi-Fi as the camera while you add it. The address has to be on your home network, and you enter the username and password in their own fields, not in the address.

A tank can have up to 4 cameras. Cora Max shows *1 of 4 cameras on this tank* while you add one, and at the limit *4 of 4 cameras. This tank is full: remove a camera to add another.* Your phone shows the same count.

Wyze, Tapo and Sonoff cameras have been tested (Wyze Cam v4, Tapo C120 and Sonoff Cam S3W). Other cameras that offer RTSP may work too.

| Camera | Turn this on first |
|---|---|
| Wyze | In the Wyze app, open the camera, then Settings, Advanced Settings, RTSP. Switch RTSP on, choose a username and password, then restart the camera. The camera needs firmware 4.52.17 or newer. |
| Tapo | In the Tapo app, open Settings, Advanced Settings, Camera Account and make a username and password. This isn't your TP-Link account. A Tapo camera can run only two of Tapo Care, SD card recording and streaming to other apps at once. |
| Sonoff | In eWeLink, turn on RTSP for the camera and set its account. Cora fills in a **Sonoff address** preset for you. |
| Other camera (RTSP) | Turn on RTSP or ONVIF in the camera's app, set a camera login, and enter the stream address from its manual. Leave the login empty if your camera has none. |

**Keep the camera's address fixed.** Your router can give a camera a new address, for example after a power cut. Cora then can't reach it and shows **Video unavailable**, while the camera's own app still works. The last setup step for each type tells you how to stop that: on a Tapo camera, Settings, Advanced Settings, Network Settings, Static IP (some older and battery models don't have it); on a Wyze camera, which has no static IP setting, reserve the address in your router (often called DHCP reservation); on other cameras, set a static IP in the camera's app or reserve the address in your router. If the address has already changed, the camera's **stopped reporting** alert opens the camera, and **Edit addresses** takes the new one. When a camera misses two checks in a row, Cora Max looks for it on your home network and moves it to its new address by itself, as long as it is sure it found the same camera.

## Changing a camera {#changing-a-camera}

Open the camera and use its menu: **Rename**, **Edit addresses**, **Change password** or **Remove device**. Removing it also deletes its saved password.

## Watching it {#watching-it}

![A camera page](img/mobile-camera.webp "The camera page, with the picture at the top and the Skimmer Watch card below.")

A camera can be a tile on your dashboard, up to 3×2 in size. See [Editing your dashboard](/help/mobile-dashboard-editing). Open it for **Full screen** and **Rotate**.

At home, with your phone on the camera's Wi-Fi, Cora plays **Live video** straight from the camera. Away from home, or when you choose **Snapshots**, your Cora Max takes still pictures from the camera and Cora shows them as near-live, updated every few seconds. If Cora Max isn't sending pictures, the tile says so.

## Skimmer Watch {#skimmer-watch}

:::note
Skimmer Watch doesn't know where the cup is yet. Tap **Mark the cup** and drag the box over it.
:::

Skimmer Watch watches the skimmer collection cup through a camera and warns you before it overflows. It lives on the camera's page, in the **Skimmer Watch** card.

![Marking the cup](img/mobile-camera-mark-cup.webp "Drag the box over the cup: bottom edge just above the cup's base ring, top edge just under the rim.")

1. Point the camera at the cup and turn on **Watch the cup**.
2. Tap **Mark the cup**. Drag the box over the cup and pull the corners to fit it: the bottom edge just above the cup's base ring, where the liquid sits when the cup is empty, the top edge just under the rim, where the cup is full. Keep the base ring out of the box: Cora Max could take it for the liquid line. Later the button reads **Move the cup box**.
3. Empty the cup and tap **Cup is empty now**. Cora takes a picture of the empty cup to compare against. It takes about 10 seconds. If you move the camera or the box, do this again.
4. Drag the **Alert at** slider to the fill level that should warn you. Leave some margin, because Cora checks every 15 minutes.

![The Skimmer Watch card on a camera page](img/mobile-skimmer-watch.webp "Cup is empty now, the last reading, the last 24 hours, Check now and the camera tips.")

Cora Max checks the cup every 15 minutes. The card shows the last reading and how long ago it was, and the camera tile on your dashboard shows the cup level too. **Check now** checks the cup now, which takes about 10 seconds. **Last 24 hours** shows how the cup filled over the day.

Under the chart, the card shows how fast the cup is filling right now, for example **Filling +5.2 %/h**. Below that, **Cups per day** is a bar chart of the last 30 days. One cup per day means the cup filled from empty to full once. Solid bars are full days. Grey bars are days with gaps in the readings or with the cup sitting full, so production is undercounted there. The outlined bar is today so far. The chart stays empty until there is a day of readings.

Each check gives a reading, and the level Cora shows is the middle one of the last five checks, so one odd picture doesn't move it. A real change shows after about three checks (30 to 45 minutes). **Check now** adds a reading at once. After you mark the cup or tap **Cup is empty now**, the count starts over. An emptying is only counted from a cup that was at least 40 % full. A cup that was put back after a missing-cup reading only counts as emptied if it reads at least 10 points under the day's peak and under 30 %. One "no cup" picture between normal pictures doesn't restart the count, but two in a row do. A broken video frame counts as no picture at all.

When the cup reaches your **Alert at** level, you get one notification. It only fires when the cup really is at that level, so a cup you have just emptied can't trigger it. It's sent under **Equipment Faults**, so keep that category on in [Notifications](/help/mobile-notifications). Once you've emptied the cup, the alert is ready to fire again.

### More Skimmer Watch warnings {#skimmer-watch-output}

Skimmer Watch also tells you when the skimmer itself changes. These use the same **Equipment Faults** switch as the cup alert.

| Notification | Comes when |
|---|---|
| **Skimmer stopped producing** | The cup has not risen for 12 hours while it is not full (24 hours when the cup reads empty, because the camera can't see the first thin layer). Needs 3 days of history |
| **Skimmer output dropped** | Two full days in a row under half the usual cups per day. Needs 7 days of history |
| **Skimmer output jumped** | A day with more than 2.5 times the usual cups per day. Needs 7 days of history |

The title starts with the tank name, and the message says what to check, for example the skimmer pump, the water level and the air intake. To switch something off when the cup is full, use the **Skimmer cup full** trigger in [Automations](/help/mobile-automation).

### Teach Cora the level {#skimmer-watch-teach}

If the level Cora shows is off, show it where the liquid really is. Cora Max keeps what you teach and uses it in the next checks of that cup.

- **Set the level** opens the newest measured picture of the cup with a percent scale (100 % at the top edge of the box, 0 % at the bottom edge). Drag the line to the liquid surface in the cup: not the foam on top, and not stains on the wall. **Line up 1%** and **Line down 1%** move it in small steps. Tap **Save**. Cora Max then checks the cup again right away (*Saved. Cora Max checks the cup again now.*). If there is no measured picture yet, it says *There is no measured picture of the cup yet. Wait for the next check of the cup, then try again.* A level you set this way is a correction: it starts the peak at your level and counts no rise, no emptying and no time.
- **Is N% right?** The card asks this about the reading it just made, with **Yes** and **Adjust**, until you have taught it 3 levels, and again whenever Cora Max is not sure. **Yes** teaches that level (*Thanks, Cora Max learns from it.*), and **Adjust** opens **Set the level**.
- **Taught N levels**, under the buttons, counts the levels you have taught.
- **Not sure (N%)** means Cora Max sees a second level almost as likely as the first, so it may keep showing the earlier level (N%) instead of switching. Teach it the right level with **Set the level**.

Teaching is optional: Skimmer Watch works without it.

### If the reading looks wrong {#skimmer-watch-problems}

| The card says | What to do |
|---|---|
| **Light too bright behind the cup** | Turn off or move the light behind the cup. See the camera tips below |
| **Not sure (low confidence)** | The picture was hard to read. Check the camera tips, then tap **Check now** |
| **Not sure (N%)** | Cora Max sees a second level almost as likely. Tap **Set the level** and drag the line to the liquid surface. See [Teach Cora the level](#skimmer-watch-teach) |
| **Mark the cup first** | Tap **Mark the cup** and draw the box |
| **Not calibrated: empty the cup and tap Cup is empty now** | Empty the cup, then tap **Cup is empty now** |
| **Box moved: calibrate again** | You moved the box. Empty the cup and tap **Cup is empty now** again |
| **Cora Max could not get a picture of the camera.** | Check that the camera is on and that the tank's Cora Max is online |
| **The last check failed.** | Tap **Check now**. If it keeps failing, see [Troubleshooting](/help/troubleshooting) |
| **No reading yet. Cora Max checks every 15 minutes.** | Wait for the first check, or tap **Check now** |

### Camera tips {#camera-tips}

**Camera tips** on the card gives you the same advice as here.

- Set the camera's night vision to On (always infrared), not Auto, so every picture looks the same day and night.
- Set the camera's spotlight to Manual and leave it off. Bubbles and water in the sump count as motion and keep switching it on.
- Keep strong lights from shining straight at the camera from behind the cup.

### On Cora Max {#skimmer-watch-on-cora-max}

![Camera tiles on Cora Max, one showing the skimmer cup level](img/max-skimmer-watch.webp "On Cora Max, the camera tile shows the cup level and how old it is.")

On Cora Max, the camera tile and the full-screen camera show **Cup** with the fill level and how old the reading is. The chip turns amber when the cup is within 10 points of your alert level and red when it reaches it. On the full-screen camera, the **Alert at** button opens **Skimmer cup alert**, where you can change the level too. While a check runs, the live picture may pause for a few seconds. More in [Controlling equipment from Cora Max](/help/max-device-control).

The chip also tells you how long until the cup is expected to be full, for example *Cup 36% · 5 min ago · Full in ~6 h*. That's the number of hours until the cup should reach 100 %, rounded, and never less than 1 h. It's recalculated at every reading from the last 2 hours of filling, and hidden while the cup isn't filling, near the top (95 % or more) or when the reading is old. On the small camera tile it's a third line, **Full in ~6 h**. Cora Mobile shows the same chip on the camera's picture and on the dashboard tile, and adds the hours only where the whole line fits.

## What happens to the pictures {#pictures}

At home, video plays straight from the camera and isn't recorded. Away from home, only one still picture per camera is kept, and each new one replaces the last. Skimmer Watch keeps the latest picture of the marked cup, the last 24 hours of fill readings (numbers only) and one small picture of the empty cup. They're deleted when you remove the camera or delete your account. The [privacy policy](/privacy-policy.html) has the full detail.

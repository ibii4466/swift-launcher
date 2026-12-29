# Swift Launcher: full guide

For version 0.9.4 (beta). Short on time? Read sections 1 to 3, then [Tips and tricks](TIPS.md).

**Contents**
1. [Install](#1-install)
2. [First setup](#2-first-setup)
3. [The home screens](#3-the-home-screens)
4. [App buttons and All apps](#4-app-buttons-and-all-apps)
5. [Speed](#5-speed)
6. [Drive screen](#6-drive-screen)
7. [Test runs: 0–100 and more](#7-test-runs-0100-and-more)
8. [Trips and route replay](#8-trips-and-route-replay)
9. [Fuel mileage](#9-fuel-mileage)
10. [Settings, page by page](#10-settings-page-by-page)
11. [What works on which head unit](#11-what-works-on-which-head-unit)
12. [Privacy](#12-privacy)
13. [Go back to your old home screen, or uninstall](#13-go-back-or-uninstall)

---

## 1. Install

**You need** an Android head unit with Android 8.0 or newer.

1. Get [SwiftLauncher.apk](https://github.com/ibii4466/swift-launcher/raw/main/SwiftLauncher.apk) onto the head unit:
   - **In the head unit's browser:** open the link and download it, or
   - **By USB stick:** download it on a phone or laptop, copy it to the stick, and open it in the head unit's file manager.
2. Tap the file. If Android says it can't install from this source, tap **Settings**, allow it, and go back.
3. Android may warn you because the app isn't from the Play Store. Only continue if you downloaded it from this page.
4. Press **Home**. Choose **Swift Launcher**, then **Always**.

If Android doesn't ask which home app to use, open Swift Launcher from your app list, then go to **Settings › Home screen › Stock home screen › Open** and pick it there.

**Updating:** install the new APK over the old one. Don't uninstall first, because uninstalling deletes your trips and fuel log.

## 2. First setup

Do this once, parked, with the engine on and a view of the sky.

1. Open **Settings** from the home screen.
2. Tap the label at the top right. It says **All good on this head unit** or how many things there are to check.
3. Go down the list:

| Line | What it's for | If it isn't green |
|---|---|---|
| **Location** | Speed, trips, test runs, weather, prayer times | Tap **Allow** |
| **Home screen** | Opens Swift Launcher when you press Home | Tap **Set** |
| **Runs in background** | Records drives while you use another app | Tap **Allow** |
| **Comes back on start** | Brings the home screen back when the car starts | Tap **Allow** (only needed on Android 10 and newer) |
| **Song names** | Shows the song that's playing. On most head units the music buttons need it too | Tap **Allow**. "Not on this head unit" is normal on low-memory units with Android 10 or older |
| **Voice** | Welcome and goodbye | Tap **Get it** and install **Speech Services by Google** (free) |
| **Ignition signal** | Knowing when the car starts | Nothing to tap. "Using backup" is normal on some units |
| **Headlights** | Night look with your lights | Nothing to tap. "Sunset backup" means it follows sunset instead |

4. Wait for the green **GPS ●** at the top of the home screen. The first fix can take a few minutes. If it stays on **GPS …**, tap it to run the **GPS check**.
5. Weather, smog and maps need internet, from a hotspot or a SIM. The weather card hides itself when it has nothing recent to show, and comes back by itself. Prayer times don't need internet, only a GPS position once.

## 3. The home screens

Choose one in **Settings › Home screen › Layout**.

### Glance (the default)
![Glance](images/glance-classic.png)

For everyday driving. Everything on one screen.

| Tap this | It opens |
|---|---|
| Speed card | Trips |
| **Today** | Today's driving |
| **Service** | The next service page |
| **Navigate** | Google Maps |
| Song name | Your music app |
| **All apps** | Every installed app |

### Sport
![Sport](images/sport.png)

A round speedometer, this drive's distance, time and average, your top speed, and one big **Test runs** button showing your best 0–100. Tap **This drive** for Trips.

### Glass
![Glass](images/glass.png)

Frosted cards over a living sky that follows the real sunrise and sunset, with stars and a moon at night. Or use your own photo: **Settings › Home screen › Glass background › My photo**. A landscape photo works best.

### Colours
Glance and Sport come in **Classic**, **Red sport**, **Sand** and **Teal**, each with a day and night version. Change them in **Settings › Home screen › Colours**.

| Red sport | Teal | Sand | Day |
|---|---|---|---|
| ![Red sport](images/glance-red-sport.png) | ![Teal](images/glance-teal.png) | ![Sand](images/glance-sand.png) | ![Day](images/glance-day.png) |

Some colours always mean the same thing: **green** is on or working, **amber** is a warning, **red** speed means you're over the limit you set.

### Top text
The words at the top left are yours to change, or leave empty to hide: **Settings › Home screen › Top text**.

## 4. App buttons and All apps

**Change a button:** press and hold it, then pick another app. You can also pick **Trips and reports**, **Add fuel** or **Launcher settings**, or reset it to the default.

**All apps** shows everything installed, in large icons.
- **Jump:** tap a letter on the right.
- **Press and hold an app** to put it on a home button (1 to 6), hide it from the list, or open Android's app info.
- **Hidden apps:** tap **Show hidden** to see them again. That button only appears once something is hidden.

## 5. Speed

- Speed comes from **GPS**, not from the car.
- **Match my speedometer:** most car speedometers read a little high. This adds 0 to 12% so the screen agrees with your dial. It starts at +5%.
- **"--" instead of a number** means GPS is lost, for example in a tunnel.
- **Red number:** you're above your warning speed. It starts at 120 km/h and can be set from 40 to 250.

All of these are in **Settings › Speed and drive**. Trips and test runs always use the true GPS speed, not the matched one.

## 6. Drive screen

![Drive](images/drive.png)

One big dial, plus distance, driving time, average and top speed for this drive. Open it with the **Drive mode** button.

To make it open by itself, turn on **Settings › Speed and drive › Open Drive by itself** and choose the speed. It's off by default.

## 7. Test runs: 0–100 and more

![Test runs](images/test-runs.png)

> **Only where it's safe and legal, such as a track or a closed road.** Set it up while stopped. Keep your eyes on the road, not the timer.

Open it from **Drive mode › Test runs**, or the button on the Sport home screen. There's **no start button**. The timer gets ready by itself and starts when the car moves.

| Test | How to run it | You get |
|---|---|---|
| **0–100** | Stop the car. Wait for **READY**. Launch when you like | Time and distance |
| **60–100** (overtaking) | Drop below 60, then accelerate through it | Time |
| **100–0** (braking) | Go above 100, then brake to a stop | Time and stopping distance |
| **400 m** (quarter mile) | Stop the car. Wait for **READY**. Launch | Time and speed at the end |

**The result** shows **Done!** or **NEW BEST!** and is saved. Your best and your last runs stay on the screen.

**A run is cancelled when:**
- GPS drops out or misses a reading
- you stop during a 0–100 or 400 m run
- you fall below 50 during a 60–100 run
- you speed up during a braking run

**How accurate is it?** Many head units update GPS about once a second. The app works out the time between readings, so expect about **±0.2 to 0.5 seconds**. A Dragy box reads GPS far more often and is more precise. For a fair comparison, do several runs on the same flat road.

**While parked,** small GPS drift no longer starts the timer. A launch counts once the car passes 12 km/h, and it's timed from the moment the car first rolled, so the big timer can appear a moment after you set off.

## 8. Trips and route replay

Drives are recorded by themselves, even while you use another app.

**When does a trip start and end?**
- It starts when the car first **moves**, not when you turn the key. You'll see a green **● TRIP ON**.
- It ends after the car has stood still for **5 minutes**. The end time is when you stopped.
- Move again within **10 minutes** of stopping and it carries on as the same trip, so a traffic jam doesn't split your drive.

**The report** has tabs, and ‹ › goes back in time:

| Tab | Shows |
|---|---|
| **Week** | Km each day, average and top speed, longest drive. Tap a day for its drives |
| **Month** | A calendar. Darker days have more km. Tap a day |
| **Year** | Km each month, busiest and quietest month. Tap a month |
| **Fuel** | See section 9 |

**Replay a drive:** tap any drive to watch it again on the map. Drag the bar to jump around and change the replay speed. The street map needs internet; the numbers don't.

**Driving score:** off by default. Turn on **Settings › Trips and fuel › Show driving score** to see harsh braking, fast starts, speeding and idling, with a tip.

**How long it's kept:** routes for 6 months, totals for 5 years.

**Stop recording:** turn off **Settings › Trips and fuel › Record drives**. If someone else drives your car, tell them it records.

## 9. Fuel mileage

![Fuel, sample numbers](images/fuel-sample.png)

*Sample numbers.*

1. Fill the tank **to full**.
2. Open **Settings › Trips and fuel › + Add fuel**, or the **Fuel** tab in Trips.
3. Enter the litres and the price, **per litre** or **total**. Last time's price is filled in for you.
4. Leave **Filled to full** on. Tap **Save fill-up**.
5. Do the same at your next full tank. **Your first km per litre appears then.**

- **Top-ups:** turn **Filled to full** off. Those litres still count towards the next full tank.
- **Mistakes:** tap a fill-up in the list to change or delete it.
- **Reads too low?** The km come from your recorded trips. Drives with recording off or no GPS aren't counted.

## 10. Settings, page by page

| Page | What you can change |
|---|---|
| **Home screen** | Layout, Glass background, your photo, colours, top text, and the way back to the stock home screen |
| **Clock and cards** | 12 or 24-hour clock. Prayer times card (off by default; Karachi method, Hanafi Asr, worked out from GPS) |
| **Theme** | **Auto** (follows headlights, or sunset), **Day** or **Night** |
| **Welcome voice** | Welcome and goodbye on or off, your own words, the voice, and opening Swift Launcher when the car starts |
| **Next service** | What is due and the date, typed as YYYY-MM-DD. The card turns amber a week before |
| **Speed and drive** | Match my speedometer, warning speed, opening Drive by itself |
| **Trips and fuel** | Trip reports, recording, driving score, mileage and add fuel |

Along the bottom: **Wi-Fi**, **Pair a phone**, **Display** and **Android settings**.

**Welcome voice in detail**
- It starts as "Welcome to Swift", or "Welcome back" on other head units. Type anything you like and tap **▶ Test**.
- If it says no speaking voice is installed, tap **Get it** and install **Speech Services by Google** from the Play Store, then come back.
- Tap the voice button to go through the voices on your head unit. Each tap plays a sample.
- It speaks once per start. On HCT / Microntek units it speaks the first time Swift Launcher opens after a start, so press **Home** if it's quiet.
- Goodbye only works if your head unit tells apps that the key was turned off, and some units cut the sound first.

**No equaliser:** head units like mine don't let apps change their sound. Use the head unit's own sound settings.

## 11. What works on which head unit

**Head unit info** (Settings › Head unit info) shows your head unit's details, missing permissions, and buttons for Android's hidden settings pages. If something doesn't work, a photo of it is the most useful thing to send. It shows no serial number, location or trips.

**Only the first column has been tested in a real car.** The others are what the app is built to do. If you try one, please [tell me how it went](https://github.com/ibii4466/swift-launcher/issues/new/choose).

| Feature | HCT / Microntek (tested) | FYT, Teyes, TS10 / TS18 (not tested) | TS7, 8227L, others (not tested) |
|---|---|---|---|
| Home screens, speed, trips, test runs, weather | Yes | Should work | Should work |
| Welcome when the car starts | First time the launcher opens | From the ignition signal | Backup: start-up or screen waking |
| Goodbye | From the ignition signal | From the ignition signal | Not available |
| Song name and buttons | Head unit's Bluetooth | Allow "Song names" | Allow "Song names" |
| Night look | Headlight signal | Screen dimming or night mode | Screen dimming or night mode |

**FlyAudio T13 (Toyota Yaris, really Android 8.1):** tested on 0.9.4. The home screen, All apps, settings, CarPlay button, welcome voice and Bluetooth music buttons work. Song names aren't possible there. Speed and trips are untested, because that car's GPS found no satellites.

**Wireless CarPlay:** some head units turn off Bluetooth music and Wi-Fi while it's connected. Use the music controls in CarPlay, and use a SIM or another connection for weather and the map.

Wide screens, 4:3 screens and tall (Tesla-style) screens are supported in the design, and tall screens stack the cards.

## 12. Privacy

- **No account, no ads, and no server of mine.** Your trips, routes, fuel log and best times are saved on your head unit. The app doesn't send them to me.
- **What does use the internet:**
  - Weather and smog send your approximate position to [Open-Meteo](https://open-meteo.com).
  - The small home map loads from Google Maps for where you are.
  - Trip replay loads street pictures for that area from OpenStreetMap, or Esri as a backup.
- **Before you share a screenshot or a replay:** the start and end of a route can show where you live.
- **Anyone using your head unit** can open your trips. There's no PIN.

**Permissions it asks for:** location (speed and trips), notification access (song names), display over other apps (coming back on start), and running in the background (recording drives).

## 13. Go back or uninstall

**Go back to your old home screen:** Settings › Home screen › Stock home screen › **Open**, then choose your head unit's own launcher.

**Uninstall:** first go back to the old home screen as above. Then hold Swift Launcher in the app list, or use Android settings › Apps › Swift Launcher › **Uninstall**. This deletes your trips, fuel log and best times.

---

The trip map uses [Leaflet](https://leafletjs.com) (BSD 2-Clause licence). Map data © OpenStreetMap contributors.

# Guide

For version 0.9.7 beta. New here? Start with **[Install, step by step](INSTALL.md)**, then come back to see what everything does.

*Pictures use sample numbers and maps.*

| Start | Use it | Understand it |
|---|---|---|
| [1. Install](#1-install) | [4. App buttons](#4-app-buttons-and-all-apps) | [10. Settings](#10-settings-page-by-page) |
| [2. First setup](#2-first-setup) | [5. Speed](#5-speed) | [11. Head unit info and GPS check](#11-head-unit-info-and-gps-check) |
| [3. Home screens](#3-the-home-screens) | [6. Drive screen](#6-drive-screen) | [12. Which head units work](#12-which-head-units-work) |
| | [7. Test runs](#7-test-runs-0100-and-more) | [13. Privacy](#13-privacy) |
| | [8. Trips](#8-trips-and-route-replay) | [14. Go back or uninstall](#14-go-back-or-uninstall) |
| | [9. Fuel mileage](#9-fuel-mileage) | |

---

## 1. Install

**[Install, step by step](INSTALL.md)** walks you through it: getting the file by Wi-Fi or USB stick, the warnings Android shows, making it your home screen, and what to do if something goes wrong.

Done it before? Download [SwiftLauncher.apk](https://github.com/ibii4466/swift-launcher/raw/main/SwiftLauncher.apk), open it, press **Home** and choose **Swift Launcher › Always**.

**Updating:** install the new APK over the old one. Don't uninstall first, because uninstalling deletes your trips and fuel log.

## 2. First setup

The app sets itself up the first time it opens. It takes about two minutes, parked. Every step can be skipped, and **Finish later** stops it at any time.

<table>
  <tr>
    <td width="50%"><img src="images/setup-scan.png" alt="Setup step 1: it looks at the head unit"><br><b>1. It looks around</b><br>Android asks for your location first: tap <b>Allow</b>. Then it finds your screen, CarPlay, phone and music apps by itself.</td>
    <td width="50%"><img src="images/setup-buttons.png" alt="Setup step 2: six buttons filled in"><br><b>2. Your six buttons</b><br>Already filled in. Choose <b>iPhone</b> or <b>Android</b>, and tap a button to change it.</td>
  </tr>
  <tr>
    <td><img src="images/setup-permissions.png" alt="Setup step 3: permissions, one at a time"><br><b>3. Permissions</b><br>One at a time, with the reason. Android opens its own page: switch on <b>Swift Launcher</b>, then press <b>Back</b>.</td>
    <td><img src="images/setup-music.png" alt="Setup step 4: the music test"><br><b>4. Music test</b><br>If you use CarPlay or Android Auto, wait until it's connected. Then play a song. It's paused once, and you say whether it stopped.</td>
  </tr>
  <tr>
    <td><img src="images/setup-look.png" alt="Setup step 5: pick a home screen and a colour"><br><b>5. Your home screen</b><br>Pick one of five, and a colour. You can change both later.</td>
    <td>If you start driving, the setup closes. It's offered once more the next time the app starts. After that you'll find it in <b>Settings › Check my setup</b>.</td>
  </tr>
</table>

**Updating from an older version?** The setup doesn't open by itself, and your buttons and settings stay. Open it from **Settings › Check my setup** if you like.

**Check my setup** shows your buttons, permissions, music, GPS, voice and internet on one page, each with a fix. Use it when something stops working.

### The full checklist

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

| Layout | Made for |
|---|---|
| [**Glance**](#glance-the-default) | Everyday driving. Everything at a quick look |
| [**Highway**](#highway) | Long drives. The biggest speed, and your music |
| [**City**](#city) | Traffic and errands. A bigger map, every app one tap away |
| [**Sport**](#sport) | Spirited driving. A round speedometer and the 0–100 timer |
| [**Glass**](#glass) | Calm. Frosted cards over a living sky |

![Home screen settings](images/settings-home-screen.png)

### Glance (the default)
![Glance](images/glance-classic.png)

| Tap this | It opens |
|---|---|
| Speed card | Trips |
| **Last tank** | Your fuel history. **Add** is for the pump |
| **Today** | Today's driving |
| **Service** | The next service page |
| **Navigate** | Google Maps |
| Song name | The [music page](#music) |
| **All apps** | Every installed app |

**Cards that hide themselves:** weather disappears when it has nothing recent to show, and prayer times wait for the first GPS position. If the map is offline too, a big clock fills the space. Everything comes back by itself.

<img src="images/clock-layout.png" alt="Glance with a big clock, without weather, prayer times or a map" width="70%">

### Highway
![Highway](images/highway.png)

The speed takes up the left side, with heading, trip, time and last tank next to it. Prayer time, weather, a small map, today and service are on the right. Your music gets a wide bar, and your apps sit along the bottom. It starts in **Gold** until you pick a colour.

<img src="images/highway-day.png" alt="Highway by day" width="70%">

### City
![City](images/city.png)

A bigger map in the middle, with weather and prayer time above it. All eight buttons are at the side: your six apps, **Navigate** and **All apps**. Without internet, a big clock takes the map's place and **Navigate** stays. Highway does the same.

<img src="images/city-day.png" alt="City by day" width="70%">

**Left or right:** on Highway and City you can move the apps and cards to the other side with **Settings › Home screen › Apps and cards on**, so they're close to your hand.

### Sport
![Sport](images/sport.png)

A round speedometer, this drive's distance, time, average and top speed, your last tank, your music, and one big **Test runs** button showing your best 0–100. Tap **This drive** for Trips.

### Glass
![Glass](images/glass.png)

Frosted cards over a living sky that follows the real sunrise and sunset, with stars and a moon at night. Or use your own photo: **Settings › Home screen › Glass background › My photo**. A landscape photo works best.

### Last tank
Every home screen shows the km per litre of your last full tank.

- **▲ better** or **▼ worse** compares it with the tank before. Under it are the two tanks before that, where there's room.
- **Tap it** for your fuel history. **Add** (on Glance, Sport and City) opens the fill-up page.
- It needs two full fill-ups. After the first one, it counts the km on this tank. See [Fuel mileage](#9-fuel-mileage).

### Music
![Music page](images/music-page.png)

- **The three buttons** work with the music your head unit lets other apps control. Some head units keep the controls inside CarPlay or Android Auto. Then use that button for your songs, and the music buttons for Bluetooth music.
- **Tap the song** for the music page: a big title, big buttons and your speed. **Open music app** goes to the player itself.
- **The wave** moves while a song plays and stops when you pause. It doesn't listen to your music. Turn it off in **Settings › Home screen › Music wave**.
- **Long song names** scroll by.

### Colours
**Classic**, **Red sport**, **Sand**, **Teal** and **Gold**, each with a day and night version. Change them in **Settings › Home screen › Colours**. They also colour the Drive screen and the music page. Glass keeps its own colours.

| Red sport | Teal | Sand |
|---|---|---|
| ![Red sport](images/glance-red-sport.png) | ![Teal](images/glance-teal.png) | ![Sand](images/glance-sand.png) |
| **Gold** | **Classic** | **Classic, day** |
| ![Gold](images/glance-gold.png) | ![Classic](images/glance-classic.png) | ![Day](images/glance-day.png) |

Some colours always mean the same thing: **green** is on or working, **amber** is a warning, **red** speed means you're over the limit you set.

### Top text
The words at the top left are yours to change, or leave empty to hide: **Settings › Home screen › Top text**.

## 4. App buttons and All apps

**Change a button:** press and hold it, then pick another app. You can also pick **Trips and reports**, **Add fuel** or **Launcher settings**, or reset it to the default.

**All apps** shows everything installed, in large icons. Two buttons at the top change the view:

- **A to Z:** the apps you open most are in a row on top, then every app by name. Tap a letter to jump.
- **Groups:** Phone, Music and video, Car and maps, Internet, and Tools.

<img src="images/all-apps-groups.png" alt="All apps in groups" width="70%">

A dimmed app, often the camera, can only be opened from the head unit's own home screen. The maker decided that, and Swift Launcher can't change it. The count of which apps you open stays on the head unit.

- **Press and hold an app** to put it on a home button (1 to 6), hide it from the list, or open Android's app info.
- **Hidden apps:** tap **Show hidden** to see them again. That button only appears once something is hidden.

## 5. Speed

- Speed comes from **GPS**, not from the car.
- **Match my speedometer:** most car speedometers read a little high. This adds 0 to 12% so the screen agrees with your dial. It starts at +3%. If you set your own value in an older version, it stays.
- **"--" instead of a number** means GPS is lost, for example in a tunnel.
- **Red number:** you're above your warning speed. It starts at 120 km/h and can be set from 40 to 250.

All of these are in **Settings › Speed and drive**. **Top speed** is the same number in Drive, Trips, replay and on Sport, with the match included. Average speeds and test runs always use the true GPS speed.

## 6. Drive screen

![Drive](images/drive.png)

One big dial, plus distance, driving time, average and top speed for this drive. It follows the colour you picked. Open it with the **Drive mode** button.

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
- It starts when you reach **10 km/h**, or after about **150 metres** of real driving at any speed, such as in a jam. Those first metres count. You'll see a green **● TRIP ON**.
- GPS that jumps around while you're parked doesn't start a trip.
- It ends after the car has stood still for **5 minutes**. The end time is when you stopped.
- Move again within **10 minutes** of stopping and it carries on as the same trip, so a traffic jam doesn't split your drive. A queue that moves less than about 60 metres in 5 minutes counts as standing still.

**The report** has tabs, and ‹ › goes back in time:

| Tab | Shows |
|---|---|
| **Week** | Km each day, average and top speed, longest drive. Tap a day for its drives |
| **Month** | A calendar. Darker days have more km. Tap a day |
| **Year** | Km each month, busiest and quietest month. Tap a month |
| **Fuel** | See section 9 |

**Replay a drive:** tap any drive to watch it again on the map. Drag the bar to jump around and change the replay speed. The street map needs internet; the numbers don't.

**Driving score:** off by default. Turn on **Settings › Trips and fuel › Show driving score** to see harsh braking, fast starts, speeding and idling, with a tip.

**In a tunnel or without GPS** the trip goes on for up to 30 minutes, and the straight line through the gap is added to the distance.

**How long it's kept:** your trips for good, and the routes of the last 3,000. Drives under 200 metres aren't saved.

**Stop recording:** turn off **Settings › Trips and fuel › Record drives**. If someone else drives your car, tell them it records.

## 9. Fuel mileage

![Fuel, sample numbers](images/fuel-sample.png)

*Sample numbers.*

1. Fill the tank **to full**.
2. Tap **Add** on the Last tank card. On Highway and Glass, use **Settings › Trips and fuel › + Add fuel**, or the **Fuel** tab in Trips.
3. Enter the litres and the price, **per litre** or **total**. Last time's price is filled in for you.
4. Leave **Filled to full** on. Tap **Save fill-up**.
5. Do the same at your next full tank. **Your first km per litre appears then.**

- **Top-ups:** turn **Filled to full** off. Those litres still count towards the next full tank.
- **Mistakes:** tap a fill-up in the list to change or delete it.
- **Reads too low?** The km come from your recorded trips. Drives with recording off or no GPS aren't counted.

## 10. Settings, page by page

![Settings](images/settings.png)

| Page | What you can change |
|---|---|
| **Home screen** | Layout, music wave, Glass background, your photo, colours, iPhone or Android, which side the apps are on (Highway and City), top text, and the way back to the stock home screen |
| **Clock and cards** | 12 or 24-hour clock. Prayer times card (off by default; Karachi method, Hanafi Asr, worked out from GPS) |
| **Theme** | **Auto** (follows headlights, or sunset), **Day** or **Night** |
| **Welcome voice** | Welcome and goodbye on or off, your own words, the voice, and opening Swift Launcher when the car starts |
| **Next service** | What is due and the date, typed as YYYY-MM-DD. The card turns amber a week before |
| **Speed and drive** | Match my speedometer, warning speed, opening Drive by itself |
| **Trips and fuel** | Trip reports, recording, driving score, mileage and add fuel |
| **Head unit info** | The head unit's details, permissions and GPS check. See [section 11](#11-head-unit-info-and-gps-check) |

Along the bottom: **Wi-Fi**, **Pair a phone**, **Display** and **Android settings**.

**Welcome voice in detail**
- It starts as "Welcome to Swift", or "Welcome back" on other head units. Type anything you like and tap **▶ Test**.
- If it says no speaking voice is installed, tap **Get it** and install **Speech Services by Google** from the Play Store, then come back.
- Tap the voice button to go through the voices on your head unit. Each tap plays a sample.
- It speaks once per start. On HCT / Microntek units it speaks the first time Swift Launcher opens after a start, so press **Home** if it's quiet.
- Goodbye only works if your head unit tells apps that the key was turned off, and some units cut the sound first.

**No equaliser:** head units like mine don't let apps change their sound. Use the head unit's own sound settings.

## 11. Head unit info and GPS check

Two pages that answer one question: **is it the app, or the head unit?**

### Head unit info
![Head unit info on a Toyota Yaris](images/head-unit-info.png)

Open it from **Settings › Head unit info**.

**Why it's there:** head units often hide things. The one in the picture says it runs Android 15 on its own settings page, but apps really run on 8.1. Many also replace Android's settings with their own menu, so you can't find a permission the app needs.

| Column | What it tells you |
|---|---|
| **This panel** | The real Android version, chip, screen and free memory, and whether it's online |
| **Permissions** | What's allowed, and a button for what isn't. **Not on this head unit** means Android doesn't offer it there, so there's nothing to fix |
| **Hidden Android pages** | Buttons for Android's own pages, such as Text to speech. **Panel's own** means the maker's menu opens instead |

Leave **Developer options** alone unless you know what you're changing.

**Reporting a bug?** A photo of this page is the most useful thing to send. It shows no serial number, location or trips.

### GPS check
![GPS check](images/gps-check.png)

Tap **GPS** at the top of the home screen, or **Test GPS** in Head unit info. Park under open sky and give it up to 3 minutes.

**Why it's there:** speed, trips and the 0–100 timer all need the head unit's own GPS. CarPlay maps can use your phone's GPS instead, so they can look fine while the head unit hears nothing.

| It says | What it means |
|---|---|
| **GPS is working** | All good |
| **Looking for satellites** | Give it time, or move out from under a roof |
| **No satellites heard** | The antenna is probably unplugged, loose or covered by metal |
| **Signal too weak** | Move the antenna near the windscreen, or away from buildings |
| **Location is switched off** or **isn't allowed** | Tap the card to fix it |

## 12. Which head units work

| Head unit | Tested in | What works |
|---|---|---|
| **HCT / Microntek**, Android 13 | Suzuki Swift GLX, up to 0.9.6 | Home screens, speed, trips, test runs, weather, voice, music buttons and night look |
| **Rockchip "auto_rk_t10"** (sold as Victor), Android 11, 1280×720 | 0.9.6 | Home screens, settings and all permissions. While wireless CarPlay is connected, the music buttons and song names don't work, because CarPlay keeps them |
| **FlyAudio T13**, really Android 8.1 | Toyota Yaris, up to 0.9.5 | Home screen, All apps, settings, CarPlay button, welcome voice and Bluetooth music buttons. No song names. Speed and trips are untested, because that car's GPS found no satellites |

<details>
<summary><b>Other head units: what to expect</b> (not tested yet)</summary>
<br>

| Feature | FYT, Teyes, TS10 / TS18 | TS7, 8227L and others |
|---|---|---|
| Home screens, speed, trips, test runs, weather | Should work | Should work |
| Welcome when the car starts | From the ignition signal | When the unit starts or its screen wakes |
| Goodbye | From the ignition signal | Not available |
| Song name | Allow **Song names** | Allow **Song names**, if offered |
| Night look | Screen dimming or night mode | Screen dimming or night mode |

Wide, 4:3 and tall screens are supported in the design.
</details>

**Wireless CarPlay:** some head units turn off Bluetooth music and Wi-Fi while it's connected. Use the music buttons in CarPlay, and a SIM or another connection for weather and the map.

[Tell me how it went on yours](https://github.com/ibii4466/swift-launcher/issues/new/choose)

## 13. Privacy

- **No account, no ads, and no server of mine.** Your trips, routes, fuel log and best times are saved on your head unit. The app doesn't send them to me.
- **What does use the internet:**
  - Weather and smog send your approximate position to [Open-Meteo](https://open-meteo.com).
  - The small home map loads from Google Maps for where you are.
  - Trip replay loads street pictures for that area from OpenStreetMap, or Esri as a backup.
- **Before you share a screenshot or a replay:** the start and end of a route can show where you live.
- **Anyone using your head unit** can open your trips. There's no PIN.

**Permissions it asks for:** location (speed and trips), notification access (song names), display over other apps (coming back on start), and running in the background (recording drives).

## 14. Go back or uninstall

**Go back to your old home screen:** Settings › Home screen › Stock home screen › **Open**, then choose your head unit's own launcher.

**Uninstall:** first go back to the old home screen as above. Then hold Swift Launcher in the app list, or use Android settings › Apps › Swift Launcher › **Uninstall**. This deletes your trips, fuel log and best times.

---

The trip map uses [Leaflet](https://leafletjs.com) (BSD 2-Clause licence). Map data © OpenStreetMap contributors.

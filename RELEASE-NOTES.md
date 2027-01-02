# What's new

**Latest: 0.9.7 beta, 2 January 2027** &nbsp;·&nbsp; [Download](https://github.com/ibii4466/swift-launcher/raw/main/SwiftLauncher.apk)

To update, install the new version over the old one. [How to](INSTALL.md#update-an-older-version) Your trips, fuel log and best times stay.

## 0.9.7 beta: it sets itself up

**New**
- **First-time setup.** On a new install the app looks at the head unit, fills in the six buttons, asks for the permissions it needs one at a time, tests the music buttons and lets you pick a home screen. Every step can be skipped or finished later, and it gets out of the way if you drive off.
- **Check my setup** in Settings: buttons, permissions, music, GPS, voice and internet on one page, each with a fix.
- **iPhone or Android:** the first button is CarPlay or Android Auto. Choose it in the setup or in **Settings › Home screen › Your phone**. An app you picked yourself stays.
- **City and Highway without internet:** the empty map box is now a big clock with the date. The map comes back by itself.

**Changed**
- **A trip starts at 10 km/h, or after about 150 metres of real driving at any speed** (a jam, a slow lane). Those first metres and their time count. Some head units show 3 to 5 km/h while parked; that no longer starts a trip, adds distance or keeps one open. A trip still ends after 5 minutes standing still.
- Tunnels and weak GPS: the trip goes on for up to 30 minutes, and the straight line through the gap is added to the distance. A queue that moves less than about 60 metres in 5 minutes counts as standing still.
- A head unit that corrects its clock during a drive no longer spoils the trip's times, and a drive across midnight counts for both days on the Today card.
- Drives are kept for good (ones under 200 metres aren't saved), and the routes of the last 3,000. Before, drives older than 5 years and routes older than 6 months were dropped by date, so a head unit with a wrong clock could lose good ones.
- If the app restarts during a drive, the way driven meanwhile is counted.
- **Music buttons** try three ways on most head units, starting with the one the music test found. If nothing answers, a short message says what to try.
- Tap **--** (no GPS yet) to open the GPS check.

**Fixed**
- The Navigate button no longer covers Google's name on the small map.
- Song names show for players that only fill in the "display" fields.
- More CarPlay and Bluetooth music apps are found by name (ApplePlay and others). If you update, buttons you never changed keep opening the app they opened before.

**To update:** install the new APK over the old one. Your trips, fuel log, buttons and settings stay, and the setup doesn't run by itself.

## 0.9.6 beta: two new home screens, a music wave and your last tank
*31 December 2026*

| Highway | City |
|---|---|
| ![Highway](images/highway.png) | ![City](images/city-day.png) |

*Sample numbers and maps.*

**New**
- **Highway:** a home screen for long drives, with the biggest speed and your music.
- **City:** a home screen for traffic and errands, with a bigger map and every app one tap away.
- **Last tank** on every home screen: your km per litre, and whether it's better or worse than the tank before. **Add** opens the fill-up page (Glance, Sport and City).
- **Music wave:** rows of dots move behind the music buttons while a song plays. The app doesn't listen to your music, it only knows play and pause. Turn it off in **Settings › Home screen › Music wave**.
- **Music page:** tap the song for a big title, big buttons, the wave and your speed.
- **Gold:** a fifth colour. Highway starts in it until you pick one.
- **Apps on the left or right** for Highway and City, for both driving sides.

**Changed**
- The music buttons on Glance, Sport and Glass are bigger. Sport has a music card now, and its top speed moved into **This drive**.
- Drive and the music page follow your colour.
- Long song names scroll instead of being cut.
- Tapping the song opens the music page. The **Music** button still opens your music app.
- The speedometer match starts at +3% instead of +5%, closer to GPS. If you set your own value, it stays.
- On tall screens, Glance, Sport and Glass are rearranged so everything fits.

**Fixed**
- **One top speed everywhere.** Drive and Trips could show different top speeds for the same drive. Now Drive, Trips, replay and Sport agree.
- **Safer trips and fuel log.** A sudden power cut can no longer leave a half-written file.

**Known issues**
- Tested on the Suzuki Swift's head unit (HCT / Microntek), so far only while parked. Not yet tried on the Toyota Yaris or other head units.
- The **Navigate** button covers part of Google's name on the small map.
- If the app restarts in the middle of a song, the wave can stay still until the next play or pause.

**New guide:** [Install, step by step](INSTALL.md), for anyone who hasn't installed an app this way before.

---

## 0.9.5 beta: a cleaner All apps page
*30 December 2026*

<img src="images/all-apps.png" alt="The new All apps page on a Toyota Yaris" width="70%">

**Changed**
- **All apps** has bigger icons and no coloured boxes. The apps you open most sit in a row on top. Until there's enough to go on, that row shows the apps on your home buttons.
- **Groups:** a new button at the top sorts your apps into Phone, Music and video, Car and maps, Internet and Tools. The page remembers which view you used last.
- The number of apps in a row follows the size of the screen.

**Fixed**
- Some head units let only their own home screen open certain apps, often the cameras. Those are now dimmed, and tapping one says so. Before, it said the app wasn't installed.

The count of which apps you open stays on the head unit.

### Why 0.9.2 to 0.9.5 happened

Versions 0.9.2 to 0.9.5 came from putting the app in a second car, a Toyota Yaris. A different head unit showed what only worked in mine.

| What went wrong | Why | What changed |
|---|---|---|
| The CarPlay button opened Settings | That head unit keeps CarPlay and Settings inside one app, and the button opened the first screen | Buttons now open the exact screen you pick |
| The music buttons did nothing | Android hadn't given permission, and the app didn't say so | It asks when it can, and sends the command directly when it can't |
| No welcome voice | No speaking voice was installed | A **Get it** button, and Google's voice is used by itself |
| It was hard to tell what the head unit could do | It hides Android's settings and shows the wrong Android version | A new **Head unit info** page |
| Speed stayed at "--" | The head unit's GPS heard no satellites | A new **GPS check** says so in plain words |
| Empty weather and map cards | There was no GPS or internet | They hide by themselves, and a big clock fills the space |
| Low memory on cheap head units | The live map kept running behind other apps | The map loads only when it's useful, and icons take less room |
| The camera button said the app wasn't installed | The maker lets only its own home screen open it | It's dimmed, and tapping it says so |

## 0.9.4 beta: asks only for what your head unit can do
*30 December 2026*

<img src="images/clock-layout.png" alt="The new clock layout on a Toyota Yaris" width="70%">

**Changed**
- **Glance without weather, prayer times or a map:** a big clock fills the space, and the music card keeps its normal size. In 0.9.3 the music card stretched. The map bar now says what's missing: GPS or internet.
- **Permissions:** low-memory head units on Android 10 or older can't give apps notification access, so Swift Launcher no longer asks for "Song names" there. "Comes back on start" is only asked for on Android 10 and newer, where it's needed.
- **Music buttons** on those head units send the play, next or previous command straight away.
- The play button follows your colour set.

**Fixed**
- **Welcome voice:** if the head unit's own speech engine is missing or doesn't start, the app uses Speech Services by Google when it's installed, without you choosing it in Android's settings.

**Known issues**
- Tested on a FlyAudio T13 (Toyota Yaris): home screen, CarPlay button, voice and Bluetooth music buttons work. GPS features are untested there, because that car's GPS found no satellites.
- Music buttons may not control songs playing through CarPlay. Use the buttons in CarPlay.

## 0.9.3 beta: lighter, smarter and easier to check
*30 December 2026*

<img src="images/head-unit-info.png" alt="Head unit info" width="70%">

**New**
- **Head unit info** (Settings): the head unit's details, missing permissions, and buttons for Android's hidden settings pages, all on one screen. Handy to photograph for a bug report. It shows no serial number, location or trips.
- **GPS check:** tap **GPS** on the home screen, or **Test GPS** in Head unit info. It shows how many satellites the head unit hears and says in plain words what's wrong.
- **Cards that hide themselves:** weather disappears when there's no reading from the last 3 hours, and comes back when there is one. Prayer times wait for the first GPS position. On Glance, an offline map shrinks to a slim bar and the music card grows.

**Lighter and faster**
- The live map is only loaded when there's internet. It's closed after another app has been in front for 2 minutes, or sooner if the head unit runs short of memory.
- App icons are kept at the size they're shown, not at full size.
- The speed number is only redrawn when it changes. The home screen stops redrawing while another app is in front.
- Today's distance no longer reads the whole trip file every 30 seconds, and logs are written in the background.
- Large photos for the Glass background are read at a smaller size, so they no longer run out of memory.

**Known issues**
- Some head units may still open their own menu from a "hidden Android page" button. Those say **Panel's own**.

## 0.9.2 beta: works better on other head units
*30 December 2026*

Found by running it in a second car, a Toyota Yaris with a T13 head unit.

**Fixed**
- **CarPlay button opened Settings.** Some head units keep CarPlay, Android Auto and Settings inside one app, and the button opened the first of them. Home buttons now remember the exact screen you pick. Buttons you already set are matched by name, so you shouldn't need to set them again.
- **Icons:** those apps now show their own icon, if the head unit gives them one.
- **Music buttons did nothing** when Android hadn't given permission. The first press now takes you to that permission, and you get a message if no music app answers.
- **Welcome voice:** if the head unit has no speaking voice, you get a **Get it** button instead of a dead **Change** button.

**Changed**
- On head units it doesn't know, the app looks for CarPlay, Bluetooth music and phone by name.
- The weather card says "Needs internet", because a hotspot works as well as a SIM.
- On other head units the starting welcome message is "Welcome back". Your own message stays.

**Known issues**
- While wireless CarPlay is connected, some head units turn off Bluetooth music and Wi-Fi. Use the music controls in CarPlay. Weather and the map need a SIM or another connection.

---

## Older versions

<details>
<summary><b>0.9.1 beta (28 December 2026): 0–100 timer fix</b></summary>
<br>

**Fixed**
- The 0–100 and 400 m timers no longer start by themselves while parked. GPS drift used to set them off. A run now counts once the car passes 12 km/h, and it's timed from when the car first rolled, so your old and new times can be compared.
- 400 m runs now count the first few metres before the timer appears.
- The SPEED label on the Test runs screen sits in the middle of its card.
</details>

<details>
<summary><b>0.9.0 beta (27 December 2026): fuel mileage, first public beta</b></summary>
<br>

**New**
- **Fuel mileage:** a **Fuel** tab in Trips with km per litre for each full tank, the month's average, cost, litres and cost per km.
- **Add fuel:** a big keypad for litres and price (per litre or total), for a full tank or a top-up. Tap a fill-up to change or delete it. It can go on any home button.

**Fixed**
- The prayer card fits the time and countdown on one line.
- If the app restarts while you're parked, the 5-minute trip countdown no longer starts again.
- On some head units, turning the key off and on with the headlights on now keeps the night look.

**Known issues**
- While parked, GPS drift can sometimes start the 0–100 timer by itself. Fixed in 0.9.1.
- Trips saved before 0.8.1 with a wrong head unit clock keep the wrong time.
- The welcome voice fix in 0.8.1 has not yet been confirmed on a real cold start.
- Fuel mileage has been checked with sample numbers, not yet over real full tanks.
- Tested in one car only: Suzuki Swift GLX, HCT / Microntek head unit, Android 13.
</details>

<details>
<summary><b>0.8.1 (27 December 2026): trips end by themselves</b></summary>
<br>

- **Trips end when you park:** after 5 minutes standing still, even with the ignition on. The end time is when the car stopped. Moving again within 10 minutes carries on the same trip. Works without GPS too.
- **Welcome voice:** no longer goes silent for hours after a full power cut set the head unit's clock wrong.
- **Trip start times:** a trip begun while the clock was wrong now gets the right start time.
- **PIN removed:** trip reports open directly.
</details>

<details>
<summary><b>0.8.0 (26 December 2026): Glass</b></summary>
<br>

- **Glass home screen:** frosted cards over a living sky, a big clock, Drive and Navigate buttons, and an app dock.
- **Living sky:** follows the real sunrise and sunset, with an orange glow at each and stars and a moon at night. No internet needed.
- **Your photo:** use your own picture as the background. It's dimmed at night.
- **Tall screens:** clock on top, cards in the middle, dock at the bottom.
- Glass replaces the older Pure screen.
</details>

<details>
<summary><b>0.7.2 (26 December 2026)</b></summary>
<br>

- Fixed the night look after a quick key-off at night.
- Fixed text fitting so labels can't redraw over and over.
</details>

<details>
<summary><b>0.7.1 (December 2026): preparing for other head units</b></summary>
<br>

- **Night look:** a brightness you set by hand no longer counts as headlights on.
- **Location:** weather and prayer times wait for GPS instead of guessing a city.
- **Play and pause:** the button shows whether music is playing in any app.
- **No web component:** the map becomes "Tap to open Maps" instead of the screen closing.
- **Test runs:** a damaged saved run is skipped instead of closing the screen.
</details>

<details>
<summary><b>0.7.0 (December 2026): new trip reports</b></summary>
<br>

- **Week, Month and Year** with ‹ › to go back in time.
- **Week:** km each day, average line, longest drive and busiest day.
- **Month:** a calendar shaded by km, with "on pace for".
- **Year:** km each month, busiest and quietest month.
- The driving score is hidden unless you turn it on.
</details>

<details>
<summary><b>0.6.0 (December 2026): colours</b></summary>
<br>

- **Classic, Red sport, Sand and Teal** for Glance and Sport, each with a day and night look.
</details>

<details>
<summary><b>0.5.x (December 2026)</b></summary>
<br>

- **Drive screen:** one big speedometer and four numbers.
- **Test runs:** 0–100, 60–100, 100–0 and 400 m with three simple steps, best times and last runs.
- **Route replay:** a street map with the route coloured by speed, a bar to scrub, and replay speed.
- **Settings:** big tiles with one simple page each, and a checklist with fix buttons.
- **Trip time** starts when the car first moves, not when the key turns.
- **Welcome voice:** works after a short key-off, and with Bluetooth music open.
- **Text fits** on every screen size, including 4:3 screens.
- **Equaliser removed:** the head unit doesn't let apps change its sound, so it did nothing you could hear.
</details>

<details>
<summary><b>0.4.0 (December 2026)</b></summary>
<br>

- **Glance and Sport** home screens.
- **Trips** recorded in the background, with a driving score.
- **All apps** list with letters to jump, and hold for options.
- **Smooth speed** with Match my speedometer.
- **"--" in tunnels** instead of a frozen speed.
- Built to support more kinds of head unit and screen shapes.
- Now needs Android 8.0.
</details>

<details>
<summary><b>0.1 to 0.3 (22 December 2026)</b></summary>
<br>

- The first home screen: speed, map, music, service card and app buttons, then the welcome voice, prayer times and the first 0–100 timer.
</details>

*Everything before 0.9.0 was tested only in my own car and never released.*

# Fix a problem

**Start here:** open **Settings** and tap the label at the top right. It lists what's missing, with a button to fix it.

Then find your problem below and tap it.

## Setup

<details>
<summary><b>It won't install</b></summary>
<br>

- **"Can't install unknown apps":** tap **Settings** in that message and turn on **Allow from this source**.
- **"App not installed":** download the file again in case it was cut short, and check for free space.
- **"Problem parsing the package":** the head unit runs Android older than 8.0, or the download is broken.
- **Play Protect warning:** if you downloaded it from this page, tap **More details**, then **Install anyway**.

[All install problems](INSTALL.md#if-something-goes-wrong)
</details>

<details>
<summary><b>"Restricted setting" when I allow Song names</b></summary>
<br>

Android 13 and newer can block this for apps from outside the Play Store. Open Android settings › Apps › Swift Launcher, tap the **three dots** at the top right, then **Allow restricted settings**. Go back and try again.
</details>

<details>
<summary><b>Home still opens the old screen</b></summary>
<br>

Settings › Home screen › Stock home screen › **Open**, then choose Swift Launcher.
</details>

<details>
<summary><b>It doesn't come back when the car starts</b></summary>
<br>

Allow **Runs in background**, and **Comes back on start** if your head unit asks for it.
</details>

## Speed and GPS

<details>
<summary><b>Speed shows "--"</b></summary>
<br>

The head unit has no GPS position. Tap **GPS** on the home screen to run the **GPS check**.

- **Under a roof?** Go outside and wait up to 3 minutes.
- **No satellites heard, even outside?** The GPS antenna is probably unplugged, loose or covered by metal. Check the plug behind the head unit.
- **CarPlay maps work but this doesn't?** CarPlay can use your phone's GPS. Swift Launcher needs the head unit's own.
</details>

<details>
<summary><b>Speed doesn't match my dial</b></summary>
<br>

Settings › Speed and drive › **Match my speedometer**.
</details>

<details>
<summary><b>The timer appears a moment after I launch</b></summary>
<br>

That's normal. It waits until you pass 12 km/h, then counts from when the car first rolled.
</details>

<details>
<summary><b>"GPS reading missed. Run cancelled"</b></summary>
<br>

GPS dropped out for a moment. Try somewhere with open sky.
</details>

## CarPlay and music

<details>
<summary><b>The CarPlay button opens Settings, or does nothing</b></summary>
<br>

Open **Settings › Check my setup** and tap **Six buttons**. Or hold the button and pick your CarPlay app again. Swift Launcher doesn't include CarPlay itself.
</details>

<details>
<summary><b>The music buttons do nothing</b></summary>
<br>

- Run the music test: **Settings › Check my setup › Music buttons**. It tries three ways and keeps the one that works.
- Allow **Song names**, if your head unit offers it.
- Some head units keep the controls inside CarPlay or Android Auto. The setting to change that doesn't exist, so use the CarPlay or Android Auto button for your songs. The music buttons still work with Bluetooth music.
</details>

<details>
<summary><b>The music wave doesn't move</b></summary>
<br>

- It only moves while a song is playing. Press pause, then play.
- Check that **Settings › Home screen › Music wave** is on.
- If the app restarted in the middle of a song, it can stay still until the next play or pause.
</details>

<details>
<summary><b>No song name</b></summary>
<br>

Allow **Song names** on the checklist. If it says **Not on this head unit**, Android doesn't let apps read song names there. That's normal on low-memory units with Android 10 or older.
</details>

## Voice

<details>
<summary><b>No welcome voice</b></summary>
<br>

1. Press **Home** once after starting the car.
2. Try Settings › Welcome voice › **▶ Test**.
3. If you see **Get it**, install **Speech Services by Google** from the Play Store. The app then uses it by itself.
</details>

## Weather, map and prayer times

<details>
<summary><b>The weather card is missing</b></summary>
<br>

It hides when it has nothing recent to show, and comes back by itself. It needs internet and one GPS position. Wireless CarPlay often uses the head unit's Wi-Fi, so the unit can be offline while CarPlay is on.
</details>

<details>
<summary><b>"Map needs internet" or "Map needs GPS"</b></summary>
<br>

The map needs both. Until then, City and Highway show a big clock instead. The map comes back by itself, and **Navigate** still opens Google Maps.
</details>

<details>
<summary><b>Prayer times aren't showing</b></summary>
<br>

Turn them on in Settings › Clock and cards. They show on **Glance**, **Highway** and **City**. They don't need internet, only a GPS position once.
</details>

## Trips and fuel

<details>
<summary><b>Trips are missing</b></summary>
<br>

Check that **Record drives** is on. Allow **Runs in background**, and give **Location** the choice **Allow all the time**. A trip starts at 10 km/h, or after about 150 metres.

In version 0.9.6 and older, a head unit with a wrong clock could delete old trips. 0.9.7 never deletes trips.
</details>

<details>
<summary><b>A trip has the wrong time</b></summary>
<br>

The head unit's clock can be wrong after a full power cut, until it corrects itself. From 0.9.7, a trip in progress is corrected along with the clock.
</details>

<details>
<summary><b>No km per litre yet</b></summary>
<br>

It needs two full tanks. Until then, the Last tank card counts the km on this tank.
</details>

<details>
<summary><b>My top speed changed after updating to 0.9.6</b></summary>
<br>

Trips used to show plain GPS speed and Drive showed the speed matched to your dial. Now both use the matched one, so older trips can read a few km/h higher.
</details>

## Look

<details>
<summary><b>The night look comes at the wrong time</b></summary>
<br>

Settings › Theme, and choose **Day** or **Night**.
</details>

---

## Still stuck? Report it

**[Open a report](https://github.com/ibii4466/swift-launcher/issues/new/choose)** (you need a free GitHub account) and include:

1. A photo of **Settings › Head unit info**
2. Your car
3. What you did, and what happened

**Reports are public,** so leave out your home address, number plate and any map of your route. I build this in my free time, so replies can take a while. Please don't send bugs in Instagram DMs, because they get lost there.

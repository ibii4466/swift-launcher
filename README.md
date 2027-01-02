<p align="center">
  <img src="images/banner.png" alt="Swift Launcher, a home screen for Android car head units" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ibii4466/swift-launcher/raw/main/SwiftLauncher.apk"><img src="images/download.png" alt="Download the APK" height="58"></a>
</p>

<p align="center">
  <b>Version 0.9.7 beta</b> &nbsp;·&nbsp; Android 8.0 or newer &nbsp;·&nbsp; 0.3 MB &nbsp;·&nbsp; Free, no ads, no account
</p>

<p align="center">
  <a href="INSTALL.md"><b>Install, step by step</b></a> &nbsp;|&nbsp;
  <a href="GUIDE.md"><b>Guide</b></a> &nbsp;|&nbsp;
  <a href="RELEASE-NOTES.md"><b>What's new</b></a> &nbsp;|&nbsp;
  <a href="TIPS.md"><b>Tips</b></a> &nbsp;|&nbsp;
  <a href="TROUBLESHOOTING.md"><b>Fix a problem</b></a> &nbsp;|&nbsp;
  <a href="https://github.com/ibii4466/swift-launcher/issues/new/choose"><b>Report a bug</b></a>
</p>

---

I wanted a home screen for my own Suzuki Swift that shows what I need while driving, in big, clear cards. So I built one with the help of Claude. It now runs on other head units too.

**New in 0.9.7:** the app **sets itself up** the first time, a choice between **CarPlay and Android Auto**, a big clock in City and Highway when there's no internet, and trips that are safer and ignore GPS jumps while parked. [Everything that changed](RELEASE-NOTES.md)

## Five home screens

<table>
  <tr>
    <td width="50%"><img src="images/glance-classic.png" alt="Glance home screen"><br><b>Glance</b><br>Everyday driving. Everything at a quick look.</td>
    <td width="50%"><img src="images/highway.png" alt="Highway home screen"><br><b>Highway</b><br>Long drives. The biggest speed, and your music.</td>
  </tr>
  <tr>
    <td><img src="images/city-day.png" alt="City home screen by day"><br><b>City</b><br>Traffic and errands. A bigger map, every app one tap away.</td>
    <td><img src="images/sport.png" alt="Sport home screen"><br><b>Sport</b><br>A round speedometer and the 0–100 timer.</td>
  </tr>
  <tr>
    <td><img src="images/glass.png" alt="Glass home screen"><br><b>Glass</b><br>Calm, over a living sky or your own photo.</td>
    <td><img src="images/music-page.png" alt="Music page"><br><b>Music page</b><br>Tap the song. Big buttons, and a wave that moves while it plays.</td>
  </tr>
</table>

*Sample numbers and maps.* Each one has a day and a night look, and all but Glass come in five colours.

## What it does

<table>
  <tr>
    <td width="50%"><img src="images/setup-buttons.png" alt="First-time setup"><br><b>Sets itself up</b> (new)<br>Finds your apps, asks for permissions one at a time and tests the music buttons.</td>
    <td width="50%"><img src="images/setup-look.png" alt="Pick a home screen and a colour"><br><b>Pick your look</b> (new)<br>Five home screens and five colours.</td>
  </tr>
  <tr>
    <td width="50%"><img src="images/test-runs.png" alt="Test runs screen"><br><b>0–100 timer</b><br>Also 60–100, 100–0 braking and 400 m. No start button.</td>
    <td width="50%"><img src="images/fuel-sample.png" alt="Fuel mileage with sample numbers"><br><b>Fuel mileage</b><br>Km per litre and cost, from your fill-ups. <i>Sample numbers.</i></td>
  </tr>
</table>

**Also inside:** a Drive screen with one big dial, trips with route replay on a map, weather and smog, prayer times, next service, your own welcome voice, and app buttons you can change.

## Install

**First time? Follow the [step-by-step guide](INSTALL.md).** It covers every screen and warning you may see. The short version:

1. **Download** [SwiftLauncher.apk](https://github.com/ibii4466/swift-launcher/raw/main/SwiftLauncher.apk) in the head unit's browser, or copy it over on a USB stick.
2. **Open it.** If Android stops you, tap **Settings**, turn on **Allow from this source**, go back and tap **Install**.
3. **Press Home**, choose **Swift Launcher**, then **Always**. You can [switch back](INSTALL.md#go-back-or-remove-it) at any time.
4. **Follow the setup** that opens by itself. It finds your apps and asks for each permission, starting with **Location**.

Set it up while parked. **Updating?** Install the new version over the old one, and your trips stay. Don't uninstall first.

## Will it work on my head unit?

| Head unit | Car | Result |
|---|---|---|
| **HCT / Microntek**, Android 13, 1024×600 | Suzuki Swift GLX | ✅ Works. This is the one I built it on. 0.9.6 runs here |
| **Rockchip "auto_rk_t10"** (sold as Victor), Android 11, 1280×720 | Another car | ✅ 0.9.6 installs, with all permissions<br>⚠️ With wireless CarPlay connected, CarPlay keeps the music buttons and song names |
| **FlyAudio T13**, Android 8.1, 1280×720 | Toyota Yaris | ✅ Tested up to 0.9.5: home screen, CarPlay button, voice and Bluetooth music work<br>⚠️ Speed and trips are untested, because that car's GPS found no satellites |
| **Anything else** on Android 8.0 or newer | | ❔ It should run, but nobody has confirmed it yet |

Tried it on another one? [Tell me how it went](https://github.com/ibii4466/swift-launcher/issues/new/choose), and add a photo of **Settings › Head unit info**.

> **This is a beta. Use it at your own risk.** It's an app, not firmware, so it doesn't change your head unit's system.

## Questions

<details>
<summary><b>Does it add CarPlay?</b></summary>
<br>

No. The first button opens the CarPlay or Android Auto app your head unit already has, such as DiPlay, ZLink or Phone Connect.
</details>

<details>
<summary><b>Android warns me about the file. Is that normal?</b></summary>
<br>

Yes. Android and Play Protect warn about any app that isn't from the Play Store. Only install it if you downloaded it from this page. [What each warning means](INSTALL.md#step-2-install-it)
</details>

<details>
<summary><b>Does the music wave listen to my music?</b></summary>
<br>

No. It only knows whether a song is playing or paused, and you can turn it off.
</details>

<details>
<summary><b>Does it send my trips anywhere?</b></summary>
<br>

No. Trips, routes and fuel logs stay on your head unit. Weather and maps do use the internet and your position. See [privacy](GUIDE.md#13-privacy).
</details>

<details>
<summary><b>My head unit says Android 15. Is that true?</b></summary>
<br>

Maybe not. The Yaris unit says 15 but really runs 8.1. **Settings › Head unit info** shows the version apps really run on.
</details>

<details>
<summary><b>How accurate is the 0–100 timer?</b></summary>
<br>

Expect about ±0.2 to 0.5 seconds, because most head units read GPS about once a second. It's close enough for fun runs, not for records. Only use it where it's safe and legal, such as a track or a closed road.
</details>

<details>
<summary><b>Is the code open source?</b></summary>
<br>

No. This page has the app, the guides and bug reports.
</details>

<details>
<summary><b>How do I remove it?</b></summary>
<br>

Switch back to your old home screen first, then uninstall it like any app. [Steps](INSTALL.md#go-back-or-remove-it)
</details>

---

<p align="center">Made by <a href="https://instagram.com/driven.ibrahim"><b>Driven by Ibrahim</b></a></p>

<p align="center">
  <img src="images/banner.png" alt="Swift Launcher, a home screen for Android car head units" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ibii4466/swift-launcher/raw/main/SwiftLauncher.apk"><img src="images/download.png" alt="Download the APK" height="58"></a>
</p>

<p align="center">
  <b>Version 0.9.5 beta</b> &nbsp;·&nbsp; Android 8.0 or newer &nbsp;·&nbsp; 0.3 MB &nbsp;·&nbsp; Free, no ads, no account
</p>

<p align="center">
  <a href="GUIDE.md"><b>Guide</b></a> &nbsp;|&nbsp;
  <a href="RELEASE-NOTES.md"><b>What's new</b></a> &nbsp;|&nbsp;
  <a href="TIPS.md"><b>Tips</b></a> &nbsp;|&nbsp;
  <a href="TROUBLESHOOTING.md"><b>Fix a problem</b></a> &nbsp;|&nbsp;
  <a href="https://github.com/ibii4466/swift-launcher/issues/new/choose"><b>Report a bug</b></a>
</p>

---

I wanted a home screen for my own Suzuki Swift that shows what I need while driving, in big, clear cards. So I built one with the help of Claude. It now runs on other head units too.

## See it

<table>
  <tr>
    <td width="50%"><img src="images/test-runs.png" alt="Test runs screen"><br><b>0–100 timer</b><br>Also 60–100, 100–0 braking and 400 m. No start button.</td>
    <td width="50%"><img src="images/drive.png" alt="Drive screen"><br><b>Drive screen</b><br>One big dial and the four numbers that matter.</td>
  </tr>
  <tr>
    <td><img src="images/fuel-sample.png" alt="Fuel mileage with sample numbers"><br><b>Fuel mileage</b><br>Km per litre and cost, from your fill-ups. <i>Sample numbers.</i></td>
    <td><img src="images/glass.png" alt="Glass home screen"><br><b>Three home screens</b><br>Glance, Sport and Glass, by day and night.</td>
  </tr>
</table>

**Also inside:** trips with route replay on a map, weather and smog, prayer times, next service, your own welcome voice, and app buttons you can change.

## Install

1. **Download** the APK on the head unit, or copy it over on a USB stick.
2. **Open it** and allow installing from this source if Android asks.
3. **Press Home**, choose **Swift Launcher**, then **Always**. You can switch back at any time.
4. **Open Settings** and tap the label at the top right. It lists what still needs a tap.

Set it up while parked. Updating? Install the new version over the old one, and your trips stay. [Full steps](GUIDE.md#1-install)

## Will it work on my head unit?

| Head unit | Car | Result |
|---|---|---|
| **HCT / Microntek**, Android 13, 1024×600 | Suzuki Swift GLX | ✅ Works. This is the one I built it on |
| **FlyAudio T13**, Android 8.1, 1280×720 | Toyota Yaris | ✅ Home screen, CarPlay button, voice and Bluetooth music work<br>⚠️ Speed and trips are untested, because that car's GPS found no satellites |
| **Anything else** on Android 8.0 or newer | | ❔ It should run, but nobody has confirmed it yet |

Tried it on another one? [Tell me how it went](https://github.com/ibii4466/swift-launcher/issues/new/choose), and add a photo of **Settings › Head unit info**.

> **This is a beta. Use it at your own risk.** It's an app, not firmware, so it doesn't change your head unit's system.

## Questions

<details>
<summary><b>Does it add CarPlay?</b></summary>
<br>

No. The CarPlay button opens the CarPlay app your head unit already has, such as DiPlay, ZLink or Phone Connect.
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

Switch back to your old home screen first, then uninstall it like any app. [Steps](GUIDE.md#14-go-back-or-uninstall)
</details>

---

<p align="center">Made by <a href="https://instagram.com/driven.ibrahim"><b>Driven by Ibrahim</b></a></p>

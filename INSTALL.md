# Install Swift Launcher, step by step

For version 0.9.7 beta. Never installed an app from outside the Play Store? Start at the top and do one step at a time. It takes about 10 minutes, parked.

**Jump to:** [Before you start](#before-you-start) · [1. Get the file](#step-1-get-the-file-onto-the-head-unit) · [2. Install it](#step-2-install-it) · [3. Make it your home screen](#step-3-make-it-your-home-screen) · [4. Let it set itself up](#step-4-let-it-set-itself-up) · [5. Check that it works](#step-5-check-that-it-works) · [Update](#update-an-older-version) · [Problems](#if-something-goes-wrong) · [Remove it](#go-back-or-remove-it)

---

## Before you start

**Will it run?** You need:

- [ ] A car head unit that **runs Android itself** and lets you install apps. If yours only shows Android Auto or CarPlay from a phone, this app can't be installed on it.
- [ ] **Android 8.0 or newer.** Look in the head unit's Settings, under About or System. Some head units show a higher number than they really run. If it's too old, the install simply stops, and nothing changes.
- [ ] One of these: internet on the head unit (Wi-Fi or your phone's hotspot), **or** a USB stick.

**Good to know**
- It's an app, not firmware. Your head unit's own home screen stays, and you can [switch back](#go-back-or-remove-it) at any time.
- It's free. There's no account and no ads.
- It's a beta, so use it at your own risk.

**Do this parked, with the engine on,** so the head unit doesn't switch off halfway.

---

## Step 1: Get the file onto the head unit

The file is called **SwiftLauncher.apk** (0.3 MB). An APK is an Android app in one file. Only download it from this page.

**Pick one way:**

<details open>
<summary><b>Way A: straight on the head unit</b> (easiest, needs internet)</summary>
<br>

1. Connect the head unit to Wi-Fi. No Wi-Fi in the car? Turn on the hotspot on your phone, then choose it in the head unit's Wi-Fi settings.
2. Open the browser on the head unit, such as Chrome.
3. Type this address: **github.com/ibii4466/swift-launcher**
4. Tap **Download** near the top of the page.
5. If the browser says the file might be harmful, tap **Download anyway** or **Keep**. It says this for every APK that isn't from the Play Store.
6. When it's done, tap **Open** at the bottom, or find the file in **Downloads**.
</details>

<details>
<summary><b>Way B: with a USB stick</b> (no internet needed in the car)</summary>
<br>

1. On a computer, open **github.com/ibii4466/swift-launcher** and click **Download**.
2. Copy **SwiftLauncher.apk** to a USB stick. Don't put it inside a folder, so it's easy to find.
3. If the head unit can't read the stick, format it as **FAT32** first. **Formatting erases everything on the stick,** so copy off anything you need.
4. Eject the stick from the computer and plug it into the car's USB port. Some cars have a port that only charges, so try another one if nothing happens.
5. On the head unit, open the file manager. It may be called **File Manager**, **Files**, **Explorer** or **APK Installer**.
6. Open the USB stick and tap **SwiftLauncher.apk**.
</details>

---

## Step 2: Install it

1. **Tap the file.**
2. **"For your security…" or "can't install unknown apps"?** This is normal the first time.
   - Tap **Settings** in that message.
   - Turn on **Allow from this source**.
   - Press **Back** and tap **Install**.
   - Older Android versions call the setting **Unknown sources**.
3. **Play Protect warning?** Google hasn't seen this app before, because it isn't in the Play Store. If you downloaded it from this page and want to go on, tap **More details**, then **Install anyway**.
4. Wait for **App installed**. Tap **Done**, not Open.

You can turn **Allow from this source** off again afterwards.

---

## Step 3: Make it your home screen

1. Press the **Home** button.
2. Android asks which home app to use. Choose **Swift Launcher**, then **Always**.

**It didn't ask?** Open **Swift Launcher** from your list of apps. Then go to **Settings › Home screen › Stock home screen › Open** and choose Swift Launcher there.

The setup opens by itself the first time. That's step 4. Afterwards you'll see your home screen, **Glance** unless you pick another:

<img src="images/glance-classic.png" alt="Glance, the first home screen you see" width="80%">

*Sample numbers. Your screen may show a clock instead of weather and the map at first. That's normal.*

---

## Step 4: Let it set itself up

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

**Skipped something?** Open **Settings › Check my setup** any time. Tap the line that needs it.

<details>
<summary><b>What each permission is for, and what to tap</b></summary>
<br>

1. Tap **Settings** on the home screen.
2. Look at the label at the **top right**. It says **All good on this head unit**, or how many things there are to check. Tap it.

   <img src="images/settings.png" alt="Settings, with the label at the top right" width="80%">

3. Go down the list and tap the button on each line that isn't green:

| Line | Why it's needed | What to do |
|---|---|---|
| **Location** | Speed, trips, test runs, weather, prayer times | Tap **Allow**. If Android gives a choice, pick **Allow all the time** and **Precise**, so trips record behind maps and music too |
| **Home screen** | Opens Swift Launcher when you press Home | Tap **Set** |
| **Runs in background** | Records your drive while you use maps or music | Tap **Allow** |
| **Comes back on start** | Brings the home screen back when the car starts | Tap **Allow**, then turn it on for Swift Launcher |
| **Song names** | Shows the song that's playing. Most head units need it for the music buttons too | Tap **Allow**, then turn it on for Swift Launcher |
| **Voice** | The welcome message | Tap **Get it** and install **Speech Services by Google** (free) |
| **Ignition signal**, **Headlights** | Knowing when the car starts and when it's dark | Nothing to tap. A backup is used if your head unit doesn't send them |

- **Not on this head unit** means Android doesn't offer it there. Skip that line.
- **"Restricted setting" when you allow Song names?** Android 13 and newer can do this for apps from outside the Play Store. Open Android settings › **Apps** › **Swift Launcher**, tap the **three dots** at the top right, then **Allow restricted settings**. Go back and try again.
</details>

---

## Step 5: Check that it works

- [ ] **GPS:** park under open sky and wait for a green **GPS ●** at the top. The first time can take a few minutes. Still **GPS …**? Tap it to run the GPS check.
- [ ] **Speed:** shows **0** when parked. **--** means there's no GPS yet.
- [ ] **CarPlay button:** opens your CarPlay app. If it opens the wrong one, hold the button and pick another. The app doesn't add CarPlay, it opens the one you already have.
- [ ] **Music:** play a song and try the buttons. The dots behind them move while it plays. If they do nothing while CarPlay or Android Auto is connected, your head unit keeps the controls there. Use that button for your songs.
- [ ] **Trips:** a trip starts at 10 km/h, or after about 150 metres. After your first drive, tap the speed to see it.

**Now make it yours:** in **Settings › Home screen**, choose one of the five layouts and a colour. [See them all](GUIDE.md#3-the-home-screens)

---

## Update an older version

1. Get the new file the same way as in [step 1](#step-1-get-the-file-onto-the-head-unit).
2. Tap it and choose **Update** or **Install**.
3. Press **Home**. The version number is at the bottom of Settings.

**Don't uninstall the old version first.** Installing over it keeps your trips, fuel log and best times. Uninstalling deletes them.

---

## If something goes wrong

| What you see | What to do |
|---|---|
| **App not installed** | The file may be cut short, so download it again. Also check that there's free space |
| **There was a problem parsing the package** | The head unit runs Android older than 8.0, or the download is broken. Download it again. If it still fails, the head unit is too old |
| Tapping the file does nothing | Open it from the file manager, not from the browser |
| The file ends in **.zip** or **.txt** | Rename it to **SwiftLauncher.apk**, or download it again |
| **Allow from this source** can't be turned on | The maker has blocked installing apps. Ask the seller |
| The USB stick doesn't show up | Try another port, or a FAT32 stick |
| Home still opens the old screen | Swift Launcher › Settings › Home screen › Stock home screen › **Open**, then choose Swift Launcher |
| Something else | [Fix a problem](TROUBLESHOOTING.md), or [report it](https://github.com/ibii4466/swift-launcher/issues/new/choose) with a photo of **Settings › Head unit info** |

---

## Go back or remove it

**Go back to your old home screen:** Settings › Home screen › Stock home screen › **Open**, then choose your head unit's own launcher.

**Remove it:** first go back to the old home screen as above. Then open Android settings › Apps › Swift Launcher › **Uninstall**. This deletes your trips, fuel log and best times.

---

<details>
<summary><b>For careful people: check the file</b></summary>
<br>

SHA-256 of SwiftLauncher.apk, version 0.9.7:

```
cf9f03b5fffd44e35bea52fd7b59b61247887695c94ef2409c770eda30370382
```

On Windows: `certutil -hashfile SwiftLauncher.apk SHA256`
</details>

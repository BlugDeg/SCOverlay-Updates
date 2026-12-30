<p align="center">
<!-- Readme Links -->
<a href="README.md"><img src="../assets/badges/readme-555.svg" alt="Readme"></a><!--
--><a href="README.md"><img src="../assets/badges/en-555.svg" alt="English"></a><!--
--><a href="README.de.md"><img src="../assets/badges/de-555.svg" alt="Deutsch"></a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<!-- Manual Links -->
<a href="MANUAL.md"><img src="../assets/badges/manual-007bff.svg" alt="Manual"></a><!--
--><a href="MANUAL.md"><img src="../assets/badges/en-ff6f00.svg" alt="English"></a><!--
--><a href="MANUAL.de.md"><img src="../assets/badges/de-555.svg" alt="Deutsch"></a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<!-- Developer/SDK Links -->
<a href="SDK_MANUAL.md"><img src="../assets/badges/developer-555.svg" alt="Developer"></a><!--
--><a href="SDK_MANUAL.md"><img src="../assets/badges/en-555.svg" alt="English"></a><!--
--><a href="SDK_MANUAL.de.md"><img src="../assets/badges/de-555.svg" alt="Deutsch"></a>
</p>

<h1 align="center">SCOverlay User Manual</h1>

<p align="center">
  <strong>Installing, configuring and using SCOverlay and its addons.</strong>
  <br>
  Written for SCOverlay 0.1.
</p>

---

## Contents

1. [Install and first start](#1-install-and-first-start)
2. [Coming from an older version](#2-coming-from-an-older-version)
3. [The launcher](#3-the-launcher)
4. [The overlay](#4-the-overlay)
5. [Adding and managing addons](#5-adding-and-managing-addons)
6. [Live data from the game](#6-live-data-from-the-game)
7. [The addons](#7-the-addons)
8. [Updates](#8-updates)
9. [When something does not work](#9-when-something-does-not-work)

---

## 1. Install and first start

1. Download the installer: **https://scoverlay.com/download/core**
2. Run it. Windows warns you because it is not signed: *More info → Run anyway*. If you want to check the file first, the steps are in [Security and privacy](../SECURITY.md).
3. Start SCOverlay. The first time, a **tour** shows what there is. It takes about a minute. You choose the language on the first page and your addons on the last one.
4. If SCOverlay does not find the Star Citizen folder, the overview says "Game folder missing". Click **Set game folder** and choose the folder `LIVE`. Some addons need it to read your game.

You can open the tour again at any time under **Settings → Help**.

## 2. Coming from an older version

A lot is new in 0.1, and **your previous addons are gone on purpose**. Everyone starts fresh and adds the ones they want.

- In the tour, **Select the ones I had** picks everything you had before.
- Your settings, hotkeys and data stay. They come back with the addon.
- Nothing was deleted. The old addons are in `%appdata%\SCOverlay\addons-vorher`. Your own sheets from QuickSheets are carried over when you add it.
- Addons that did not come from the Gallery stay installed.
- The settings are no longer in the overlay but in the launcher.

## 3. The launcher

<p align="center"><img src="../assets/manual/overview-en.png" alt="Overview in the launcher" width="720"></p>

The launcher opens when you start SCOverlay. When you close it, SCOverlay keeps running. You then find it through the icon next to the clock or the **Launcher** button in the overlay.

| Page | What you find there |
|---|---|
| **Overview** | What is ready and what is missing, with a button next to it. Also questions and notes from addons, updates, important hotkeys |
| **My addons** | Switch on and off, set up (gear), remove |
| **Gallery** | New addons |
| **News** | What changed |
| **Language & info** | XP, blueprints and component details in the texts of the game |
| **Game setup** | Game folder, RSI Launcher, live data, restore your in-game key bindings, delete old shaders |
| **Hotkeys** | All hotkeys at a glance |
| **Backup** | Save settings and addon data to one file and restore them. Passwords are left out |
| **Settings** | Look, language and start of SCOverlay |

At the bottom left, **RSI Launcher** starts the launcher of Star Citizen.

<kbd>Ctrl</kbd> + <kbd>K</kbd> searches addons, settings and hotkeys.

### Settings

<p align="center"><img src="../assets/manual/settings-en.png" alt="Settings in the launcher" width="720"></p>

- **Overlay:** colours, size of the bar and the windows. **Show overlay** brings the real overlay to the front, so you see what happens while you adjust it.
- **SCOverlay:** language, start with Windows, what opens on start, speaker for sounds.
- **Help:** tour, report a problem, log, data folder, exit SCOverlay.

Everything applies immediately. Game folder and live data (see [section 6](#6-live-data-from-the-game)) are under **Game setup**.

## 4. The overlay

<p align="center"><img src="../assets/manual/overlay-en.jpg" alt="The overlay with bar, ExecTimer and Omnia" width="900"></p>
<p align="center"><em>Shown here without the game on an empty background.</em></p>

- **<kbd>Shift</kbd> + <kbd>F10</kbd>** opens and closes it. You change the hotkey under **Hotkeys**.
- **The bar at the bottom:** one click opens an addon, another click closes it. Gallery, Hotkeys, Launcher and Close are on the right.
- **Windows** open at the edge. You can move them, they stay where you put them.
- **At the top** is the clock, with live data also your place and ship.
- **The hotkey does not work in the game?** Switch on the Scroll Lock key under **Hotkeys**. Then pressing <kbd>Scroll Lock</kbd> twice opens the overlay.

## 5. Adding and managing addons

<p align="center"><img src="../assets/manual/gallery-en.png" alt="The Gallery" width="720"></p>

- **Add:** click **Install** in the **Gallery**. All addons are free.
- **Switch off:** use the switch under **My addons**. The addon stays installed.
- **Set up:** click the gear under **My addons**. You also change the addon's hotkeys there.
- **Remove:** click the bin under **My addons**.
- **From a file:** click **Install from file** under **My addons**. Only use files from people you trust: an addon can do everything on your PC that SCOverlay can.

If a change needs a restart of SCOverlay, the launcher says so and offers **Restart now**.

## 6. Live data from the game

Since Alpha 5.0, Star Citizen can share data with programs on your PC. Addons then know your place, your ship, your balance and the mission you track. **This is optional.** Flight Log, Life Signs, Ship Voices and Cinematic Arrival need it, all others work without it.

1. In SCOverlay, open **Game setup → Connect to the game → Set up**. The guide is there.
2. In the game, open the options, tab **"Comms, FOIP, VR & Head Tracking"**.
3. Set **Local Services Access** to **Local Only** and **Game Telemetry** to **Yes**.
4. Leave **Game Telemetry Actions** off. SCOverlay only reads.
5. Copy the **Game Telemetry Passphrase** into the field in SCOverlay, click **Check** and then **Save**.

This is **not** the password of your RSI account. Never enter that one. If you press **Regenerate** in the game, a new passphrase applies. SCOverlay tells you, and you enter the new one.

The data stays on your PC. Details: [Security and privacy](../SECURITY.md).

## 7. The addons

These are the default hotkeys. You change them with the gear of the addon.

| Addon | What it does | Hotkey |
|---|---|---|
| **Omnia** | One search box for all of Star Citizen: places, ships, goods, gear, blueprints, missions and prices. Works offline too. If you like, ask with a key or "Hey Omnia" and have the answer read to you; to switch it on and for the guide: launcher, *My addons*, gear next to Omnia. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>L</kbd>, <kbd>Shift</kbd> + <kbd>F5</kbd>, ask: <kbd>Shift</kbd> + <kbd>F6</kbd> |
| **OreScout** | Which ore is found where, and what the number on your scanner means. Marked ores in a small in-game display. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> |
| **Workbench** | All blueprints: what you need, what you get back when dismantling, which ones you own. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> |
| **ExecTimer** | When the Executive Hangar in Pyro is open and for how long, with an alert beforehand. | from the bar |
| **RepTracker** | Measures the reputation bar on the screen and shows how many missions are missing for the next rank. | <kbd>Shift</kbd> + <kbd>PageUp</kbd> |
| **CitizenHauler** | Trade routes for your cargo space and your money, from buying to selling. Prices from UEXCorp. | <kbd>Shift</kbd> + <kbd>F9</kbd> |
| **Grid Planner (new)** | Where every box goes in your cargo hold, sorted by stop. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>K</kbd> |
| **Ship Workshop (new)** | Compares weapons, shields and drives for your ship and shows what an upgrade costs. | from the bar |
| **Cinematic Arrival (new)** | Shows the name big like in a movie when you arrive at a station or in a city, with a melody. Needs the live data. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>A</kbd> |
| **Ship Voices (new)** | Gives each ship its own voice that warns you. 20 personalities. Needs the live data. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>V</kbd> |
| **Flight Log (new)** | Keeps a record of your session: earnings, ships, places and missions. Needs the live data. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> |
| **Crew Split (new)** | Splits your group's earnings and tells you who sends how much to whom. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>U</kbd> |
| **Ready Timer (new)** | Tells you when crafting, ship or refinery are done. You type in the remaining time. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>T</kbd> |
| **Life Signs (new)** | Warns you before oxygen, health, temperature, drink or food run low. Needs the live data. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> |
| **QuickSheets** | Your own maps and guides over the game, sorted like a card index. | from the bar |
| **OrgaStorage** | Shared tables for your organisation. Needs an account on the website, where the tables are stored. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> |
| **Wingman** | Accepts missions your party shares. Presses a key in the game to do so. | <kbd>Shift</kbd> + <kbd>Ü</kbd> |
| **MouseMover** | Warns you when you have been idle for too long, then moves the mouse. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>M</kbd> |
| **BetterPicture** | Take pictures in the game and edit them right away. | <kbd>Shift</kbd> + <kbd>F12</kbd> |

<kbd>Shift</kbd> + <kbd>Ü</kbd> is the key to the right of <kbd>P</kbd> on a German keyboard. On other keyboards, choose your own hotkey for Wingman.

### Good to know

- **QuickSheets:** put your own pictures (`.png`, `.jpg`) into the folder for sheets, one click in the addon opens it. Each subfolder becomes a tab. If a picture is named like a place, for example `Lorville.png`, it comes first there with live data.
- **ExecTimer:** the cycle shifts with patches and server restarts. The addon syncs it over the internet.
- **OrgaStorage:** connect the addon once with your account on the website. You enter the code at https://scoverlay.com/verbinden.
- **Workbench:** it reads which blueprints you own from the game log on your PC, so the list may be incomplete.
- **Ready Timer:** the game does not tell when something is done. You type in the time from the terminal, for example "2h 15m".
- **Wingman and MouseMover:** both send input. Cloud Imperium Games may regard that as forbidden automation. Whether you use them is up to you. Wingman is switched off after every start.

## 8. Updates

- New versions show up in the **Overview**. Click **Install all**, SCOverlay restarts afterwards.
- While you play there is only a short notice. Nothing is installed in the middle of the game.
- Every download is checked against its checksum (SHA-256). If it does not match, it is deleted.
- Hotkeys, language and game folder are kept during an update.

## 9. When something does not work

**Windows or my antivirus warns me.**
SCOverlay is not signed, so Windows warns on every new version. You can check that the file really comes from the website: [Security and privacy](../SECURITY.md) shows how. It also explains why SCOverlay listens to keys.

**The hotkey does nothing in the game.**
Switch on the Scroll Lock key under **Hotkeys** and press <kbd>Scroll Lock</kbd> twice. Also check whether the game uses the same key.

**My addons are gone.**
When moving to 0.1 this is on purpose, see [section 2](#2-coming-from-an-older-version). Later: an addon that does not start is listed in the overview. Remove it and add it again from the Gallery.

**I play on the PTU or moved the game.**
**Game setup → Star Citizen folder → Change.**

**No live data arrives.**
**Game setup → Read live data** says why.

**My in-game keys are gone after a patch.**
The launcher notices and asks. A click on **Restore** writes your last bindings back; Star Citizen has to be closed for that.

**Where is my data?**
**Settings → Data folder → Open.** It is `%appdata%\SCOverlay`.

**I need help.**
Report it on GitHub: **https://github.com/BlugDeg/SCOverlay-Updates/issues**. German is welcome too. First switch on the log under **Settings → Help**, repeat the problem and attach the matching lines from `debug.log`. Remove anything private. Without a GitHub account: [Discord](https://discord.com/invite/fAqJaKkaUV).

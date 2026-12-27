<p align="center">
  <!-- Readme Links -->
  <a href="README.md"><img src="https://img.shields.io/badge/Readme-007bff?style=for-the-badge" alt="Readme"></a><!--
  --><a href="README.md"><img src="https://img.shields.io/badge/EN-ff6f00?style=for-the-badge" alt="English"></a><!--
  --><a href="README.de.md"><img src="https://img.shields.io/badge/DE-555?style=for-the-badge" alt="Deutsch"></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <!-- Manual Links -->
  <a href="MANUAL.md"><img src="https://img.shields.io/badge/Manual-555?style=for-the-badge" alt="Manual"></a><!--
  --><a href="MANUAL.md"><img src="https://img.shields.io/badge/EN-555?style=for-the-badge" alt="English"></a><!--
  --><a href="MANUAL.de.md"><img src="https://img.shields.io/badge/DE-555?style=for-the-badge" alt="Deutsch"></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <!-- Developer/SDK Links -->
  <a href="SDK_MANUAL.md"><img src="https://img.shields.io/badge/Developer-555?style=for-the-badge" alt="Developer"></a><!--
  --><a href="SDK_MANUAL.md"><img src="https://img.shields.io/badge/EN-555?style=for-the-badge" alt="English"></a><!--
  --><a href="SDK_MANUAL.de.md"><img src="https://img.shields.io/badge/DE-555?style=for-the-badge" alt="Deutsch"></a>
</p>

<!-- Header: Logo, Title, and Tagline -->
<p align="center">
  <svg width="150" height="150" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
    <path d="M12 21C16.9706 21 21 16.9706 21 12C21 7.02944 16.9706 3 12 3C7.02944 3 3 7.02944 3 12C3 16.9706 7.02944 21 12 21Z" stroke="#4a90e2" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" opacity="0.4"/>
    <path d="M12 17V12" stroke="#4a90e2" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M12 3C12 3 15 6 15 9C15 12 12 17 12 17" stroke="#4a90e2" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M12 3C12 3 9 6 9 9C9 12 12 17 12 17" stroke="#4a90e2" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  </svg>
</p>

<h1 align="center">SCOverlay</h1>

<p align="center">
  <strong>Your modular cockpit assistant for Star Citizen.</strong>
  <br>
  A free, lightweight in-game overlay that you extend with addons.
</p>

<!-- Badges -->
<p align="center">
  <a href="https://scoverlay.it-en.ch/"><img src="https://img.shields.io/badge/Website-scoverlay.it--en.ch-007bff" alt="Website"></a>
  <a href="https://scoverlay.it-en.ch/download/core"><img src="https://img.shields.io/badge/Download-latest%20installer-brightgreen" alt="Download"></a>
  <a href="https://scoverlay.it-en.ch/donate"><img src="https://img.shields.io/badge/Donate-support%20the%20project-orange" alt="Donate"></a>
  <a href="../SECURITY.md"><img src="https://img.shields.io/badge/Security-what%20it%20does%20on%20your%20PC-555" alt="Security"></a>
  <a href="../LICENSE.md"><img src="https://img.shields.io/badge/License-free%20of%20charge-555" alt="License"></a>
</p>

---

## What is SCOverlay?

SCOverlay is a small Windows program for Star Citizen. It has two parts:

- **The launcher** on your desktop: add addons, updates, news and all settings.
- **The overlay** in the game: <kbd>Shift</kbd> + <kbd>F10</kbd> shows a bar with your addons at the bottom. They open at the edge, the middle of the screen stays free.

<p align="center"><img src="../assets/manual/overlay-en.jpg" alt="The overlay: bar at the bottom, ExecTimer at the top, Omnia on the right" width="900"></p>
<p align="center"><em>The overlay, shown here without the game on an empty background.</em></p>

Everything you use is an **addon**. You choose the ones you want.

## Free, funded by donations

SCOverlay and all addons are free. There is no licence key and no subscription, and you do not need an account (exception: OrgaStorage). If SCOverlay is useful to you, you can make a voluntary donation: **https://scoverlay.it-en.ch/donate**

## What it can do

- **16 addons** in the Gallery, added with one click.
- **Live data from the game**, if you like: addons then know your place, ship and balance. You switch it on yourself, and the data stays on your PC. SCOverlay only reads.
- **Updates** for SCOverlay and every addon. Every download is checked against its checksum (SHA-256) before it is installed.
- **Hotkeys** that work in the game and can be changed.
- **English and German.**
- **Documented:** what the program reads, writes and sends on your PC is written down in [Security and privacy](../SECURITY.md).

<p align="center"><img src="../assets/manual/overview-en.png" alt="The launcher with the overview" width="720"></p>

## Download and install

1. **Download the installer:** https://scoverlay.it-en.ch/download/core
   The website is the source of truth. The releases on this GitHub page are old.
2. **Run the file.** Windows warns you because it is not signed. Choose *More info → Run anyway*. Why that is and how to check the file first is explained in [Security and privacy](../SECURITY.md).
3. **Start SCOverlay.** A short tour shows you everything. At the end you choose your addons.
4. **Launch Star Citizen** and press <kbd>Shift</kbd> + <kbd>F10</kbd>.

**Coming from an older version?** With 0.1 your addons are gone on purpose, everyone starts fresh. Your settings and data stay and come back with the addon.

More in the [user manual](MANUAL.md).

## Addons

You find all of them in the Gallery in the launcher and on the [website](https://scoverlay.it-en.ch/gallery).

| Addon | What it does |
|---|---|
| **Omnia** | One search box for all of Star Citizen: places, ships, goods, gear, blueprints, missions and prices. Works offline too. |
| **OreScout** | Which ore is found where, and what the number on your scanner means. Marked ores in a small in-game display. |
| **Workbench** | All blueprints: what you need, what you get back when dismantling, which ones you own. |
| **ExecTimer** | When the Executive Hangar in Pyro is open and for how long, with an alert beforehand. |
| **RepTracker** | Measures the reputation bar on the screen and shows how many missions are missing for the next rank. |
| **CitizenHauler** | Trade routes for your cargo space and your money, from buying to selling. Prices from UEXCorp. |
| **Grid-Planer / Grid Planner (new)** | Where every box goes in your cargo hold, sorted by stop. |
| **Flugbuch / Flight Log (new)** | Keeps a record of your session: earnings, ships, places and missions. Needs the live data. |
| **Crew-Kasse / Crew Split (new)** | Splits your group's earnings and tells you who sends how much to whom. |
| **Abholbereit / Ready Timer (new)** | Tells you when crafting, ship or refinery are done. You type in the remaining time. |
| **Lebenszeichen / Life Signs (new)** | Warns you before oxygen, health, temperature, drink or food run low. Needs the live data. |
| **QuickSheets** | Your own maps and guides over the game, sorted like a card index. |
| **OrgaStorage** | Shared tables for your organisation. Needs an account on the website, where the tables are stored. |
| **Wingman** | Accepts missions your party shares. Presses a key in the game to do so. |
| **MouseMover** | Warns you when you have been idle for too long, then moves the mouse. |
| **BetterPicture** | Take pictures in the game and edit them right away. |

SCOverlay is an independent fan project. Roberts Space Industries and Cloud Imperium Games neither support nor endorse it. Wingman and MouseMover send input. Cloud Imperium Games may regard that as forbidden automation, whether you use them is up to you.

## Security and trust

The core is closed source. So that you do not have to take that on faith, [SECURITY.md](../SECURITY.md) lists exactly which hosts the application contacts, which files it writes, what its input listener does and how the addon trust model works, in a form you can verify with a firewall or Process Monitor. It also states plainly what is not there: no code signing, no independent audit, no addon sandbox.

## Documentation

- [User manual](MANUAL.md) (English) · [Benutzerhandbuch](MANUAL.de.md) (Deutsch)
- [SDK manual](SDK_MANUAL.md) for addon developers (English) · [SDK-Handbuch](SDK_MANUAL.de.md) (Deutsch)
- [Security and privacy](../SECURITY.md) (English) · [Sicherheit und Datenschutz](../SECURITY.de.md) (Deutsch)
- [Patch notes](https://scoverlay.it-en.ch/patchnotes) on the website

## Get involved

- **Found a bug or have an idea?** Open an [issue](https://github.com/BlugDeg/SCOverlay-Updates/issues). German is as welcome as English.
- **Want to build an addon?** The [SDK manual](SDK_MANUAL.md) takes you from an empty project to a working addon in a few minutes. An addon is your work and stays yours.

## License

SCOverlay is free of charge under a proprietary licence: use it freely, do not redistribute or modify the application itself. Addons you write belong to you. Full text in [LICENSE.md](../LICENSE.md).

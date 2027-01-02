# Security and Privacy

*Last reviewed: 1 January 2027, against SCOverlay 0.1.3.0. Deutsche Fassung: [SECURITY.de.md](SECURITY.de.md).*

SCOverlay is a free, donation-funded desktop overlay for Star Citizen, written by one person. Its core is closed source. This document is meant for people who, quite reasonably, want to know what a closed-source program does on their machine before they run it. Everything below is stated so that you can **verify it yourself** with a firewall log, Process Monitor or Wireshark; nothing here asks you to take my word for it.

It also says plainly what SCOverlay does **not** offer. I would rather you read an honest "no" here than discover it later.

SCOverlay is an independent fan project. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games.

## 1. What is and isn't in place

| Question | Answer |
|---|---|
| Is the installer or the executable code-signed? | **No.** Windows SmartScreen will warn on first launch. See section 2 for how to verify a download instead. |
| Are release hashes published? | **Yes.** Every release of the core and of every add-on is published with its SHA-256 through the update API, and the client verifies that hash before it extracts anything. |
| Does SCOverlay send usage data, crash reports or analytics? | **No.** The application sends no usage data, no identifiers and no hardware information. When it asks for updates and news, however, the server sees and logs the IP address; see section 2. |
| Does SCOverlay read live data from the game? | **Only if you turn it on.** It stays on your PC. See section 4. |
| Can an add-on send something I enter to the internet? | **Three can, all only when you use them for that:** OrgaStorage (shared tables), CitizenHauler (price reports to UEXCorp, cargo contracts to our website) and Workbench (blueprints to our website). See section 6. |
| Is an account required? | **No.** OrgaStorage can be paired with a website account, and price reports in CitizenHauler need an account at UEXCorp. To send cargo contracts or blueprints you sign in with your SCOverlay account. All of this is optional. |
| Has the code been independently audited? | **No**, and there are no plans for one. A donation-funded hobby project cannot pay for it. |
| Are add-ons sandboxed or permission-gated? | **No.** See section 5. This is the most important limitation in this document. |

## 2. Downloads and updates

**Where files come from.** The website `scoverlay.com` is the control plane. If it does not answer, the application asks at the previous address `scoverlay.it-en.ch`; both point to the same server. When the application checks for updates it asks `https://scoverlay.com/api/updates` (all products in one request) or `https://scoverlay.com/api/updates/<product>`. The answer contains the version, the file size, the **SHA-256** of the file and a short-lived download link on `release-assets.githubusercontent.com`. The actual binaries are stored as GitHub release assets in private repositories; the website fetches a fresh signed link per request, so the client never holds any GitHub credential.

**How the client verifies.** The downloaded file is hashed and compared to the SHA-256 from the API answer. On a mismatch the file is deleted and the update aborted. This protects against a corrupted or altered download. It does **not** protect against a compromised website that lies about both the file and the hash, and it says nothing about what the software does.

**Verify a download yourself.** The hash is public, so you can check it independently of the app:

```powershell
# 1. Ask the API what it currently publishes (version, sha256)
Invoke-RestMethod https://scoverlay.com/api/updates/core | Select-Object version, @{n='sha256';e={$_.asset.sha256}}

# 2. Hash the file you downloaded and compare
Get-FileHash .\SCOverlay-Setup-0.1.0.0.exe -Algorithm SHA256
```

Replace `core` with an add-on's product key (for example `wingman`, `orescout`, `omnia`) to check an add-on package.

**When the app talks to the server.** At start (update check, then the broadcast message check), afterwards every two hours for updates and once a minute for the broadcast message (a tiny request with an ETag, answered with "nothing new" almost every time), and whenever the launcher, the Gallery or an add-on needs the list of add-ons. If you open the donation page in the launcher, it loads the names of the donors. If you have chosen "English" or "Deutsch" under *Language & info*, it checks for new texts and mission values at start and every six hours (section 3). Everything is plain HTTPS `GET`; the core never sends a `POST`. **A download only starts after you trigger or confirm it.** Updates found while you are playing are only announced.

**What a server sees.** As with any website, the other side sees your IP address and the time of the request. The core adds only the name of the program part (for example `SCOverlay-Updater/2.0`), no identifier of you or your PC. Both addresses sit behind Cloudflare, which passes the requests on.

**What is stored of that.** My server logs every request: time, IP address, requested address and name of the program part. The log is overwritten after about five weeks. Because SCOverlay asks for the broadcast message every minute, the log could show when it was running on an internet connection. If you load details in Omnia, it also shows which entry it was. I use the log to find errors, fend off abuse and count how many people use SCOverlay. So that each connection is counted only once, the server turns the IP address into a check value using a random key. Both are deleted at the end of the day, week and month. Only the totals remain. I do not build profiles of individual people. For visits to the website with a browser, see the page [Legal](https://scoverlay.it-en.ch/legal).

**The big update to 0.1.0.0.** On its first start, this version sets your existing Gallery add-ons aside once, in `%AppData%\SCOverlay\addons-vorher\`. You then choose which ones you want back. Your settings and data are kept.

## 3. What the application does on your system

Verified against the source of 0.1.3.0. If you find behaviour that is not listed here, that is a bug in either the software or this document and I want to know about it.

### Network

| Host | Purpose | When |
|---|---|---|
| `scoverlay.com`, or `scoverlay.it-en.ch` if the first does not answer | Update check, gallery listing, broadcast message, names of the donors, mission values for the game texts | See section 2 |
| `release-assets.githubusercontent.com` | The actual download of an update or add-on package | Only after you trigger or confirm an install |
| `raw.githubusercontent.com` | Thumbnails of the add-ons | When the Gallery, launcher or tour shows an image that is not on your PC yet |
| `raw.githubusercontent.com` | The German translation of the game by SC Deutsch | Only if you choose "Deutsch" under *Language & info*, then at start and every six hours |
| `127.0.0.1:2942` (your own PC) | Live data from the running Star Citizen | Only if you turn it on; see section 4 |

That is the complete list for the core. What individual add-ons contact is listed in section 6. Links that open in your browser (donations at `donate.stripe.com`, GitHub) are not connections the application makes itself. Versions before 0.0.4.0 contacted GitHub's API directly for their update check; current versions do not.

### Files and registry

| Location | Content |
|---|---|
| `%AppData%\SCOverlay\settings.json` | All settings, including hotkeys and add-on settings stored through the host API. **Plain text.** Next to it the previous version (`.alt`) and, if the file was ever damaged, that one as `.defekt-…`. |
| `%AppData%\SCOverlay\telemetrie.dat` | The passphrase for the game's live data, DPAPI-encrypted under your Windows user. It is not your RSI account password. |
| `%AppData%\SCOverlay\debug.log` | Diagnostic log, **only if you turn it on**. It records events and the **names** of hotkeys that fired, never raw keystrokes. The core writes no live data into it. |
| `%AppData%\SCOverlay\log\` | Update log. CitizenHauler keeps a log of its requests here, which is deleted after 7 days. |
| `%AppData%\SCOverlay\addons\<AddonName>\` | Installed add-ons, one folder each. |
| `%AppData%\SCOverlay\addons-vorher\` | Add-ons set aside by the big update. You can delete the folder once you no longer need them. |
| `%AppData%\SCOverlay\AddonData\` and folders named after an add-on | Data of individual add-ons; see section 6. |
| `%AppData%\SCOverlay\Resources\` | Sounds, icons and fonts of the program. |
| `%AppData%\SCOverlay\spieltexte\` | Only with the game texts set up: the downloaded texts and mission values, your choices, a backup of the previous game texts, and which blueprints you own according to your game logs. |
| `%AppData%\SCOverlay\spieltasten\` | Up to 20 copies of your in-game key bindings, so you can restore them after a patch. |
| `%AppData%\SCOverlay\spielprofil\` | Copies of key bindings, settings, saved control profiles and characters from the game, at most ten earlier states. Without the live data password. |
| `%AppData%\SCOverlay\usercfg\` | Only if you change something under *Graphics & FPS*: copies of your `user.cfg`, your earlier values from the game menu and your profiles. |
| `%AppData%\SCOverlay\spielstand.json` | For the overview: average load of processor and graphics card in the last session, frames per second, the names of both parts and the graphics settings. With live data turned on, also your last balance in the game. |
| `%AppData%\SCOverlay\sicherungen\` | Your previous state before a backup was restored. The last three at most. |
| A file you choose | Only if you click "Save" or turn on the weekly backup: settings and add-on data as a zip. With "Export": keys, settings and characters from the game. |
| `%AppData%\SCOverlay\cache\gallery\` | Thumbnails for the Gallery. |
| `%LocalAppData%\SCOverlay\fonts\` | The embedded UI fonts, extracted so Windows can load them from disk. |
| `%TEMP%` | Downloaded packages during an installation. |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | **Only** if "Start with Windows" is on. The box for it is already ticked on the first installation; untick it if you do not want it. The entry is removed again when you turn it off in the launcher. |
| `HKLM` and `HKCU`, `…\CurrentVersion\Uninstall` | Only read, to find the RSI Launcher on your PC. |
| Your Star Citizen folder | The core asks where the game is installed so add-ons can read `Game.log` and the localization files. For "English" it also reads the English texts from `Data.p4k`. **It writes there only when you click: if you choose "English" or "Deutsch" under *Language & info*, change something under *Graphics & FPS*, or restore keys, settings or characters;** see below. |

**Game texts (*Language & info*).** This is off at first. If you choose "English" or "Deutsch", SCOverlay writes two files in your game folder: `global.ini` under `data\Localization\english\` or `data\Localization\german_(germany)\` with the texts and your info, and the entries `g_language` and `g_languageAudio` in `user.cfg`. Other lines in `user.cfg` stay unchanged. It never writes while the game is running and changes no program file of the game. It reads the English texts from `Data.p4k` on your PC; that file is only read, and nothing from it is sent. After a game patch it reads them again; until then new texts can be missing in the game, so let SCOverlay run once after a patch before you play. If another program has set up these texts, SCOverlay asks first. If you want your blueprints marked, it reads `Game.log` and its backups for that, only on your PC. "Original" restores what was there before. **Choose "Original" before you uninstall SCOverlay,** otherwise the changed texts stay in the game. The German translation is made by the community SC Deutsch, not by Cloud Imperium Games.

**Graphics & FPS.** If you change something here, SCOverlay writes exactly that setting to `user.cfg` in your game folder. Settings that also exist in the game menu are changed one by one in the game's `attributes.xml`. Both happen only when you click, and never while the game is running. Before the first change it keeps the old values in its data folder; "As before SCOverlay" brings them back. It does not copy the live data password, which is stored in `attributes.xml`. It reads `Game.log` to show which lines the game rejects. None of this is sent anywhere.

**In-game key bindings.** At start and after each play session, SCOverlay reads `user\client\0\Profiles\default\actionmaps.xml` in your game folder and keeps a copy if it changed. It is written back only when you click "Restore", and never while the game is running. The replaced state is kept as a copy as well. None of this is sent anywhere.

**Settings and characters in the game.** At start and after each session SCOverlay also copies your settings, saved control profiles and characters from `user\client\0` to its data folder. You can turn this off under *Backup*. It removes the live data password, which is stored in the same file. It writes to the game folder only when you click "Bring back the old", "Restore" or "Use this", and never while the game is running. Exported files contain the file names of your characters; you decide who gets them.

**Joysticks.** SCOverlay asks Windows which joysticks are connected and reads in `Game.log` and `logbackups` in which order the game last saw them. If one is missing or they are swapped, it warns you. It reads no input for this. With "Stop warning me" it remembers the name on your PC.

**Load while playing.** While Star Citizen is running, SCOverlay asks Windows how busy the processor and graphics card are, and reads the frames per second from the game's log. Nothing touches the game and nothing is sent.

**Clipboard.** Only when you click "Copy", SCOverlay puts the joystick command or the report for help there. The report lists versions, screens, game folder, free space, the names of your joysticks and your add-ons, no account name and no password.

**Old shaders.** Under `%LocalAppData%\star citizen\` the game creates one shader folder per version. If you click "Delete", SCOverlay removes only folders of earlier game versions; the newest always stays. They are deleted for good, not moved to the recycle bin. If the game needs one again, it creates it anew.

**Backup.** The file stays where you save it and is sent nowhere. Passwords, API keys and sign-ins are left out as far as SCOverlay recognises them; for add-ons by others it cannot guarantee that. The file holds your data in plain text, for example from Flight Log and Omnia's storage list, so share it only if that is fine with you. When restoring, no program files and no addresses are taken from the file. "Save automatically every week" is off at first. If you turn it on, you choose a folder, and once a week SCOverlay puts the same backup there; the last four are kept. If the folder belongs to a cloud service such as OneDrive, that service transfers the file under its own terms.

**RSI Launcher.** The button starts the program on your PC. If you want, SCOverlay starts it along with itself; that is off at first. SCOverlay passes nothing to it and reads nothing from it.

**Deleting.** Uninstalling asks whether your data should go as well. If you choose Yes, it removes `%AppData%\SCOverlay` completely, including settings, the live data passphrase and all add-on data stored there. If you choose No, the default, the folder stays; you can delete it yourself at any time. A silent uninstall keeps it. What remains in any case are the fonts under `%LocalAppData%\SCOverlay`, pictures you took with BetterPicture, and backups you saved elsewhere. Tables in OrgaStorage are stored on the server and are not deleted by uninstalling.

### Input

The core registers a **Raw Input** listener for keyboard and mouse with the `INPUTSINK` flag on its overlay window. That means it is notified of key and mouse events system-wide, also while the game has focus. This is how the global hotkeys work over a fullscreen game. What happens with the events: each key event is compared against the registered hotkey combinations and then discarded. Keystrokes are not stored, not logged and not transmitted. There are no low-level keyboard hooks (`SetWindowsHookEx`).

The core itself *generates* a mouse click in two cases:

- **When the overlay opens**, it clicks once on its own bar so that the bar receives keyboard and mouse.
- **When the overlay closes**, it clicks once in the middle of the screen that holds the previously active window, usually the game, so that it responds again right away. If the previous window was SCOverlay's own launcher, it does not click.

The mouse pointer moves along with it. While an add-on claims input exclusively, both clicks are skipped.

Individual add-ons may send input themselves; see section 6.

### Screen

The core can take a screenshot with `CopyFromScreen`, but only when an add-on asks for one through the host API. The core itself never does this on its own. It does not read the game's memory, does not inject anything into the game process and does not hook the game's renderer: the overlay is an ordinary topmost window drawn by Windows.

## 4. Live data from Star Citizen

Since Alpha 5.0 the game can share selected data with programs on your own PC. SCOverlay uses the interface that Cloud Imperium Games provides for such programs.

**When.** Live data starts **off** in SCOverlay. You have to turn it on in two places: in the game and in SCOverlay. A connection is made only while the game is running and something needs the data: an add-on, the header of the open overlay (it shows location and ship) or the "Check" button.

**What is read:**

- character name, balance (aUEC) and CrimeStat
- health, oxygen, hunger, thirst, body temperature, heart rate and intoxication
- location, jurisdiction and armistice
- your vehicle, seat mode, role on board and whether you walk, float or sit
- condition, shields, power, doors, landing gear, VTOL thrusters, lights, master mode, warning lights, countermeasures and weapons of your vehicle
- fuel, speed, altitude, heading, G-force, flight assists and air density in flight
- quantum travel: phase, preparation, destination, time and distance to arrival
- surroundings: temperature, radiation, pressure, gravity and whether the air is breathable
- state of the game: main menu, loading or in game, pause menu and game mode. Only if you also turn on "Game Telemetry Debug Info" in the game: frames per second, video memory, ping, packet loss, server speed and shard name
- the contract you are currently tracking
- events: spawned, died, revived, incapacitated, entered or left a seat

**What for.** To show you these values and to supply your add-ons, for example so that the right map appears for your location.

**Who receives it.** Only SCOverlay and the add-ons on your PC. Neither the core nor any add-on in section 6 sends live data to the internet or pools it across players. The connection to the game never leaves your PC. It is unencrypted because that is how the game offers it.

**How long.** The core keeps only the current state in memory, except your last balance, which it keeps in `spielstand.json` on your PC for the overview. Five add-ons store some of it on your PC to do their job: Flight Log, Ready Timer, Grid Planner, Ship Voices and Cinematic Arrival. Section 6 says what exactly and how to delete it.

**What SCOverlay does not do with it.** It only reads. It never triggers an action in the game through this interface, although the interface offers that. Leave "Game Telemetry Actions" off in the game; SCOverlay does not need it.

**The passphrase.** The game gives you a separate passphrase for this connection. Never enter your RSI account password in SCOverlay; it will never ask for it. The passphrase is stored encrypted in `telemetrie.dat`. Add-ons do not receive it through the host API. Because add-ons run in the same process, a malicious add-on could technically read it anyway; see section 5.

**Turning off and deleting.** Turn live data off in the launcher under *Game setup*. To remove the stored passphrase, delete `telemetrie.dat`. "Regenerate" in the game invalidates the old passphrase.

**Limits.** Values can be missing, late or wrong, and a game update can change the interface. In a critical situation, rely on the display in the game.

## 5. Add-ons: the trust model, stated plainly

An add-on is a .NET assembly that SCOverlay loads **into its own process with full trust**. There is no sandbox, no permission manifest and no capability check. An add-on can technically do anything your Windows user account can: read and write files, open network connections, read and send input, take screenshots. The host API offers convenience for some of that (screenshots, input blocking, hotkeys, settings, live data), but it is not a gate; an add-on does not need the API to do any of it.

I would rather state that than imply a permission model that does not exist. Consequences:

- **Installing an add-on is trusting its author, fully.** The SHA-256 check only proves that you received the file the server published.
- **What stands between a listing and your machine is the maintainer.** Every add-on in the Gallery is built and published by me from source I hold: BetterPicture was written by P-WHITE and is compiled by me from its source, all others are my own. There is no third-party add-on in the Gallery that I have not compiled myself. Add-on updates go through the same path, so a new version of an add-on does not reach anyone without passing through my hands.
- **An add-on can suggest another one.** Through the host API, an add-on can have another add-on from the Gallery opened or installed. It is installed only after you say yes in a window of SCOverlay.
- **Rule for the Gallery:** only add-ons whose source I can read and build get listed. If that changes, this document changes first.
- The **Performance Watchdog** can unload an add-on that stalls the overlay. That is a performance feature, not a security boundary.
- You can disable or remove an add-on in the launcher under *My addons*, or delete its folder under `%AppData%\SCOverlay\addons\` while SCOverlay is closed.

A real permission or manifest system would have to be enforced by the host, and with in-process .NET that is not something I can honestly promise. If one is ever added, it will be described here, including what it can and cannot enforce.

## 6. What each listed add-on does

All add-ons below are in the Gallery as of the review date. Table 1 shows what an add-on accesses. Table 2 shows what it stores on your PC.

### Table 1: access

"Contacts" lists every external host the add-on connects to; "Game files" lists files of the game it reads; "Live data" lists what it uses of that if you have turned it on.

| Add-on | Contacts | Game files | Live data | Sends input | Screenshots |
|---|---|---|---|---|---|
| BetterPicture | – (see below) | – | – | Yes, one click to focus its own window | Yes, that is its purpose |
| Cinematic Arrival | – | – | Location, jurisdiction, armistice, CrimeStat | – | – |
| CitizenHauler | `api.uexcorp.space`, `scoverlay.it-en.ch`; to sign in, `scoverlay.com` opens in your browser | – | Location, balance, tracked contract | – | Yes, only when you press the photo button or the key that reads a contract (Insert by default) |
| Crew Split | – | – | – | – | – |
| ExecTimer | `scoverlay.it-en.ch`, `scoverlay.com` | – | Location (star system only) | – | – |
| Flight Log | – | – | Balance, vehicle, location, tracked contract, death and incapacitation; character name in memory only | – | – |
| Grid Planner | `scoverlay.com`, at start and when you press "Load ships" | – | Vehicle, location | – | – |
| Life Signs | – | – | Vital signs, events | – | – |
| MouseMover | – | – | – | Yes: moves the mouse when you are idle | – |
| Omnia | `scoverlay.it-en.ch`, `scoverlay.com`; images on demand from `media.starcitizen.tools`, `cstone.space`, `cdn.star-citizen.wiki`; the speech package from `huggingface.co` and its download servers, only if you press "Load now" | `global.ini`, `Data.p4k`, `Game.log` (incl. backups) | Location, vehicle | – | – |
| OreScout | `scoverlay.com` | – | Location, seat mode | – | – |
| OrgaStorage | `scoverlay.it-en.ch` (reads **and sends**) | – | – | – | – |
| QuickSheets | `scoverlay.com` | – | Location | – | – |
| Ready Timer | – | – | Location, tracked contract | – | – |
| RepTracker | `scoverlay.com` | `Game.log` (incl. backups), `global.ini` | Tracked contract | – | Yes, when you measure a reputation bar |
| Ship Voices | – | – | Vehicle with its condition, shields, fuel, flight values, warning lights and quantum travel; armistice; health | – | – |
| Ship Workshop | `scoverlay.com`, at start and when you search, press "My ship" or open "Opponent" | – | Vehicle | – | – |
| Wingman | – | `Game.log`, `global.ini` | – | Yes: presses the accept key and can bring the game to the foreground | – |
| Workbench | `scoverlay.it-en.ch`, `scoverlay.com`; to sign in, `scoverlay.com` opens in your browser; images on demand from `media.starcitizen.tools`, `cstone.space`, `cdn.star-citizen.wiki` | `Game.log` (incl. backups), `global.ini`, `build_manifest.id` | – | – | – |

### Table 2: what is stored on your PC

Paths without a drive are below `%AppData%\SCOverlay\`. Unless stated otherwise, the data stays until you delete it. Next to the lists of some add-ons is the previous version (`.bak`) and, if a file was damaged, that one as `.defekt-…`.

| Add-on | Stored |
|---|---|
| BetterPicture | Your pictures in the Windows *Pictures* folder under `BetterPicture`; settings and editor data under `AddonData\`. |
| Cinematic Arrival | The time of your last visit to each station or city, at most 400 places, in plain text in `settings.json`. This is on at first. You can turn it off and delete the places in the launcher. |
| CitizenHauler | History, favourites, cargo contracts it has read and the approved contracts of other players in `AddonData\CitizenHauler\`; your website sign-in, encrypted, in `Konto\geraet.dat`; prices and terminal photos in the add-on's folder. **The UEXCorp token and secret key are stored as plain text in `settings.json`.** |
| Crew Split | The names and amounts you type in, in `CrewSplit\`. If you split by time, also how long each person was there. |
| ExecTimer | Cache of the hangar cycle and a list of game data; in `settings.json`, which boards you ticked and which clocks you started. |
| Flight Log | One file per play session in `FlightLog\`, plain text: times, ships, places, tracked contracts, deaths and balance changes. Your character name is not stored. It asks you before the first recording. You can delete single sessions or all of them in the add-on. |
| Grid Planner | Ship list, a list of game data and your cargo plan including the ship, in `AddonData\GridPlanr\`. |
| Life Signs | Only settings and two warning tones. Your vital signs are not stored. |
| MouseMover | Settings only. |
| Omnia | Search index, lists of game data, details and images in `Omnia\`, plus the English texts of the game and the speech package if you load it (can be deleted in the same window). Also what you put into or took out of station storage and crates, according to the game log. The list stays on your PC and can be switched off in the launcher. |
| OreScout | Cache of the mining data and a list of game data. |
| OrgaStorage | The device token in `OrgaStorage\`, DPAPI-encrypted under your Windows user, never in `settings.json`. Encrypted the same way in `texte.dat`: titles and text cells of the tables you opened, so they can be searched on your PC. The file is not sent and is deleted when the PC is disconnected from the account. |
| QuickSheets | Settings and a list of game data. Your maps are images you put in `QuickSheets\Karten\`. Maps from the add-on's old `sheets` folder are copied there. |
| Ready Timer | Your pickup slips: type, time, what and where, in `ReadyTimer\`. |
| RepTracker | Contracts, contractors and reputation, plus the images of the last measurement, in `RepTracker\`. One of them can show your whole screen. Also lists of game data. If RepTracker corrects old entries after you agree, it first makes a copy of them. |
| Ship Voices | The ships you have flown, with voice, volume and switched-off messages, in `settings.json`. You can remove any ship from the list in the add-on. |
| Ship Workshop | Upgrades you save, per ship, in `settings.json`. The public lists of ships, parts and other game data in `AddonData\ShipWorkshop\`. |
| Wingman | Settings only. |
| Workbench | Which blueprints you own, derived from your logs, and images. Also a list of game data, your parts list, the material stock you enter, your own blueprints and the approved ones of other players. Your website sign-in is stored encrypted in `Konto\geraet.dat`. |

### What else you should know

- **CitizenHauler sends only when you submit a price report or cargo contracts.** With a price report, terminal, commodity, prices and stock go to UEXCorp, together with your UEXCorp token and secret key and, if you took one, a photo. The photo shows the **whole screen**, not just the terminal; the overlay is hidden first. Check what else is visible. Live data is not sent to UEXCorp. UEXCorp's own terms apply to what you submit.
- **CitizenHauler reads cargo contracts from the screen when you press the key.** It captures the screen with the game and reads the text on it. The picture stays on your PC and is not saved, only the contract it read. It reads your rank and the measured reputation from the files of RepTracker on the same PC.
- **Cargo contracts go to the website only when you click "Send".** It then sends the name, company, rank, places, SCU, pay, goods, possible blueprints and measured reputation of the contracts and your SCOverlay account to `scoverlay.it-en.ch`. Pictures and live data are not sent. I check every contract before others see it, and I see your account name when I do, including in a Discord message. Other users do not. Rejected contracts are deleted after 90 days. When you open the "Contracts" tab, CitizenHauler loads the approved contracts of other players at most once a day and, if you have sent any, the status of your own.
- **Where the list of cargo contracts comes from.** It is included with the add-on and is not loaded from the internet. Details from `star-citizen.wiki`, pay from SCMDB (`scmdb.net`, licence CC BY-NC-ND 4.0).
- **Workbench sends only when you submit a blueprint.** It then sends what you entered in the form, your SCOverlay account and whether the name appears in your game log to `scoverlay.it-en.ch`. The log itself and live data are not sent. I check every blueprint before others see it, and I see your account name when I do, including in a Discord message. Other users do not. Rejected blueprints are deleted after 90 days. When you open it, Workbench loads the approved blueprints of other players and, if you have sent any, the status of your own.
- **OrgaStorage is made for sharing.** What you write into a table is stored on `scoverlay.it-en.ch` and visible to the members of your org. Pairing sends a one-time code and the name of your PC to the server. The server stores tables, memberships and paired devices. Do not write anything the others should not see. If you delete a table, the server currently only marks it as deleted and stops showing it. If you want the data removed for good, use one of the contacts in section 7.
- **Images in Omnia and Workbench** come from community sites. Those sites see your IP address and which image is loaded. An entry from your live data or your storage only loads by itself in Omnia if you switched on "Load details and images automatically". Omnia asks you once; until then, and if you say no, it only loads when you click.
- **Grid Planner** always loads the whole public list of cargo bays from my website. Which ship you fly and where you are is not sent.
- **Ship Workshop** loads the whole public lists of ships and parts from my website, at most every two hours, and searches them on your PC. Neither the ship you search for nor the one you fly is sent. The values originally come from star-citizen.wiki; your PC no longer contacts that server.
- **Ship Voices** plays ready-made recordings that come with the add-on. The voices are computer-generated, no real person was imitated. It does not listen and needs no microphone. If the diagnostic log is on, it records for each message what the ship showed at that moment, such as speed and hull condition, but not your name or location.
- **Omnia and your microphone.** Voice search is off by default. If you switch it on, Omnia opens your microphone after you press the key and right after it asks you something, until you pause. If you also switch on "Hey Omnia", the microphone stays open while Star Citizen is running or Omnia is on screen. The sound is processed on your PC, is not stored and is not sent anywhere. Omnia loads the entry it found from my website, as it does when you click one.
- **Omnia's speech package.** Listening and reading aloud need a speech package (about 350 MB in total). Omnia only downloads it when you click "Load now", straight from Hugging Face. Hugging Face sees your IP address when you do. Omnia checks every file against a fixed checksum. Reading aloud happens on your PC with a computer voice, the text is not sent anywhere.
- **Game data in Omnia.** At start and every three hours after that, Omnia fetches whole public lists of game data from `scoverlay.com`, each at most every two hours. It only sends which list it wants and which version you already have, never anything about you, your character or your search.
- **Game data in other add-ons.** At start, RepTracker, Workbench, Grid Planner, Ship Workshop, QuickSheets, OreScout and ExecTimer fetch small public lists of game data from `scoverlay.com`, each at most every two hours. After that, Workbench and OreScout check for new data every three hours. They only send which list they want and which version you already have, never anything about you or your character. Without a connection, what is on your PC or in the add-on applies.
- **RepTracker** loads a list of blueprints from `scoverlay.com` when you press the button in the "Goal" tab. To find contracts assigned to the wrong company, it reads your old game logs once, only on your PC.
- **OrgaStorage in Omnia.** If you use both add-ons, Omnia finds titles and text cells of the tables you opened in OrgaStorage. This happens on your PC. Omnia stores none of it and sends none of it.
- **Game texts in Omnia** appear in the language of SCOverlay. If the English ones are missing, Omnia reads them once per game version from `Data.p4k`. The file is only read, and none of it is sent anywhere.
- **Cinematic Arrival** remembers when you were last at a station or in a city, so it can show "last visit 3 days ago". It makes no internet connection. The melodies are computer-generated and come with the add-on.
- **Wingman** works only while it is enabled and starts disabled on every launch. If the diagnostic log is on, it also contains the player ID of whoever shared a contract.
- **MouseMover** reads keyboard, mouse and joystick *state* to detect idleness; nothing is recorded.
- **Risk for your game account:** Wingman and MouseMover send input without a key press from you. Cloud Imperium Games may regard that as prohibited automation. Whether you use them is your decision.
- **BetterPicture** displays its editor with Microsoft WebView2. The add-on itself calls no internet address. I have not checked whether WebView2 contacts Microsoft on its own.

Star Citizen's `Game.log` contains your character name and the names of players around you. Add-ons that read it do so locally; none of the add-ons above upload it.

## 7. Contact

| What it is about | Where |
|---|---|
| Bugs and ideas | [Issue in this repository](https://github.com/BlugDeg/SCOverlay-Updates/issues). Public, so please no passwords and no personal data. |
| Security issue, privacy, deletion, licence questions | [Private report](https://github.com/BlugDeg/SCOverlay-Updates/security/advisories/new). Only you and I can see it. You need a GitHub account for this. |
| Help without a GitHub account | [Discord](https://discord.com/invite/fAqJaKkaUV). The server is public. For anything confidential, ask there for a private conversation without giving details. |

Reports about add-ons are welcome in all of these places too. SCOverlay is a spare-time project; I cannot promise a fixed response time.

## 8. History of this document

- 2 January 2027: RepTracker, Workbench, Grid Planner, Ship Workshop, QuickSheets, OreScout and ExecTimer fetch lists of game data from `scoverlay.com` at start. RepTracker reads old game logs once, Wingman also reads `global.ini`.
- 1 January 2027: Omnia 0.4.2.0 fetches lists of game data from `scoverlay.com` and searches opened OrgaStorage tables on your PC.
- 1 January 2027: version 0.1.3.0. *Graphics & FPS* changes single settings of the game when you click. Add-ons can open other add-ons and install them after you say yes. More live data on surroundings, state of the game, role on board and weapons.
- 1 January 2027: OrgaStorage 0.2.0.0 keeps titles and text cells of opened tables encrypted on your PC.
- 31 December 2026: Ship Workshop 0.2.1.0 and Grid Planner 0.1.1.0 load their lists from `scoverlay.com` instead of `api.star-citizen.wiki`. Ship Workshop searches on your PC, keeps the lists there and also loads them when you open "Opponent".
- 31 December 2026: when you split by time, Crew Split stores the duration per person; ExecTimer stores the ticked boards and running clocks.
- 30 December 2026: added speech and game texts in Omnia.
- 31 December 2026: Workbench 0.1.4.0. You can add and submit blueprints, and it stores a parts list with your stock.
- 30 December 2026: version 0.1.2.0. Backup of settings and add-on data, copies of the in-game key bindings, settings and characters, weekly backup if you want it, deleting old shaders, starting the RSI Launcher, a warning about missing joysticks, load and last balance in the overview. New: Cinematic Arrival. Uninstalling asks whether your data should go. Your own QuickSheets maps are kept in the data folder. Workbench also reads `global.ini` and `build_manifest.id`. Six add-ons now have the same English name in both languages. The website is now `scoverlay.com`; the add-ons keep using `scoverlay.it-en.ch` for now.
- 28 December 2026: added Ship Voices.
- 28 December 2026: version 0.1.1.0. Game texts in English and German including writing to the game folder, names of the donors in the launcher, more live data on vehicle and flight, storage in Omnia.
- 28 December 2026: added Ship Workshop.
- 27 December 2026: added live data from Star Citizen, storage and deletion, private contact and five new add-ons (Crew Split, Flight Log, Grid Planner, Life Signs, Ready Timer). Also corrected statements that were missing or wrong in the first version: thumbnails come from `raw.githubusercontent.com`; the core clicks every time the overlay opens and closes; CitizenHauler can send price reports to UEXCorp; images in Omnia and Workbench also come from `cdn.star-citizen.wiki`; Workbench does not read `global.ini`.
- 2026-09-09: first version.

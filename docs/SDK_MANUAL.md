<p align="center">
<!-- Readme Links -->
<a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/README.md"><img src="../assets/badges/readme-555.svg" alt="Readme"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/README.md"><img src="../assets/badges/en-555.svg" alt="English"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/README.de.md"><img src="../assets/badges/de-555.svg" alt="Deutsch"></a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<!-- Manual Links -->
<a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/MANUAL.md"><img src="../assets/badges/manual-555.svg" alt="Manual"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/MANUAL.md"><img src="../assets/badges/en-555.svg" alt="English"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/MANUAL.de.md"><img src="../assets/badges/de-555.svg" alt="Deutsch"></a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<!-- Developer/SDK Links -->
<a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/SDK_MANUAL.md"><img src="../assets/badges/developer-007bff.svg" alt="Developer"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/SDK_MANUAL.md"><img src="../assets/badges/en-ff6f00.svg" alt="English"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/SDK_MANUAL.de.md"><img src="../assets/badges/de-555.svg" alt="Deutsch"></a>
</p>

<h1 align="center">SCOverlay: build your own addons</h1>

<p align="center">
  <strong>From an empty project to your own addon.</strong>
  <br>
  <em>For SCOverlay 0.1.3</em>
</p>

<!-- Badges -->
<p align="center">
  <a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/LICENSE.md"><img src="../assets/badges/license.svg" alt="License"></a>
  <a href="https://scoverlay.com/donate"><img src="../assets/badges/donate.svg" alt="Donate"></a>
  <a href="https://github.com/BlugDeg/SCOverlay-Updates/issues"><img src="../assets/badges/issue-council.svg" alt="Status"></a>
</p>

Anyone can build addons for SCOverlay and share them. You need no account and no permission. We only review your addon if you want it in the Gallery.

## Contents

1. [Your first addon in five steps](#1-your-first-addon-in-five-steps)
2. [Share your addon](#2-share-your-addon)
3. [If your addon does not show up](#3-if-your-addon-does-not-show-up)
4. [What your addon must contain](#4-what-your-addon-must-contain)
5. [What SCOverlay offers you](#5-what-scoverlay-offers-you)
6. [Live data from the game](#6-live-data-from-the-game)
7. [Questions and notes in the launcher](#7-questions-and-notes-in-the-launcher)
8. [Hotkeys](#8-hotkeys)
9. [Look and settings](#9-look-and-settings)
10. [Rules and pitfalls](#10-rules-and-pitfalls)
11. [Getting into the Gallery](#11-getting-into-the-gallery)

---

## 1. Your first addon in five steps

**You need:** Windows, SCOverlay and Visual Studio 2022 with ".NET desktop development" (or the .NET 8 SDK and an editor).

**Shortcut:** [NewAddon.zip](../addons/NewAddon.zip) is a ready-made empty addon. Unpack it, build it and go on with step 5.

1. **Create the project.** Create a C# **Class Library** named `MyAddon`.
2. **Get the interface.** Download [SCOverlay.API.dll](../addons/SCOverlay.API.dll) and put it into a folder named `libs` in your project.
3. **Replace the project file.** This goes into `MyAddon.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
    <Nullable>enable</Nullable>
    <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
    <Version>1.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <Reference Include="SCOverlay.API">
      <HintPath>libs\SCOverlay.API.dll</HintPath>
      <!-- Required: SCOverlay brings this file itself. -->
      <Private>false</Private>
    </Reference>
  </ItemGroup>

  <!-- Copies the addon into the addon folder after every build. -->
  <Target Name="CopyToAppData" AfterTargets="Build">
    <ItemGroup>
      <AddonFiles Include="$(TargetDir)**\*.*" />
    </ItemGroup>
    <Copy SourceFiles="@(AddonFiles)"
          DestinationFolder="$(AppData)\SCOverlay\addons\$(ProjectName)\%(RecursiveDir)"
          SkipUnchangedFiles="true" />
  </Target>

</Project>
```

4. **Write the code.** This goes into `MyAddon.cs`:

```csharp
using SCOverlay.API;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;

namespace MyAddon
{
    [Addon]
    public class MyAddon : IAddon
    {
        private IAddonHost? _host;

        public string Name => "Hello World";
        public string Author => "Your name";
        public string Version => "1.0.0";
        public string Kurzbeschreibung => "Says hello";

        public void Initialize(IAddonHost host)
        {
            _host = host;
            _host.LogInfo("MyAddon started");
        }

        public IEnumerable<AddonButton> GetMainMenuButtons()
        {
            yield return new AddonButton(
                id: "MyAddon_Hello",
                getLabel: () => _host!.T("MyAddon_Hello"),
                onClick: () => _host!.Window.ShowToast(
                    _host.T("MyAddon_Works"), Name, NotificationLevel.Success),
                iconKey: "sheet");
        }

        public IDictionary<string, (string en, string de)> GetLocalizations() =>
            new Dictionary<string, (string en, string de)>
            {
                ["MyAddon_Hello"] = ("Hello", "Hallo"),
                ["MyAddon_Works"] = ("It works!", "Es läuft!"),
            };

        // Required, but may stay empty.
        public void Shutdown() { }
        public void Draw(Graphics g, Rectangle bounds) { }
        public void OnOverlayVisibilityChanged(bool isVisible) { }
        public IEnumerable<AddonControl> GetSettingsControls() => [];
    }
}
```

5. **Build it and look at it.** Exit SCOverlay, build the project and start SCOverlay again. Your addon is now listed as "Hello World" under **My addons**, and its button is in the bar.

> SCOverlay loads addons only when it starts. Exit it before every build, otherwise the file is locked.

---

## 2. Share your addon

1. Open `%AppData%\SCOverlay\addons`.
2. Pack the whole `MyAddon` folder into a zip file.
3. Share the zip file.

The other person clicks **Install from file** under **My addons**, picks the zip file and restarts SCOverlay.

The zip file contains exactly one folder, and it has the same name as your DLL:

```
MyAddon.zip
└── MyAddon
    ├── MyAddon.dll
    └── (other files your addon needs)
```

Addons outside the Gallery get no automatic updates. To get a new version, people install the new zip file.

An addon can do everything on the PC that SCOverlay can. It is best to publish the source code so others can check it.

---

## 3. If your addon does not show up

Turn on **Write a log** under **Settings** in the launcher and restart. The log `%AppData%\SCOverlay\debug.log` tells you what happened while loading. You can also watch messages live in the developer console (`Ctrl+Shift+D`).

An addon that does not start is listed under **My addons** in red with "Did not start".

| What you see | Cause |
| :--- | :--- |
| The log does not mention your addon | Folder and DLL have different names. Correct: `addons\MyAddon\MyAddon.dll`. |
| `Failed to load assembly` | Wrong .NET. It must be `net8.0-windows`. |
| `Could not inspect types` | Usually a DLL that your addon needs is missing. |
| `MissingMethodException` | Your addon uses something this SCOverlay does not know yet. See [chapter 10](#10-rules-and-pitfalls). |
| Another error right after loading | Your `Initialize` failed. The addon is then left out. |

---

## 4. What your addon must contain

One class with `[Addon]` that implements `IAddon`:

| Member | What it is for |
| :--- | :--- |
| `Name`, `Author`, `Version` | Details about your addon. The version number in the launcher comes from the project file. |
| `Kurzbeschreibung` | Optional. A short description, at most 40 characters. |
| `Initialize(host)` | Runs once at startup. Keep `host`, it gives you access to everything else. Keep it short, otherwise SCOverlay starts slowly. |
| `GetMainMenuButtons()` | Your buttons in the bar. Use short names, long ones are cut. |
| `GetLocalizations()` | Your texts in English and German. |
| `GetSettingsControl(host)` | Optional. Your settings as a `UserControl`. They appear under **My addons** behind the gear. |
| `GetSettingsControls()` | Older way for simple settings. Return an empty list if you do not need it. |
| `Draw(g, bounds)` | Draws into the open overlay. It does not run while the overlay is closed. |
| `OnOverlayVisibilityChanged(visible)` | The overlay was opened or closed. |
| `OnExclusiveHotkey()` | Optional. See [chapter 8](#8-hotkeys). |
| `Shutdown()` | Clean up: stop timers, close windows, unsubscribe. |

If something should be visible while the overlay is closed, for example a timer, open a small window of your own for it.

---

## 5. What SCOverlay offers you

### General (`host`)

| Call | What it is for |
| :--- | :--- |
| `T(key)` | Your text in the user's language. |
| `GetSetting(key, default)` / `SetSetting(key, value)` | Stores short texts permanently. |
| `LogInfo(text)` / `LogError(text, ex)` | Writes to the log. |
| `TakeScreenshotAsync()` | Screenshot as an `Image`, from a specific screen if you like. |
| `HideMenu()` | Closes the overlay. |
| `TakeMenuControl(this, onBack)` / `ReleaseMenuControl()` | Shows your own submenu in the overlay and releases it again. |
| `BlockGameInput(true)` | Keyboard and mouse no longer reach the game. Release them with `false`. |
| `RequestHighPerformanceMode(...)` | Only writes a line to the log these days. Leave it out of new addons. |

### Windows and messages (`host.Window`)

| Call | What it is for |
| :--- | :--- |
| `ShowToast(text, title, level, seconds)` | Small message at the bottom right: `Info`, `Success`, `Warning`, `Error`. |
| `ShowRainbowToast(text, title, seconds)` | The same with a colourful border, for special moments. |
| `ShowNotification(options)` | Large text directly on the screen, for warnings in the game. |
| `CreateStandardWindow(title)` | Empty window in the SCOverlay style. The easiest way to your own interface. |
| `CreateThemedWindow(title)` | The same, if you draw everything yourself. |
| `SetMousePassthrough(true)` | Clicks go through the overlay. |

### Sounds (`host.Sound`)

`PlayFile(path, volume)` plays `.mp3` and `.wav`, volume 0.0 to 1.0. Use the full path. This is how you find sounds in your addon folder:

```csharp
string folder = System.IO.Path.GetDirectoryName(GetType().Assembly.Location)!;
_host.Sound.PlayFile(System.IO.Path.Combine(folder, "ding.wav"), 0.5f);
```

### Game folder (`host.Spiel`)

This tells you where Star Citizen is installed: `Kanalordner` (channel folder), `Kanal` (channel), `GameLog`, `LogBackups`, `GlobalIni` and more. `Geaendert` reports a change. **Check `Bekannt` (known) first.** If it is `false`, the paths are `null`. Do not guess a path then.

### Other addons (`host.Addons`), new in 0.1.3

Your addon can list other addons, open them and install them from the Gallery. The `Id` is the folder name, for example `OrgaStorageAddon`:

```csharp
// using System; using System.Linq; using System.Runtime.CompilerServices;
private void OpenOrInstall(string id)   // only after the user clicked
{
    try { OpenOrInstallNow(id); }
    catch (Exception ex) when (ex is MissingMethodException or TypeLoadException)
    { /* older SCOverlay: offer nothing */ }
}

[MethodImpl(MethodImplOptions.NoInlining)]
private void OpenOrInstallNow(string id)
{
    var addons = _host!.Addons;
    var zustand = addons?.Liste.FirstOrDefault(a => a.Id == id)?.Zustand;
    if (zustand == AddonZustand.Bereit) addons!.Oeffne(id);
    else if (zustand == AddonZustand.NichtInstalliert) _ = addons!.InstalliereAsync(id);
}
```

- **`Liste`** (list) contains the installed addons and all from the Gallery, each with `Id`, `Name`, `Beschreibung` (description) and `Zustand` (state: `Bereit` = ready, `NichtInstalliert` = not installed). Call `LadeAsync()` (load) first, for example when your window opens. In `Initialize` the list is still empty.
- **`Geaendert`** (changed) reports every change of the list. Unsubscribe in `Shutdown`.
- **SCOverlay itself asks the user before every installation** and names your addon. Without a yes nothing happens, and `InstalliereAsync` returns `false`. The new addon only runs after SCOverlay has been restarted.
- Wait for `InstalliereAsync` with `await`. `.Result` and `.Wait()` freeze SCOverlay.

---

## 6. Live data from the game

SCOverlay connects to the game once and passes the data on to all addons. Your addon subscribes and receives it:

```csharp
// using System; using System.Linq; using System.Runtime.CompilerServices;
private IDisposable? _live;

public void Initialize(IAddonHost host)
{
    _host = host;
    try { StartLiveData(); }
    catch (Exception ex) when (ex is MissingMethodException or TypeLoadException)
    { /* older SCOverlay: carry on without live data */ }
}

[MethodImpl(MethodImplOptions.NoInlining)]
private void StartLiveData() =>
    _live = _host!.Telemetrie.Abonniere(Name, d =>
    {
        // Runs on the UI thread. Every part can be null.
        string? place = d.Ort?.Namen.LastOrDefault()?.Anzeige;
        string? ship = d.Fahrzeug?.Name;
    }, maxProSekunde: 1);

public void Shutdown() => _live?.Dispose();
```

| Part | Content |
| :--- | :--- |
| `Spieler` (player) | Name, balance, CrimeStat, health, oxygen, hunger, thirst, body temperature |
| `Ort` (place) | System, planet, moon, place, jurisdiction, armistice zone |
| `Auftrag` (mission) | The mission tracked in the game with title, objective and progress |
| `Fahrzeug` (vehicle) | Name, class, manufacturer, condition |
| `Fahrzeug`, since 0.1.1 | Shields, flight values, fuel, warning lights, quantum travel, master mode, power, doors, decoys |
| `Fahrzeug`, **new in 0.1.3** | Weapons of your own seat, exterior lights, heading, highest G-force, VTOL, flight assists, and for quantum travel the remaining distance, spooling and calibration |
| `Spieler`, **new in 0.1.3** | Role on board, movement, pulse, intoxication |
| `Umgebung` (surroundings), **new in 0.1.3** | Temperature, radiation, breathable air, pressure, gravity |
| `Spiel` (game), **new in 0.1.3** | Main menu, loading or in game, pause menu open, game mode, performance |
| `Ereignisse` (events) | For example died, revived, entered a seat |

- **Your addon must also work without live data.** The user turns it on, and it can stop in the middle of the game. `Telemetrie.ZustandText` gives the reason in the user's language.
- **Use `Kennung` (id) and `Klasse` (class) for lookups.** The displayed names depend on the game language.
- **`Spiel.Leistung` (performance) is usually missing.** Frame rate, ping and server values only arrive if the user also turns on "Game Telemetry Debug Info" in the game.
- **You can only read.** Please also read the [CIG licence](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE). The data may not be used for automation, for example.

**Guard new values:** What is new in 0.1.3 is missing in older versions. Read it in a method of its own:

```csharp
// in your handler
try { ReadNewValues(d); }
catch (Exception ex) when (ex is MissingMethodException or TypeLoadException) { }

[MethodImpl(MethodImplOptions.NoInlining)]
private void ReadNewValues(TelemetrieDaten d)
{
    double? gravity = d.Umgebung?.Schwerkraft;
}
```

---

## 7. Questions and notes in the launcher

Questions belong in the launcher, not in a window of your own at startup:

```csharp
// using System; using System.Runtime.CompilerServices;
private void AskOnce()   // call this in Initialize on every start
{
    try { ShowQuestion(); }
    catch (Exception ex) when (ex is MissingMethodException or TypeLoadException) { }
}

[MethodImpl(MethodImplOptions.NoInlining)]
private void ShowQuestion() => _host!.Launcher?.Zeige(this,
    new LauncherMeldung("size", () => _host.T("MyAddon_Size"))
    {
        Antworten = new[]
        {
            new LauncherAntwort(() => _host.T("MyAddon_Large"), () => _host.SetSetting("MyAddon_Size", "large")),
            new LauncherAntwort(() => _host.T("MyAddon_Small"), () => _host.SetSetting("MyAddon_Size", "small")),
        },
    });
```

SCOverlay remembers what has been answered. So never change the id (`"size"`). Without `Antworten` (answers) it is a note the user can hide. An addon may have at most three open messages at a time.

---

## 8. Hotkeys

```csharp
_host.RegisterHotkey(OpenWindow, "MyAddon_Open", "Ctrl+Shift+K", "Open window");
```

- Register hotkeys **only in `Initialize`**.
- The last text appears in the launcher under **Hotkeys**.
- The order is fixed: `Ctrl+`, `Alt+`, `Shift+`, then the name from the .NET enum [`Keys`](https://learn.microsoft.com/dotnet/api/system.windows.forms.keys). With a typo nothing happens, and there is no message.
- Never return a `HotkeyControl` from `GetSettingsControls()`. It overwrites the hotkey you registered.

**The user wants to change the hotkey?** That only works in the settings of your addon. Add a button there:

```csharp
string current = _host.GetSetting("MyAddon_Open", "Ctrl+Shift+K");
if (_host.ShowHotkeyDialog(current, out string newKey))
{
    _host.SetSetting("MyAddon_Open", current);   // needed, otherwise the old hotkey stays active after the first change
    _host.RebindHotkey("MyAddon_Open", newKey);
}
```

**Take over the main hotkey:** Your window can open instead of the overlay when the user presses the SCOverlay hotkey (`Shift+F10` by default). Only one addon can do this at a time.

```csharp
if (_host.RequestExclusiveHotkeyControl(this))   // false if another addon already has it
{
    _host.HideMenu();
    _window.Show();
}

public void OnExclusiveHotkey() => _window.Visible = !_window.Visible;

// When your window closes. Never forget this!
_host.ReleaseExclusiveHotkeyControl(this);
```

---

## 9. Look and settings

`host.Nyx` gives you colours, fonts, spacing and ready-made parts in the SCOverlay style:

- `Color(...)`, `Font(...)`, `Space(...)`, `Radius(...)`. `Scale(...)` converts sizes for the screen.
- `DrawSurface`, `DrawButton`, `DrawInput`, `DrawTag`, `DrawText`, `DrawStat`, `DrawDivider`, `DrawIconTile`.
- `ThemeChanged` tells you when to redraw.

**Symbols:** Give your button an `iconKey` (`timer`, `trade`, `mining`, `scan`, `log`, `settings`, `picture`, `sound`, `sheet`, `table`, `craft`, `accept`, `rep`) or your own `Image`.

**WPF:** Also set `<UseWPF>true</UseWPF>`. In your window, after `InitializeComponent()`:

```csharp
if (host.Nyx.SharedResourceDictionary is ResourceDictionary nyx)
    Resources.MergedDictionaries.Insert(0, nyx);
System.Windows.Forms.Integration.ElementHost.EnableModelessKeyboardInterop(this);
```

Always use `{DynamicResource}` for colours. **Without the last line no key reaches your window**, even though everything looks healthy.

---

## 10. Rules and pitfalls

- **Use your own names.** All addons share settings, hotkeys and texts. Start every key with your addon name, for example `MyAddon_Volume`.
- **No `T()` in `Initialize`.** It only returns the key there. Your texts are known only afterwards.
- **Other threads.** You may call `ShowToast` and `ShowNotification` from anywhere. Change your own windows only on the UI thread, otherwise use `myWindow.BeginInvoke(...)`.
- **Catch errors.** An error in a thread of your own ends all of SCOverlay. Always use `try/catch` there.
- **Stay fast.** Nobody switches off a slow addon. Load nothing large in `Draw` or on the UI thread, otherwise the overlay stutters for everyone.
- **Never ship `SCOverlay.API.dll`.** An old copy can hide new functions.
- **Older versions of SCOverlay.** If a new function is missing there, your addon does not start, or it fails only when the call is made. So put new calls into a method of their own with `NoInlining`, and the `try/catch` around the call to it, as in chapters 5 and 6.
- **Existing addons keep working.** We only add to the interface and take nothing away.

**Which version do I have?** The `SCOverlay.API.dll` here belongs to **SCOverlay 0.1.3**. The file properties still say 0.0.5.0. If you are missing `host.Addons`, for example, download it again.

---

## 11. Getting into the Gallery

Addons in the Gallery are installed with one click and get automatic updates. The rules:

- **The source code is open to us.** We read it and build the package ourselves, for every update too. [SECURITY.md](../SECURITY.md) explains why.
- **The package is clean.** Structure as in [chapter 2](#2-share-your-addon), without `.pdb` and without `SCOverlay.API.dll`.
- **Every version has a higher version number.** Otherwise nobody gets the update.
- **German and English.** Texts in the addon and the description come in both languages.

**How to apply:** Open an [issue](https://github.com/BlugDeg/SCOverlay-Updates/issues), describe your addon and link the source code. Your addon stays your work, and you choose the licence yourself.

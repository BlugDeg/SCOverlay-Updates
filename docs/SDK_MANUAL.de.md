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
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/SDK_MANUAL.md"><img src="../assets/badges/en-555.svg" alt="English"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/SDK_MANUAL.de.md"><img src="../assets/badges/de-ff6f00.svg" alt="Deutsch"></a>
</p>

<h1 align="center">SCOverlay: eigene Addons bauen</h1>

<p align="center">
  <strong>Vom leeren Projekt zum eigenen Addon.</strong>
  <br>
  <em>Stand: SCOverlay 0.1.3</em>
</p>

<!-- Badges -->
<p align="center">
  <a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/LICENSE.md"><img src="../assets/badges/license.svg" alt="License"></a>
  <a href="https://scoverlay.com/donate"><img src="../assets/badges/donate.svg" alt="Donate"></a>
  <a href="https://github.com/BlugDeg/SCOverlay-Updates/issues"><img src="../assets/badges/issue-council.svg" alt="Status"></a>
</p>

Jeder kann Addons für SCOverlay bauen und weitergeben. Du brauchst dafür keine Anmeldung und keine Erlaubnis. Nur wenn dein Addon in der Gallery erscheinen soll, prüfen wir es vorher.

## Inhalt

1. [In fünf Schritten zum ersten Addon](#1-in-fünf-schritten-zum-ersten-addon)
2. [Dein Addon weitergeben](#2-dein-addon-weitergeben)
3. [Wenn dein Addon nicht erscheint](#3-wenn-dein-addon-nicht-erscheint)
4. [Was dein Addon enthalten muss](#4-was-dein-addon-enthalten-muss)
5. [Was SCOverlay dir bietet](#5-was-scoverlay-dir-bietet)
6. [Live-Daten aus dem Spiel](#6-live-daten-aus-dem-spiel)
7. [Fragen und Hinweise im Launcher](#7-fragen-und-hinweise-im-launcher)
8. [Tasten](#8-tasten)
9. [Aussehen und Einstellungen](#9-aussehen-und-einstellungen)
10. [Regeln und Stolperfallen](#10-regeln-und-stolperfallen)
11. [In die Gallery kommen](#11-in-die-gallery-kommen)

---

## 1. In fünf Schritten zum ersten Addon

**Du brauchst:** Windows, SCOverlay und Visual Studio 2022 mit «.NET-Desktopentwicklung» (oder das .NET 8 SDK und einen Editor).

**Abkürzung:** [NewAddon.zip](../addons/NewAddon.zip) ist ein fertiges, leeres Addon. Entpacken, bauen, weiter bei Schritt 5.

1. **Projekt anlegen.** Erstelle in C# eine **Klassenbibliothek** mit dem Namen `MyAddon`.
2. **Schnittstelle holen.** Lade [SCOverlay.API.dll](../addons/SCOverlay.API.dll) herunter und lege sie im Projekt in den Ordner `libs`.
3. **Projektdatei ersetzen.** Das kommt in `MyAddon.csproj`:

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
      <!-- Pflicht: SCOverlay bringt diese Datei selbst mit. -->
      <Private>false</Private>
    </Reference>
  </ItemGroup>

  <!-- Kopiert das Addon nach jedem Bauen in den Addon-Ordner. -->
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

4. **Code schreiben.** Das kommt in `MyAddon.cs`:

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
        public string Author => "Dein Name";
        public string Version => "1.0.0";
        public string Kurzbeschreibung => "Sagt hallo";

        public void Initialize(IAddonHost host)
        {
            _host = host;
            _host.LogInfo("MyAddon gestartet");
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

        // Pflicht, darf aber leer bleiben.
        public void Shutdown() { }
        public void Draw(Graphics g, Rectangle bounds) { }
        public void OnOverlayVisibilityChanged(bool isVisible) { }
        public IEnumerable<AddonControl> GetSettingsControls() => [];
    }
}
```

5. **Bauen und ansehen.** Beende SCOverlay, baue das Projekt und starte SCOverlay neu. Dein Addon steht jetzt als «Hello World» unter **Meine Addons**, sein Knopf in der Leiste.

> SCOverlay lädt Addons nur beim Start. Beende es vor jedem Bauen, sonst ist die Datei gesperrt.

---

## 2. Dein Addon weitergeben

1. Öffne `%AppData%\SCOverlay\addons`.
2. Packe den ganzen Ordner `MyAddon` in eine Zip-Datei.
3. Gib die Zip-Datei weiter.

Der andere klickt unter **Meine Addons** auf **Aus Datei installieren**, wählt die Zip-Datei und startet SCOverlay neu.

In der Zip-Datei liegt genau ein Ordner, und er heisst wie deine DLL:

```
MyAddon.zip
└── MyAddon
    ├── MyAddon.dll
    └── (weitere Dateien, die dein Addon braucht)
```

Addons ausserhalb der Gallery bekommen keine automatischen Updates. Wer eine neue Fassung will, installiert die neue Zip-Datei.

Ein Addon darf auf dem PC alles, was SCOverlay auch darf. Leg am besten den Quellcode offen, dann können andere nachsehen.

---

## 3. Wenn dein Addon nicht erscheint

Schalte im Launcher unter **Einstellungen** den Punkt **Protokoll schreiben** ein und starte neu. Im Protokoll `%AppData%\SCOverlay\debug.log` steht, was beim Laden geschah. Meldungen siehst du auch live in der Entwicklerkonsole (`Ctrl+Shift+D`).

Ein Addon, das nicht startet, steht unter **Meine Addons** rot mit «Nicht gestartet».

| Was du siehst | Ursache |
| :--- | :--- |
| Dein Addon kommt im Protokoll nicht vor | Ordner und DLL heissen nicht gleich. Richtig: `addons\MyAddon\MyAddon.dll`. |
| `Failed to load assembly` | Falsches .NET. Es muss `net8.0-windows` sein. |
| `Could not inspect types` | Meist fehlt eine DLL, die dein Addon braucht. |
| `MissingMethodException` | Dein Addon nutzt etwas, das dieses SCOverlay noch nicht kennt. Siehe [Kapitel 10](#10-regeln-und-stolperfallen). |
| Ein anderer Fehler direkt nach dem Laden | Dein `Initialize` ist abgebrochen. Das Addon wird dann ausgelassen. |

---

## 4. Was dein Addon enthalten muss

Eine Klasse mit `[Addon]`, die `IAddon` umsetzt:

| Mitglied | Wofür |
| :--- | :--- |
| `Name`, `Author`, `Version` | Angaben zu deinem Addon. Die Versionsnummer im Launcher kommt aus der Projektdatei. |
| `Kurzbeschreibung` | Freiwillig. Ein Halbsatz, höchstens 40 Zeichen. |
| `Initialize(host)` | Läuft einmal beim Start. Merk dir `host`, darüber erreichst du alles Weitere. Halte es kurz, sonst startet SCOverlay langsam. |
| `GetMainMenuButtons()` | Deine Knöpfe in der Leiste. Nimm kurze Namen, lange werden gekürzt. |
| `GetLocalizations()` | Deine Texte auf Englisch und Deutsch. |
| `GetSettingsControl(host)` | Freiwillig. Deine Einstellungen als `UserControl`. Sie erscheinen unter **Meine Addons** beim Zahnrad. |
| `GetSettingsControls()` | Älterer Weg für einfache Einstellungen. Gib eine leere Liste zurück, wenn du ihn nicht brauchst. |
| `Draw(g, bounds)` | Zeichnet ins offene Overlay. Bei geschlossenem Overlay läuft es nicht. |
| `OnOverlayVisibilityChanged(visible)` | Das Overlay ging auf oder zu. |
| `OnExclusiveHotkey()` | Freiwillig. Siehe [Kapitel 8](#8-tasten). |
| `Shutdown()` | Aufräumen: Timer stoppen, Fenster schliessen, abmelden. |

Soll etwas auch bei geschlossenem Overlay zu sehen sein, zum Beispiel ein Timer, dann öffne dafür ein eigenes kleines Fenster.

---

## 5. Was SCOverlay dir bietet

### Allgemein (`host`)

| Aufruf | Wofür |
| :--- | :--- |
| `T(key)` | Dein Text in der Sprache des Nutzers. |
| `GetSetting(key, default)` / `SetSetting(key, value)` | Speichert kurze Texte dauerhaft. |
| `LogInfo(text)` / `LogError(text, ex)` | Schreibt ins Protokoll. |
| `TakeScreenshotAsync()` | Bildschirmfoto als `Image`, auf Wunsch von einem bestimmten Bildschirm. |
| `HideMenu()` | Schliesst das Overlay. |
| `TakeMenuControl(this, onBack)` / `ReleaseMenuControl()` | Zeigt ein eigenes Untermenü im Overlay und gibt es wieder frei. |
| `BlockGameInput(true)` | Tastatur und Maus gehen nicht mehr ans Spiel. Mit `false` wieder freigeben. |
| `RequestHighPerformanceMode(...)` | Schreibt nur noch eine Zeile ins Protokoll. In neuen Addons weglassen. |

### Fenster und Meldungen (`host.Window`)

| Aufruf | Wofür |
| :--- | :--- |
| `ShowToast(text, title, level, seconds)` | Kleine Meldung unten rechts: `Info`, `Success`, `Warning`, `Error`. |
| `ShowRainbowToast(text, title, seconds)` | Dasselbe mit buntem Rand, für besondere Momente. |
| `ShowNotification(options)` | Grosser Text direkt auf dem Bildschirm, für Warnungen im Spiel. |
| `CreateStandardWindow(title)` | Leeres Fenster im Stil von SCOverlay. Der einfachste Weg zur eigenen Oberfläche. |
| `CreateThemedWindow(title)` | Dasselbe, wenn du alles selbst zeichnest. |
| `SetMousePassthrough(true)` | Klicks gehen durch das Overlay hindurch. |

### Töne (`host.Sound`)

`PlayFile(path, volume)` spielt `.mp3` und `.wav`, Lautstärke 0.0 bis 1.0. Gib den vollen Pfad an. Töne aus deinem Addon-Ordner findest du so:

```csharp
string folder = System.IO.Path.GetDirectoryName(GetType().Assembly.Location)!;
_host.Sound.PlayFile(System.IO.Path.Combine(folder, "ding.wav"), 0.5f);
```

### Spielordner (`host.Spiel`)

Hier steht, wo Star Citizen installiert ist: `Kanalordner`, `Kanal`, `GameLog`, `LogBackups`, `GlobalIni` und mehr. `Geaendert` meldet einen Wechsel. **Prüfe zuerst `Bekannt`.** Ist es `false`, sind die Pfade `null`. Rate dann keinen Pfad.

### Andere Addons (`host.Addons`), neu in 0.1.3

Dein Addon kann andere Addons nennen, öffnen und aus der Gallery installieren. Die `Id` ist der Ordnername, zum Beispiel `OrgaStorageAddon`:

```csharp
// using System; using System.Linq; using System.Runtime.CompilerServices;
private void OpenOrInstall(string id)   // nur nach einem Klick des Nutzers
{
    try { OpenOrInstallNow(id); }
    catch (Exception ex) when (ex is MissingMethodException or TypeLoadException)
    { /* älteres SCOverlay: nichts anbieten */ }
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

- **`Liste`** nennt die installierten Addons und alle aus der Gallery, je mit `Id`, `Name`, `Beschreibung` und `Zustand`. Rufe vorher `LadeAsync()` auf, zum Beispiel beim Öffnen deines Fensters. In `Initialize` ist die Liste noch leer.
- **`Geaendert`** meldet jede Änderung der Liste. Melde dich in `Shutdown` wieder ab.
- **SCOverlay fragt den Nutzer vor jedem Installieren selbst** und nennt dabei dein Addon. Ohne sein Ja geschieht nichts, und `InstalliereAsync` liefert `false`. Das neue Addon läuft erst nach einem Neustart von SCOverlay.
- Warte auf `InstalliereAsync` mit `await`. `.Result` und `.Wait()` frieren SCOverlay ein.

---

## 6. Live-Daten aus dem Spiel

SCOverlay verbindet sich einmal mit dem Spiel und gibt die Daten an alle Addons weiter. Dein Addon meldet sich an und bekommt sie:

```csharp
// using System; using System.Linq; using System.Runtime.CompilerServices;
private IDisposable? _live;

public void Initialize(IAddonHost host)
{
    _host = host;
    try { StartLiveData(); }
    catch (Exception ex) when (ex is MissingMethodException or TypeLoadException)
    { /* älteres SCOverlay: ohne Live-Daten weiter */ }
}

[MethodImpl(MethodImplOptions.NoInlining)]
private void StartLiveData() =>
    _live = _host!.Telemetrie.Abonniere(Name, d =>
    {
        // Läuft auf dem UI-Thread. Jeder Teil kann null sein.
        string? place = d.Ort?.Namen.LastOrDefault()?.Anzeige;
        string? ship = d.Fahrzeug?.Name;
    }, maxProSekunde: 1);

public void Shutdown() => _live?.Dispose();
```

| Teil | Inhalt |
| :--- | :--- |
| `Spieler` | Name, Kontostand, CrimeStat, Gesundheit, Sauerstoff, Hunger, Durst, Körpertemperatur |
| `Ort` | System, Planet, Mond, Ort, Rechtszone, Waffenruhe |
| `Auftrag` | Der im Spiel verfolgte Auftrag mit Titel, Ziel und Fortschritt |
| `Fahrzeug` | Name, Klasse, Hersteller, Zustand |
| `Fahrzeug`, seit 0.1.1 | Schilde, Flugwerte, Treibstoff, Warnlampen, Quantensprung, Betriebsart, Strom, Türen, Köder |
| `Fahrzeug`, **neu in 0.1.3** | Waffen am eigenen Sitz, Aussenlicht, Kurs, höchste G-Kraft, Schwenktriebwerke, Flughilfen, beim Quantensprung Reststrecke, Spulen und Kalibrieren |
| `Spieler`, **neu in 0.1.3** | Rolle an Bord, Fortbewegung, Puls, Rausch |
| `Umgebung`, **neu in 0.1.3** | Temperatur, Strahlung, Luft atembar, Druck, Schwerkraft |
| `Spiel`, **neu in 0.1.3** | Hauptmenü, Laden oder im Spiel, Pausenmenü offen, Spielmodus, Leistung |
| `Ereignisse` | Zum Beispiel gestorben, wiederbelebt, Sitz betreten |

- **Dein Addon muss auch ohne Live-Daten laufen.** Der Nutzer schaltet sie selbst ein, und sie können mitten im Spiel aufhören. `Telemetrie.ZustandText` sagt in seiner Sprache, woran es liegt.
- **Zum Nachschlagen `Kennung` und `Klasse` nehmen.** Die angezeigten Namen hängen von der Sprache des Spiels ab.
- **`Spiel.Leistung` fehlt meistens.** Bildrate, Ping und Serverwerte kommen nur, wenn der Nutzer im Spiel zusätzlich «Game Telemetry Debug Info» einschaltet.
- **Du kannst nur lesen.** Lies auch die [Lizenz von CIG](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE). Die Daten dürfen zum Beispiel nicht für Automatik benutzt werden.

**Neue Werte absichern:** Was neu in 0.1.3 ist, fehlt auf älteren Fassungen. Lies es in einer eigenen Methode:

```csharp
// in deinem Behandler
try { ReadNewValues(d); }
catch (Exception ex) when (ex is MissingMethodException or TypeLoadException) { }

[MethodImpl(MethodImplOptions.NoInlining)]
private void ReadNewValues(TelemetrieDaten d)
{
    double? gravity = d.Umgebung?.Schwerkraft;
}
```

---

## 7. Fragen und Hinweise im Launcher

Fragen gehören in den Launcher und nicht in ein eigenes Fenster beim Start:

```csharp
// using System; using System.Runtime.CompilerServices;
private void AskOnce()   // bei jedem Start in Initialize aufrufen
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

SCOverlay merkt sich, was beantwortet ist. Ändere die Kennung (`"size"`) darum nie. Ohne `Antworten` ist es ein Hinweis zum Ausblenden. Ein Addon darf höchstens drei Meldungen gleichzeitig offen haben.

---

## 8. Tasten

```csharp
_host.RegisterHotkey(OpenWindow, "MyAddon_Open", "Ctrl+Shift+K", "Open window");
```

- Melde Tasten **nur in `Initialize`** an.
- Der letzte Text erscheint im Launcher unter **Tasten**.
- Die Reihenfolge ist fest: `Ctrl+`, `Alt+`, `Shift+`, dann der Name aus dem .NET-Enum [`Keys`](https://learn.microsoft.com/dotnet/api/system.windows.forms.keys). Bei einem Tippfehler passiert nichts, und es kommt keine Meldung.
- Gib nie ein `HotkeyControl` aus `GetSettingsControls()` zurück. Es überschreibt deine angemeldete Taste.

**Der Nutzer will die Taste ändern?** Das geht nur in den Einstellungen deines Addons. Bau dort einen Knopf ein:

```csharp
string current = _host.GetSetting("MyAddon_Open", "Ctrl+Shift+K");
if (_host.ShowHotkeyDialog(current, out string newKey))
{
    _host.SetSetting("MyAddon_Open", current);   // nötig, sonst bleibt beim ersten Ändern auch die alte Taste aktiv
    _host.RebindHotkey("MyAddon_Open", newKey);
}
```

**Die Haupttaste übernehmen:** Dein Fenster kann statt des Overlays aufgehen, wenn der Nutzer die Taste von SCOverlay drückt (ab Werk `Shift+F10`). Das kann immer nur ein Addon gleichzeitig.

```csharp
if (_host.RequestExclusiveHotkeyControl(this))   // false, wenn ein anderes Addon sie schon hat
{
    _host.HideMenu();
    _window.Show();
}

public void OnExclusiveHotkey() => _window.Visible = !_window.Visible;

// Beim Schliessen deines Fensters. Nie vergessen!
_host.ReleaseExclusiveHotkeyControl(this);
```

---

## 9. Aussehen und Einstellungen

`host.Nyx` liefert Farben, Schriften, Abstände und fertige Bausteine im Stil von SCOverlay:

- `Color(...)`, `Font(...)`, `Space(...)`, `Radius(...)`. `Scale(...)` rechnet Grössen für den Bildschirm um.
- `DrawSurface`, `DrawButton`, `DrawInput`, `DrawTag`, `DrawText`, `DrawStat`, `DrawDivider`, `DrawIconTile`.
- `ThemeChanged` meldet, wenn du neu zeichnen musst.

**Symbole:** Gib beim Knopf einen `iconKey` an (`timer`, `trade`, `mining`, `scan`, `log`, `settings`, `picture`, `sound`, `sheet`, `table`, `craft`, `accept`, `rep`) oder ein eigenes `Image`.

**WPF:** Setze zusätzlich `<UseWPF>true</UseWPF>`. Im Fenster, nach `InitializeComponent()`:

```csharp
if (host.Nyx.SharedResourceDictionary is ResourceDictionary nyx)
    Resources.MergedDictionaries.Insert(0, nyx);
System.Windows.Forms.Integration.ElementHost.EnableModelessKeyboardInterop(this);
```

Nimm für Farben immer `{DynamicResource}`. **Ohne die letzte Zeile kommt keine Taste in deinem Fenster an**, obwohl alles gesund aussieht.

---

## 10. Regeln und Stolperfallen

- **Eigene Namen.** Einstellungen, Tasten und Texte teilen sich alle Addons. Beginne jeden Schlüssel mit deinem Addon-Namen, zum Beispiel `MyAddon_Volume`.
- **Kein `T()` in `Initialize`.** Dort kommt nur der Schlüssel zurück. Deine Texte sind erst danach bekannt.
- **Andere Threads.** `ShowToast` und `ShowNotification` darfst du von überall aufrufen. Deine eigenen Fenster änderst du nur auf dem UI-Thread, sonst mit `myWindow.BeginInvoke(...)`.
- **Fehler abfangen.** Ein Fehler in einem eigenen Thread beendet ganz SCOverlay. Setz dort immer ein `try/catch`.
- **Schnell bleiben.** Niemand schaltet ein langsames Addon ab. Lade in `Draw` und auf dem UI-Thread nichts Grosses, sonst ruckelt das Overlay für alle.
- **`SCOverlay.API.dll` nie mitliefern.** Eine alte Kopie kann neue Funktionen verdecken.
- **Ältere Fassungen von SCOverlay.** Fehlt dort eine neue Funktion, startet dein Addon nicht, oder es bricht erst beim Aufruf ab. Setz neue Aufrufe darum in eine eigene Methode mit `NoInlining` und das `try/catch` um deren Aufruf, wie in Kapitel 5 und 6.
- **Bestehende Addons laufen weiter.** Wir ergänzen die Schnittstelle nur und nehmen nichts weg.

**Welche Fassung habe ich?** Die `SCOverlay.API.dll` hier gehört zu **SCOverlay 0.1.3**. In den Dateieigenschaften steht weiterhin 0.0.5.0. Fehlt dir zum Beispiel `host.Addons`, lade sie neu herunter.

---

## 11. In die Gallery kommen

Addons in der Gallery installiert man mit einem Klick, und sie bekommen automatische Updates. Dafür gilt:

- **Der Quellcode ist einsehbar.** Wir lesen ihn und bauen das Paket selbst, auch bei jedem Update. Warum, steht in [SECURITY.de.md](../SECURITY.de.md).
- **Das Paket ist sauber.** Aufbau wie in [Kapitel 2](#2-dein-addon-weitergeben), ohne `.pdb` und ohne `SCOverlay.API.dll`.
- **Jede Fassung hat eine höhere Versionsnummer.** Sonst bekommt niemand das Update.
- **Deutsch und Englisch.** Texte im Addon und Beschreibung gibt es in beiden Sprachen.

**So meldest du dich:** Öffne ein [Issue](https://github.com/BlugDeg/SCOverlay-Updates/issues), beschreibe dein Addon und verlinke den Quellcode. Dein Addon bleibt dein Werk, und du wählst die Lizenz selbst.

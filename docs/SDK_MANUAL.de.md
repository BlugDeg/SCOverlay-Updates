<p align="center">
<!-- Readme Links -->
<a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/README.md"><img src="https://img.shields.io/badge/Readme-555?style=for-the-badge" alt="Readme"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/README.md"><img src="https://img.shields.io/badge/EN-555?style=for-the-badge" alt="English"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/README.de.md"><img src="https://img.shields.io/badge/DE-555?style=for-the-badge" alt="Deutsch"></a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<!-- Manual Links -->
<a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/MANUAL.md"><img src="https://img.shields.io/badge/Manual-555?style=for-the-badge" alt="Manual"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/MANUAL.md"><img src="https://img.shields.io/badge/EN-555?style=for-the-badge" alt="English"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/MANUAL.de.md"><img src="https://img.shields.io/badge/DE-555?style=for-the-badge" alt="Deutsch"></a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<!-- Developer/SDK Links -->
<a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/SDK_MANUAL.md"><img src="https://img.shields.io/badge/Developer-007bff?style=for-the-badge" alt="Developer"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/SDK_MANUAL.md"><img src="https://img.shields.io/badge/EN-555?style=for-the-badge" alt="English"></a><!--
--><a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/docs/SDK_MANUAL.de.md"><img src="https://img.shields.io/badge/DE-ff6f00?style=for-the-badge" alt="Deutsch"></a>
</p>

<h1 align="center">SCOverlay Addon SDK (SCOverlay 0.1)</h1>

<p align="center">
  <strong>Das ultimative Entwicklerhandbuch für die SCOverlay-Plattform.</strong>
  <br>
  <em>Aktualisiert für die neuste API-Architektur & Thread-Sicherheit.</em>
</p>

<!-- Badges -->
<p align="center">
  <a href="https://github.com/BlugDeg/SCOverlay-Updates/blob/main/LICENSE.md"><img src="https://img.shields.io/github/license/BlugDeg/SCOverlay-Updates" alt="License"></a>
  <a href="https://scoverlay.it-en.ch/donate"><img src="https://img.shields.io/badge/Donate-support%20the%20project-orange" alt="Donate"></a>
  <a href="https://github.com/BlugDeg/SCOverlay-Updates/issues"><img src="https://img.shields.io/badge/Issue%20Council-Active-brightgreen" alt="Status"></a>
</p>

## Inhaltsverzeichnis

1.  [Kapitel 1: Vision & Architektur](#kapitel-1-vision--architektur)
2.  [Kapitel 2: Quickstart - Ihr erstes Add-on](#kapitel-2-quickstart---ihr-erstes-add-on)
3.  [Kapitel 3: Die `IAddon`-Schnittstelle (Der Vertrag)](#kapitel-3-die-iaddon-schnittstelle-der-vertrag)
4.  [Kapitel 4: Die API-Referenz (Alle Methoden & Parameter)](#kapitel-4-die-api-referenz-alle-methoden--parameter) **(WICHTIG!)**
5.  [Kapitel 5: Hotkey-System & Exklusive Kontrolle](#kapitel-5-hotkey-system--exklusive-kontrolle)
6.  [Kapitel 6: UI & Einstellungen (Modern vs. Legacy)](#kapitel-6-ui--einstellungen-modern-vs-legacy)
7.  [Kapitel 7: Best Practices & Thread-Sicherheit](#kapitel-7-best-practices--thread-sicherheit)
8.  [Kapitel 8: API-Neuerungen seit 0.0.4.0](#kapitel-8-api-neuerungen-seit-0040)
9.  [Kapitel 9: In die Gallery kommen](#kapitel-9-in-die-gallery-kommen)

---

## Kapitel 1: Vision & Architektur

SCOverlay ist ein modularer Host. Der "Core" verwaltet lediglich das Fenster, die Eingaben (RawInput) und die Systemdienste. Die eigentliche Magie kommt von IHNEN, den Add-on-Entwicklern.

*   **Framework:** .NET 8.0 (Windows Desktop / WinForms).
*   **Isolation:** Jedes Add-on ist eine eigene `.dll`.
*   **Sicherheit:** Der `PerformanceWatchdog` überwacht Ihr Add-on. Wenn Ihre `Draw`-Methode zu lange dauert und die FPS des Spiels beeinträchtigt, wird Ihr Add-on zur Laufzeit automatisch deaktiviert ("ejected").

---

## Kapitel 2: Quickstart - Ihr erstes Add-on

### Voraussetzungen
*   Visual Studio 2022 (Workload: .NET Desktopentwicklung)
*   .NET 8 SDK

### 1. Projekt erstellen
Erstellen Sie eine **Klassenbibliothek (Class Library)** für **C#**.

### 2. Die `.csproj` Datei (Automatisierung)
Wir konfigurieren das Projekt so, dass es die API referenziert, aber **nicht** mit in den Ausgabeordner kompiliert (da SCOverlay die API bereits hat). Zudem kopieren wir das fertige Add-on automatisch in Ihren `%AppData%`-Ordner zum Testen.

Ersetzen Sie Ihren `.csproj` Inhalt hiermit:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
    <Nullable>enable</Nullable>
    <Version>1.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <!-- 
      Referenzieren Sie die API DLL. 
      Laden Sie diese aus dem Repo oder nehmen Sie sie aus Ihrem SCOverlay-Installationsordner.
    -->
    <Reference Include="SCOverlay.API">
      <HintPath>C:\Pfad\Zu\Ihrer\SCOverlay.API.dll</HintPath>
      <!-- WICHTIG: Private=false verhindert Versionskonflikte! -->
      <Private>false</Private>
    </Reference>
  </ItemGroup>

  <!-- Auto-Deploy in den AppData Ordner zum Testen -->
  <Target Name="CopyToAppData" AfterTargets="Build">
    <PropertyGroup>
      <AddonDir>$(AppData)\SCOverlay\addons\$(ProjectName)</AddonDir>
    </PropertyGroup>
    <MakeDir Directories="$(AddonDir)" />
    <Copy SourceFiles="$(TargetDir)$(ProjectName).dll" DestinationFolder="$(AddonDir)" />
    <Copy SourceFiles="$(TargetDir)$(ProjectName).pdb" DestinationFolder="$(AddonDir)" Condition="Exists('$(TargetDir)$(ProjectName).pdb')" />
  </Target>

</Project>
```

### 3. Der Code (`MeinAddon.cs`)

```csharp
using SCOverlay.API;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;

namespace MeinErstesAddon
{
    [Addon] // Markiert diese Klasse als Einstiegspunkt
    public class MeinAddon : IAddon
    {
        private IAddonHost? _host;

        public string Name => "Mein Erstes Addon";
        public string Author => "Ihr Name";
        public string Version => "1.0.0";

        public void Initialize(IAddonHost host)
        {
            _host = host;
            _host.LogInfo("Addon initialisiert!");
        }

        public IEnumerable<AddonButton> GetMainMenuButtons()
        {
            yield return new AddonButton(
                id: "btn_hello",
                getLabel: () => "Hallo Welt",
                onClick: () => {
                    // Zeigt ein Pop-up unten rechts (KEIN HUD Overlay!)
                    _host?.Window.ShowToast(
                        "Dies ist eine Nachricht", 
                        "Titel", 
                        NotificationLevel.Success
                    );
                }
            );
        }

        // Pflicht-Methoden (können leer sein)
        public void Shutdown() { }
        public void Draw(Graphics g, Rectangle bounds) { }
        public void OnOverlayVisibilityChanged(bool isVisible) { }
        public void OnExclusiveHotkey() { }
        public IEnumerable<AddonControl> GetSettingsControls() => [];
        public UserControl? GetSettingsControl(IAddonHost host) => null;
        
        // Lokalisierung (Englisch, Deutsch Tuple)
        public IDictionary<string, (string en, string de)> GetLocalizations() 
            => new Dictionary<string, (string, string)>();
    }
}
```

---

## Kapitel 3: Die `IAddon`-Schnittstelle (Der Vertrag)

Jedes Add-on muss diese Schnittstelle implementieren.

| Methode / Eigenschaft | Rückgabetyp | Beschreibung |
| :--- | :--- | :--- |
| `Name`, `Author`, `Version` | `string` | Metadaten für die Anzeige in den Einstellungen. |
| `Initialize(host)` | `void` | **Wichtigste Methode.** Hier erhalten Sie den `IAddonHost`. Speichern Sie diesen in einer Variablen! Hier können Sie auch Events registrieren oder Hintergrund-Tasks starten. |
| `GetMainMenuButtons()` | `IEnumerable<AddonButton>` | Gibt Knöpfe zurück, die in der Leiste am unteren Bildschirmrand erscheinen. Kurze Namen wählen, lange werden gekürzt. |
| `GetSettingsControl(host)` | `UserControl?` | (Modern) Gibt ein komplettes WinForms `UserControl` zurück, das der Launcher unter *Meine Addons* beim Zahnrad zeigt. Ermöglicht komplexe UIs. |
| `GetSettingsControls()` | `IEnumerable<AddonControl>` | (Legacy) Veraltete Methode für einfache Listen-Einstellungen. Nutzen Sie lieber `GetSettingsControl`. |
| `Draw(g, bounds)` | `void` | Wird aufgerufen, wenn das Overlay gezeichnet wird. **Achtung:** Langsamer Code hier verlangsamt das Spiel! Nutzen Sie dies nur für Overlays, die *immer* sichtbar sein müssen (z.B. Fadenkreuz). |
| `OnOverlayVisibilityChanged(visible)` | `void` | Wird gefeuert, wenn der Nutzer das Overlay-Menü öffnet oder schliesst. |
| `OnExclusiveHotkey()` | `void` | Wird aufgerufen, wenn Sie per `RequestExclusiveHotkeyControl` den Haupt-Hotkey übernommen haben und der Nutzer ihn drückt. |
| `GetLocalizations()` | `IDictionary` | Gibt ein Dictionary zurück. Key = ID. Value = Tuple `(string en, string de)`. |
| `Shutdown()` | `void` | Aufräumen. Stoppen Sie Timer, schliessen Sie Fenster und geben Sie Ressourcen frei. |

---

## Kapitel 4: Die API-Referenz (Alle Methoden & Parameter)

Dies ist das Herzstück der Dokumentation. Hier finden Sie alle Funktionen, die Ihnen der `IAddonHost` zur Verfügung stellt.

### 4.1 Der Host (`IAddonHost`)

Der Host ist Ihre Schaltzentrale.

| Methode | Parameter | Beschreibung |
| :--- | :--- | :--- |
| `LogInfo` / `LogError` | `string message` | Schreibt in die `debug.log` und die Entwicklerkonsole (`Strg+Shift+D`). |
| `T` | `string key` | Übersetzt einen Textschlüssel basierend auf der gewählten Sprache (En/De). |
| `RequestExclusiveHotkeyControl` | `IAddon addon` | Versucht, den globalen SCOverlay-Hotkey (z.B. F10) für Ihr Addon zu beanspruchen. Gibt `true` zurück, wenn erfolgreich. |
| `ReleaseExclusiveHotkeyControl` | `IAddon addon` | Gibt den Hotkey wieder frei. **Muss** beim Schliessen Ihres Addon-Fensters aufgerufen werden! |
| `BlockGameInput` | `bool block` | `true` = Maus/Tastatur gehen an das Overlay (Spiel gestoppt). `false` = Eingaben gehen ans Spiel. |
| `TakeMenuControl` | `IAddon, Action onBack` | Ersetzt das Hauptmenü temporär durch Ihr Addon-Menü. |
| `HideMenu` | - | Schliesst das Overlay-Menü komplett. |
| `RequestHighPerformanceMode` | `IAddon, string reason` | Bittet den Performance-Watchdog, kurzzeitig wegzuschauen (z.B. beim Laden grosser Daten). |
| `GetSetting` / `SetSetting` | `key, value` | Speichert einfache Strings persistent in der `settings.json`. Nutzen Sie einen Präfix (z.B. `MeinAddon_Volume`). |
| `TakeScreenshotAsync` | `string? deviceName` | Erstellt einen Screenshot. Optional von einem spezifischen Monitor. Gibt ein `Image` zurück. |

### 4.2 Das Fenster-System (`IAddonHost.Window`)

Hier passierten früher die meisten Fehler ("Toasted User"). Bitte unterscheiden Sie genau!

| Methode | Signatur | Beschreibung & Verwendungszweck |
| :--- | :--- | :--- |
| **`ShowToast`** | `(string msg, string title, NotificationLevel level, int durationSeconds)` | **Das Pop-up unten rechts.**<br>• `level`: `Info`, `Success` (Grün), `Warning` (Gelb), `Error` (Rot).<br>• Nutzen Sie dies für Feedback ("Speichern erfolgreich", "Fehler beim Login"). |
| **`ShowRainbowToast`** | `(string msg, string title, int durationSeconds)` | Ein Toast mit animiertem Regenbogen-Rand. Für besondere "High Score" Momente oder seltene Events. |
| **`ShowNotification`** | `(CustomNotificationOptions options)` | **KEIN POP-UP!** Dies ist ein HUD-Element.<br>Zeigt Text gross und zentriert (oder an anderer Position) *direkt auf dem Bildschirm* an.<br>• Nutzen Sie dies für In-Game Warnungen ("Munition leer!", "Timer abgelaufen"). |
| **`CreateStandardWindow`** | `(string title) -> Form` | Erstellt ein leeres Formular im SCOverlay-Design (Dunkel, Rahmenlos).<br>• **Perfekt für:** Eigene GUIs, Taschenrechner, Browser, etc.<br>• Fügen Sie diesem Formular Standard-WinForms-Controls (`Button`, `Label`) hinzu. |
| **`CreateThemedWindow`** | `(string title) -> Form` | Ähnlich wie StandardWindow, aber "nackter". Eher für benutzerdefiniertes Zeichnen (GDI+) gedacht. Meistens ist `CreateStandardWindow` die bessere Wahl. |

### 4.3 Der Sound-Service (`IAddonHost.Sound`)

| Methode | Parameter | Beschreibung |
| :--- | :--- | :--- |
| `PlayFile` | `string path, float volume` | Spielt eine `.mp3` oder `.wav` Datei ab.<br>• `path`: Kann absolut sein oder relativ zum SCOverlay-Ordner.<br>• `volume`: 0.0 bis 1.0. |

---

## Kapitel 5: Hotkey-System & Exklusive Kontrolle

Möchten Sie, dass Ihr Add-on aufgeht, wenn der Nutzer den SCOverlay-Hotkey drückt (statt des Hauptmenüs)? Das geht so:

```csharp
// 1. Anfordern
if (_host.RequestExclusiveHotkeyControl(this)) 
{
    _host.HideMenu(); // Hauptmenü weg
    MeinFensterOeffnen(); // Ihr Fenster her
}

// 2. Reagieren (in Ihrer IAddon Klasse)
public void OnExclusiveHotkey()
{
    // Wird aufgerufen, wenn Nutzer Hotkey drückt WÄHREND Sie die Kontrolle haben
    if (MeinFenster.Visible) MeinFenster.Hide();
    else MeinFenster.Show();
}

// 3. Freigeben (WICHTIG!)
// Wenn der Nutzer Ihr Fenster explizit schliesst (X-Button):
_host.ReleaseExclusiveHotkeyControl(this);
```

---

## Kapitel 6: UI & Einstellungen (Modern vs. Legacy)

### Die Moderne Methode: `UserControl`
Erstellen Sie in Visual Studio ein neues "Benutzersteuerelement (Windows Forms)". Designen Sie es mit dem Designer (Buttons, Checkboxen, etc.).

In Ihrer `IAddon`-Klasse:
```csharp
public UserControl GetSettingsControl(IAddonHost host)
{
    // Übergeben Sie den Host, damit das Control Themes abrufen oder speichern kann
    return new MeinSettingsControl(host); 
}
```

In Ihrem `UserControl`:
Nutzen Sie `host.Theme_Background`, `host.Theme_Text` etc., um die Farben Ihrer Controls im Konstruktor anzupassen. So sieht Ihr Add-on nativ aus.

---

## Kapitel 7: Best Practices & Thread-Sicherheit

### Das "Cross-Thread Operation" Problem
SCOverlay ist eine UI-Anwendung. Wenn Sie in einem Hintergrund-Thread (z.B. `Task.Run` oder nach einem `HttpClient` Request) etwas an der UI ändern wollen (z.B. `ShowToast`), stürzt die App ab.

**Falsch:**
```csharp
await Task.Run(() => {
    // BUMM! Absturz, da falscher Thread.
    _host.Window.ShowToast("Fertig", "Info", NotificationLevel.Success);
});
```

**Richtig:**
Nutzen Sie das `Form` oder `Control`, das Sie gerade bedienen, zum Synchronisieren. Wenn Sie keines haben, erstellen Sie kurzfristig eines oder nutzen Sie Pattern-Matching, falls der Host Zugriff auf das Main-Form gewährt (via Hacks), aber sauberer ist:

```csharp
// Speichern Sie eine Referenz zu Ihrem Settings-Control oder Fenster
_meinControl.Invoke((MethodInvoker)delegate {
    _host.Window.ShowToast("Fertig", "Info", NotificationLevel.Success);
});
```

### Performance
*   Laden Sie keine grossen Dateien im `Draw`-Loop.
*   Nutzen Sie `RequestHighPerformanceMode`, wenn Sie wissen, dass Sie kurzzeitig viel CPU brauchen.

**Viel Erfolg beim Entwickeln!**

---
## Kapitel 8: API-Neuerungen seit 0.0.4.0

Die `SCOverlay.API.dll` in diesem Repository (`addons/SCOverlay.API.dll`) ist genau die aus **SCOverlay 0.1.0.0**. Ihre Dateiversion lautet weiterhin 0.0.5.0, `Telemetrie` und `Launcher` sind aber neu dazugekommen. Lade sie neu herunter, wenn dir die beiden fehlen. Mitglieder zu `IAddonHost` hinzuzufügen ist binärsicher, ein damit gebautes Addon lädt also auch auf einem älteren Core, solange es die neuen Mitglieder dort nicht *aufruft* (solche Aufrufe absichern, siehe letzter Punkt).

| Mitglied | Wofür |
| :--- | :--- |
| `IAddon.Kurzbeschreibung` | Ein Halbsatz (höchstens 40 Zeichen) zum Addon, im Launcher und als Hinweis beim Zeigen auf den Knopf. Hat eine Standard-Implementierung (leer), ältere Addons übersetzen also weiter. |
| `AddonButton(id, getLabel, onClick, string iconKey)` | Wählt eines der eingebauten Symbole (`timer`, `trade`, `mining`, `scan`, `log`, `settings`, `picture`, `sound`, `sheet`, `table`, `craft`, `accept`, `rep`, ...). Unbekannte Schlüssel zeichnen ein abgerundetes Quadrat. |
| `AddonButton(id, getLabel, onClick, Image icon)` | Ein eigenes Symbol als Bitmap. Läuft auf jedem ausgelieferten Core. |
| `IAddonHost.RegisterHotkey(callback, id, defaultHotkey, string? beschreibung)` | Wie bisher, plus eine kurze Beschreibung, die der Core im Launcher unter *Tasten* neben dem Kürzel zeigt. |
| `IAddonHost.Spiel` (`ISpielPfade`) | Wo Star Citizen installiert ist, einmal vom Core beantwortet und an jedes Addon weitergereicht: `Bekannt`, `Kanalordner`, `Kanal`, `GameLog`, `LogBackups`, `LogDateien(mitBackups)`, `GlobalIni`, `GlobalIniDateien`, dazu ein Ereignis `Geaendert`. **Immer zuerst `Bekannt` prüfen**; „nicht installiert" und „Frage übersprungen" sind gültige Zustände, und dann ist alles `null`. Keinen Pfad selbst raten. |
| `IAddonHost.Nyx` (`INyxTheme`) | Das Design-System: `Color(token)`, `Font(rolle[, designPx])`, `Space`, `Radius`, `Scale(designPx)` für DPI, und fertige GDI+-Aufrufe (`DrawSurface`, `DrawButton`, `DrawInput`, `DrawTag`, `DrawIconTile`, `DrawText`, `DrawStat`, `DrawDivider`). `ThemeChanged` feuert, wenn der Nutzer das Farbschema wechselt. Für **WPF**-Addons ist `SharedResourceDictionary` ein `ResourceDictionary`, das du in dein Fenster einhängst (`Resources.MergedDictionaries.Insert(0, (ResourceDictionary)host.Nyx.SharedResourceDictionary)`); durchgängig `{DynamicResource}` benutzen, dann erreicht ein Themenwechsel dein Fenster live. |
| `IAddonHost.Telemetrie` (`ITelemetrie`), neu in SCOverlay 0.1 | Live-Daten aus dem Spiel: Ort, Schiff, Kontostand, Vitalwerte, verfolgter Auftrag. Nur lesen. Der Core verbindet sich einmal, dein Addon meldet sich mit `Abonniere` an. Siehe unten. |
| `IAddonHost.Launcher` (`ILauncher`), neu in SCOverlay 0.1 | Fragen und Hinweise in der Übersicht des Launchers statt in einem eigenen Fenster: `Zeige`, `Entferne`, `Oeffne`. Bei jedem Start aufrufen, der Core merkt sich, was beantwortet ist. Höchstens drei offene Meldungen je Addon. `Einstellen` ist `true`, solange der Nutzer mit *Overlay zeigen* etwas verstellt; eine Anzeige soll dann auch ohne Spiel erscheinen. |
| `IWindowService.SetMousePassthrough(bool)` | Macht das Overlay klickdurchlässig für HUD-artige Addons. |
| `[Addon(LicenseId = ...)]` | Übersetzt noch, tut nichts. Die Lizenzierung ist entfallen; SCOverlay ist kostenlos. In neuen Addons weglassen. |

**Live-Daten benutzen:**

```csharp
public void Initialize(IAddonHost host)
{
    _host = host;
    try { StartLiveData(); }
    catch (Exception ex) when (ex is MissingMethodException or TypeLoadException) { /* älterer Core: ohne Live-Daten weiter */ }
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

Dein Addon muss auch ohne Live-Daten funktionieren: Der Nutzer schaltet sie selbst ein, und sie können mitten im Spiel aufhören. `Telemetrie.Zustand` sagt, woran es liegt, `ZustandText` fertig in der Sprache des Nutzers. Zum Nachschlagen `Kennung` und `Klasse` nehmen, die Anzeigenamen hängen von der Sprache des Spiels ab. Lies vorher die [Lizenz von CIG](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE): Die Daten dürfen zum Beispiel nicht für Automatik benutzt werden.

Dinge, die echte Zeit kosten und nicht offensichtlich sind:

- **`host.T()` liefert während `Initialize` nur die rohen Schlüssel.** Der Core registriert dein `GetLocalizations()` erst, *nachdem* `Initialize` zurückgekehrt ist. In `Initialize` keinen sichtbaren Text bauen; erst im ersten Timer-Takt oder beim Öffnen eines Fensters.
- **Ein modeless gezeigtes WPF-Fenster nimmt keine Tastatureingabe an**, bis du nach `InitializeComponent()` `System.Windows.Forms.Integration.ElementHost.EnableModelessKeyboardInterop(fenster)` aufrufst. Ohne den Aufruf wirkt das Fenster völlig gesund: es zeichnet, die Maus geht, das Textfeld hat sogar den Fokus, und nichts von dem, was du tippst, kommt an.
- **Nie ein `HotkeyControl` aus `GetSettingsControls()` zurückgeben.** Der Core registriert dafür automatisch ein Kürzel mit leerer Aktion, und das überschreibt den Callback, den du in `Initialize` registriert hast. Kürzel nur in `Initialize` registrieren.
- **Kürzel-Zeichenketten müssen exakt der Schreibweise des Cores entsprechen**, sonst feuern sie stillschweigend nie: `Ctrl+`, dann `Alt+`, dann `Shift+`, dann der Name aus dem .NET-8-Enum `Keys` (zum Beispiel `"Shift+OemSemicolon"` für Shift+Ü auf einer deutschen Tastatur). Ein Tippfehler erzeugt keine Fehlermeldung.
- **Ein neues API-Mitglied auf einem älteren Core aufzurufen wirft in `Initialize` eine `MissingMethodException`, und der Core verschluckt sie**; dein Addon verschwindet dann einfach. Wer ältere Cores unterstützen will, legt den Aufruf in eine eigene Methode mit `[MethodImpl(MethodImplOptions.NoInlining)]` und setzt das `try/catch` um den *Aufruf*; ein `try` um den direkten Zugriff hilft nicht, weil die Ausnahme beim JIT-Übersetzen der umgebenden Methode entsteht, bevor das `try` betreten wird.
- **Keine Kopie von `SCOverlay.API.dll` mit dem Addon ausliefern.** Der Host stellt sie bereit; eine veraltete Kopie neben deiner DLL überschattet die des Hosts und lässt neue Mitglieder verschwinden.

---

## Kapitel 9: In die Gallery kommen

Die Gallery in SCOverlay und auf der Website listet Addons, die Nutzer mit einem Klick installieren können. Was darin steht, ist in [SECURITY.de.md](../SECURITY.de.md) ehrlich beschrieben, und daraus folgt die Regel für die Aufnahme:

- **Gelistet wird nur, was der Betreuer im Quellcode lesen und selbst bauen kann.** Es gibt keine Sandbox und kein Berechtigungsmodell; dass der Betreuer das Paket aus dem Quellcode baut, ist das, was zwischen einem Eintrag und dem Rechner des Nutzers steht. Das gilt auch für Updates.
- **Paketformat:** eine `.zip` namens `<AddonId>.zip` mit genau einem Ordner `<AddonId>/` auf oberster Ebene, darin deine DLL, ihre `.deps.json` und alle Ressourcen, die du zur Laufzeit lädst (Töne, Sheets, Daten). Keine `.pdb`, keine `SCOverlay.API.dll`, keine Reste aus `bin/obj`.
- **Versionierung:** der Updater vergleicht nur Versionsnummern. Ein neu gebautes Paket mit derselben Version erreicht niemanden; `<Version>`/`<AssemblyVersion>`/`<FileVersion>` für jede Veröffentlichung anheben.
- **Beschreibung:** zweisprachig, mit `DE:` und `EN:` als Markern auf eigenen Zeilen; das Overlay zeigt den Teil, der zur Sprache des Nutzers passt.
- **So fängst du an:** ein Issue in diesem Repository öffnen, das Addon beschreiben und auf den Quellcode verlinken. Das Urheberrecht bleibt bei dir, und die Lizenz für dein Addon wählst du selbst.

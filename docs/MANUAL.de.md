<p align="center">
<!-- Readme Links -->
<a href="README.de.md"><img src="../assets/badges/liesmich-555.svg" alt="Liesmich"></a><!--
--><a href="README.md"><img src="../assets/badges/en-555.svg" alt="English"></a><!--
--><a href="README.de.md"><img src="../assets/badges/de-555.svg" alt="Deutsch"></a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<!-- Manual Links -->
<a href="MANUAL.de.md"><img src="../assets/badges/anleitung-007bff.svg" alt="Anleitung"></a><!--
--><a href="MANUAL.md"><img src="../assets/badges/en-555.svg" alt="English"></a><!--
--><a href="MANUAL.de.md"><img src="../assets/badges/de-ff6f00.svg" alt="Deutsch"></a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<!-- Developer/SDK Links -->
<a href="SDK_MANUAL.de.md"><img src="../assets/badges/entwickler-555.svg" alt="Entwickler"></a><!--
--><a href="SDK_MANUAL.md"><img src="../assets/badges/en-555.svg" alt="English"></a><!--
--><a href="SDK_MANUAL.de.md"><img src="../assets/badges/de-555.svg" alt="Deutsch"></a>
</p>

<h1 align="center">SCOverlay Benutzerhandbuch</h1>

<p align="center">
  <strong>SCOverlay und seine Addons installieren, einrichten und benutzen.</strong>
  <br>
  Geschrieben für SCOverlay 0.1.
</p>

---

## Inhalt

1. [Installieren und erster Start](#1-installieren-und-erster-start)
2. [Von einer älteren Version kommen](#2-von-einer-älteren-version-kommen)
3. [Der Launcher](#3-der-launcher)
4. [Das Overlay](#4-das-overlay)
5. [Addons hinzufügen und verwalten](#5-addons-hinzufügen-und-verwalten)
6. [Live-Daten aus dem Spiel](#6-live-daten-aus-dem-spiel)
7. [Die Addons](#7-die-addons)
8. [Updates](#8-updates)
9. [Wenn etwas nicht geht](#9-wenn-etwas-nicht-geht)

---

## 1. Installieren und erster Start

1. Lade die Installationsdatei: **https://scoverlay.com/download/core**
2. Führe sie aus. Windows warnt, weil sie nicht signiert ist: *Weitere Informationen → Trotzdem ausführen*. Wer sie vorher prüfen will, findet die Schritte in [Sicherheit und Datenschutz](../SECURITY.de.md).
3. Starte SCOverlay. Beim ersten Mal zeigt ein **Rundgang**, was es gibt. Er dauert etwa eine Minute. Auf der ersten Seite wählst du die Sprache, auf der letzten deine Addons.
4. Findet SCOverlay den Ordner von Star Citizen nicht, steht in der Übersicht «Spielordner fehlt». Klicke auf **Spielordner wählen** und wähle den Ordner `LIVE`. Einige Addons brauchen ihn, um dein Spiel zu lesen.

Den Rundgang öffnest du jederzeit wieder unter **Einstellungen → Hilfe**.

## 2. Von einer älteren Version kommen

Mit 0.1 ist vieles neu, und **deine bisherigen Addons sind mit Absicht weg**. Alle fangen frisch an und fügen hinzu, was sie möchten.

- Im Rundgang wählt **Meine bisherigen wählen** alles, was du vorher hattest.
- Deine Einstellungen, Tasten und Daten bleiben. Sie kommen mit dem Addon zurück.
- Gelöscht wurde nichts. Die alten Addons liegen in `%appdata%\SCOverlay\addons-vorher`. Eigene Karten aus QuickSheets kommen beim Hinzufügen von selbst mit.
- Addons, die nicht aus der Gallery stammen, bleiben installiert.
- Die Einstellungen sind nicht mehr im Overlay, sondern im Launcher.

## 3. Der Launcher

<p align="center"><img src="../assets/manual/overview-de.png" alt="Übersicht im Launcher" width="720"></p>

Der Launcher öffnet sich, wenn du SCOverlay startest. Schliesst du ihn, läuft SCOverlay weiter. Du findest ihn dann über das Symbol neben der Uhr oder über den Knopf **Launcher** im Overlay.

| Seite | Was du dort findest |
|---|---|
| **Übersicht** | Was bereit ist und was fehlt, mit Knopf daneben. Dazu Fragen und Hinweise der Addons, Updates, wichtige Tasten |
| **Meine Addons** | Ein- und ausschalten, einstellen (Zahnrad), entfernen |
| **Gallery** | Neue Addons |
| **Neuigkeiten** | Was sich geändert hat |
| **Sprache & Infos** | XP, Baupläne und Angaben zu Komponenten in den Texten des Spiels |
| **Spiel einrichten** | Spielordner, RSI Launcher, Live-Daten, Tastenbelegung im Spiel zurückholen, alte Shader löschen |
| **Tasten** | Alle Tasten auf einen Blick |
| **Sicherung** | Einstellungen und Daten der Addons in einer Datei sichern und zurückholen. Passwörter kommen nicht hinein |
| **Einstellungen** | Aussehen, Sprache und Start von SCOverlay |

Unten links startet **RSI Launcher** den Launcher von Star Citizen.

<kbd>Ctrl</kbd> + <kbd>K</kbd> sucht nach Addons, Einstellungen und Tasten.

### Einstellungen

<p align="center"><img src="../assets/manual/settings-de.png" alt="Einstellungen im Launcher" width="720"></p>

- **Overlay:** Farben, Grösse der Leiste und der Fenster. **Overlay zeigen** holt das echte Overlay nach vorne, damit du beim Einstellen siehst, was passiert.
- **SCOverlay:** Sprache, mit Windows starten, was sich beim Start öffnet, Lautsprecher für die Töne.
- **Hilfe:** Rundgang, Fehler melden, Protokoll, Datenordner, SCOverlay beenden.

Alles gilt sofort. Spielordner und Live-Daten (siehe [Abschnitt 6](#6-live-daten-aus-dem-spiel)) stehen unter **Spiel einrichten**.

## 4. Das Overlay

<p align="center"><img src="../assets/manual/overlay-de.jpg" alt="Das Overlay mit Leiste, ExecTimer und Omnia" width="900"></p>
<p align="center"><em>Hier ohne Spiel vor einem leeren Hintergrund.</em></p>

- **<kbd>Shift</kbd> + <kbd>F10</kbd>** öffnet und schliesst es. Die Taste änderst du unter **Tasten**.
- **Die Leiste unten:** Ein Klick öffnet ein Addon, noch ein Klick schliesst es. Rechts stehen Gallery, Tasten, Launcher und Schliessen.
- **Fenster** öffnen sich am Rand. Du kannst sie verschieben, sie bleiben dort.
- **Oben** steht die Uhr, mit Live-Daten auch dein Ort und dein Schiff.
- **Die Taste geht im Spiel nicht?** Schalte unter **Tasten** die Rollen-Taste ein. Dann öffnet zweimal <kbd>Rollen</kbd> das Overlay.

## 5. Addons hinzufügen und verwalten

<p align="center"><img src="../assets/manual/gallery-de.png" alt="Die Gallery" width="720"></p>

- **Hinzufügen:** In der **Gallery** auf **Installieren** klicken. Alle Addons sind gratis.
- **Ausschalten:** Unter **Meine Addons** den Schalter umlegen. Das Addon bleibt installiert.
- **Einstellen:** Unter **Meine Addons** auf das Zahnrad klicken. Dort änderst du auch die Tasten des Addons.
- **Entfernen:** Unter **Meine Addons** auf den Papierkorb klicken.
- **Aus einer Datei:** Unter **Meine Addons** auf **Aus Datei installieren** klicken. Nimm nur Dateien von Leuten, denen du vertraust: Ein Addon darf auf deinem PC alles, was SCOverlay auch darf.

Braucht eine Änderung einen Neustart von SCOverlay, sagt es der Launcher und bietet **Jetzt neu starten** an.

## 6. Live-Daten aus dem Spiel

Star Citizen kann seit Alpha 5.0 Daten an Programme auf deinem PC geben. Addons kennen dann deinen Ort, dein Schiff, deinen Kontostand und den verfolgten Auftrag. **Das ist freiwillig.** Flight Log, Life Signs, Ship Voices und Cinematic Arrival brauchen es, alle anderen gehen auch ohne.

1. Öffne in SCOverlay **Spiel einrichten → Mit dem Spiel verbinden → Einrichten**. Dort steht die Anleitung.
2. Öffne im Spiel die Optionen, Reiter **«Comms, FOIP, VR & Head Tracking»**.
3. Stelle **Local Services Access** auf **Local Only** und **Game Telemetry** auf **Yes**.
4. Lass **Game Telemetry Actions** aus. SCOverlay liest nur.
5. Kopiere die **Game Telemetry Passphrase** in das Feld in SCOverlay, klicke auf **Prüfen** und dann auf **Speichern**.

Das ist **nicht** das Passwort deines RSI-Kontos. Gib dieses nie ein. Drückst du im Spiel auf **Regenerate**, gilt ein neues Passwort. SCOverlay sagt es dir, und du trägst das neue ein.

Die Daten bleiben auf deinem PC. Einzelheiten: [Sicherheit und Datenschutz](../SECURITY.de.md).

## 7. Die Addons

Die Tasten sind die Vorgaben. Du änderst sie beim Zahnrad des Addons.

| Addon | Was es tut | Taste |
|---|---|---|
| **Omnia** | Ein Suchfeld für ganz Star Citizen: Orte, Schiffe, Waren, Ausrüstung, Baupläne, Aufträge und Preise. Geht auch ohne Internet. Auf Wunsch fragst du per Taste oder mit „Hey Omnia" und lässt dir die Antwort vorlesen; einschalten und Anleitung: Launcher, *Meine Addons*, Zahnrad bei Omnia. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>L</kbd>, <kbd>Shift</kbd> + <kbd>F5</kbd>, fragen: <kbd>Shift</kbd> + <kbd>F6</kbd> |
| **OreScout** | Welches Erz es wo gibt und was der Wert auf deinem Scanner bedeutet. Gemerkte Erze klein im Spiel. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> |
| **Workbench** | Alle Baupläne: was du brauchst, was du beim Zerlegen zurückbekommst, welche du schon hast. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> |
| **ExecTimer** | Wann der Executive Hangar in Pyro offen ist und wie lange noch, mit Vorwarnung. | über die Leiste |
| **RepTracker** | Misst den Rufbalken am Bildschirm und zeigt, wie viele Aufträge bis zum nächsten Rang fehlen. | <kbd>Shift</kbd> + <kbd>PageUp</kbd> |
| **CitizenHauler** | Handelsrouten für deinen Laderaum und dein Geld, vom Kauf bis zum Verkauf. Preise von UEXCorp. | <kbd>Shift</kbd> + <kbd>F9</kbd> |
| **Grid Planner (neu)** | Wo jede Kiste im Laderaum hingehört, geordnet nach Halten. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>K</kbd> |
| **Ship Workshop (neu)** | Vergleicht Waffen, Schilde und Antriebe für dein Schiff und zeigt, was ein Umbau kostet. | über die Leiste |
| **Cinematic Arrival (neu)** | Zeigt den Namen gross wie im Film, wenn du an einer Station oder in einer Stadt ankommst, mit Melodie. Braucht die Live-Daten. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>A</kbd> |
| **Ship Voices (neu)** | Gibt jedem Schiff eine eigene Stimme, die dich warnt. 20 Persönlichkeiten. Braucht die Live-Daten. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>V</kbd> |
| **Flight Log (neu)** | Schreibt deine Sitzung mit: Verdienst, Schiffe, Orte und Aufträge. Braucht die Live-Daten. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> |
| **Crew Split (neu)** | Teilt den Verdienst eurer Gruppe auf und sagt, wer wem wie viel überweist. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>U</kbd> |
| **Ready Timer (neu)** | Meldet sich, wenn Herstellung, Schiff oder Raffinerie fertig sind. Du tippst die Restzeit ein. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>T</kbd> |
| **Life Signs (neu)** | Warnt, bevor Sauerstoff, Gesundheit, Temperatur, Trinken oder Essen knapp werden. Braucht die Live-Daten. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> |
| **QuickSheets** | Deine eigenen Karten und Anleitungen über dem Spiel, sortiert wie in einem Karteikasten. | über die Leiste |
| **OrgaStorage** | Gemeinsame Tabellen für deine Organisation. Braucht ein Konto auf der Website, dort liegen die Tabellen. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> |
| **Wingman** | Nimmt Aufträge an, die deine Gruppe teilt. Drückt dafür eine Taste im Spiel. | <kbd>Shift</kbd> + <kbd>Ü</kbd> |
| **MouseMover** | Warnt dich, wenn du zu lange nichts machst, und bewegt danach die Maus. | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>M</kbd> |
| **BetterPicture** | Bilder im Spiel aufnehmen und gleich bearbeiten. | <kbd>Shift</kbd> + <kbd>F12</kbd> |

### Gut zu wissen

- **QuickSheets:** Lege eigene Bilder (`.png`, `.jpg`) in den Ordner für Karten, ein Klick im Addon öffnet ihn. Jeder Unterordner wird ein Register. Heisst ein Bild wie ein Ort, zum Beispiel `Lorville.png`, erscheint es mit Live-Daten dort zuvorderst.
- **ExecTimer:** Der Zyklus verschiebt sich mit Patches und Neustarts der Server. Das Addon gleicht ihn über das Internet ab.
- **OrgaStorage:** Verbinde das Addon einmal mit deinem Konto auf der Website. Den Code gibst du auf https://scoverlay.com/verbinden ein.
- **Workbench:** Welche Baupläne du hast, liest es aus dem Protokoll des Spiels auf deinem PC. Die Liste kann darum unvollständig sein.
- **Ready Timer:** Das Spiel verrät nicht, wann etwas fertig ist. Du tippst die Zeit vom Terminal ab, zum Beispiel «2h 15m».
- **Wingman und MouseMover:** Beide senden Eingaben. Cloud Imperium Games kann das als unerlaubte Automatik ansehen. Ob du sie benutzt, entscheidest du. Wingman ist nach jedem Start ausgeschaltet.

## 8. Updates

- Neue Versionen erscheinen in der **Übersicht**. Ein Klick auf **Alle einspielen**, danach startet SCOverlay neu.
- Während du spielst, kommt nur ein kurzer Hinweis. Mitten im Spiel wird nichts eingespielt.
- Jeder Download wird anhand seiner Prüfsumme (SHA-256) kontrolliert. Passt sie nicht, wird er gelöscht.
- Tasten, Sprache und Spielordner bleiben bei einem Update erhalten.

## 9. Wenn etwas nicht geht

**Windows oder mein Virenscanner warnt.**
SCOverlay ist nicht signiert, darum warnt Windows bei jeder neuen Version. Du kannst prüfen, ob die Datei wirklich von der Website stammt: [Sicherheit und Datenschutz](../SECURITY.de.md) zeigt, wie. Dort steht auch, warum SCOverlay Tasten mitliest.

**Die Taste tut im Spiel nichts.**
Schalte unter **Tasten** die Rollen-Taste ein und drücke zweimal <kbd>Rollen</kbd>. Prüfe auch, ob im Spiel etwas anderes auf der Taste liegt.

**Meine Addons sind weg.**
Beim Umstieg auf 0.1 ist das Absicht, siehe [Abschnitt 2](#2-von-einer-älteren-version-kommen). Später: Ein Addon, das nicht startet, steht in der Übersicht. Entferne es und füge es aus der Gallery neu hinzu.

**Ich spiele auf dem PTU oder habe das Spiel verschoben.**
**Spiel einrichten → Ordner von Star Citizen → Ändern.**

**Die Live-Daten kommen nicht an.**
Unter **Spiel einrichten → Live-Daten lesen** steht, woran es liegt.

**Meine Tasten im Spiel sind nach einem Patch weg.**
Der Launcher merkt es und fragt. Ein Klick auf **Zurückholen** schreibt deine letzte Belegung zurück, Star Citizen muss dafür beendet sein.

**Wo liegen meine Daten?**
**Einstellungen → Datenordner → Öffnen.** Es ist `%appdata%\SCOverlay`.

**Ich brauche Hilfe.**
Melde es auf GitHub: **https://github.com/BlugDeg/SCOverlay-Updates/issues**, gern auf Deutsch. Schalte vorher unter **Einstellungen → Hilfe** das Protokoll ein, wiederhole den Fehler und hänge die passenden Zeilen aus `debug.log` an. Entferne, was privat ist. Ohne GitHub-Konto: [Discord](https://discord.com/invite/fAqJaKkaUV).

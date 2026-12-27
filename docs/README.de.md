<p align="center">
  <!-- Readme Links -->
  <a href="README.de.md"><img src="https://img.shields.io/badge/Liesmich-007bff?style=for-the-badge" alt="Liesmich"></a><!--
  --><a href="README.md"><img src="https://img.shields.io/badge/EN-555?style=for-the-badge" alt="English"></a><!--
  --><a href="README.de.md"><img src="https://img.shields.io/badge/DE-ff6f00?style=for-the-badge" alt="Deutsch"></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <!-- Manual Links -->
  <a href="MANUAL.de.md"><img src="https://img.shields.io/badge/Anleitung-555?style=for-the-badge" alt="Anleitung"></a><!--
  --><a href="MANUAL.md"><img src="https://img.shields.io/badge/EN-555?style=for-the-badge" alt="English"></a><!--
  --><a href="MANUAL.de.md"><img src="https://img.shields.io/badge/DE-555?style=for-the-badge" alt="Deutsch"></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <!-- Developer/SDK Links -->
  <a href="SDK_MANUAL.de.md"><img src="https://img.shields.io/badge/Entwickler-555?style=for-the-badge" alt="Entwickler"></a><!--
  --><a href="SDK_MANUAL.md"><img src="https://img.shields.io/badge/EN-555?style=for-the-badge" alt="English"></a><!--
  --><a href="SDK_MANUAL.de.md"><img src="https://img.shields.io/badge/DE-555?style=for-the-badge" alt="Deutsch"></a>
</p>

<!-- Kopf: Logo, Titel, Untertitel -->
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
  <strong>Dein modularer Cockpit-Assistent für Star Citizen.</strong>
  <br>
  Ein kostenloses, leichtgewichtiges In-Game-Overlay, das du mit Addons erweiterst.
</p>

<!-- Badges -->
<p align="center">
  <a href="https://scoverlay.it-en.ch/"><img src="https://img.shields.io/badge/Website-scoverlay.it--en.ch-007bff" alt="Website"></a>
  <a href="https://scoverlay.it-en.ch/download/core"><img src="https://img.shields.io/badge/Download-neuester%20Installer-brightgreen" alt="Download"></a>
  <a href="https://scoverlay.it-en.ch/donate"><img src="https://img.shields.io/badge/Spenden-Projekt%20unterst%C3%BCtzen-orange" alt="Spenden"></a>
  <a href="../SECURITY.de.md"><img src="https://img.shields.io/badge/Sicherheit-was%20es%20auf%20deinem%20PC%20tut-555" alt="Sicherheit"></a>
  <a href="../LICENSE.md"><img src="https://img.shields.io/badge/Lizenz-kostenlos-555" alt="Lizenz"></a>
</p>

---

## Was ist SCOverlay?

SCOverlay ist ein kleines Windows-Programm für Star Citizen. Es hat zwei Teile:

- **Der Launcher** auf dem Desktop: Addons hinzufügen, Updates, Neuigkeiten und alle Einstellungen.
- **Das Overlay** im Spiel: <kbd>Shift</kbd> + <kbd>F10</kbd> zeigt unten eine Leiste mit deinen Addons. Sie öffnen sich am Rand, die Bildmitte bleibt frei.

<p align="center"><img src="../assets/manual/overlay-de.jpg" alt="Das Overlay: Leiste unten, ExecTimer oben, Omnia rechts" width="900"></p>
<p align="center"><em>Das Overlay, hier ohne Spiel vor einem leeren Hintergrund.</em></p>

Alles, was du benutzt, ist ein **Addon**. Du wählst selbst, welche du möchtest.

## Gratis, getragen von Spenden

SCOverlay und alle Addons sind gratis. Es gibt keinen Lizenzschlüssel und kein Abo, und du brauchst kein Konto (Ausnahme: OrgaStorage). Wenn dir SCOverlay etwas bringt, kannst du freiwillig spenden: **https://scoverlay.it-en.ch/donate**

## Was es kann

- **16 Addons** in der Gallery, mit einem Klick hinzugefügt.
- **Live-Daten aus dem Spiel**, wenn du willst: Addons kennen dann deinen Ort, dein Schiff und deinen Kontostand. Du schaltest es selbst ein, und die Daten bleiben auf deinem PC. SCOverlay liest nur.
- **Updates** für SCOverlay und jedes Addon. Jeder Download wird vor dem Einspielen anhand seiner Prüfsumme (SHA-256) kontrolliert.
- **Tasten**, die im Spiel funktionieren und sich ändern lassen.
- **Deutsch und Englisch.**
- **Offengelegt:** Was das Programm auf deinem PC liest, schreibt und sendet, steht in [Sicherheit und Datenschutz](../SECURITY.de.md).

<p align="center"><img src="../assets/manual/overview-de.png" alt="Der Launcher mit der Übersicht" width="720"></p>

## Herunterladen und installieren

1. **Installationsdatei laden:** https://scoverlay.it-en.ch/download/core
   Die Website ist die massgebliche Quelle. Die Releases auf dieser GitHub-Seite sind alt.
2. **Datei ausführen.** Windows warnt, weil sie nicht signiert ist. Wähle *Weitere Informationen → Trotzdem ausführen*. Warum das so ist und wie du die Datei vorher prüfst, steht in [Sicherheit und Datenschutz](../SECURITY.de.md).
3. **SCOverlay starten.** Ein kurzer Rundgang zeigt dir alles. Am Ende wählst du deine Addons.
4. **Star Citizen starten** und <kbd>Shift</kbd> + <kbd>F10</kbd> drücken.

**Du kommst von einer älteren Version?** Mit 0.1 sind deine Addons mit Absicht weg, alle fangen frisch an. Deine Einstellungen und Daten bleiben und kommen mit dem Addon zurück.

Mehr dazu in der [Anleitung](MANUAL.de.md).

## Addons

Alle findest du in der Gallery im Launcher und auf der [Website](https://scoverlay.it-en.ch/gallery).

| Addon | Was es tut |
|---|---|
| **Omnia** | Ein Suchfeld für ganz Star Citizen: Orte, Schiffe, Waren, Ausrüstung, Baupläne, Aufträge und Preise. Geht auch ohne Internet. |
| **OreScout** | Welches Erz es wo gibt und was der Wert auf deinem Scanner bedeutet. Gemerkte Erze klein im Spiel. |
| **Workbench** | Alle Baupläne: was du brauchst, was du beim Zerlegen zurückbekommst, welche du schon hast. |
| **ExecTimer** | Wann der Executive Hangar in Pyro offen ist und wie lange noch, mit Vorwarnung. |
| **RepTracker** | Misst den Rufbalken am Bildschirm und zeigt, wie viele Aufträge bis zum nächsten Rang fehlen. |
| **CitizenHauler** | Handelsrouten für deinen Laderaum und dein Geld, vom Kauf bis zum Verkauf. Preise von UEXCorp. |
| **Grid-Planer (neu)** | Wo jede Kiste im Laderaum hingehört, geordnet nach Halten. |
| **Flugbuch (neu)** | Schreibt deine Sitzung mit: Verdienst, Schiffe, Orte und Aufträge. Braucht die Live-Daten. |
| **Crew-Kasse (neu)** | Teilt den Verdienst eurer Gruppe auf und sagt, wer wem wie viel überweist. |
| **Abholbereit (neu)** | Meldet sich, wenn Herstellung, Schiff oder Raffinerie fertig sind. Du tippst die Restzeit ein. |
| **Lebenszeichen (neu)** | Warnt, bevor Sauerstoff, Gesundheit, Temperatur, Trinken oder Essen knapp werden. Braucht die Live-Daten. |
| **QuickSheets** | Deine eigenen Karten und Anleitungen über dem Spiel, sortiert wie in einem Karteikasten. |
| **OrgaStorage** | Gemeinsame Tabellen für deine Organisation. Braucht ein Konto auf der Website, dort liegen die Tabellen. |
| **Wingman** | Nimmt Aufträge an, die deine Gruppe teilt. Drückt dafür eine Taste im Spiel. |
| **MouseMover** | Warnt dich, wenn du zu lange nichts machst, und bewegt danach die Maus. |
| **BetterPicture** | Bilder im Spiel aufnehmen und gleich bearbeiten. |

SCOverlay ist ein unabhängiges Fanprojekt. Roberts Space Industries und Cloud Imperium Games unterstützen oder empfehlen es nicht. Wingman und MouseMover senden Eingaben. Cloud Imperium Games kann das als unerlaubte Automatik ansehen, ob du sie benutzt, entscheidest du.

## Sicherheit und Vertrauen

Der Kern ist nicht quelloffen. Damit du das nicht einfach glauben musst, listet [SECURITY.de.md](../SECURITY.de.md) genau auf, welche Hosts die Anwendung kontaktiert, welche Dateien sie schreibt, was ihr Eingabe-Horcher tut und wie das Vertrauensmodell für Addons aussieht, in einer Form, die du mit Firewall oder Process Monitor nachprüfen kannst. Es sagt auch klar, was es nicht gibt: keine Code-Signierung, kein unabhängiges Audit, keine Sandbox für Addons.

## Dokumentation

- [Benutzerhandbuch](MANUAL.de.md) (Deutsch) · [User manual](MANUAL.md) (English)
- [SDK-Handbuch](SDK_MANUAL.de.md) für Addon-Entwickler (Deutsch) · [SDK manual](SDK_MANUAL.md) (English)
- [Sicherheit und Datenschutz](../SECURITY.de.md) (Deutsch) · [Security and privacy](../SECURITY.md) (English)
- [Patchnotes](https://scoverlay.it-en.ch/patchnotes) auf der Website

## Mach mit

- **Fehler gefunden oder eine Idee?** Öffne ein [Issue](https://github.com/BlugDeg/SCOverlay-Updates/issues). Deutsch ist genauso willkommen wie Englisch.
- **Ein Addon bauen?** Das [SDK-Handbuch](SDK_MANUAL.de.md) bringt dich in wenigen Minuten vom leeren Projekt zum funktionierenden Addon. Ein Addon ist dein Werk und bleibt es.

## Lizenz

SCOverlay ist kostenlos unter einer proprietären Lizenz: frei benutzen, aber die Anwendung selbst nicht weiterverbreiten oder verändern. Addons, die du schreibst, gehören dir. Der volle Text steht in [LICENSE.md](../LICENSE.md).

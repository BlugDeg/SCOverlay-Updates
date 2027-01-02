# Sicherheit und Datenschutz

*Stand: 1. Januar 2027, geprüft gegen SCOverlay 0.1.3.0. English version: [SECURITY.md](SECURITY.md).*

SCOverlay ist ein kostenloses, spendenfinanziertes Desktop-Overlay für Star Citizen, geschrieben von einer Person. Der Kern ist nicht quelloffen. Dieses Dokument richtet sich an Leute, die vernünftigerweise wissen wollen, was ein Programm ohne einsehbaren Quellcode auf ihrem Rechner tut, bevor sie es starten. Alles hier ist so formuliert, dass du es **selbst nachprüfen** kannst, mit einem Firewall-Protokoll, Process Monitor oder Wireshark; nichts hier verlangt, mir zu glauben.

Es sagt ausserdem klar, was SCOverlay **nicht** bietet. Lieber liest du hier ein ehrliches „Nein", als es später zu entdecken.

SCOverlay ist ein unabhängiges Fanprojekt. Es wird von Roberts Space Industries und Cloud Imperium Games weder unterstützt noch empfohlen.

## 1. Was vorhanden ist und was nicht

| Frage | Antwort |
|---|---|
| Sind Installer oder Programmdatei code-signiert? | **Nein.** Windows SmartScreen warnt beim ersten Start. Abschnitt 2 zeigt, wie du einen Download stattdessen prüfst. |
| Werden Prüfsummen veröffentlicht? | **Ja.** Jede Fassung des Kerns und jedes Addons wird mit ihrer SHA-256 über die Update-API veröffentlicht, und der Client prüft diese Summe, bevor er etwas entpackt. |
| Sendet SCOverlay Nutzungsdaten, Absturzberichte oder Analytik? | **Nein.** Die Anwendung sendet keine Nutzungsdaten, keine Kennungen und keine Hardware-Informationen. Wenn sie nach Updates und Neuigkeiten fragt, sieht und protokolliert der Server aber die IP-Adresse; siehe Abschnitt 2. |
| Liest SCOverlay Live-Daten aus dem Spiel? | **Nur wenn du es einschaltest.** Sie bleiben auf deinem PC. Siehe Abschnitt 4. |
| Kann ein Addon etwas ins Internet senden, das ich eingebe? | **Drei können es, alle nur, wenn du sie dafür benutzt:** OrgaStorage (gemeinsame Tabellen), CitizenHauler (Preismeldung an UEXCorp, Frachtaufträge an unsere Website) und Workbench (Baupläne an unsere Website). Siehe Abschnitt 6. |
| Braucht es ein Konto? | **Nein.** OrgaStorage kann mit einem Website-Konto gekoppelt werden, und für Preismeldungen in CitizenHauler brauchst du ein Konto bei UEXCorp. Willst du Frachtaufträge oder Baupläne senden, meldest du dich mit deinem SCOverlay-Konto an. Alles davon ist freiwillig. |
| Wurde der Code unabhängig geprüft (Audit)? | **Nein**, und es ist keines geplant. Ein spendenfinanziertes Hobbyprojekt kann das nicht bezahlen. |
| Sind Addons in einer Sandbox oder mit Berechtigungen versehen? | **Nein.** Siehe Abschnitt 5. Das ist die wichtigste Einschränkung in diesem Dokument. |

## 2. Downloads und Updates

**Woher die Dateien kommen.** Die Website `scoverlay.com` ist die Steuerzentrale. Antwortet sie nicht, fragt die Anwendung unter der bisherigen Adresse `scoverlay.it-en.ch`; beide zeigen auf denselben Server. Beim Prüfen auf Updates fragt die Anwendung `https://scoverlay.com/api/updates` (alle Produkte in einer Anfrage) oder `https://scoverlay.com/api/updates/<produkt>`. Die Antwort enthält die Version, die Dateigrösse, die **SHA-256** der Datei und einen kurzlebigen Download-Link auf `release-assets.githubusercontent.com`. Die eigentlichen Dateien liegen als GitHub-Release-Assets in privaten Repositories; die Website holt je Anfrage einen frischen signierten Link, der Client hält also nie eine GitHub-Zugangsberechtigung.

**Wie der Client prüft.** Die heruntergeladene Datei wird gehasht und mit der SHA-256 aus der API-Antwort verglichen. Bei Abweichung wird die Datei gelöscht und das Update abgebrochen. Das schützt vor einem beschädigten oder veränderten Download. Es schützt **nicht** vor einer kompromittierten Website, die Datei und Prüfsumme gleichzeitig fälscht, und es sagt nichts darüber, was die Software tut.

**Einen Download selbst prüfen.** Die Prüfsumme ist öffentlich, du kannst sie also unabhängig von der App vergleichen:

```powershell
# 1. Die API fragen, was sie gerade ausliefert (Version, sha256)
Invoke-RestMethod https://scoverlay.com/api/updates/core | Select-Object version, @{n='sha256';e={$_.asset.sha256}}

# 2. Die heruntergeladene Datei hashen und vergleichen
Get-FileHash .\SCOverlay-Setup-0.1.0.0.exe -Algorithm SHA256
```

Ersetze `core` durch den Produktschlüssel eines Addons (zum Beispiel `wingman`, `orescout`, `omnia`), um ein Addon-Paket zu prüfen.

**Wann die App mit dem Server spricht.** Beim Start (Update-Prüfung, danach die Abfrage der Rundnachricht), danach alle zwei Stunden für Updates und einmal pro Minute für die Rundnachricht (eine winzige Anfrage mit ETag, fast immer beantwortet mit „nichts Neues"), und wenn der Launcher, die Gallery oder ein Addon die Liste der Addons braucht. Öffnest du die Spendenseite im Launcher, lädt er die Namen der Spender. Hast du unter *Sprache & Infos* „English" oder „Deutsch" gewählt, fragt er beim Start und alle sechs Stunden nach neuen Texten und Missionswerten (Abschnitt 3). Alles sind reine HTTPS-`GET`-Anfragen; der Kern sendet nie ein `POST`. **Ein Download beginnt erst, wenn du ihn auslöst oder bestätigst.** Updates, die während des Spielens gefunden werden, werden nur gemeldet.

**Was ein Server dabei sieht.** Wie bei jeder Website sieht die Gegenstelle deine IP-Adresse und die Uhrzeit der Anfrage. Der Kern schickt dazu nur den Namen des Programmteils (zum Beispiel `SCOverlay-Updater/2.0`), keine Kennung von dir oder deinem PC. Beide Adressen liegen hinter Cloudflare, das die Anfragen durchleitet.

**Was davon gespeichert wird.** Mein Server protokolliert jede Anfrage: Zeitpunkt, IP-Adresse, aufgerufene Adresse und Name des Programmteils. Das Protokoll wird nach rund fünf Wochen überschrieben. Weil SCOverlay jede Minute nach der Rundnachricht fragt, liesse sich daraus ablesen, wann es an einem Internetanschluss lief. Lädst du in Omnia Einzelheiten nach, steht dort auch, welcher Eintrag es war. Ich benutze das Protokoll, um Fehler zu suchen, Missbrauch abzuwehren und zu zählen, wie viele SCOverlay benutzen. Damit jeder Anschluss beim Zählen nur einmal zählt, bildet der Server aus der IP-Adresse einen Prüfwert mit einem zufälligen Schlüssel. Beides wird am Ende des Tages, der Woche und des Monats gelöscht. Übrig bleiben nur Anzahlen. Ein Profil über einzelne Personen erstelle ich nicht. Für Besuche auf der Website mit dem Browser gilt die Seite [Rechtliches](https://scoverlay.it-en.ch/legal).

**Das grosse Update auf 0.1.0.0.** Beim ersten Start legt diese Fassung die bisherigen Addons aus der Gallery einmalig beiseite, nach `%AppData%\SCOverlay\addons-vorher\`. Du wählst danach selbst, welche du wieder willst. Deine Einstellungen und Daten bleiben erhalten.

## 3. Was die Anwendung auf deinem System tut

Geprüft gegen den Quellcode von 0.1.3.0. Wenn du ein Verhalten findest, das hier nicht steht, ist das ein Fehler in der Software oder in diesem Dokument, und ich will davon wissen.

### Netzwerk

| Host | Zweck | Wann |
|---|---|---|
| `scoverlay.com`, ersatzweise `scoverlay.it-en.ch` | Update-Prüfung, Gallery-Liste, Rundnachricht, Namen der Spender, Missionswerte für die Spieltexte | Siehe Abschnitt 2 |
| `release-assets.githubusercontent.com` | Der eigentliche Download eines Updates oder Addon-Pakets | Nur nachdem du eine Installation ausgelöst oder bestätigt hast |
| `raw.githubusercontent.com` | Vorschaubilder der Addons | Wenn Gallery, Launcher oder Rundgang ein Bild zeigen, das noch nicht auf deinem PC liegt |
| `raw.githubusercontent.com` | Die deutsche Übersetzung des Spiels von SC Deutsch | Nur wenn du unter *Sprache & Infos* „Deutsch" wählst, danach beim Start und alle sechs Stunden |
| `127.0.0.1:2942` (dein eigener PC) | Live-Daten aus dem laufenden Star Citizen | Nur wenn du sie einschaltest; siehe Abschnitt 4 |

Das ist die vollständige Liste für den Kern. Was einzelne Addons kontaktieren, steht in Abschnitt 6. Links, die sich in deinem Browser öffnen (Spenden bei `donate.stripe.com`, GitHub), sind keine Verbindungen, die die Anwendung selbst aufbaut. Fassungen vor 0.0.4.0 haben die GitHub-API direkt für ihre Update-Prüfung angesprochen; aktuelle Fassungen tun das nicht.

### Dateien und Registry

| Ort | Inhalt |
|---|---|
| `%AppData%\SCOverlay\settings.json` | Alle Einstellungen, einschliesslich Tastenkürzel und der Addon-Einstellungen, die über die Host-API gespeichert werden. **Klartext.** Daneben die vorige Fassung (`.alt`) und, falls die Datei einmal beschädigt war, diese als `.defekt-…`. |
| `%AppData%\SCOverlay\telemetrie.dat` | Das Passwort für die Live-Daten des Spiels, DPAPI-verschlüsselt unter deinem Windows-Benutzer. Es ist nicht das Passwort deines RSI-Kontos. |
| `%AppData%\SCOverlay\debug.log` | Diagnoseprotokoll, **nur wenn du es einschaltest**. Es hält Ereignisse und die **Namen** ausgelöster Tastenkürzel fest, nie rohe Tastendrücke. Der Kern schreibt keine Live-Daten hinein. |
| `%AppData%\SCOverlay\log\` | Protokoll der Updates. CitizenHauler legt hier ein Protokoll seiner Abfragen ab, das nach 7 Tagen gelöscht wird. |
| `%AppData%\SCOverlay\addons\<AddonName>\` | Installierte Addons, ein Ordner je Addon. |
| `%AppData%\SCOverlay\addons-vorher\` | Addons, die das grosse Update beiseitegelegt hat. Du kannst den Ordner löschen, wenn du sie nicht mehr brauchst. |
| `%AppData%\SCOverlay\AddonData\` und Ordner mit dem Namen eines Addons | Daten einzelner Addons; siehe Abschnitt 6. |
| `%AppData%\SCOverlay\Resources\` | Töne, Symbole und Schriften des Programms. |
| `%AppData%\SCOverlay\spieltexte\` | Nur mit eingerichteten Spieltexten: die geladenen Texte und Missionswerte, deine Auswahl, eine Sicherung der vorherigen Spieltexte und welche Baupläne laut deinen Spielprotokollen dir gehören. |
| `%AppData%\SCOverlay\spieltasten\` | Bis zu 20 Kopien deiner Tastenbelegung aus dem Spiel, damit du sie nach einem Patch zurückholen kannst. |
| `%AppData%\SCOverlay\spielprofil\` | Kopien von Tastenbelegung, Einstellungen, gespeicherten Belegungen und Figuren aus dem Spiel, höchstens zehn frühere Stände. Ohne das Passwort der Live-Daten. |
| `%AppData%\SCOverlay\usercfg\` | Nur wenn du unter *Grafik & Leistung* etwas änderst: Kopien deiner `user.cfg`, deine früheren Werte aus dem Spielmenü und deine Profile. |
| `%AppData%\SCOverlay\spielstand.json` | Für die Übersicht: durchschnittliche Auslastung von Prozessor und Grafikkarte der letzten Spielrunde, Bilder pro Sekunde, Namen der beiden Teile und die eingestellte Grafik. Mit eingeschalteten Live-Daten auch dein letzter Kontostand im Spiel. |
| `%AppData%\SCOverlay\sicherungen\` | Dein bisheriger Stand, bevor eine Sicherung zurückgeholt wurde. Höchstens die letzten drei. |
| Eine Datei, die du selbst wählst | Nur wenn du auf „Sichern" klickst oder das wöchentliche Sichern einschaltest: Einstellungen und Daten der Addons als Zip. Bei „Exportieren": Tasten, Einstellungen und Figuren aus dem Spiel. |
| `%AppData%\SCOverlay\cache\gallery\` | Vorschaubilder für die Gallery. |
| `%LocalAppData%\SCOverlay\fonts\` | Die eingebetteten UI-Schriften, entpackt, damit Windows sie von der Platte laden kann. |
| `%TEMP%` | Heruntergeladene Pakete während einer Installation. |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | **Nur**, wenn „Mit Windows starten" eingeschaltet ist. Bei der ersten Installation ist das Kästchen dafür schon angekreuzt; nimm das Häkchen weg, wenn du es nicht willst. Beim Ausschalten im Launcher wird der Eintrag wieder entfernt. |
| `HKLM` und `HKCU`, `…\CurrentVersion\Uninstall` | Nur gelesen, um den RSI Launcher auf deinem PC zu finden. |
| Dein Star-Citizen-Ordner | Der Kern fragt, wo das Spiel installiert ist, damit Addons `Game.log` und die Lokalisierungsdateien lesen können. Für „English" liest er zudem die englischen Texte aus `Data.p4k`. **Geschrieben wird dort nur auf deinen Klick: wenn du unter *Sprache & Infos* „English" oder „Deutsch" wählst, unter *Grafik & Leistung* etwas änderst oder Tasten, Einstellungen oder Figuren zurückholst;** siehe unten. |

**Spieltexte (*Sprache & Infos*).** Das ist anfangs aus. Wählst du „English" oder „Deutsch", schreibt SCOverlay zwei Dateien in deinen Spielordner: `global.ini` unter `data\Localization\english\` oder `data\Localization\german_(germany)\` mit den Texten samt deinen Infos und die Einträge `g_language` und `g_languageAudio` in `user.cfg`. Andere Zeilen in `user.cfg` bleiben unverändert. Es schreibt nie, solange das Spiel läuft, und ändert keine Programmdatei des Spiels. Die englischen Texte liest es aus `Data.p4k` auf deinem PC; diese Datei wird nur gelesen, und nichts davon wird gesendet. Nach einem Patch des Spiels liest es sie neu; bis dahin können neue Texte im Spiel fehlen, darum lass SCOverlay nach einem Patch einmal laufen, bevor du spielst. Hat ein anderes Programm diese Texte eingerichtet, fragt SCOverlay zuerst. Sollen deine Baupläne markiert werden, liest es dafür `Game.log` und ihre Sicherungen, nur auf deinem PC. „Original" stellt den Zustand von vorher wieder her. **Wähle „Original", bevor du SCOverlay deinstallierst,** sonst bleiben die geänderten Texte im Spiel. Die deutsche Übersetzung stammt von der Community SC Deutsch, nicht von Cloud Imperium Games.

**Grafik & Leistung.** Änderst du hier etwas, schreibt SCOverlay genau diese Einstellung in die `user.cfg` in deinem Spielordner. Einstellungen, die es auch im Spielmenü gibt, ändert es einzeln in der Datei `attributes.xml` des Spiels. Beides geschieht nur auf deinen Klick und nie, solange das Spiel läuft. Vor der ersten Änderung behält es die alten Werte in seinem Datenordner; mit „Wie vor SCOverlay" holst du sie zurück. Das Passwort der Live-Daten, das in `attributes.xml` steht, kopiert es dabei nicht. Es liest `Game.log`, um zu zeigen, welche Zeilen das Spiel ablehnt. Nichts davon wird gesendet.

**Tastenbelegung im Spiel.** SCOverlay liest beim Start und nach jedem Spielen die Datei `user\client\0\Profiles\default\actionmaps.xml` in deinem Spielordner und behält davon eine Kopie, wenn sie sich geändert hat. Zurückgeschrieben wird sie nur, wenn du auf „Zurückholen" klickst, und nie, solange das Spiel läuft. Den ersetzten Stand behält SCOverlay ebenfalls als Kopie. Nichts davon wird gesendet.

**Einstellungen und Figuren im Spiel.** Beim Start und nach jedem Spielen kopiert SCOverlay aus `user\client\0` auch deine Einstellungen, gespeicherten Belegungen und Figuren in seinen Datenordner. Unter *Sicherung* kannst du das ausschalten. Das Passwort der Live-Daten, das in derselben Datei steht, nimmt es dabei heraus. In den Spielordner schreibt es nur, wenn du auf „Alten Stand zurückholen", „Zurückholen" oder „Diese nehmen" klickst, und nie bei laufendem Spiel. Exportierte Dateien enthalten die Dateinamen deiner Figuren; wem du sie gibst, entscheidest du.

**Joysticks.** SCOverlay fragt Windows, welche Joysticks angeschlossen sind, und liest in `Game.log` und `logbackups`, in welcher Reihenfolge das Spiel sie zuletzt sah. Fehlt einer oder sind sie vertauscht, warnt es. Eingaben liest es dafür keine. Bei „Nicht mehr warnen" merkt es sich den Namen auf deinem PC.

**Auslastung beim Spielen.** Während Star Citizen läuft, fragt SCOverlay Windows nach der Auslastung von Prozessor und Grafikkarte und liest Bilder pro Sekunde aus dem Protokoll des Spiels. Ins Spiel greift dabei nichts ein, gesendet wird nichts.

**Zwischenablage.** Nur wenn du auf „Kopieren" klickst, legt SCOverlay den Befehl für die Joysticks oder den Bericht für Hilfe hinein. Im Bericht stehen Versionen, Bildschirme, Spielordner, freier Platz, Namen deiner Joysticks und deine Addons, kein Kontoname und kein Passwort.

**Alte Shader.** Unter `%LocalAppData%\star citizen\` legt das Spiel je Version einen Ordner mit Shadern an. Klickst du auf „Löschen", entfernt SCOverlay nur Ordner früherer Spielversionen; der neueste bleibt immer. Gelöscht wird endgültig, nicht in den Papierkorb. Braucht das Spiel einen davon wieder, legt es ihn neu an.

**Sicherung.** Die Datei liegt dort, wo du sie speicherst, und wird nirgendwohin gesendet. Passwörter, API-Schlüssel und Anmeldungen kommen nicht hinein, soweit SCOverlay sie erkennt; bei Addons von anderen kann es das nicht garantieren. Sie enthält deine Daten im Klartext, zum Beispiel aus Flight Log und das Lager von Omnia: gib sie nur weiter, wenn das in Ordnung ist. Beim Zurückholen werden keine Programmdateien und keine Adressen aus der Datei übernommen. „Jede Woche von selbst sichern" ist anfangs aus. Schaltest du es ein, wählst du einen Ordner, und SCOverlay legt dort einmal pro Woche dieselbe Sicherung ab; die letzten vier bleiben. Liegt der Ordner in einer Cloud wie OneDrive, überträgt sie die Datei nach ihren Regeln.

**RSI Launcher.** Der Knopf startet das Programm auf deinem PC. Auf Wunsch startet SCOverlay es bei jedem eigenen Start mit, das ist anfangs aus. SCOverlay gibt ihm nichts mit und liest nichts daraus.

**Löschen.** Die Deinstallation fragt, ob auch deine Daten weg sollen. Bei Ja löscht sie `%AppData%\SCOverlay` vollständig, also Einstellungen, das Passwort für die Live-Daten und alle Addon-Daten, die darin liegen. Bei Nein, der Vorgabe, bleibt der Ordner; du kannst ihn jederzeit selbst löschen. Eine stille Deinstallation behält ihn. Übrig bleiben in jedem Fall die Schriften unter `%LocalAppData%\SCOverlay`, Bilder, die du mit BetterPicture gemacht hast, und Sicherungen, die du anderswo gespeichert hast. Tabellen in OrgaStorage liegen auf dem Server und werden durch eine Deinstallation nicht gelöscht.

### Eingabe

Der Kern registriert einen **Raw-Input**-Horcher für Tastatur und Maus mit dem Flag `INPUTSINK` auf seinem Overlay-Fenster. Das heisst, er wird systemweit über Tasten- und Mausereignisse benachrichtigt, auch während das Spiel den Fokus hat. So funktionieren die globalen Tastenkürzel über einem Vollbildspiel. Was mit den Ereignissen passiert: jedes Tastenereignis wird mit den registrierten Kürzeln verglichen und dann verworfen. Tastendrücke werden nicht gespeichert, nicht protokolliert und nicht übertragen. Es gibt keine Low-Level-Tastaturhooks (`SetWindowsHookEx`).

Der Kern *erzeugt* in zwei Fällen selbst einen Mausklick:

- **Beim Öffnen des Overlays** klickt er einmal auf seine eigene Leiste, damit sie Tastatur und Maus bekommt.
- **Beim Schliessen** klickt er einmal in die Mitte des Bildschirms, auf dem das vorher aktive Fenster liegt, meist also ins Spiel, damit es sofort wieder reagiert. War das vorherige Fenster der Launcher von SCOverlay, klickt er nicht.

Der Mauszeiger bewegt sich dabei mit. Solange ein Addon die Eingabe für sich allein beansprucht, entfallen beide Klicks.

Einzelne Addons können selbst Eingaben senden; siehe Abschnitt 6.

### Bildschirm

Der Kern kann mit `CopyFromScreen` ein Bildschirmfoto machen, aber nur, wenn ein Addon über die Host-API eines anfordert. Von sich aus tut der Kern das nie. Er liest nicht den Speicher des Spiels, injiziert nichts in den Spielprozess und hängt sich nicht in dessen Renderer: Das Overlay ist ein gewöhnliches, von Windows gezeichnetes Fenster im Vordergrund.

## 4. Live-Daten aus Star Citizen

Seit Alpha 5.0 kann das Spiel ausgewählte Daten an Programme auf deinem eigenen PC geben. SCOverlay benutzt dafür die Schnittstelle, die Cloud Imperium Games für solche Programme vorgesehen hat.

**Wann.** In SCOverlay sind Live-Daten anfangs **aus**. Du musst sie an zwei Orten einschalten: im Spiel und in SCOverlay. Verbunden wird nur, solange das Spiel läuft und etwas die Daten braucht: ein Addon, die Kopfzeile des offenen Overlays (sie zeigt Ort und Schiff) oder der Knopf „Prüfen".

**Was gelesen wird:**

- Charaktername, Kontostand (aUEC) und CrimeStat
- Gesundheit, Sauerstoff, Hunger, Durst, Körpertemperatur, Puls und Rausch
- Ort, Rechtszone und Waffenruhe
- dein Fahrzeug, dein Sitzmodus, deine Rolle an Bord und ob du gehst, schwebst oder sitzt
- Zustand, Schilde, Strom, Türen, Fahrwerk, Schwenktriebwerke, Licht, Betriebsart, Warnlampen, Täuschkörper und Waffen deines Fahrzeugs
- Treibstoff, Tempo, Höhe, Kurs, Belastung (G), Flughilfen und Luftdichte im Flug
- Quantensprung: Phase, Vorbereitung, Ziel, Zeit und Strecke bis zur Ankunft
- Umgebung: Temperatur, Strahlung, Druck, Schwerkraft und ob die Luft atembar ist
- Zustand des Spiels: Hauptmenü, Laden oder im Spiel, Pausenmenü und Spielmodus. Nur wenn du im Spiel zusätzlich „Game Telemetry Debug Info" einschaltest: Bilder pro Sekunde, Grafikspeicher, Ping, Paketverlust, Tempo des Servers und Name des Shards
- der Auftrag, den du gerade verfolgst
- Ereignisse: erschienen, gestorben, wiederbelebt, bewusstlos, Sitz betreten oder verlassen

**Wozu.** Um dir diese Werte anzuzeigen und deine Addons damit zu versorgen, zum Beispiel damit die passende Karte zu deinem Ort erscheint.

**Wer sie bekommt.** Nur SCOverlay und die Addons auf deinem PC. Weder der Kern noch eines der Addons in Abschnitt 6 sendet Live-Daten ins Internet oder sammelt sie über mehrere Spieler. Die Verbindung zum Spiel verlässt deinen PC nicht. Sie ist unverschlüsselt, weil das Spiel sie so anbietet.

**Wie lange.** Der Kern hält nur den aktuellen Stand im Arbeitsspeicher, ausser deinem letzten Kontostand, den er für die Übersicht in `spielstand.json` auf deinem PC behält. Fünf Addons speichern etwas daraus auf deinem PC, damit sie ihren Zweck erfüllen: Flight Log, Ready Timer, Grid Planner, Ship Voices und Cinematic Arrival. Was genau und wie du es löschst, steht in Abschnitt 6.

**Was SCOverlay damit nicht tut.** Es liest nur. Es löst über diese Schnittstelle nie eine Aktion im Spiel aus, obwohl sie das anbietet. Lass „Game Telemetry Actions" im Spiel ausgeschaltet; SCOverlay braucht es nicht.

**Das Passwort.** Das Spiel gibt dir für diese Verbindung ein eigenes Passwort. Gib in SCOverlay nie das Passwort deines RSI-Kontos ein, es wird nie danach gefragt. Das Passwort liegt verschlüsselt in `telemetrie.dat`. Ein Addon bekommt es über die Host-API nicht. Weil Addons im selben Prozess laufen, könnte ein bösartiges Addon es technisch trotzdem lesen; siehe Abschnitt 5.

**Ausschalten und löschen.** Schalte Live-Daten im Launcher unter *Spiel einrichten* aus. Das gespeicherte Passwort entfernst du, indem du `telemetrie.dat` löschst. Mit „Regenerate" im Spiel wird das alte Passwort ungültig.

**Grenzen.** Die Werte können fehlen, verspätet oder falsch sein, und ein Spiel-Update kann die Schnittstelle ändern. Verlass dich in einer kritischen Lage auf die Anzeige im Spiel.

## 5. Addons: das Vertrauensmodell, klar gesagt

Ein Addon ist eine .NET-Assembly, die SCOverlay **in seinen eigenen Prozess mit vollem Vertrauen** lädt. Es gibt keine Sandbox, kein Berechtigungsmanifest und keine Fähigkeitsprüfung. Ein Addon kann technisch alles, was dein Windows-Benutzerkonto kann: Dateien lesen und schreiben, Netzwerkverbindungen öffnen, Eingaben lesen und senden, Bildschirmfotos machen. Die Host-API bietet für manches davon Bequemlichkeit (Bildschirmfotos, Eingabeblockierung, Tastenkürzel, Einstellungen, Live-Daten), aber sie ist keine Schranke; ein Addon braucht die API für nichts davon.

Ich sage das lieber offen, als ein Berechtigungsmodell anzudeuten, das es nicht gibt. Die Folgen:

- **Ein Addon zu installieren heisst, seinem Autor vollständig zu vertrauen.** Die SHA-256-Prüfung belegt nur, dass du die Datei bekommen hast, die der Server veröffentlicht hat.
- **Zwischen einem Eintrag und deinem Rechner steht der Betreuer.** Jedes Addon in der Gallery ist von mir aus Quellcode gebaut und veröffentlicht, der mir vorliegt: BetterPicture stammt von P-WHITE und wird von mir aus dessen Quellcode gebaut, alle anderen sind meine eigenen. In der Gallery liegt kein fremdes Addon, das ich nicht selbst übersetzt habe. Addon-Updates laufen denselben Weg, eine neue Fassung eines Addons erreicht also niemanden, ohne durch meine Hände zu gehen.
- **Ein Addon kann dir ein anderes vorschlagen.** Über die Host-API darf ein Addon ein anderes aus der Gallery öffnen oder installieren lassen. Installiert wird erst, wenn du in einem Fenster von SCOverlay Ja sagst.
- **Regel für die Gallery:** gelistet wird nur, was ich im Quellcode lesen und selbst bauen kann. Ändert sich das, ändert sich zuerst dieses Dokument.
- Der **Performance Watchdog** kann ein Addon entladen, das das Overlay ausbremst. Das ist eine Leistungsfunktion, keine Sicherheitsgrenze.
- Du kannst ein Addon im Launcher unter *Meine Addons* abschalten oder entfernen, oder seinen Ordner unter `%AppData%\SCOverlay\addons\` löschen, während SCOverlay geschlossen ist.

Ein echtes Berechtigungs- oder Manifestsystem müsste vom Host durchgesetzt werden, und bei .NET im selben Prozess kann ich das nicht ehrlich versprechen. Sollte je eines dazukommen, wird es hier beschrieben, einschliesslich dessen, was es durchsetzen kann und was nicht.

## 6. Was jedes gelistete Addon tut

Alle Addons unten stehen zum Prüfdatum in der Gallery. Tabelle 1 zeigt, worauf ein Addon zugreift. Tabelle 2 zeigt, was es auf deinem PC speichert.

### Tabelle 1: Zugriffe

„Kontaktiert" nennt jeden externen Host, mit dem das Addon Verbindung aufnimmt; „Spieldateien" nennt Dateien des Spiels, die es liest; „Live-Daten" nennt, was es davon benutzt, falls du sie eingeschaltet hast.

| Addon | Kontaktiert | Spieldateien | Live-Daten | Sendet Eingaben | Bildschirmfotos |
|---|---|---|---|---|---|
| BetterPicture | – (siehe unten) | – | – | Ja, ein Klick, um sein eigenes Fenster zu fokussieren | Ja, das ist sein Zweck |
| Cinematic Arrival | – | – | Ort, Rechtszone, Waffenruhe, CrimeStat | – | – |
| CitizenHauler | `api.uexcorp.space`, `scoverlay.it-en.ch`; zum Anmelden öffnet sich `scoverlay.com` im Browser | – | Ort, Kontostand, verfolgter Auftrag | – | Ja, nur wenn du den Fotoknopf oder die Taste zum Lesen eines Auftrags drückst (ab Werk Einfg) |
| Crew Split | – | – | – | – | – |
| ExecTimer | `scoverlay.it-en.ch`, `scoverlay.com` | – | Ort (nur das Sternsystem) | – | – |
| Flight Log | – | – | Kontostand, Fahrzeug, Ort, verfolgter Auftrag, Tod und Bewusstlosigkeit; Charaktername nur im Arbeitsspeicher | – | – |
| Grid Planner | `scoverlay.com`, beim Start und wenn du „Schiffe laden" drückst | – | Fahrzeug, Ort | – | – |
| Life Signs | – | – | Vitalwerte, Ereignisse | – | – |
| MouseMover | – | – | – | Ja: bewegt die Maus, wenn du untätig bist | – |
| Omnia | `scoverlay.it-en.ch`, `scoverlay.com`; Bilder bei Bedarf von `media.starcitizen.tools`, `cstone.space`, `cdn.star-citizen.wiki`; das Sprachpaket von `huggingface.co` und dessen Download-Servern, nur wenn du „Jetzt laden" drückst | `global.ini`, `Data.p4k`, `Game.log` (inkl. Backups) | Ort, Fahrzeug | – | – |
| OreScout | `scoverlay.com` | – | Ort, Sitzmodus | – | – |
| OrgaStorage | `scoverlay.it-en.ch` (liest **und sendet**) | – | – | – | – |
| QuickSheets | `scoverlay.com` | – | Ort | – | – |
| Ready Timer | – | – | Ort, verfolgter Auftrag | – | – |
| RepTracker | `scoverlay.com` | `Game.log` (inkl. Backups), `global.ini` | verfolgter Auftrag | – | Ja, wenn du einen Rufbalken misst |
| Ship Voices | – | – | Fahrzeug samt Zustand, Schilden, Treibstoff, Flugwerten, Warnlampen und Quantensprung; Waffenruhe; Gesundheit | – | – |
| Ship Workshop | `scoverlay.com`, beim Start und wenn du suchst, „Mein Schiff" drückst oder „Gegner" öffnest | – | Fahrzeug | – | – |
| Wingman | – | `Game.log`, `global.ini` | – | Ja: drückt die Annahmetaste und kann das Spiel nach vorn holen | – |
| Workbench | `scoverlay.it-en.ch`, `scoverlay.com`; zum Anmelden öffnet sich `scoverlay.com` im Browser; Bilder bei Bedarf von `media.starcitizen.tools`, `cstone.space`, `cdn.star-citizen.wiki` | `Game.log` (inkl. Backups), `global.ini`, `build_manifest.id` | – | – | – |

### Tabelle 2: Was auf deinem PC gespeichert wird

Pfade ohne Laufwerk liegen unter `%AppData%\SCOverlay\`. Wo nichts anderes steht, bleiben die Daten, bis du sie löschst. Neben Listen einiger Addons liegt die vorige Fassung (`.bak`) und, falls eine Datei beschädigt war, diese als `.defekt-…`.

| Addon | Gespeichert |
|---|---|
| BetterPicture | Deine Bilder im Windows-Ordner *Bilder* unter `BetterPicture`; Einstellungen und Daten des Editors unter `AddonData\`. |
| Cinematic Arrival | Den Zeitpunkt deines letzten Besuchs je Station oder Stadt, höchstens 400 Orte, im Klartext in `settings.json`. Das ist anfangs eingeschaltet. Im Launcher kannst du es ausschalten und die Orte löschen. |
| CitizenHauler | Verlauf, Favoriten, gelesene Frachtaufträge und die freigegebenen Aufträge anderer Spieler in `AddonData\CitizenHauler\`; deine Anmeldung bei der Website verschlüsselt in `Konto\geraet.dat`; Preise und Terminalfotos im Ordner des Addons. **UEXCorp-Token und Secret Key liegen im Klartext in `settings.json`.** |
| Crew Split | Die Namen und Beträge, die du eintippst, in `CrewSplit\`. Teilst du nach Zeit, auch wie lange jede Person dabei war. |
| ExecTimer | Zwischenspeicher des Hangar-Zyklus und eine Liste mit Spieldaten; in `settings.json`, welche Boards du abgehakt und welche Uhren du gestartet hast. |
| Flight Log | Eine Datei je Spielsitzung in `FlightLog\`, Klartext: Zeiten, Schiffe, Orte, verfolgte Aufträge, Tode und Änderungen am Kontostand. Dein Charaktername wird nicht gespeichert. Es fragt dich vor der ersten Aufzeichnung. Du kannst einzelne oder alle Sitzungen im Addon löschen. |
| Grid Planner | Schiffsliste, eine Liste mit Spieldaten und dein Ladeplan samt Schiff in `AddonData\GridPlanr\`. |
| Life Signs | Nur Einstellungen und zwei Warntöne. Deine Vitalwerte werden nicht gespeichert. |
| MouseMover | Nur Einstellungen. |
| Omnia | Suchindex, Listen mit Spieldaten, Einzelheiten und Bilder in `Omnia\`, dazu die englischen Texte des Spiels und das Sprachpaket, falls du es lädst (im selben Fenster wieder löschbar). Dazu, was du laut Spielprotokoll in Stationslager und Kisten gelegt oder herausgenommen hast. Die Liste bleibt auf deinem PC und lässt sich im Launcher abschalten. |
| OreScout | Zwischenspeicher der Bergbaudaten und eine Liste mit Spieldaten. |
| OrgaStorage | Das Geräte-Token in `OrgaStorage\`, DPAPI-verschlüsselt unter deinem Windows-Benutzer, nie in `settings.json`. Ebenso verschlüsselt in `texte.dat`: Titel und Textzellen der Tabellen, die du geöffnet hast, damit sie sich auf deinem PC durchsuchen lassen. Die Datei wird nicht gesendet und beim Trennen vom Konto gelöscht. |
| QuickSheets | Einstellungen und eine Liste mit Spieldaten. Deine Karten sind Bilder, die du in `QuickSheets\Karten\` legst. Karten aus dem alten Ordner `sheets` des Addons werden dorthin kopiert. |
| Ready Timer | Deine Abholscheine: Art, Zeit, was und wo, in `ReadyTimer\`. |
| RepTracker | Aufträge, Auftraggeber und Ruf sowie die Bilder der letzten Messung in `RepTracker\`. Eines davon kann deinen ganzen Bildschirm zeigen. Dazu Listen mit Spieldaten. Berichtigt RepTracker nach deinem Ja alte Einträge, legt es vorher eine Kopie davon an. |
| Ship Voices | Die Schiffe, die du geflogen bist, mit Stimme, Lautstärke und abgeschalteten Meldungen, in `settings.json`. Du kannst jedes Schiff im Addon aus der Liste nehmen. |
| Ship Workshop | Umbauten, die du speicherst, je Schiff in `settings.json`. Die öffentlichen Listen der Schiffe, Teile und weiterer Spieldaten in `AddonData\ShipWorkshop\`. |
| Wingman | Nur Einstellungen. |
| Workbench | Welche Baupläne du besitzt, abgeleitet aus deinen Logs, und Bilder. Dazu eine Liste mit Spieldaten, deine Stückliste, der Materialvorrat, den du einträgst, deine eigenen Baupläne und die freigegebenen anderer Spieler. Deine Anmeldung bei der Website liegt verschlüsselt in `Konto\geraet.dat`. |

### Was du dazu wissen solltest

- **CitizenHauler sendet nur, wenn du eine Preismeldung oder Frachtaufträge abschickst.** Bei einer Preismeldung gehen Terminal, Ware, Preise und Bestand an UEXCorp, zusammen mit deinem UEXCorp-Token und Secret Key und, wenn du eines gemacht hast, einem Foto. Das Foto zeigt den **ganzen Bildschirm**, nicht nur das Terminal; das Overlay wird vorher ausgeblendet. Prüfe, was sonst sichtbar ist. Live-Daten gehen nicht an UEXCorp. Für diese Daten gelten die Regeln von UEXCorp.
- **CitizenHauler liest Frachtaufträge vom Bildschirm, wenn du die Taste drückst.** Es nimmt den Bildschirm mit dem Spiel auf und liest den Text darauf. Das Bild bleibt auf deinem PC und wird nicht gespeichert, nur der gelesene Auftrag. Deinen Rang und den gemessenen Ruf liest es aus den Dateien von RepTracker auf demselben PC.
- **Frachtaufträge gehen nur an die Website, wenn du auf „Senden" klickst.** Dann gehen Name, Firma, Rang, Orte, SCU, Lohn, Waren, mögliche Baupläne und gemessener Ruf der Aufträge sowie dein SCOverlay-Konto an `scoverlay.it-en.ch`. Bilder und Live-Daten werden nicht gesendet. Ich prüfe jeden Auftrag, bevor andere ihn sehen, und sehe dabei deinen Kontonamen, auch in einer Nachricht in Discord. Andere Nutzer sehen ihn nicht. Abgelehnte Aufträge werden nach 90 Tagen gelöscht. Öffnest du den Reiter „Aufträge", lädt CitizenHauler höchstens einmal am Tag die freigegebenen Aufträge anderer Spieler und, wenn du schon gesendet hast, den Stand deiner eigenen.
- **Woher die Liste der Frachtaufträge stammt.** Sie liegt dem Addon bei und wird nicht aus dem Internet geladen. Angaben von `star-citizen.wiki`, Löhne von SCMDB (`scmdb.net`, Lizenz CC BY-NC-ND 4.0).
- **Workbench sendet nur, wenn du einen Bauplan einreichst.** Dann gehen die Angaben aus dem Formular, dein SCOverlay-Konto und die Angabe, ob der Name in deinem Spielprotokoll steht, an `scoverlay.it-en.ch`. Das Protokoll selbst und Live-Daten werden nicht gesendet. Ich prüfe jeden Bauplan, bevor andere ihn sehen, und sehe dabei deinen Kontonamen, auch in einer Nachricht in Discord. Andere Nutzer sehen ihn nicht. Abgelehnte Baupläne werden nach 90 Tagen gelöscht. Beim Öffnen lädt Workbench die freigegebenen Baupläne anderer Spieler und, wenn du schon gesendet hast, den Stand deiner eigenen.
- **OrgaStorage ist zum Teilen da.** Was du in eine Tabelle schreibst, liegt auf `scoverlay.it-en.ch` und ist für die Mitglieder deiner Orga sichtbar. Beim Koppeln gehen ein Einmalcode und der Name deines PCs an den Server. Der Server speichert Tabellen, Mitgliedschaften und gekoppelte Geräte. Schreib nichts hinein, was die anderen nicht sehen sollen. Löschst du eine Tabelle, wird sie auf dem Server derzeit nur als gelöscht markiert und niemandem mehr gezeigt. Willst du die Daten endgültig entfernt haben, melde dich über einen Weg in Abschnitt 7.
- **Bilder in Omnia und Workbench** kommen von Seiten der Community. Diese Seiten sehen dabei deine IP-Adresse und welches Bild geladen wird. Ein Eintrag aus deinen Live-Daten oder deinem Lager lädt in Omnia nur dann von selbst etwas nach, wenn du „Einzelheiten und Bilder automatisch laden" eingeschaltet hast. Omnia fragt dich einmal danach; vorher und bei Nein lädt es erst auf Klick.
- **Grid Planner** lädt immer die ganze öffentliche Liste der Laderäume von meiner Website. Welches Schiff du fliegst und wo du bist, wird nicht gesendet.
- **Ship Workshop** lädt die ganzen öffentlichen Listen der Schiffe und Teile von meiner Website, höchstens alle zwei Stunden, und sucht darin auf deinem PC. Weder das gesuchte noch dein eigenes Schiff wird gesendet. Die Werte stammen ursprünglich von star-citizen.wiki, dein PC spricht diesen Server nicht mehr an.
- **Ship Voices** spielt fertige Aufnahmen ab, die mit dem Addon kommen. Die Stimmen sind am Computer erzeugt, kein Mensch wurde nachgeahmt. Es hört nicht zu und braucht kein Mikrofon. Ist das Diagnoseprotokoll eingeschaltet, steht darin zu jeder Meldung, was das Schiff gerade anzeigte, zum Beispiel Tempo und Zustand der Hülle, aber nicht dein Name oder Ort.
- **Omnia und dein Mikrofon.** Die Sprachsuche ist ab Werk aus. Schaltest du sie ein, öffnet Omnia dein Mikrofon nach einem Druck auf die Taste und direkt nach einer Rückfrage, bis du eine Pause machst. Schaltest du zusätzlich „Hey Omnia" ein, bleibt das Mikrofon offen, solange Star Citizen läuft oder Omnia zu sehen ist. Der Ton wird auf deinem PC verarbeitet, nicht gespeichert und nirgendwohin gesendet. Den gefundenen Eintrag lädt Omnia wie bei einem Klick von meiner Website.
- **Sprachpaket von Omnia.** Zuhören und Vorlesen brauchen ein Sprachpaket (zusammen rund 350 MB). Omnia lädt es erst, wenn du auf „Jetzt laden" klickst, direkt von Hugging Face. Hugging Face sieht dabei deine IP-Adresse. Omnia prüft jede Datei anhand einer festen Prüfsumme. Vorgelesen wird auf deinem PC mit einer Computerstimme, der Text geht nirgendwohin.
- **Spieldaten in Omnia.** Omnia holt beim Start und danach alle drei Stunden ganze öffentliche Listen mit Spieldaten von `scoverlay.com`, jede höchstens alle zwei Stunden. Gesendet wird nur, welche Liste gemeint ist und welche Fassung du schon hast, nie etwas über dich, deine Figur oder deine Suche.
- **Spieldaten in anderen Addons.** RepTracker, Workbench, Grid Planner, Ship Workshop, QuickSheets, OreScout und ExecTimer holen beim Start kleine öffentliche Listen mit Spieldaten von `scoverlay.com`, jede höchstens alle zwei Stunden. Workbench und OreScout fragen danach alle drei Stunden nach neuen Daten. Gesendet wird nur, welche Liste gemeint ist und welche Fassung du schon hast, nie etwas über dich oder deine Figur. Ohne Netz gilt, was auf deinem PC liegt oder im Addon steht.
- **RepTracker** lädt im Reiter „Ziel" auf Knopfdruck eine Liste der Baupläne von `scoverlay.com`. Um falsch zugeordnete Aufträge zu finden, liest es einmal deine alten Spielprotokolle, nur auf deinem PC.
- **OrgaStorage in Omnia.** Nutzt du beide Addons, findet Omnia Titel und Textzellen der Tabellen, die du in OrgaStorage geöffnet hast. Das geschieht auf deinem PC. Omnia speichert davon nichts und sendet nichts davon.
- **Spieltexte in Omnia** erscheinen in der Sprache von SCOverlay. Fehlen die englischen, liest Omnia sie einmal je Spielversion aus `Data.p4k`. Die Datei wird nur gelesen, nichts davon wird gesendet.
- **Cinematic Arrival** merkt sich, wann du zuletzt an einer Station oder in einer Stadt warst, damit es „letzter Besuch vor 3 Tagen" zeigen kann. Es nimmt keine Verbindung ins Internet auf. Die Melodien sind am Computer erzeugt und kommen mit dem Addon.
- **Wingman** arbeitet nur, solange es eingeschaltet ist, und startet bei jedem Start ausgeschaltet. Ist das Diagnoseprotokoll eingeschaltet, steht darin auch die Spieler-Nummer dessen, der einen Auftrag geteilt hat.
- **MouseMover** liest den *Zustand* von Tastatur, Maus und Joystick, um Untätigkeit zu erkennen; nichts wird aufgezeichnet.
- **Risiko für dein Spielkonto:** Wingman und MouseMover senden Eingaben ohne einen Tastendruck von dir. Cloud Imperium Games kann das als unerlaubte Automatik ansehen. Ob du sie benutzt, entscheidest du.
- **BetterPicture** zeigt seinen Editor mit Microsoft WebView2 an. Das Addon selbst ruft keine Internetadresse auf. Ob WebView2 von sich aus mit Microsoft spricht, habe ich nicht geprüft.

Die `Game.log` von Star Citizen enthält deinen Charakternamen und die Namen von Spielern in deiner Nähe. Addons, die sie lesen, tun das lokal; keines der Addons oben lädt sie hoch.

## 7. Kontakt

| Worum es geht | Weg |
|---|---|
| Fehler und Ideen | [Issue in diesem Repository](https://github.com/BlugDeg/SCOverlay-Updates/issues). Öffentlich, also bitte keine Passwörter und keine persönlichen Daten. |
| Sicherheitslücke, Datenschutz, Löschung, Lizenzfragen | [Private Meldung](https://github.com/BlugDeg/SCOverlay-Updates/security/advisories/new). Nur du und ich sehen sie. Du brauchst dafür ein GitHub-Konto. |
| Hilfe ohne GitHub-Konto | [Discord](https://discord.com/invite/fAqJaKkaUV). Der Server ist öffentlich. Für Vertrauliches frag dort nach einem privaten Gespräch, ohne Einzelheiten zu nennen. |

Meldungen zu Addons sind überall ebenfalls willkommen. SCOverlay ist ein Projekt in der Freizeit; eine feste Antwortzeit kann ich nicht versprechen.

## 8. Änderungen an diesem Dokument

- 2. Januar 2027: RepTracker, Workbench, Grid Planner, Ship Workshop, QuickSheets, OreScout und ExecTimer holen beim Start Listen mit Spieldaten von `scoverlay.com`. RepTracker liest einmal alte Spielprotokolle, Wingman liest zusätzlich `global.ini`.
- 1. Januar 2027: Omnia 0.4.2.0 holt Listen mit Spieldaten von `scoverlay.com` und durchsucht auf deinem PC geöffnete Tabellen aus OrgaStorage.
- 1. Januar 2027: Fassung 0.1.3.0. *Grafik & Leistung* ändert auf deinen Klick einzelne Einstellungen des Spiels. Addons können andere Addons öffnen und nach deinem Ja installieren. Weitere Live-Daten zu Umgebung, Spielzustand, Rolle an Bord und Waffen.
- 1. Januar 2027: OrgaStorage 0.2.0.0 behält Titel und Textzellen geöffneter Tabellen verschlüsselt auf deinem PC.
- 31. Dezember 2026: Ship Workshop 0.2.1.0 und Grid Planner 0.1.1.0 laden ihre Listen von `scoverlay.com` statt von `api.star-citizen.wiki`. Ship Workshop sucht auf deinem PC, behält die Listen dort und lädt sie auch, wenn du „Gegner" öffnest.
- 31. Dezember 2026: Crew Split speichert beim Teilen nach Zeit die Dauer je Person, ExecTimer die abgehakten Boards und laufenden Uhren.
- 30. Dezember 2026: Sprache und Spieltexte in Omnia ergänzt.
- 31. Dezember 2026: Workbench 0.1.4.0. Du kannst Baupläne eintragen und einreichen, und es speichert eine Stückliste mit deinem Vorrat.
- 30. Dezember 2026: Fassung 0.1.2.0. Sicherung von Einstellungen und Addon-Daten, Kopien der Tastenbelegung im Spiel, Einstellungen und Figuren, wöchentliches Sichern auf Wunsch, Löschen alter Shader, Start des RSI Launchers, Warnung bei fehlenden Joysticks, Auslastung und letzter Kontostand in der Übersicht. Neu: Cinematic Arrival. Die Deinstallation fragt, ob deine Daten weg sollen. Eigene Karten von QuickSheets liegen im Datenordner. Workbench liest zusätzlich `global.ini` und `build_manifest.id`. Sechs Addons heissen jetzt in beiden Sprachen gleich (Abholbereit: Ready Timer, Crew-Kasse: Crew Split, Flugbuch: Flight Log, Grid-Planer: Grid Planner, Lebenszeichen: Life Signs, Schiffswerkstatt: Ship Workshop). Die Website heisst neu `scoverlay.com`, die Addons benutzen vorerst weiter `scoverlay.it-en.ch`.
- 28. Dezember 2026: Ship Voices ergänzt.
- 28. Dezember 2026: Fassung 0.1.1.0. Spieltexte auf Englisch und Deutsch samt Schreiben in den Spielordner, Namen der Spender im Launcher, weitere Live-Daten zu Fahrzeug und Flug, Lager in Omnia.
- 28. Dezember 2026: Schiffswerkstatt ergänzt.
- 27. Dezember 2026: Live-Daten aus Star Citizen, Speicherung und Löschung, private Kontaktwege und fünf neue Addons ergänzt (Abholbereit, Crew-Kasse, Flugbuch, Grid-Planer, Lebenszeichen). Dazu Angaben berichtigt, die in der ersten Fassung fehlten oder falsch waren: Vorschaubilder kommen von `raw.githubusercontent.com`; der Kern klickt bei jedem Öffnen und Schliessen des Overlays; CitizenHauler kann Preismeldungen an UEXCorp senden; Bilder in Omnia und Workbench kommen auch von `cdn.star-citizen.wiki`; Workbench liest `global.ini` nicht.
- 09.09.2026: erste Fassung.

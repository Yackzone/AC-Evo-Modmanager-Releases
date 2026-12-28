# Changelog

Alle Versionen von ACEM (bis v0.24: AC EVO Modmanager), die neueste oben.

## v0.28 – Stabilität

- **ACEM startet auch mit beschädigten Dateien.** Notizen, Links, Einstellungen, Profile und Sessions haben jetzt einen vorigen Stand als Reserve. Ein beschädigtes Original bleibt mit der Endung `.defekt` erhalten, und ACEM sagt beim Start, was betroffen ist.
- **Gesperrte Dateien:** Hält ein Virenscanner oder OneDrive eine Datei kurz fest, versucht ACEM es noch einmal und überschreibt nichts. Das gilt auch für die Reserve. Was du währenddessen änderst, meldet ACEM als „Noch nicht gespeichert“ und speichert es, sobald die Datei wieder frei ist.
- **Mods mit defekter Infodatei** blockieren die Liste nicht mehr. Der Mod bleibt sichtbar und zeigt einen Hinweis.
- **Rundenzeiten:** Eine beschädigte Zeile kostet nur diese eine Runde, alle anderen bleiben da.
- **Export und Datensicherung** der Runden sagen jetzt, wenn das Speichern nicht geklappt hat, zum Beispiel weil die Datei noch in Excel offen ist. Der vorige Stand der Datei bleibt dann erhalten. Die CSV-Datei hat keine Leerzeilen mehr. Andere Dateien im Zielordner bleiben unberührt.
- **Fehlerprotokoll:** Fehler stehen in `%APPDATA%\AC-Evo-Modmanager\fehlerprotokoll.txt`, ohne deinen Windows-Benutzernamen. Die Datei bleibt auf deinem PC.
- **ACEM läuft nur noch einmal.** Startest du es ein zweites Mal, kommt das offene Fenster nach vorn. So überschreiben sich zwei Fenster nicht mehr gegenseitig.
- **Rundenzeiten im Rennen:** Die letzte Runde wird jetzt gespeichert. Und Runde 1 zählt nicht mehr als ungültig, nur weil AC EVO vor der Ampel „ungültig“ meldet. Echte Verstöße bleiben ungültig. Meldet AC EVO im Ziel keine neue Zeit, steht die Runde als „unklar“ da und zählt nie als Bestzeit.
- **Ladebildschirm:** Schließt er sich, liegt AC EVO vorn und nicht mehr das Fenster von ACEM. Hat beim Start ein anderes Programm den Fokus, verdeckt er das Hauptmenü des Spiels jetzt trotzdem. Ein Klick zeigt erst nur einen Hinweis, der zweite schließt ihn. Esc schließt weiter sofort. Der Haken neben „AC EVO starten“ ist weg: Der Ladebildschirm ist jetzt für alle an und lässt sich in den Einstellungen unter „Automatisch“ ausschalten.
- **Einstellungen:** Die Seite springt beim Ändern nicht mehr nach oben.

## v0.27 – Ladebildschirm

- **Ladebildschirm:** Mit dem neuen Haken „Ladebildschirm zeigen“ neben „AC EVO starten“ siehst du Fahrzeug, Strecke, Session und deine Bestzeit, während AC EVO startet und lädt. Der Balken folgt den Meldungen des Spiels, die Bilder kommen aus deiner eigenen Installation. Er schließt sich in der Box, ohne „Session gleich starten“ schon nach der Übernahme, dazu bei einem Fehler, per Klick und spätestens nach 90 Sekunden. Der Haken ist anfangs aus.

## v0.26 – Session gleich starten

- **Session gleich starten:** Mit dem neuen Haken neben „AC EVO starten“ lädt AC EVO nach der Übernahme sofort die Strecke, im Training und im schnellen Rennen. „Drive“ in der Box drückst du selbst, vorher kannst du dort noch das Setup einstellen. Der Haken ist anfangs aus.
- **Rückmeldung:** Die Spielintegration zeigt, ob die Session gestartet ist, und sagt Bescheid, wenn AC EVO den Start nicht bestätigt. ACEM versucht den Start je Klick nur einmal. Zurück im Hauptmenü startet nichts von selbst neu.

## v0.25 – ACEM

Erste Version unter dem neuen Namen. Sie enthält alles seit v0.23, v0.24 war eine interne Zwischenversion.

**Neuer Name, neue Oberfläche**

- Aus dem AC EVO Modmanager wird **ACEM – Assetto Corsa EVO Manager**, mit neuem Logo, neuem Symbol und komplett neuer Oberfläche. Mods, Angaben, Backups, Startprofile und Rundenzeiten bleiben erhalten.
- Oberfläche auf Deutsch, Englisch oder Spanisch, umschaltbar ohne Neustart. Die Rundenzeiten gibt es vorerst nur auf Deutsch.
- Tabelle oder Karten, Mehrfachauswahl, Bedienung per Tastatur und eine Suche, die auch Befehle findet. Mit 1.500 Test-Mods bleibt die Liste flüssig.
- Vorschaubilder kommen aus deinen eigenen Mod- und Spieldateien. EvoForge und Internet sind dafür nicht nötig.

**Session: Auswahl direkt ans Spiel übergeben**

- Fahrzeug, Strecke und Bedingungen in ACEM wählen, „AC EVO starten“ stellt sie im Spiel ein. Das geht für Training (Dauer, Uhrzeit, Wetter, Grip, Zeitmultiplikator) und schnelles Rennen (Runden, Gegner, Startplatz, KI-Stärke und Verhalten). Losfahren musst du im Spiel selbst.
- **Technische Daten bei der Fahrzeugauswahl:** Leistung in PS, Gewicht, Drehmoment und auf Wunsch mehr, gelesen aus deinem Spiel.
- **Ausführung und Lackierung wählen**, mit den Namen aus dem Spiel und passendem Vorschaubild. „Lackierung offen“ lässt sie, wie sie ist.
- **Eine Karte je Strecke:** Das Layout wählst du darunter in der Liste. Die Suche findet auch Layoutnamen wie „Indy“.
- **Sessions** speichern Fahrzeug, Strecke, Bedingungen und Startoptionen unter einem Namen. Fehlt etwas oder ist ein Mod aus, steht das direkt dabei.

**Spielintegration**

- Für die Übergabe erstellt ACEM ein eigenes Mod-Paket auf deinem PC, aus deiner Spielinstallation und passend zu deinen Mods. Im Download steckt kein Spielcode, Originaldateien werden nur gelesen. Ändern sich deine Mods, passt ACEM das Paket selbst an.
- Neben „AC EVO starten“ steht jetzt immer, wie es um die Spielintegration steht. Ein Klick erklärt, was los ist, was es für dich bedeutet und was du tun kannst.
- Grün wird die Anzeige nur, wenn das Spiel das Laden oder die Übernahme bestätigt hat. Ein vorzeitig beendeter Start gilt nicht als Fehler der Spielintegration. Ursachen sind als bestätigt, vermutet oder unbekannt gekennzeichnet.
- **Eine Auswahl gilt nur für genau einen Spielstart.** Scheitert er, endet er vor der Übernahme oder schließt du ACEM vorher, nimmt ACEM die Auswahl zurück. Ein späterer Start über Steam übernimmt keine alte Auswahl.
- Ersetzt ein anderer Mod dieselbe Spieldatei, etwa der ACE UI App Loader, entscheidest du über den Vorrang. Ein unbekanntes Paket mit demselben Namen ersetzt ACEM nur nach deiner Bestätigung und mit Sicherungskopie.
- Mit „Beim Spielstart übernehmen“ lässt sich die Übergabe abschalten. Ist sie gerade nicht möglich, kannst du trotzdem starten.

**Mods**

- **Modprofile** merken sich, welche Mods an sind, und schalten sie zusammen um, ohne Dateien zu kopieren. Vorher siehst du, was sich ändert, danach geht es mit „Rückgängig“ zurück. Geht unterwegs etwas schief, stellt ACEM den vorherigen Zustand wieder her.
- **Dateien ins Fenster ziehen** klappt jetzt auch mit Umlauten, # oder %20 im Namen, und abgelegte ZIP-Dateien öffnen sich nicht mehr in Windows. Dateien aus einem geöffneten ZIP-Fenster lehnt ACEM mit einer klaren Meldung ab.
- Entfernen und Umschalten lassen sich mit „Rückgängig“ zurücknehmen. Beim Entfernen mehrerer Mods fragt ACEM vorher nach. Entfernte Mods liegen wie bisher im Backup.
- Solange AC EVO läuft, sind Änderungen an Mods gesperrt.
- Leere Ordner im Mods-Ordner zählen nicht mehr als Mod.

**Weitere Korrekturen**

- Nach einem abgebrochenen Start kannst du sofort neu starten. Bisher hieß es noch bis zu 30 Sekunden „AC EVO läuft bereits“.
- Kann ACEM beim Schließen nicht speichern, fragt es nach, auch bei Alt+F4.
- Die Lizenzen der mitgelieferten Bibliotheken, Schriften und Symbole stehen in den Einstellungen unter „Über ACEM“.

**Entfallen**

- **VR-Start:** Er ist nicht verlässlich getestet und deshalb vorerst ausgebaut. ACEM startet AC EVO auf dem Desktop. Gespeicherte VR-Startprofile bleiben erhalten, werden aber nicht angezeigt.
- Trainingsziele (Challenges) und der JSON-Import des Katalogs aus v0.23.

## v0.23 – Fahren, Dashboard und Challenges

- AC EVO über Steam starten, Desktop oder VR wählen und eigene Startprofile mit zusätzlichen Parametern speichern.
- Persönliche Statistik und letzte Fahrt im Dashboard ansehen. Der durchsuchbare Katalog ergänzt das Rundentagebuch optional um einen lokalen JSON-Import.
- Trainingsziele aus eigenen Zeiten ableiten, etwa 0,250 oder 0,500 Sekunden schneller fahren, drei saubere Runden schaffen oder fünf Runden innerhalb einer Sekunde bleiben.
- Startparameter werden beim Speichern geprüft. Einmalig geänderte Optionen lassen das gespeicherte Profil unverändert.
- Während der Modmanager Moddateien verschiebt oder installiert, meldet der Launcher, dass der Start warten muss.
- Weniger Hintergrundarbeit bei der Modverwaltung. Die Statusanzeige kopiert keine Rundenlisten mehr und das Speichern von Startprofilen schreibt die Moddaten nicht erneut.

## v0.22 – Mehrfachinstallation, Speicherplatz und Backups

- Mehrere Dateien auf einmal auswählen oder ins Fenster ziehen. Die Vorschau zeigt Updates, Konflikte und die entpackte Größe. Eine fehlerhafte Datei hält die übrigen Installationen nicht auf.
- Unter „Speicherplatz“ siehst du die Belegung nach Kategorie, deaktivierte Mods, Backups und freien Platz auf dem ACE-Laufwerk.
- Backups sind nach Mod gruppiert. Neue Sicherungen zeigen den Grund und die bisherige Version, wenn bekannt. Du kannst Sicherungen schützen und mehrere nach Bestätigung endgültig löschen.
- Die optionale Bereinigung behält die drei neuesten ungeschützten Update-Backups je Mod. Sie ist standardmäßig ausgeschaltet und berücksichtigt nur eindeutig zugeordnete Update-Backups ab v0.22.

## v0.21 – Zuverlässigere Update-Erkennung

- Manuell ausgewählte Dateien bleiben auch nach einem Klick auf „Update herunterladen“ manuelle Updates.
- Automatische Zuordnungen gelten einmalig für den passenden Download und verfallen nach 30 Minuten. Bei geänderten Dateien muss die Installation neu gestartet werden.
- Die lokal erkannte Version hat Vorrang. Eine fehlgeschlagene oder ergebnislose Online-Prüfung bestätigt ein Update nicht mehr als aktuell.

## v0.20 – Updates gelten wieder automatisch als aktuell
- Wird ein Update über „Update herunterladen“ bzw. den Download-Ordner installiert, gilt der Mod danach automatisch als aktuell. Dafür wird die Download-Seite kurz neu geprüft.
- Bei Updates aus anderen Quellen (Datei von Hand gewählt) bleibt es wie in v0.19: Ohne erkannte Version kannst du den Stand mit „Als aktuell markieren“ bestätigen.

## v0.19 – Stabilitätsupdate

- Installationen werden zuerst vollständig in einem temporären Ordner vorbereitet. Fehlen geplante Dateien im ZIP, bleibt die installierte Version erhalten.
- Bei Fehlern während des Dateitauschs macht der Modmanager bereits ausgeführte Verschiebungen rückgängig. Das gilt auch beim Wiederherstellen von Backups.
- Deaktivierte Mods bleiben nach Updates deaktiviert.
- Neue Backups unterscheiden vollständige Mod-Ordner von Teilbackups. Beim Zurückwechseln werden auch neu hinzugekommene Dateien im Mod-Ordner gesichert. Ältere Backups bleiben dateiweise nutzbar.
- Online gefundene Versionsnummern werden nur nach Bestätigung als installiert übernommen.
- Das Rundentagebuch koordiniert Aufzeichnung, Import und Wiederherstellung. Es meldet fehlerhafte Zeilen und schützt neue Runden nach abgebrochenen Einträgen.
- Geschlossene Installationsdialoge geben ihre Installationspläne frei.

## v0.18 – Eigenes Icon
- Neues App-Icon für die .exe, die Taskleiste und oben links in der Leiste.
- Die „AC“-Kachel neben „Assetto Corsa EVO“ ist entfernt.
- Ist der Modmanager zweimal offen, zeigt das zweite Fenster jetzt richtig an, dass schon im ersten aufgezeichnet wird.

## v0.17 – Kompaktere Rundenzeiten
- Der Inhalt der Rundenzeiten-Ansicht ist um etwa 20 % kleiner, damit mehr auf einen Blick passt.

## v0.16 – Rundentagebuch eingebaut
- Neu: Oben rechts gibt es jetzt den Umschalter „MODS | RUNDENZEITEN“, im Stil des Content Managers.
- Das Rundentagebuch ist jetzt Teil des Modmanagers. Solange er offen ist, wird jede Runde in AC EVO automatisch aufgezeichnet, ohne PowerShell-Fenster. Die Telemetrie wird nur gelesen.
- Rundenzeiten-Ansicht im Schwarz-Lila-Design: Live-Ticker mit letzter Runde, Bestzeit, Sektoren und Großanzeige, Zeitenverlauf, Trainingseinheiten, Rundenliste und Bestzeiten-Tabelle.
- Beim ersten Start werden die Runden aus dem bisherigen Rundentagebuch als Kopie übernommen. Der alte Ordner bleibt unverändert.
- Unter „Daten“: CSV-Export, Datensicherung, Runden hinzufügen, Sicherung wiederherstellen und Datenordner öffnen. Bei jedem Start wird automatisch eine Sicherung angelegt (die letzten 20 bleiben).
- Läuft das alte Rundentagebuch gleichzeitig, zeichnet der Modmanager nicht doppelt auf.
- Dein Name fürs Rundentagebuch lässt sich in den Einstellungen ändern.

## v0.15 – Maximieren ohne Taskleiste
- Behoben: Beim Maximieren hat das Fenster die Windows-Taskleiste überdeckt. Es füllt jetzt nur den freien Bereich des Bildschirms, auf dem es gerade ist.

## v0.14 – Mehr Mod-Seiten
- Die Update-Prüfung liest jetzt auch crashmods.com („Mod version: V1.2“) und acmods.net aus. Steht auf einer Seite keine Version, wird das Änderungsdatum der Seite genutzt.
- Angaben zur Spielversion (z. B. „game version: 0.9.x“) werden nicht mehr fälschlich als Mod-Version erkannt.
- Getestet mit modland.net, assettocorsamods.org, crashmods.com, acmods.net und GitHub. OverTake.gg und Nexus Mods blockieren automatische Abfragen.

## v0.13 – assettocorsamods.org
- Die Update-Prüfung liest jetzt auch Mod-Seiten von assettocorsamods.org aus (z. B. „Current Mod Version: 3.0“).
- Allgemein werden Angaben wie „Current Version“ oder „Latest Version“ besser erkannt, auch wenn sie auf der Seite fett oder anders formatiert sind.

## v0.12 – Klarere Beschriftung
- Der Knopf „Im Explorer zeigen“ in den Mod-Details heißt jetzt „Speicherort öffnen“.

## v0.11 – Updates mit fast einem Klick
- Der Modmanager beobachtet den Download-Ordner, solange er läuft. Kommt eine neue Mod-Datei an, erkennt er, zu welchem Mod sie gehört, und bietet „Update für …“ an. Ein Klick installiert sie, die alte Version kommt vorher ins Backup.
- Heißt die neue Datei anders als die alte, wird sie dem Mod zugeordnet, dessen Download-Seite zuletzt geöffnet wurde.
- Ganz neue Mods im Download-Ordner werden ebenfalls zum Installieren angeboten.
- Neuer Knopf „Update herunterladen“, wenn ein Update verfügbar ist.
- Das Beobachten lässt sich in den Einstellungen ausschalten. Bei .7z- und .rar-Archiven gibt es einen Hinweis, sie zu entpacken.

## v0.10 – Lackierungen
- Lackierungen (z. B. aus LiveryLab) werden erkannt und unter **Cars** angezeigt, mit eigenem Vorschaubild und dem Auto, zu dem sie gehören.
- Behoben: Eine Lackierung landete unter Tools, und ihre `manifest.json` tauchte als eigener Eintrag auf.

## v0.9 – Drag & Drop mit Ladeanzeige
- Behoben: Beim Ziehen einer Datei ins Fenster blieb die Anzeige „Datei hier ablegen“ hängen.
- Während ein Mod geprüft oder installiert wird, ist der Fensterinhalt unscharf und eine Ladeanimation läuft.

## v0.8 – Mod-Ordner automatisch finden
- Der Ordner „Gespeicherte Spiele“ wird direkt bei Windows abgefragt und auch gefunden, wenn er verschoben wurde (z. B. auf D: oder in OneDrive).
- Wird kein Mods-Ordner gefunden, fragt das Programm beim Start danach.

## v0.7 – Bilder von der Download-Seite, Link beim Installieren
- Fehlt ein Vorschaubild, wird das Titelbild der hinterlegten Download-Seite geholt (z. B. modland.net).
- Im Installationsfenster kann direkt die Download-Seite des Mods eingetragen werden. Version und Bild werden dann sofort geholt.

## v0.6 – Fenster ohne Titelleiste, Bilder der Autos
- Keine Windows-Titelleiste mehr. Minimieren, Maximieren und Schließen erscheinen, wenn die Maus in die rechte obere Ecke fährt.
- Verschieben über Spielname oder Logo, Doppelklick maximiert, Größe ändern am rechten und unteren Rand.
- Autos und Strecken zeigen gerenderte Bilder aus dem Zwischenspeicher von EvoForge, falls EvoForge installiert ist.

## v0.5 – Update-Prüfung verbessert
- Behoben: Nach dem Speichern eines neuen Links kam die Meldung, es sei keine Download-Seite hinterlegt.
- Versionen von modland.net werden erkannt.
- Die erste erfolgreiche Prüfung übernimmt die gefundene Version als installierte Version.

## v0.4 – Mod-Liste eingerückt
- Die Mod-Liste ist so weit eingerückt, dass die Ecke des Overlays nicht mehr in die Bilder ragt.

## v0.3 – Bedienelemente in die linke Leiste
- Alle Knöpfe, Suche, Filter und Übersicht sitzen in der linken Leiste auf der Overlay-Grafik.
- Im transparenten Bereich stehen nur noch Spielname, Reiter und Mod-Liste, rechts die Details.

## v0.2 – Design in Schwarz/Lila
- Farben auf Schwarz und Lila umgestellt.
- Ein eigenes Stream-Overlay, lila eingefärbt, dient als Rahmen des Fensters.

## v0.1 – Erster Entwurf
- Eigenständige .exe, keine Installation nötig.
- Drei Reiter: **Maps**, **Cars**, **Tools**. Erkennt `.kspkg`-Pakete, entpackte Autos und Strecken, UI-Apps und EvoForge.
- Mods aktivieren und deaktivieren.
- Mods installieren per Knopf oder Drag & Drop (.zip, .kspkg oder Ordner), vorhandene Dateien kommen vorher ins Backup.
- Mods entfernen (ins Backup) und Backups wiederherstellen.
- Pro Mod: Download-Seite, installierte Version, Reiter und Notiz speichern.
- Update-Prüfung über GitHub und Mod-Seiten. OverTake.gg blockiert automatische Abfragen.
- Suche, Filter (Alle, Aktiv, Deaktiviert, Updates) und Sortierung.

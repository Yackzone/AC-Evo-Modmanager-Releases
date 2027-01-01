# ACEM – Assetto Corsa EVO Manager

Verwaltet deine Mods für **Assetto Corsa EVO** unter Windows, bereitet Training und Rennen vor und zeichnet deine Rundenzeiten auf. Bis v0.23 hieß das Programm „AC EVO Modmanager“. Oberfläche auf Deutsch, Englisch und Spanisch.

*Mod manager, session launcher and lap logbook for Assetto Corsa EVO. The interface is available in English, German and Spanish. Download `ACEM-v0.33.exe` from [Releases](../../releases/latest) and run it, no installation needed. A welcome screen guides you through the setup when you start ACEM for the first time.*

Dieses Repository enthält die Downloads und Versionshinweise. Der Quellcode ist nicht öffentlich.

## Download

Die neueste Version gibt es unter [Releases](../../releases/latest): `ACEM-v0.33.exe` herunterladen und starten. Keine Installation nötig. Windows SmartScreen kann beim ersten Start nachfragen, weil die EXE nicht signiert ist.

**Beim ersten Start** zeigt der Willkommensbildschirm, ob ACEM das Spiel und deinen Mods-Ordner gefunden hat. Dort legst du die wichtigsten Einstellungen fest. Gespeichert wird erst mit „Los geht’s“.

**Umstieg von einer älteren Version:** Altes Programm schließen und die neue EXE starten. Mods, Notizen, Backups, Sessions, Profile und Rundenzeiten sind sofort da, die alte EXE kannst du löschen. Das gilt auch für den früheren AC EVO Modmanager.

## Session

- Fahrzeug, Ausführung, Lackierung, Strecke und Layout wählen, mit Leistung, Gewicht und Drehmoment aus deinem Spiel
- Training mit Dauer oder schnelles Rennen mit Runden, Gegnern, Startplatz und KI-Stärke, beides mit Uhrzeit, Wetter und Grip
- Eigene Auswahlfenster für Auto und Strecke mit Suche. Beim Durchgehen von Lackierungen, Ausführungen und Layouts zeigt ACEM gleich das passende Vorschaubild
- Sessions mit Namen und Notiz speichern, filtern und mit einem Klick laden
- „AC EVO starten“ steht auf jeder Seite oben rechts und stellt deine Auswahl im Spiel ein. Mit „Session gleich starten“ in den Einstellungen lädt AC EVO danach sofort die Strecke, „Drive“ in der Box drückst du selbst
- Mit dem Haken „Nur EVO starten“ daneben startet das Spiel ohne deine Auswahl
- Ein Ladebildschirm zeigt Fahrzeug, Strecke, Session und deine Bestzeit, bis du in der Box bist. In den Einstellungen lässt er sich ausschalten
- Die Spielintegration dafür erstellt ACEM auf deinem PC aus deiner eigenen Spielinstallation, aber erst, wenn du zustimmst. Die Anzeige unten links sagt dir, ob deine Auswahl angekommen ist. In den Einstellungen kannst du sie jederzeit wieder entfernen

## Mods

- Aktivieren und deaktivieren, ohne sie zu löschen, einzeln oder zusammen als Modprofil. Klappt etwas nicht, liegt danach alles wieder wie vorher
- Installieren per Knopf oder Drag & Drop (.zip, .kspkg oder Ordner), auch mehrere auf einmal, mit automatischem Backup. ACEM sagt vorher, ob es ein Update oder ein neuer Mod ist, und lehnt beschädigte Pakete ab
- Endet ACEM mitten beim Installieren, Ersetzen oder Entfernen, etwa durch einen Absturz, kannst du das Backup des alten Mods danach zurückholen, solange alle Teile noch unverändert da sind. Fehlt etwas, sagt ACEM das und ändert nichts
- Update-Prüfung über die Download-Seite des Mods: GitHub, modland.net, assettocorsamods.org, crashmods.com und acmods.net
- Erkennt neue Downloads im Download-Ordner und installiert Updates mit einem Klick
- Weist auf jeder Seite auf neue ACEM-Versionen hin, lädt aber nichts selbst herunter. Der Hinweis lässt sich für eine Version ausblenden oder ganz abschalten

## Rundenzeiten

- Solange ACEM offen ist, wird jede Runde automatisch aufgezeichnet, inklusive Sektorzeiten und Gültigkeit. Neue Runden merken sich, ob es Training oder Rennen war, wenn das Spiel es eindeutig meldet
- Trainingsrunden aus der Box heißen „Einführungsrunde“ und zählen nicht für Bestzeiten
- Ist die Rundendatei gerade gesperrt oder das Laufwerk voll, merkt sich ACEM die Runde und speichert sie nach, sobald es geht
- Live-Ticker mit Großanzeige, Zeitenverlauf, Trainingseinheiten und Bestzeiten je Auto und Strecke
- Dein Name darüber kommt aus deinem Fahrerprofil in AC EVO, ACEM liest ihn nur. In den Einstellungen kannst du einen eigenen eintragen
- Export als CSV, Datensicherung und Wiederherstellen, ohne deinen Namen

## Bekannte Einschränkungen

- Lass ACEM offen und bleib im Hauptmenü des Spiels, bis die Auswahl übernommen ist. Klickst du vorher weiter, bricht die Übergabe ab. Modus, Auto und Strecke können dann schon gesetzt sein, die übrigen Einstellungen noch nicht
- Abweichungen von deiner Auswahl erkennt ACEM nur, wenn AC EVO sie meldet. Wirf vor dem Losfahren einen kurzen Blick auf Auto, Strecke und Wetter
- Kein VR-Start, er ist noch nicht verlässlich getestet
- Ausführungen und Lackierungen von Mod-Fahrzeugen sind noch nicht gezielt im Spiel geprüft
- ACE UI App Loader und Spielintegration ersetzen dieselbe Spieldatei, nur eines von beiden kann wirken
- Mods verschiebt ACEM nur innerhalb eines Laufwerks. Liegt einer der Mod-Ordner auf einem anderen, sagt ACEM das und ändert nichts
- Stürzt ACEM oder der PC ab, während eine Runde noch auf das Speichern wartet, ist sie weg
- Das Zurückholen nach einem Abbruch ist mit hart beendetem ACEM geprüft, nicht mit einem echten Stromausfall und nicht auf exFAT- oder Netzlaufwerken
- Der Wechsel zwischen mehreren Fahrerprofilen ist nur mit Testprofilen geprüft

## Versionen

Alle Änderungen stehen im [Changelog](CHANGELOG.md), die Lizenzen der mitgelieferten Bibliotheken, Schriften und Symbole in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

ACEM ist ein inoffizielles Fanprojekt ohne Verbindung zu KUNOS Simulazioni.

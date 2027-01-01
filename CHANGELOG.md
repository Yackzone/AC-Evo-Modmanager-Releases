# Changelog

Alle Versionen von ACEM (bis v0.24: AC EVO Modmanager), die neueste oben.

## v0.33 – Innen aufgeräumt

- **Übergabe ans Spiel abgesichert:** Erkennt ACEM während der Übergabe, dass Modus, Auto, Ausführung oder Lackierung im Spiel nicht zu deiner Auswahl passen, startet die Session nicht von selbst, und ACEM sagt Bescheid. Ohne gewähltes Datum bleibt der Tag stehen, der im Spiel eingestellt war. ACEM richtet die Spielintegration dafür einmal neu ein.
- **Aufgeräumt:** Der Programmcode rund um die Rundenzeiten und die Spielintegration ist neu geordnet. Für dich ändert sich dadurch nichts, deine Runden bleiben, wie sie sind.

## v0.32 – Wetter im Rennen

- **„Nur EVO starten“:** Neben „AC EVO starten“ steht auf jeder Seite ein Haken. Ist er gesetzt, startet das Spiel ohne deine Auswahl. ACEM richtet dann nichts ein und entfernt nichts. Er bleibt gesetzt, bis du ihn wegnimmst. Er ersetzt „Beim Spielstart übernehmen“ unter der Session. Wer das ausgeschaltet hatte, findet den Haken gesetzt.
- **Spielintegration nur mit deinem Ja:** Ist sie noch nicht eingerichtet, fragt ACEM beim Klick auf „AC EVO starten“: „Einrichten und starten“, „Nur EVO starten“ oder „Abbrechen“. Einrichten kannst du sie auch unten links und in den Einstellungen. Nach „Spielintegration entfernen“ kommt sie nicht von selbst wieder.
- **„Session gleich starten“** steht jetzt in den Einstellungen neben „Ladebildschirm zeigen“. Deine Einstellung bleibt erhalten.
- **Wetter:** Es gibt nur noch eine Wahl. Ein Klick auf Bild und Name des gewählten Wetters öffnet die acht Bilder. „Verlauf“ bleibt daneben.
- **Streckengrafik im Ladebildschirm:** Die Strecke ist jetzt eine einzelne Linie in der Mitte der Fahrbahn. Bisher war es der Rand. Der Punkt fährt nur, wenn die Strecke eine geschlossene Runde ergibt, und dann gleichmäßig. Sonst steht dort das Streckenbild ohne Punkt.
- **Wetter, Grip und Uhrzeit im Rennen:** Unter „Rennen“ stellst du jetzt dieselben Bedingungen ein wie unter „Training“, nur ohne Dauer. ACEM übergibt sie ans Spiel. Training und Rennen einer Session teilen sich die Werte. **Gespeicherte Rennen starten damit mit den Bedingungen ihrer Session** und nicht mehr mit denen aus dem Spielmenü. Eine leere Startzeit nimmt weiter die Uhrzeit aus dem Spiel. Erkennt ACEM, dass AC EVO etwas davon nicht übernommen hat, startet das Rennen nicht von selbst, und ACEM sagt es dir. In der Sessionliste und im Ladebildschirm stehen die Bedingungen jetzt auch beim Rennen, im Ladebildschirm sind es Startzeit, Wetter und Grip.
- **Mehr Platz auf der Session-Seite:** Die Leiste unten erscheint nur noch, wenn sie etwas zu sagen hat.
- **Training oder Rennen:** Neue Runden merken sich, in welcher Session sie gefahren sind. „Alle Runden“ und der CSV-Export haben dafür eine Spalte. Ist es nicht eindeutig oder ist die Runde älter, steht dort „—“.
- **Einführungsrunde:** Beginnt eine Trainingsrunde in der Box oder Boxengasse, heißt sie jetzt so. Bisher stand sie meist als „Ungültig“ da. Sie zählt nicht für Bestzeit, Schnitt, Konstanz und Sektoren. Alte Runden bleiben, wie sie sind.
- **Startgrip:** Bisher stand bei jeder Runde „Grün“, auch wenn das Spiel gar keinen Startgrip gemeldet hat. Jetzt steht dort „—“, und ohne Werte fehlt die Spalte.
- **Lufttemperatur:** Neue Runden bekommen die Temperatur der Luft am Rundenende. Die Spalte heißt jetzt „Luft“. Den Asphalt zeigt ACEM nicht mehr, weil das Spiel dafür bisher immer genau 30 °C gemeldet hat. Im CSV bleibt die Spalte stehen, aber leer.
- **Diagnose für die Rundenzeiten:** Der Schalter in den Einstellungen hieß bisher „Diagnose für die letzte Rennrunde“. Die Datei enthält jetzt auch Art der Session, Startgrip und Temperaturen.

## v0.31 – Besser geschützt bei Abbrüchen

- **Neue ACEM-Version:** Der Hinweis steht jetzt auch links in der Leiste über „Spielintegration“, in Lila und auf jeder Seite. Ein Klick öffnet die Release-Seite, ACEM lädt weiterhin nichts selbst. Mit dem X blendest du ihn für genau diese Version aus, bei der nächsten kommt er wieder. In den Einstellungen bleibt er stehen.
- **Fahrername:** ACEM liest bei jeder Abfrage nach, welches Fahrerprofil in AC EVO aktiv ist. So fällt ein Wechsel auch dann auf, wenn die Datei danach genauso groß ist und denselben Zeitstempel hat.
- **Logo:** Es ist jetzt auch bei eingeklappter Seitenleiste ganz zu sehen. Bisher lag das Suchfeld darüber.
- **Backup nach einem Absturz:** Endet ACEM mitten beim Installieren, Ersetzen, Entfernen oder Zurückholen, steht das Backup danach mit „Nicht abgeschlossen“ in der Liste. Sind alle Teile des alten Mods noch da, kannst du es zurückholen. Bisher lehnte ACEM es als „leer oder unvollständig“ ab. Fehlt ein Teil, hat er sich seit dem Absturz erkennbar verändert oder ist nicht sicher, ob er zu diesem Backup gehört, ändert ACEM nichts und nennt ihn. Das automatische Aufräumen lässt solche Backups liegen. Geprüft ist das mit hart beendetem ACEM, nicht mit einem echten Stromausfall.
- **Reste abgebrochener Installationen:** Bricht eine Installation ab, bleibt im ACE-Ordner ein Zwischenordner liegen, der mehrere GB groß sein kann. ACEM vergleicht ihn beim nächsten Start im Hintergrund mit der ursprünglichen Datei und räumt ihn weg, wenn es alles darin dort noch genauso gibt. Sonst bleibt er liegen, und ACEM nennt ihn unter „Backups & Speicher“.
- **Beschädigte ZIP-Datei:** Zeigt sich der Schaden erst beim Entpacken, sagt ACEM jetzt auch dann „Die ZIP-Datei ist beschädigt.“ Bisher stand dort ein englischer technischer Text. Geändert wird wie bisher nichts, die übrigen Dateien einer Auswahl werden installiert.
- **Runden werden nachgespeichert:** Ist die Rundendatei am Rundenende gesperrt oder das Laufwerk voll, merkt sich ACEM die Runde und speichert sie nach, sobald es geht. Zeit, Gültigkeit und Reihenfolge bleiben erhalten, auch über mehrere Runden. Die laufende Runde wird weiter aufgezeichnet. Solange etwas wartet, steht das unten in der Fußzeile und über den Rundenzeiten. Beim Schließen versucht ACEM es noch einmal und fragt dich, falls es wieder nicht klappt. Bisher wurde so eine Runde unklar oder fehlte ganz. Die Grenze: Stürzt ACEM oder der PC ab, während noch Runden warten, sind diese Runden weg.

## v0.30 – Neue Session-Seite

- **Auto und Strecke:** Beide Karten sind jetzt ganz anklickbar und heben sich hervor, wenn du mit der Maus oder der Tastatur darauf bist. Sie zeigen Ausführung, Leistung und Lackierung, deine Runden und die Bestzeit mit genau diesem Auto.
- **„AC EVO starten“** steht auf jeder Seite oben rechts, daneben der Stand des Spiels.
- **Spielintegration** steht auf jeder Seite unten links mit ihrem echten Stand, zum Beispiel „Bereit“, „Eingerichtet“, „Wird eingerichtet“, „Entfernt“ oder „Übernahme aus“. Ein Klick zeigt die Einzelheiten.
- **Sessions:** Eine eigene Leiste zeigt alle gespeicherten Sessions mit Auto, Strecke, Einstellungen und Notiz. Der Filter durchsucht das alles. „Laden“ öffnet eine Session und holt bei der geöffneten den gespeicherten Stand zurück. Das Datum steht im Format der gewählten Sprache.
- **Speichern:** Es gibt nur die Knöpfe, die gerade passen. Neu: „Speichern“ mit einem Vorschlag für den Namen. Geändert: „Überschreiben“ und „Als neue speichern“. Unverändert: keiner davon.
- **Training:** Datum, Startzeit, Zeitfaktor, Grip und Wetter stehen kompakter zusammen, das Wetter mit eigenem Bild. Die Notiz öffnet sich in einem Fenster und darf mehrere Zeilen haben.
- **Auto- und Streckenwahl:** Vorschaubilder lädt ACEM erst, wenn sie zu sehen sind. Gehst du Lackierungen, Ausführungen oder Layouts durch, wechselt nur das Vorschaubild im Menü, zusammen mit abweichenden Werten wie PS oder Streckenlänge. Die Karte dahinter zeigt erst den gewählten Eintrag. Das alte Bild bleibt stehen, bis das neue da ist. Zweimal schnell Esc beim Suchen ergibt keinen Fehler mehr.
- **Klicks und Fokus:** Der erste Klick nach einer Eingabe wirkt sofort. Beim Tippen verschiebt sich die Seite nicht mehr. Nach „Beim Spielstart übernehmen“ bleibt der Tastaturfokus auf dem Haken.
- **Mod-Autos ohne schwarzen Kasten:** Viele Mods liefern ihr Autobild mit schwarzem Hintergrund. Im Ladebildschirm steht das Auto jetzt frei wie die Originale. Ist es selbst fast schwarz und der Umriss deshalb unsicher, zeigt ACEM es in einem schrägen Rahmen. Auf der Session-Seite geht das Schwarz in der Karte auf. Die Dateien der Mods bleiben unverändert.
- **Ladebildschirm schließen:** Unter „Noch mal klicken zum Schließen“ läuft eine lila Leiste ab. Ist sie weg, zählt der nächste Klick wieder als erster. Esc schließt weiterhin sofort.
- **Dein Name über den Rundenzeiten:** ACEM zeigt dort groß deinen Nickname und klein darunter Vor- und Nachname. Er kommt aus deinem Fahrerprofil in AC EVO, das ACEM nur liest. In den Einstellungen kannst du einen eigenen Namen eintragen und jederzeit zum Namen aus dem Spiel zurück. In CSV und Sicherungen steht kein Name.
- **Streckenname im Ladebildschirm:** Beim ersten Start nach dem Öffnen von ACEM war er kleiner als danach. Jetzt hat er sofort die richtige Größe. Lange Namen wie „Sebring International Raceway“ sind jetzt gut lesbar, vorher schoben sich ihre Buchstaben ineinander. Auch der letzte Buchstabe ist nicht mehr angeschnitten.
- **Rundenzeiten auf Englisch und Spanisch:** Der ganze Bereich folgt jetzt der gewählten Sprache, auch Meldungen, Rückfragen, Datum und Zahlen. Rundenzeiten und Abstände stehen überall mit Punkt (1:33.200). Gespeicherte Runden, CSV und Sicherungen bleiben unverändert.

## v0.29 – Willkommen und sichere Mods

- **Willkommensbildschirm:** Wer ACEM zum ersten Mal öffnet, sieht, ob AC EVO und der Mods-Ordner gefunden wurden, kann einen anderen Ordner wählen und legt Standardprofil, Download-Hinweise und Spielintegration selbst fest. Gespeichert wird erst mit „Los geht’s“. „Später einrichten“ merkt sich ACEM. Wer ACEM schon nutzt, sieht ihn nach dem Update nicht. In den Einstellungen lässt er sich jederzeit öffnen, dort ändert sich nur, was du änderst. Die Fahrzeugbilder kommen aus deiner eigenen Spielinstallation. ACEM liefert keine mit.
- **Neue Installation:** „Beim Spielstart übernehmen“ ist jetzt am Anfang aus. ACEM legt sein Paket erst an, wenn du die Spielintegration einschaltest. Bestehende Einstellungen bleiben, wie sie sind. Ist gar keine Entscheidung gespeichert oder sind die Einstellungen nicht lesbar, legt ACEM ebenfalls nichts an. Nur wenn sein Paket schon installiert ist, bleibt die Übernahme an.
- **Verschieben ganz oder gar nicht:** Ist beim Umschalten, Entfernen, Installieren oder Zurückholen eine Datei des Mods noch in einem anderen Programm offen, liegt danach alles exakt wie vorher. Das gilt auch für den Wechsel eines ganzen Modprofils. ACEM nennt den betroffenen Mod und lädt die Liste neu.
- **Verknüpfte Ordner:** `Mods`, `Mods_deaktiviert` und `Mods_backup` dürfen Verknüpfungen auf demselben Laufwerk sein. Was ACEM bei Verknüpfungen nicht sicher rückgängig machen kann, lehnt es vorher mit einer klaren Meldung ab. Einen Mod, dessen Ordner selbst eine Verknüpfung ist, kannst du ein- und ausschalten.
- **Andere Laufwerke:** Liegt einer dieser Ordner auf einem anderen Laufwerk, sagt ACEM das und ändert nichts. Bisher hat ACEM beim Ein- und Ausschalten kopiert.
- **Fehlt der gewählte Spielordner,** etwa weil sein Laufwerk nicht angeschlossen ist, ändert ACEM nichts und fragt nach. Bisher hat es still einen anderen gefundenen Ordner genommen.
- **Eine Regel fürs Installieren:** Einzelne Dateien, mehrere Dateien und Downloads werden jetzt gleich behandelt. ACEM sagt vorher, ob eine Datei ein Update ist, ein neuer Mod oder nur teilweise zu einem Mod passt. Im letzten Fall wählst du, ob der Mod ganz ersetzt oder nur ergänzt wird. Passt eine Datei zu mehreren Mods, nennt ACEM sie und ändert nichts. Ein ausgeschalteter Mod bleibt nach dem Update aus.
- **Datei ohne passenden Mod:** „Als neuen Mod installieren“ ist immer vorausgewählt, auch wenn du die Datei bei einem Mod ausgewählt hast oder gerade seine Download-Seite offen war. So ersetzt du nicht aus Versehen den falschen.
- **Deine Angaben folgen dem Mod:** Ersetzt du einen Mod durch eine Datei mit anderem Namen, wandern Notiz, Link, Kategorie und die Einträge in allen Modprofilen mit. Holst du die alte Fassung zurück, fragt ACEM, was mit der neuen geschehen soll. Auch die Versionsangabe passt danach wieder.
- **UI-Apps:** Bringt ein Update keine Datei für den Ordner `Video` mit, bleibt die vorhandene liegen.
- **Mehrere Fassungen in einem Archiv,** zum Beispiel 4K und 2K: ACEM sagt schon in der Vorschau, welche Dateien doppelt sind. Bisher kam erst beim Installieren eine unverständliche Meldung.
- **Geänderte Dateien:** Ändert sich eine Datei zwischen Vorschau und Installation, bricht ACEM ab und bittet um eine neue Prüfung. Das galt bisher nur für Downloads.
- **Defekte Pakete:** Unvollständige oder beschädigte `.kspkg`-Dateien lehnt ACEM beim Installieren mit einer klaren Meldung ab. Bisher landeten sie im Mods-Ordner.
- **Backup zurückholen:** Der Mod bleibt an oder aus, wie er gerade ist, und liegt danach nur einmal da. Bisher konnte er doppelt vorhanden sein, einmal an und einmal aus.
- **Klare Meldung nach dem Installieren:** Liegen die neuen Dateien schon an ihrem Platz und scheitert danach etwas anderes, etwa das Speichern des Links, meldet ACEM die Installation als gelungen und nennt den Rest als Hinweis. Das gilt auch beim Zurückholen.
- **Sessions:** Eine einzelne falsche Angabe in den gespeicherten Sessions kostet nur diese Angabe. Vorher konnte die Ansicht „Session“ daran scheitern.
- **Ehrliche Update-Meldung:** „Alles aktuell“ steht nur noch da, wenn jeder Mod wirklich geprüft wurde. Sonst zählt ACEM auf, wie viele aktuell sind, wie viele nicht geprüft werden konnten und wie viele keine Download-Seite haben. Auch Seiten, die keine automatische Prüfung erlauben, werden genannt. Kommt eine Datei von der Download-Seite und nennt selbst keine Version, heißt es jetzt „Vermutlich aktuell“, bis du es bestätigst.
- **Spielintegration entfernen:** In den Einstellungen und bei der Anzeige neben „AC EVO starten“ lässt sich das Paket von ACEM wieder aus dem Mods-Ordner löschen. Es kommt danach nicht von selbst zurück, erst wenn du „Beim Spielstart übernehmen“ wieder einschaltest. Ist die Übernahme aus, legt ACEM das Paket gar nicht erst an. Ein vorhandenes bleibt und wird weiter angepasst. Pakete, die nicht von ACEM stammen, rührt es nicht an.
- **Spielintegration ganz oder gar nicht:** Lässt sich ihr Stand beim Einrichten oder Entfernen nicht speichern, liegt danach wieder genau das vorherige Paket im Mods-Ordner. Bisher konnten Paket und gespeicherter Stand auseinanderlaufen. Stürzt ACEM mittendrin ab, bringt der nächste Start das in Ordnung.
- **Gespeicherte Session:** Ein Klick auf die geöffnete Session lädt jetzt ihren gespeicherten Stand zurück, wenn du etwas geändert hast. Vorher fragt ACEM nach.
- **Neue Session:** Hast du an einer noch nicht gespeicherten Session etwas geändert, fragt ACEM auch dort nach, bevor du eine andere öffnest, eine neue anfängst oder die letzte Auswahl lädst. „Rückgängig“ ersetzt keine Auswahl mehr, an der du inzwischen gearbeitet hast.
- **Bestzeit:** Unter „Session“ zählt nur noch die Bestzeit für genau dieses Auto auf genau dieser Strecke mit diesem Layout. Bisher stand dort die schnellste Zeit irgendeines Autos auf der Strecke. Ohne passende gültige Runde steht dort „Noch keine Zeit“.
- **Neue ACEM-Version:** Gibt es eine, steht das unten in der Leiste, unter „Updates & Aktivität“ und in den Einstellungen, mit Link zur Release-Seite. ACEM lädt nichts selbst herunter. Der Hinweis lässt sich in den Einstellungen abschalten. Ohne Internet bleibt er einfach weg.
- **Defektes Paket im Mods-Ordner:** ACEM nennt den betroffenen Mod und bietet an, ihn auszuschalten. Bisher scheiterte die Einrichtung der Spielintegration mit einer allgemeinen Meldung. Von selbst schaltet ACEM nichts aus, und gelöscht wird nichts.
- **Nach einem Spielupdate** zeigt die Spielintegration erst wieder Grün, wenn das neue Spiel sie geladen hat. Bisher konnte die Bestätigung der alten Spielversion stehen bleiben.
- **„AC EVO starten“ reagiert immer:** Zeigt sich erst beim Klick, dass deine Auswahl nicht übergeben werden kann, etwa weil ein Mod dieselbe Spieldatei nutzt, bietet ACEM sofort den Start ohne Übernahme an. Bisher passierte dann nichts. Die Prüfung davor dauert höchstens 45 Sekunden.
- **Ladebildschirm:** Der Schalter in den Einstellungen bleibt immer sichtbar. Ist die Übernahme beim Spielstart aus, ist er gesperrt und nennt den Grund. Deine Auswahl bleibt dabei erhalten.
- **Rundenzeiten:** Jede Datensicherung lässt sich wiederherstellen, auch wenn zwei Runden dieselbe Kennung haben. Verschiedene Runden bleiben dabei alle erhalten.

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

<img src="Logo.svg" width="48" alt="">

# Update Manager · KOJAC

Software-Updates für Windows x64 über WinGet. Wähle im Setup, ob der Agent im Hintergrund nach Updates suchen soll. Die Desktopverknüpfung ist optional.

[Stabile Version](https://github.com/derkojac/UpdateManager/releases/latest) · [Alle Versionen einschließlich BETA](https://github.com/derkojac/UpdateManager/releases)

Lade die passende Setup-EXE unter **Assets** herunter. Die von GitHub automatisch erzeugten Quellcodearchive enthalten lediglich diese Dokumentation und das Logo. Die .sig-Dateien nutzt der integrierte Updater. Die Installer haben noch keine Windows-Herausgebersignatur.

## Neu in 5.0.13

Beide Varianten zeigen Programme, Versionswechsel und Sicherheitsbewertungen im gleichen kompakten Layout. Die stabile Ausgabe enthält ausschließlich echte Programmdaten.

Die BETA erkennst du am violetten Kopfbereich, dem BETA-Badge neben dem Namen und den violetten Dialogüberschriften. Unter Windows 11 ist die aktive Titelleiste ebenfalls violett.

## Neu in 5.0.12

- Einstellungen → Benachrichtigungen → Guard-Erinnerungen → „Im nächsten Jahrtausend“ schaltet Guard-Flyouts dauerhaft stumm. Bewertungen und normale Update-Hinweise bleiben erhalten.
- Die violette BETA zeigt vier fiktive Programme zusammen mit echten Updates. Die mit TEST markierten Beispiele sind nicht installierbar und lassen sich für die Sitzung ausblenden.
- Beim manuellen Download die Datei mit Versionsnummer wählen. Die zusätzlichen Downloads ohne Versionsnummer sind identische Kopien für ältere Updater.

## Reparatur in 5.0.11

Fehlt beim Selbstupdate aus 5.0.9 oder 5.0.10 die Datei Restart.exe, bitte den Update Manager über „Beenden“ vollständig schließen und das passende Setup ab 5.0.11 einmal manuell über die bestehende Installation installieren. Die bisherige Agent-Auswahl wird vorbelegt. Keine Deinstallation erforderlich.

## Was ist neu in 5.0.10?

- Unter Einstellungen → Agent findest du Autostart, Start im Tray und das Prüfintervall. Darstellung und Fensterposition lassen sich speichern.
- Unter Benachrichtigungen legst du fest, ob Desktop-Hinweise erscheinen und wie oft Guard erinnert.
- Unter Updates kannst du die Suche beim Start und die tägliche Prüfung des Update Managers einstellen. Die Installation benötigt deine Bestätigung.
- Der lokale Updateverlauf zeigt bis zu 500 Installationsversuche der letzten 90 Tage. Du kannst ihn exportieren, löschen oder die Aufzeichnung deaktivieren.
- BETA verwendet für echte Programme und Beispiele die gleichen Zeilenabstände und dieselbe Versionsdarstellung. Nur echte Programme sind auswählbar.

## Seit 5.0.9

- Betriebsmodus neben dem Programmnamen, Einstellungen und Info mit Symbolen.
- Unter Einstellungen findest du Darstellung, Windows-Build, Architektur, WinGet-Version und Agent-Status.
- Der Guard Modus weist für unterstützte Firefox- und Thunderbird-Versionen auf Sicherheitskorrekturen hin. Er installiert keine Updates.
- In der BETA kannst du über Einstellungen → Benachrichtigungen testen fünf Szenarien ausprobieren. Der Guard-Test zeigt bei Erfolg ein gemischtes Flyout. Mit „Test beenden“ entfernst du die Beispiele. Echte Updates bleiben getrennt.
- Die BETA hat ein eigenes Installationsverzeichnis und erhält nur Vorabversionen.

Für den Wechsel von 5.0.8 einmalig das passende Setup ausführen. Ab 5.0.9 prüft „Update Manager aktualisieren“ den jeweiligen GitHub-Kanal. Nach einem erfolgreichen Selbstupdate entscheidest du über den Neustart.

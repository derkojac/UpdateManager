<img src="Logo.svg" width="48" alt="">

# Update Manager · KOJAC

Software-Updates für Windows x64 über WinGet. Wähle im Setup, ob der Agent im Hintergrund nach Updates suchen soll. Die Desktopverknüpfung ist optional.

[Stabile Version](https://github.com/derkojac/UpdateManager/releases/latest) · [Alle Versionen einschließlich BETA](https://github.com/derkojac/UpdateManager/releases)

Lade die passende Setup-EXE unter **Assets** herunter. Die von GitHub automatisch erzeugten Quellcodearchive enthalten lediglich diese Dokumentation und das Logo. Die .sig-Dateien nutzt der integrierte Updater. Die Installer haben noch keine Windows-Herausgebersignatur.

## Was ist neu in 5.0.9?

- Betriebsmodus neben dem Programmnamen, Einstellungen und Info mit Symbolen.
- Unter Einstellungen findest du Darstellung, Windows-Build, Architektur, WinGet-Version und Agent-Status.
- Der Guard Modus weist für unterstützte Firefox- und Thunderbird-Versionen auf Sicherheitskorrekturen hin. Er installiert keine Updates.
- In der BETA kannst du über Einstellungen → Benachrichtigungen testen fünf Szenarien ausprobieren. Der Guard-Test zeigt bei Erfolg ein gemischtes Flyout. Mit „Test beenden“ entfernst du die Beispiele. Echte Updates bleiben getrennt.
- Die BETA hat ein eigenes Installationsverzeichnis und erhält nur Vorabversionen.

Für den Wechsel von 5.0.8 einmalig das passende Setup ausführen. Ab 5.0.9 prüft „Update Manager aktualisieren“ den jeweiligen GitHub-Kanal. Nach einem erfolgreichen Selbstupdate entscheidest du über den Neustart.

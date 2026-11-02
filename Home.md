# Website Manager

Der Website Manager verwaltet lokale Joomla- und WordPress-Websites: Projekte erstellen, Akeeba-Backups importieren, Erweiterungen installieren und Websites mit passenden PHP- und Datenbankversionen betreiben.

## Dokumentationsstand

Diese Dokumentation beschreibt den am **2. November 2026 geprüften Quellcode**. `app/release.json` enthält die Version **1.2.3**; zugleich enthält der Arbeitsstand Funktionen aus **Unveröffentlicht**. Dazu zählen insbesondere Papierkorb und Wiederherstellung, Dateimanager, Zeitpläne, Projektbenutzer und Diensteverwaltung. Diese Funktionen sind hier beschrieben, aber damit nicht als Bestandteil eines veröffentlichten Installationspakets zugesagt. Maßgeblich für Veröffentlichungen ist das [Änderungsprotokoll](https://github.com/TentacleGuy/Website-Manager/blob/main/CHANGELOG.md).

## Erste Schritte

1. [Voraussetzungen prüfen](Voraussetzungen).
2. Die Anleitung für [Windows](Installation-Windows), [macOS](Installation-macOS) oder [Linux](Installation-Linux) verwenden.
3. [Ein Projekt erstellen](Projekte) oder [ein Akeeba-Backup importieren](Akeeba-Import).

Die Installationspakete stehen unter [GitHub Releases](https://github.com/TentacleGuy/Website-Manager/releases). Das Dashboard öffnet sich unter **http://localhost:8090/** auf dem Installationsrechner.

## Anleitungen

| Aufgabe | Anleitung |
| --- | --- |
| Projekt erstellen, öffnen oder löschen | [Projekte](Projekte) |
| Vorhandene Website aus Akeeba übernehmen | [Akeeba-Import](Akeeba-Import) |
| PHP und Datenbank auswählen | [Laufzeiten und Datenbanken](Laufzeiten-und-Datenbanken) |
| Plugins, Themes und Joomla-Erweiterungen verwalten | [Erweiterungen und Lizenzen](Erweiterungen-und-Lizenzen) |
| CMS-Benutzer und Backend-Login verwalten | [Benutzer und Zugangsdaten](Benutzer-und-Zugangsdaten) |
| Website sichern oder als neues Projekt wiederherstellen | [Backups und Wiederherstellung](Backups-und-Wiederherstellung) |
| Pakete aufräumen oder aus dem Papierkorb zurückholen | [Dateimanager und Papierkorb](Dateimanager-und-Papierkorb) |
| Dateien auf einen anderen Datenträger verschieben | [Speicherorte und Umzug](Speicherorte-und-Umzug) |
| Prüfungen und Sicherungen planen | [Aufgaben und Aktivitäten](Aufgaben-und-Aktivitaeten) |
| Dienste, lokale Domains und Ordnerzugriff prüfen | [System und Fehlerbehebung](System-und-Fehlerbehebung) |
| Den Manager aktualisieren | [Manager-Updates](Manager-Updates) |
| Aus Quellcode starten, testen oder veröffentlichen | [Entwicklung](Entwicklung) |

## Daten und Zugriff

Der Manager hat keine eigene Anmeldung. Die Standardinstallation bindet den Manager an den lokalen Rechner. Netzwerkzugriff muss bewusst eingerichtet werden; siehe [Voraussetzungen](Voraussetzungen).

Website-Dateien und Datenbanken werden getrennt gespeichert. Für einen vollständigen Umzug genügt es nicht, nur den Programmordner oder `data/` zu kopieren. Nutze [vollständige Sicherungen](Speicherorte-und-Umzug).

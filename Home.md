# Website Manager

Der Website Manager verwaltet lokale Joomla- und WordPress-Websites: Projekte erstellen, Akeeba-Backups importieren, Erweiterungen installieren und Websites mit passenden PHP- und Datenbankversionen betreiben.

## Aktuelle Version

Diese Anleitungen gelten für die veröffentlichte Version **2.0.4**. Grundlage ist der [Release-Tag v2.0.4](https://github.com/TentacleGuy/Website-Manager/tree/v2.0.4). Das Wiki wird mit einer neuen Veröffentlichung auf deren Stand gebracht. Geplante Weiterentwicklungen stehen separat in der [Roadmap](Roadmap).

## Erste Schritte

1. [Voraussetzungen prüfen](Voraussetzungen).
2. Die Anleitung für [Windows](Installation-Windows), [macOS](Installation-macOS) oder [Linux](Installation-Linux) verwenden.
3. [Ein Projekt erstellen](Projekte) oder [ein Akeeba-Backup importieren](Akeeba-Import).

Die Installationspakete stehen im [Release v2.0.4](https://github.com/TentacleGuy/Website-Manager/releases/tag/v2.0.4). Das Dashboard öffnet sich unter **http://localhost:8090/** auf dem Installationsrechner.

## Anleitungen

| Aufgabe | Anleitung |
| --- | --- |
| Projekt erstellen, öffnen oder löschen | [Projekte](Projekte) |
| Vorhandene Website aus Akeeba übernehmen | [Akeeba-Import](Akeeba-Import) |
| PHP und Datenbank auswählen | [Laufzeiten und Datenbanken](Laufzeiten-und-Datenbanken) |
| Plugins, Themes und Joomla-Erweiterungen verwalten | [Erweiterungen und Lizenzen](Erweiterungen-und-Lizenzen) |
| CMS-Benutzer und Backend-Login verwalten | [Benutzer und Zugangsdaten](Benutzer-und-Zugangsdaten) |
| Importvorlagen, Livesite-Backups und lokale Sicherungen verwalten | [Backups und Wiederherstellung](Backups-und-Wiederherstellung) |
| Pakete aufräumen oder aus dem Papierkorb zurückholen | [Dateimanager und Papierkorb](Dateimanager-und-Papierkorb) |
| Dateien auf einen anderen Datenträger verschieben | [Speicherorte und Umzug](Speicherorte-und-Umzug) |
| Prüfungen und Sicherungen planen | [Aufgaben und Aktivitäten](Aufgaben-und-Aktivitaeten) |
| Dienste, lokale Domains und Ordnerzugriff prüfen | [System und Fehlerbehebung](System-und-Fehlerbehebung) |
| Startvideo ein- oder ausschalten | [Startvideo](Startvideo) |
| Den Manager aktualisieren | [Manager-Updates](Manager-Updates) |
| Aus Quellcode starten, testen oder veröffentlichen | [Entwicklung](Entwicklung) |

## Daten und Zugriff

Der Manager hat keine eigene Anmeldung. Die Standardinstallation bindet den Manager an den lokalen Rechner. Netzwerkzugriff muss bewusst eingerichtet werden; siehe [Voraussetzungen](Voraussetzungen).

Website-Dateien und Datenbanken werden getrennt gespeichert. Für einen vollständigen Umzug genügt es nicht, nur den Programmordner oder `data/` zu kopieren. Nutze [vollständige Sicherungen](Speicherorte-und-Umzug).

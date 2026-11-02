# Website Manager

Der Website Manager verwaltet lokale Joomla- und WordPress-Websites: Projekte erstellen, Akeeba-Backups importieren, Erweiterungen installieren und Websites mit passenden PHP- und Datenbankversionen betreiben.

## Aktuelle Version

Diese Anleitungen gelten für die veröffentlichte Version **1.2.3**. Grundlage ist der zugehörige [Release-Tag v1.2.3](https://github.com/TentacleGuy/Website-Manager/tree/v1.2.3). Das Wiki wird mit einer neuen Veröffentlichung auf deren Stand gebracht.

Geplante Weiterentwicklungen stehen ausschließlich in der [Roadmap](Roadmap). Sie sind kein Bestandteil der hier beschriebenen Version.

## Erste Schritte

1. [Voraussetzungen prüfen](Voraussetzungen).
2. Die Anleitung für [Windows](Installation-Windows), [macOS](Installation-macOS) oder [Linux](Installation-Linux) verwenden.
3. [Ein Projekt erstellen](Projekte) oder [ein Akeeba-Backup importieren](Akeeba-Import).

Die Installationspakete stehen im [Release v1.2.3](https://github.com/TentacleGuy/Website-Manager/releases/tag/v1.2.3). Das Dashboard öffnet sich unter **http://localhost:8090/** auf dem Installationsrechner.

## Anleitungen

| Aufgabe | Anleitung |
| --- | --- |
| Projekt erstellen, öffnen oder löschen | [Projekte](Projekte) |
| Vorhandene Website aus Akeeba übernehmen | [Akeeba-Import](Akeeba-Import) |
| PHP und Datenbank auswählen | [Laufzeiten und Datenbanken](Laufzeiten-und-Datenbanken) |
| Erweiterungen installieren und aktualisieren | [Erweiterungen und Lizenzen](Erweiterungen-und-Lizenzen) |
| CMS-Benutzer und gespeicherte Zugänge verwalten | [Benutzer und Zugangsdaten](Benutzer-und-Zugangsdaten) |
| Website sichern | [Backups](Backups-und-Wiederherstellung) |
| Gespeicherte Archive herunterladen oder entfernen | [Gespeicherte Dateien](Gespeicherte-Dateien) |
| Dateien auf einen anderen Datenträger verschieben | [Speicherorte und Umzug](Speicherorte-und-Umzug) |
| Ergebnisse und Fehlermeldungen nachlesen | [Aktivitäten](Aktivitaeten) |
| Infrastruktur, lokale Domains und Ordnerzugriff prüfen | [System und Fehlerbehebung](System-und-Fehlerbehebung) |
| Den Manager aktualisieren | [Manager-Updates](Manager-Updates) |
| Den veröffentlichten Quellcode ausführen und prüfen | [Entwicklung](Entwicklung) |

## Daten und Zugriff

Der Manager hat keine eigene Anmeldung. Die Standardinstallation bindet den Manager an den lokalen Rechner. Netzwerkzugriff muss bewusst eingerichtet werden; siehe [Voraussetzungen](Voraussetzungen).

Website-Dateien und Datenbanken werden getrennt gespeichert. Für einen vollständigen Umzug genügt es nicht, nur den Programmordner oder `data/` zu kopieren. Nutze [vollständige Sicherungen](Speicherorte-und-Umzug).

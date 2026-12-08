# Projektantrag: TauchLog

## Team

| Name | Rolle | GitHub |
|---|---|---|
| Kevin Ertl | Product Owner | |
| Stefanie Gerber | Scrum Master | |
| Martin Wyss | Developer (Schwerpunkt Test) | |
| Christophe Grädel | Developer | |
| Davide Goyanes | Developer | |

Repository: https://github.com/seanat0r/M426

## Produktvision

Für Freizeittaucherinnen und Freizeittaucher, die sich auf Tauchgänge
vorbereiten und ihre Beobachtungen festhalten möchten, ist TauchLog eine
Web-App, die Tauchplätze, Logbucheinträge und Sichtmeldungen an einem
Ort verwaltet und übersichtlich darstellt.

## Problem

Angaben zu Tauchplätzen, eigene Tauchgänge und Sichtverhältnisse sind
verstreut (Notizen, Papierlogbuch, Chats). Taucher finden Informationen
vor dem Tauchgang schwer und können Beobachtungen danach nicht
strukturiert vergleichen. TauchLog bündelt alles und nutzt dieselben
Tauchplätze in allen drei Bereichen.

## Kernfunktionen

| Nr. | Funktion | Priorität |
|---|---|---|
| 1 | Tauchplätze erfassen (Name, Standort, Koordinaten, Beschreibung, Schwierigkeit; Einstieg freiwillig), als Liste und Detailseite anzeigen, mit Validierung und dauerhafter Speicherung | hoch |
| 2 | Logbuch: Tauchgang erfassen (Pflicht: Datum, Tauchplatz, Einstiegszeit, Tauchzeit, max. Tiefe), nach Datum anzeigen und wieder öffnen, mit Validierung | hoch |
| 3 | Sichtweiten melden (Tauchplatz, Datum, Sichtstufe pro Tiefenbereich, mind. ein Bereich) | hoch |
| 4 | Sichtmeldungen als Tabelle mit 6 Tiefenspalten, Farbe und Text, neueste zuerst, Filter nach Tauchplatz, Hinweis bei leerer Liste | mittel |
| 5 | Tauchplatzkarte (Bild oder Link) auf der Detailseite | tief |

## Technologie

- Sprache und Framework: TypeScript/ JavaScript, Web-App (Framework im Team festlegen)
- Datenhaltung: lokal im Browser (localStorage) oder JSON-Datei, DB?
- Hosting: GitHub

## Risiken

- Wenig Zeit für zwei Sprints, daher Funktionen früh priorisieren
- Unterschiedliches Vorwissen mit TypeScript/ Javascript und Git im Team
- Tauchplätze sind in allen Bereichen gemeinsam, deshalb müssen sie zuerst fertig sein (Abhängigkeit)
- Das Logbuch-Formular hat viele Felder, Gefahr von zu grossem Umfang
- Die Nutzerbedürfnisse sind Annahmen, die mit den zwei Gesprächen geprüft werden müssen
# Sprint-Durchführung – Vorlage

Sprint: [Nr.] · Sprint-Ziel: [Link zum Planning] · Sprint-Ansicht: [Link zu GitHub Projects]

## Task Board

Das GitHub-Board ist die aktuelle Aufgabenliste. Stories und Tasks haben den Sprint-Milestone. Jeder Task hat einen Titel, eine Schätzung in Stunden und einen aktuellen Restaufwand. Verknüpft ihn mit der zugehörigen Story und tragt die verantwortliche Person ein.

- **Backlog:** Noch nicht für die Umsetzung vorbereitet.
- **Ready:** Kann als Nächstes bearbeitet werden.
- **In Progress:** Jemand arbeitet daran.
- **QA:** Test oder Review ist offen.
- **Done:** Die Aufgabe ist abgeschlossen. Für eine Story gilt die [Definition of Done](../definition-of-done.md).

Neue Anforderungen kommen in den Product Backlog. Entdeckt ihr einen Fehler in einer laufenden Story, erfasst ihr ihn als verknüpften Task und prüft, ob das Sprint-Ziel gefährdet ist. Fehler in älterem Code kommen als Bug in den Product Backlog.

## Sprint Burndown

Kopiert die Tabelle für den jeweiligen Sprint. Am Sprintstart entspricht der Restaufwand der Summe der geplanten Task-Stunden. Die ideale Linie fällt bis zum letzten Arbeitstag gleichmässig auf null. Für die Ist-Linie summiert ihr am Ende jedes Arbeitstags die Reststunden aus dem Sprint-Board. Erfasst pro Tag einen Wert; nehmt keinen neuen Nullwert an, wenn noch Arbeit offen ist.

| Sprint-Tag / Datum | Ideal verbleibend (h) | Tatsächlich verbleibend (h) | Ursache bei auffälliger Abweichung |
| --- | ---: | ---: | --- |
| Start / [Datum] | [Startaufwand] | [Startaufwand] | |
| Tag 1 / [Datum] | [h] | [h] | [Notiz] |
| […] | [h] | [h] | [Notiz] |
| Letzter Arbeitstag / [Datum] | 0 | [h] | [Notiz] |

## Hindernisse

Sprecht Hindernisse im Weekly Scrum an. Der Scrum Master hält sie im [Impediment Backlog](../learning-documentation/stefanie-gerber/impediment-backlog.md) nach. Für jeden Blocker notiert ihr das betroffene Issue, den nächsten Schritt, die zuständige Person und den nächsten Prüftermin. Dringende Blocker meldet ihr direkt und wartet nicht bis Donnerstag.

| Blocker / Issue | Auswirkung aufs Sprint-Ziel | Nächster Schritt | Verantwortlich | Prüftermin / Status |
| --- | --- | --- | --- | --- |
| [Beschreibung / #…] | [Auswirkung] | [Massnahme] | [Name] | [Datum / offen oder gelöst] |

## Sprint-Metriken und Reflexion

Nutzt die Zahlen aus dem Planning und aus dem Board am Sprintende. Vergleicht geschätzte und tatsächliche Stunden für dieselbe Menge an Tasks.

| Metrik | Berechnung | Ergebnis |
| --- | --- | --- |
| Velocity | Summe der Story Points abgeschlossener Stories | [SP] |
| Sprint Completion Rate | Fertiggestellte geplante Stories / zu Sprintbeginn geplante Stories × 100 | [%] |
| Time Estimation Accuracy | Tatsächliche Stunden / geschätzte Stunden × 100 | [%] |

Ist der Nenner null oder fehlen die Daten, notiert ihr «nicht berechenbar». Bei der Zeitschätzung entsprechen 100 % der Schätzung; mehr als 100 % bedeutet Mehraufwand.

1. Wo sind wir vom Plan abgewichen und warum? [Antwort]
2. Hat das Weekly geholfen, Hindernisse rechtzeitig zu erkennen? [Antwort]
3. Welche konkrete Massnahme nehmen wir ins nächste Planning mit? [Antwort]

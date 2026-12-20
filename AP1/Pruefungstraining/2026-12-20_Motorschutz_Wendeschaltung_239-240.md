# Aufgaben 239 und 240 – Motorschutz in der Wendeschützschaltung

[Zum Hauptstromkreis aus Aufgabe 238](2026-12-20_Wendeschuetzschaltung_238.md)

## 239 · Auswahl

Die Wahl des Motorschutzrelais ist richtig. Die Sicherungen F1 übernehmen den Kurzschlussschutz. Ein gemeinsames dreipoliges Motorschutzrelais B1 schützt den Motor in beiden Drehrichtungen vor Überlast. Für den Motor aus Aufgabe 233 beträgt der Einstellwert 1,95 A.

## 240 · Linkslauf mit Q2

B1 sitzt direkt an Q1. Entscheidend ist, dass die Ausgänge von Q2 ebenfalls auf der Eingangsseite von B1 angeschlossen sind. Dabei bleibt die Vertauschung der beiden Außenleiter aus Aufgabe 238 erhalten.

| Ausgang Q2 | Gemeinsamer Anschluss an Q1 vor B1 |
|---|---|
| 2 | 2 |
| 4 | 6 |
| 6 | 4 |

So fließt auch bei geöffnetem Q1 der Motorstrom von Q2 durch B1 zum Motor. Der Öffner 95–96 von B1 liegt im gemeinsamen Steuerstromkreis vor der Aufteilung auf die beiden Schützspulen. Bei Überlast fällt das jeweils aktive Schütz ab.

**Merksatz** – Ein gemeinsamer Motorstromweg durch B1 schützt beide Drehrichtungen.

[Schaltungsbeispiel zur Wendeschützkombination, S. 40](https://docs.rs-online.com/60e9/0900766b80177f42.pdf#page=40)

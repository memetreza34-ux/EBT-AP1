# Aufgabe 238 – Wendeschützschaltung

[Zum Steuerstromkreis aus Aufgabe 214](2026-12-19_Wendeschaltung_214.md)

## Hauptstromkreis lesen

1. Zwei Schütze schalten den Drehstrommotor für Rechts- und Linkslauf um.
2. Bei üblichem Rechtsdrehfeld der Einspeisung ist Q2 für den Linkslauf zuständig. Es vertauscht L2 und L3.
3. Schließen beide Schütze gleichzeitig, entsteht ein Kurzschluss zwischen L2 und L3.
4. Eine gegenseitige Verriegelung verhindert das. Elektrisch liegt der Öffner von Q1 in Reihe mit der Spule von Q2 und umgekehrt. Eine mechanische Verriegelung blockiert das jeweils andere Schütz.

| Schütz | U1 | V1 | W1 |
|---|---|---|---|
| Q1 | L1 | L2 | L3 |
| Q2 | L1 | L3 | L2 |

**Lernstand** – Schaltung, Q2, Kurzschluss und Verriegelung richtig erkannt. Zur Begründung genügt es, V1 zu verfolgen. Über Q1 wäre V1 mit L2 verbunden, über Q2 mit L3. Bei gleichzeitig geschlossenen Schützen wären die beiden Außenleiter direkt verbunden.

[Funktionsweise der Wendeschützschaltung](https://www.elektrikerwissen.de/wendeschuetzschaltung/)

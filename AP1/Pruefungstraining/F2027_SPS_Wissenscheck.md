# SPS-Wissenscheck

22.12.2026: Themenwechsel auf Nutzerwunsch, keine weiteren repetitiven Motor-/MSS-Fragen.

## Stopptaster als Öffner
Antwort: Bei Drahtbruch kein Eingangssignal; Negierung aktiviert R am RS-Speicher. Richtig für entsprechend programmierten Betriebsstopp. Ruhestromprinzip; Not-Halt erfordert geeignete Sicherheitsschaltung.

## RS/SR Priorität
Antwort: letzter Buchstabe hat Vorrang. Richtig für Siemens TIA Portal: RS setzdominant, SR rücksetzdominant; IEC-Bezeichnung abweichend. Für Stoppriorität rücksetzdominanten Baustein wählen. Vorherige Stopptaster-Erklärung setzt voraus, dass kein konkurrierendes Setzsignal Vorrang hat.

## TON und TOF – 22.12.2026
Antwort: TON Einschaltverzögerung, TOF Ausschaltverzögerung. Richtige Zuordnung. TON Q nach PT ein, sofort aus; TOF Q sofort ein, nach PT aus. Normales Verhalten ohne Sonderfälle.

## TON bei zu kurzem Eingangssignal – 22.12.2026
PT=5 s, IN nur 3 s aktiv. Antwort: nach 5 s Ausgangssignal. Falsch. Q bleibt 0, ET wird beim Abfallen von IN auf 0 s zurückgesetzt. Eingang muss für PT ununterbrochen anliegen. Wiederholung nötig.

## TON Kontrollfrage – 22.12.2026
PT=5 s, IN=1 für 8 s. Antwort: nach 5 s für 3 s Ausgangssignal. Richtig. t_Q=8 s−5 s=3 s. Verständnis verbessert.

## Merker und Ausgang – 22.12.2026
Antwort: Merker hält Signal, Ausgang gibt es extern aus. Teilweise richtig. Merker speichert interne Zustände/Zwischenergebnisse, Q steuert zugeordnete externe Betriebsmittel. Merker nicht automatisch remanent; Zustand kann durch Programm überschrieben werden. Remanenz wiederholen.

## Remanenz – 22.12.2026
Antwort: nicht gewusst. Remanente Speicher behalten konfigurierte Werte bei Spannungsausfall. Beispiel Stückzähler 150 bleibt erhalten; nicht remanenter Zähler kann auf Startwert zurückgesetzt werden. Gefährlichen Wiederanlauf verhindern. Wiederholung erforderlich.

## UND/ODER – 22.12.2026
Antwort: ODER mindestens ein Signal, UND beide Signale. Richtig. UND entspricht Reihenschaltung, ODER Parallelschaltung von Schließerkontakten.

## OR/XOR – 22.12.2026
Antwort: OR auch bei beiden Eingängen 1; XOR bei zwei Eingängen genau einer 1, sonst 0. Vollständig richtig.

## Flankenerkennung – 22.12.2026
Antwort: nicht gewusst. Positive Flanke 0→1, negative Flanke 1→0; Flankenbaustein erzeugt Impuls für einen SPS-Zyklus. Verhindert Mehrfachzählung bei zyklischer pegelgesteuerter Zählung; IEC-CTU besitzt bereits positive Flankenauswertung. Wiederholung nötig.

## Induktive und kapazitive Sensoren – 22.12.2026
Antwort: kapazitiv fast alles, induktiv nur Metall. Richtig. Induktiv elektromagnetisches Feld/Wirbelströme; kapazitiv Kapazitätsänderung durch Metall und Nichtmetall, abhängig von Material und Abstand.

## Dreileitersensor Aderfarben – 22.12.2026
Antwort: nicht gewusst. Üblicher 24-V-DC-Sensor: BN braun L+ 24 V, BU blau M 0 V, BK schwarz Schaltausgang. Herstelleranschlussplan beachten. Wiederholung nötig.

## PNP/NPN-Sensor – 22.12.2026
Antwort: nicht gewusst. PNP plusschaltend (aktiver Ausgang nahe L+ 24 V), NPN minusschaltend (aktiver Ausgang nahe M 0 V). Passenden SPS-Eingang und Herstelleranschlussplan beachten. Wiederholung nötig.

## Sensorwahl Holzbrett – 22.12.2026
Antwort: kapazitiv. Richtige Auswahl; Begründung ergänzen: Holz ist nichtmetallisch und verändert die Kapazität, sofern Sensor und Schaltabstand geeignet sind.

## Schalthysterese – 22.12.2026
Antwort: Einschalten bei 8 mm, Ausschalten bei 11 mm, Hysterese 3 mm; verhindert Flattern und Mehrfachsignale eines Werkstücks. Vollständig richtig. H=11 mm−8 mm=3 mm (hypothetisches Beispiel, keine konkreten Herstellerdaten).

## Optische Sensoren – 22.12.2026
Antwort: Einweglichtschranke getrennte Gehäuse, große Reichweite; Reflexionslichtschranke gemeinsames Gehäuse, transparente Objekte; Reflexionslichttaster gemeinsames Gehäuse, Tastweite abhängig vom Reflexionsgrad. Größtenteils richtig. Reflexionslichtschranke benötigt separaten Reflektor; transparente Objekte erfordern geeignete Ausführung. Beim Lichttaster reflektiert das Objekt selbst. Nutzer kann Eigenschaften im Tabellenbuch nachschlagen. Funktionsprinzip festigen.

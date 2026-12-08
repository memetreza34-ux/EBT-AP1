# A1 – Motorschutzschalter F3
Stand 08.12.2026. Priorität A. Status: Wissenscheck gestellt, Antworten noch offen. Keine Kompetenz als nachgewiesen markieren.
Grundlage: F27 3090 B1, PDF S.9 und 14; Motortypenschild S.6. 
## Einstufungsfragen
1. Wie lauten die fünf Sicherheitsregeln?
2. Welche Aufgabe hat ein Motorschutzschalter?
3. Welche zwei Auslösemechanismen besitzt er und wie funktionieren sie?
4. Unterschied Motorschutzschalter und Leitungsschutzschalter?
5. Auf welchen Strom wird ein Motorschutzschalter beim Direktanlauf normalerweise eingestellt?
6. Wozu dienen Hilfskontakte am Motorschutzschalter?
7. Was passiert bei Außenleiterausfall eines laufenden Drehstrommotors?
8. Welche wichtigen Informationen stehen im Datenblatt?
9. M1 Nennstrom 3,25 A, F3 Einstellbereich 2,2–3,2 A: Was fällt auf und wie damit umgehen? Tatsächliche Geräte und IHK-Klarstellung mit Ausbilder prüfen, keine eigenmächtigen Änderungen.
## Danach
Aufbau, Funktion, Schaltzeichen, Anschlüsse, Auslösung, Kennlinien, Phasenausfall, Datenblatt des konkreten Geräts, Dimensionierung, SPS-Anbindung, Besichtigung, Prüfung, Fehlersuche, Fachgespräch, Merksätze. Nur Lücken ausführlich erklären, sichere Inhalte kurz bestätigen.
## Lernfortschritt
Antworten, Fehler, Korrekturen und Wiederholungsbedarf noch offen.
Verbindlicher Plan: [Januar-Lernplan](F2027_LERNPLAN_BIS_31_JANUAR.md). Februar ausschließlich selbstständige Wiederholung.

## Antwort 1 – 08.12.2026
Nutzer nennt (Rechtschreibung normalisiert) Freischalten, gegen Wiedereinschalten sichern, Spannungsfreiheit feststellen, erden und kurzschließen, benachbarte unter Spannung stehende Teile abdecken oder abschranken. Alle fünf in korrekter Reihenfolge. Interne Bewertung 5/5, grün für Aufzählung; praktische Anwendung noch zu überprüfen. Nächste Frage: Aufgabe Motorschutzschalter.

## Antworten 2 und 3 – 08.12.2026
Nutzer nennt Überlast- und Kurzschlussschutz, elektromagnetische Spule/Anker für Kurzschluss und thermisches Bimetall für Überlast, erwähnt Phasenausfall (Begriff unklar). Schutzaufgabe korrekt; Auslöseprinzip weitgehend korrekt. Ergänzung: Bimetall erwärmt/verformt sich und löst zeitverzögert aus, Magnetkraft betätigt Auslösung bei hohem Strom; Phasenausfallempfindlichkeit je Bauart, unterschiedliche Bimetallerwärmung. Frage 7 prüft Phasenausfall separat. Nächste Frage 4: Unterschied MSS/LS.

## Antwort 4 – 08.12.2026
Nutzer erkennt Einstellrad des MSS und festen Nennstrom beim LS; nimmt an, dass thermische und magnetische Auslösung gemeinsam angepasst werden und dadurch Selektivität entsteht. Bewertung: teilweise richtig (gelb). Korrektur: MSS primär Motorschutz, LS primär Leitungsschutz; thermischer Überlastauslöser beim typischen MSS einstellbar, magnetischer Kurzschlussauslöser häufig fest (konkretes Datenblatt maßgebend); MSS häufig phasenausfallempfindlich. Selektivität entsteht nicht automatisch durch Einstellrad, sondern durch Koordination der Schutzgeräte anhand Kennlinien/Herstellerangaben. Wiederholungsbedarf: Einstellrad, magnetischer Auslöser, Selektivität. Nächste Frage 5: Einstellung bei Direktanlauf.

## Antwort 5 – 08.12.2026
Nutzer vermutet höheren Einstellstrom wegen höherem Einschaltstrom; sonst unsicher. Bewertung: rot für Einstellung, Anlaufstrom als solcher richtig erkannt. Korrektur: bei Direktanlauf MSS im Außenleiter auf Motornennstrom laut Typenschild für tatsächliche Betriebsverschaltung einstellen, nicht wegen Anlaufstrom erhöhen. Thermische Auslösung zeitverzögert; magnetische Schwelle und Anlaufverträglichkeit anhand Gerätekennlinie/Herstellerangaben prüfen. Zu hohe Einstellung gefährdet Überlastschutz. AP1 M1 3,25 A vs F3 2,2–3,2 A: mit Ausbilder klären, nicht eigenmächtig einstellen/ändern. Wiederholungsbedarf: Nennstrom vs Anlaufstrom, Auslösekennlinie. Nächste Frage 6: Hilfskontakte am MSS.

## Antwort 6
Nutzer erklärt zutreffend die Rückmeldung des Ein-/Aus-Zustands an SPS und mögliche Ansteuerung einer Meldeleuchte. Bewertung: grün für Grundfunktion. Ergänzung: gewöhnliche Hilfskontakte melden Schaltstellung; spezielle Störmeldekontakte können schutzbedingte Auslösung von manuellem Ausschalten unterscheiden, je nach Gerät. Konkrete AP1: F3 an E13, Störungsverarbeitung über SPS und P2. Konkrete Kontaktart anhand Plan/Datenblatt prüfen. Nächste Frage 7: Phasenausfall bei laufendem Drehstrommotor.

## Antwort 7
Nutzer erklärt: laufender Motor läuft weiter, zwei verbleibende Außenleiter werden stärker belastet/erwärmen sich, MSS erkennt ungleiche Erwärmung und löst durch Phasenausfallempfindlichkeit schneller aus. Bewertung: grün für Grundprinzip. Präzisierung: Motor kann abhängig von Last weiterlaufen oder stehen bleiben; Strom steigt typischerweise unter Last, Drehmoment sinkt; bei phasenausfallempfindlichem Bimetall-MSS beschleunigte Auslösung durch unterschiedliche Bimetallerwärmung. Stillstehender Motor läuft normalerweise nicht selbstständig an. Nächste Frage 8: Datenblattangaben.

## Antwort 8
Nutzer beschreibt überwiegend Motor-Typenschild: Nennspannung/-strom, mechanische Abgabeleistung, elektrische Leistungsberechnung, cos phi, IP, Stern/Dreieck, Läuferverschaltung. Bewertung gelb für Motorwissen, rot/erneut prüfen für spezifische MSS-Datenblattkompetenz. Korrekturen: phi Winkel, cos phi Verschiebungsfaktor bei sinusförmigen Größen; IP erste Ziffer Berührungs-/Fremdkörperschutz, zweite Wasserschutz; Stern/Dreieck am üblichen Kurzschlussläufermotor betrifft Stator, nicht Läufer. MSS-Datenblatt: Ue, Ie, thermischer Einstellbereich, magnetische Auslöseschwelle, Icu/Ics, Auslöseklasse und Kennlinie, Motorleistung bei definierter Spannung, Phasenausfallempfindlichkeit, Ui/Uimp, IP, Anschlussquerschnitt, Anzugsdrehmoment, Umgebungstemperatur. Konkrete Werte erst anhand tatsächlicher Artikelnummer. Kontrollfrage zur Bedeutung von 2,2–3,2 A und Unterschied zu magnetischer Auslöseschwelle; danach Frage 9. 

## Kontrollfrage 8.1
Nutzer erkennt thermischen Einstellbereich, verwechselt Einstellung auf Höchstwert und 1,45-fachen Prüfstrom des LS mit MSS. Bewertung gelb. Korrektur: auf tatsächlichen Motornennstrom einstellen. Typische MSS nach IEC 60947-4-1: bei 1,05 × Einstellstrom keine Auslösung innerhalb 2 h, bei 1,2 × Einstellstrom Auslösung innerhalb 2 h unter Normprüfbedingungen. LS nach IEC 60898-1 bis 63 A: 1,13 bzw. 1,45 × In, 1 h unter Normprüfbedingungen. Beispiel 3,2 A: 3,36 A bzw. 3,84 A; bei 3,3 A keine sofortige Auslösung zu erwarten. Konkrete Kennlinie und Vorbelastung beachten. Quelle: https://www.bgrci.de/exinfode/ex-schutz-wissen/antworten-auf-haeufig-gestellte-fragen/explosionsschutz-an-maschinen/32-welche-anforderungen-sind-an-elektrische-schutzmassnahmen-fuer-elektromotoren-zu-stellen/ . Nächste Frage 9: Einstellbereich F3 und Motornennstrom M1 vergleichen.

## Antwort 9
Nutzer erkennt korrekt: 3,25 A liegt außerhalb 2,2–3,2 A, auch bei nur 0,05 A Differenz. Grün für Eignungsbeurteilung hinsichtlich Einstellbereich; Vorgehen ergänzt: Abweichung melden, tatsächliches Typenschild/Datenblatt und IHK-Klarstellung mit Ausbilder prüfen, geeignetes Gerät auswählen, keine eigenmächtige Änderung. 
## Ergebnis Einstufung A1
Sicher im abgefragten Grundwissen: fünf Sicherheitsregeln (Aufzählung), Schutzaufgabe, Grundprinzip Auslöser, Hilfskontakte, Phasenausfall, Einstellbereich beurteilen. Wiederholungsbedarf: MSS vs LS, Einstellstrom vs Anlaufstrom, thermische Prüfströme und Kennlinie, Selektivität, magnetische Auslösung, MSS-Datenblattbegriffe. Noch offen: konkrete Herstellerdaten, Schaltzeichen/Klemmen, vollständige Kennlinienauswertung, Besichtigung/Prüfung und anlagenbezogene Fehlersuche. Nächster Schritt: gezielte Vertiefung und Kontrollfragen, keine erneute vollständige Grundlagenerklärung. Kapitel noch nicht abgeschlossen.

## Vertiefung 1 – Einstellstrom, Kennlinie, Auslöseklasse
Beispielgerät Eaton PKZM0-4, Art. 072737 (nicht bestätigtes reales F3). Hersteller: https://www.eaton.com/de/de-de/skuPage.072737.html ; Datenblatt mit Kennlinie S.6: https://doc.r-s-group.com/72737-MOE.pdf . Ir=2,5–4 A; Iu=4 A; magnetische Schwelle Irm=15,5 × Iu=62 A fest, ±20 %. Bei Ir=3,25 A unverändert 62 A. Beispiel-Anlaufstrom 6 × 3,25=19,5 A; thermische Anlaufverträglichkeit zusätzlich über Zeit-Strom-Kennlinie prüfen. 3,25 A im Einstellbereich, weitere Eignungsvoraussetzungen separat prüfen. Kennlinie S.6: x-Achse Vielfaches Ir, y-Achse Auslösezeit (s/min), logarithmisch; bei 2 × Ir und dreiphasiger Belastung grob 1–1,5 min abgelesen; bei zweiphasiger Belastung beschleunigte Auslösung, gestrichelte Kennlinien. Magnetischer Bereich steil. Auslöseklasse 10 A bedeutet unter normierten Bedingungen aus kaltem Zustand bei 7,2 × Ir mehr als 2 bis höchstens 10 s, nicht 10 Ampere und nicht generell exakt 10 s. Bei 3,25 A entspricht das 23,4 A. Quelle für Klasse: https://library.e.abb.com/public/61931bb764074e4c8b0e82f2f386cf58/1SAC200017M0002_en_C_Contactors%20and%20Overload%20relays%20guide.pdf (Tabelle Abschnitt 7/6). Kontrollfragen: Motor 3 A, Ir?, Irm?, bei 6 A Faktor? Kennlinie ungefähr welche Zeit? Bedeutung Class 10 A? Status: erklärt, Antworten offen. Weitere Datenblattangaben, Icu/Ics, Selektivität, Anschlüsse und Prüfen folgen.

## Vertiefungstest 1
1: 3 A richtig; 2: magnetische Schwelle beim Beispielgerät fest richtig (nicht auf alle MSS verallgemeinern); 3: 2 × Ir, thermische Auslösung richtig; 4: ungefähr 1 min passend zur Beispielkennlinie; 5: thermisches Auslöseverhalten richtig im Ansatz, genaue Prüfbedingung fehlt. Interne Bewertung 4,5/5 = 90 %. CLASS 10 A: bei 7,2 × Ir aus kaltem Zustand unter normierten Bedingungen >2 bis 10 s; bei Ir=3 A: 21,6 A. Einstellstrom im Übungsbeispiel jetzt sicher, erneuter Abruf später.
## Vertiefung 2 – Icu und Ics
Icu = Bemessungsgrenzkurzschlussausschaltvermögen, maximaler zugeordneter prospektiver Kurzschlussstrom unter normierten Prüfbedingungen bei definierter Spannung; nach Icu-Prüfung weitere normale Betriebsfähigkeit nicht im selben Umfang gefordert wie nach Ics. Ics = Bemessungsbetriebskurzschlussausschaltvermögen, nach vorgeschriebener Prüfsequenz weitere Betriebsfähigkeit nachzuweisen. Beide keine Auslöseschwellen. Beispiel Eaton PKZM0-4 072737: bei 400 V AC beide 150 kA laut https://www.eaton.com/de/de-de/skuPage.072737.html . Quelle Definitionen: https://new.abb.com/news/detail/11829/defining-short-circuit-values-for-circuit-breakers ; https://www.electrical-installation.org/enwiki/Other_characteristics_of_a_circuit-breaker . Beispiel für Auswahl: prospektiver Kurzschlussstrom 8 kA und Icu 6 kA -> allein nicht ausreichend; nur nachgewiesene Backup-Koordination könnte Eignung herstellen. Keine reale Auslösung absichtlich erzeugen. Nach tatsächlichem Kurzschluss Ursache und Gerät nach Herstellervorgaben prüfen, nicht einfach einschalten. Kontrollfragen offen: 62 A vs 150 kA, Icu vs Ics, 8 kA vs 6 kA. Tatsächlicher F3-Typ weiterhin unbekannt.

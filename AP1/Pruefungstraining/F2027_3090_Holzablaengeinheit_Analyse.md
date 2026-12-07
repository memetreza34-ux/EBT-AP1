# AP1 Frühjahr 2027 – Lernanalyse Holzablängeinheit
Stand: 07.12.2026. Eigene Lernnotizen, keine Kopie der IHK-Unterlagen.
Quelle: https://www.ihk.de/blueprint/servlet/resource/blob/7200772/0c0fd3e56e587adfd8372dd46032ba9e/f27-3090-b1-data.pdf
Offizielle Aktualisierungen und Standardbereitstellung: https://www.ihk.de/stuttgart/pal/berufe-a-bis-z/elektroniker-in-fuer-betriebstechnik-3090--5093198

## Dokumentstruktur und Vorbereitung
27 Seiten: 1–2 Hinweise, 3–4 Simulationsplatine, 5 Verbrauchsmaterial, 6–8 Prozess und Auftrag, 9–12 Montage/Bedienung/Klemmen, 13–19 Stromlauf- und Anschlusspläne, 20 Zuordnung, 21–22 Grundprogramm, 23–24 Prüfprotokoll, 25–27 graues mitzubringendes Programm. Auftragsänderung unbekannt. Sicherheitsunterweisung, Arbeitskleidung, beide Bereitstellungshefte, vorbereitete Anlage, Dokumentation und Speichermedium beachten.

## Lernmodule
1. Drehstromversorgung, Netzteil, PELV bei sicherer Trennung und PE-Verbindung des 0-V-Potentials; F1 D01 6 A, F2 C4 DC, F3 Motorschutz, RCBO B16/10 mA (Einbauort offen).
2. M1 Drehstrommotor 400 V Delta, 3,25 A, 1,5 kW, 2860/min, 50 Hz, cos phi 0,85, S1, IP54, Klasse B. Direktanlauf über Q1. Berechnet: S=2252 VA, P1=1914 W, Q≈1186 var, eta≈78,4%, Verlust≈414 W, ns=3000/min, Schlupf≈4,67%, p=1, M≈5,01 Nm, Strangstrom≈1,88 A.
3. Schütz Q1 24 V DC, 3 Hauptkontakte, 2 NO und 2 NC, Spule A1/A2, Freilaufdiode und Hilfskontakt zur Anzeige. Hilfskontakt meldet Schützstellung, nicht nachgewiesene Motorbewegung.
4. SPS K1: E/A, FBS/FUP, UND/ODER/NICHT, RS mit Resetvorrang, Zyklus, Zuordnung der realen Adressen, Programmübertragung. Graue Seiten 25–27 sind vorzubereiten. E14 ist in die Störung aufgenommen; E6/E8/E9/A7/A8 ergänzen eine gegenseitige Verriegelung mit Speicher. Konkrete neue Bauteilzuordnung unbekannt, M4/B11/B12/P14/P15 nur als mögliche Erweiterung erkennbar. Grundprogramm und graues Programm nicht gleichsetzen.
5. Sensoren B10 Systemdruck, B13 Schnittlänge, B14 untere Endlage (NC), B15 Niederhalterdruck; Bedienung S1/S2/S3/S4(NC)/S5, P1–P3. M2/M3 simuliert über P12/P13, P11 über Q1-Hilfskontakt.
6. Platine X10, LEDs P11–P15, Widerstände R11–R15, Wechselschalter B10–B15; Widerstand und Verlustleistung, Löten, Leiterbahnunterbrechungen, Polarität. Beispiel bei 2,1 V und 10 mA: R=2190 Ohm, 2,2 kOhm, P≈0,219 W; Leistungsreserve berücksichtigen, reale LED-Daten prüfen.
7. Klemmen X1 Netz/Motor/PE, X2 DC, X3 Bedienung, X4 SPS, X10 Simulation. Potentiale, Brücken, Querverweise, Leiterkennzeichnung, H07V-K 1,5 und H05V-K 0,75, Aderendhülsen, Tragschiene, Verdrahtungskanal, Zugentlastung.
8. DIN VDE 0100-600: Besichtigen, Schutzleiterdurchgängigkeit, Isolationsmessung, Rechtsdrehfeld und Funktionsprüfung, Dokumentation; zusätzliche notwendige Nachweise abhängig von Anlage. Prüfspannungen und Trennung empfindlicher Elektronik mit Ausbilder abstimmen. Fünf Sicherheitsregeln, DGUV, VDE 0105-100.
9. Fehlersuche und Fachgespräch: Signalweg, Motor läuft nicht, Störung bleibt, Schütz schaltet nicht, LED leuchtet nicht, Kurzschluss/Leiterbruch, Spannungsmessung und sichere Prüfverfahren.

## Auffälligkeiten / offen
- Typenschild 3,25 A, Stückliste F3 2,2–3,2 A. Nicht eigenmächtig einstellen/ändern; tatsächlichen Motor, geeigneten Schutz und IHK-Klarstellung mit Ausbilder prüfen.
- RCBO in Verbrauchsmaterial, kein Einbau im Grundstromlaufplan eindeutig erkennbar.
- E14 im grauen Programm hat im Grundplan keinen zugeordneten Eingang; fehlendes Signal kann die Störung setzen. Keine Brücken oder Sicherheitsumgehung eigenmächtig vornehmen.
- B13 und B15 sind im Grundprogramm keine dauerhafte Rücksetzbedingung für die Säge: Schnittlänge wird angezeigt, B15 ist Setzbedingung. Für reale Maschine wären gesonderte Risikobeurteilung und Sicherheitsfunktionen erforderlich.
- Standardbereitstellungsheft und tatsächlicher SPS-Typ noch nicht im Detail geprüft; keine konkreten Prüfungsfragen oder Auftragsänderung behauptet.
- Lernstatus: Analyse erstellt; Einzelmodule noch nicht abgefragt.

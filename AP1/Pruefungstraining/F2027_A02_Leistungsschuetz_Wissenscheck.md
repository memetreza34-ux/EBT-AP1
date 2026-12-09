# A2 – Leistungsschütz Q1
Vorwissen zuerst prüfen, anschließend gezielt vertiefen. Funktion, Aufbau, Anschlüsse, Gebrauchskategorien, Freilaufdiode, Datenblatt, Anlagenbezug, Prüfung und Fehlersuche. Zeitfeedback nach Themenabschluss.

## Frage 1 – Funktion
Nutzer erklärt Ein-/Ausschalten des Drehstrommotors und SPS-Ansteuerung über A1. Grundgedanke richtig; Präzisierung: Spulenkreis A1/A2 24 V DC, Hauptstromkreis 400 V AC, geringe Steuerleistung schaltet größere Lastleistung; Motor statt Drehmoment. Bewertung gut, Begründung der Leistungstrennung ergänzt. Nächste Frage: innerer Aufbau und elektromagnetische Betätigung. Tatsächlicher Schütztyp noch unbekannt.

Klarstellung Frage 1: Nutzer meinte Drehstrommotor, nicht Drehmoment; kein fachlicher Fehler an dieser Stelle.
## Frage 2 – Innerer Aufbau
Nutzer erklärt Magnetfeld der Spule, Anziehung und mechanische Betätigung der Schließer/Öffner richtig. Bewertung gut, Fachbegriff beweglicher Anker ergänzt. Nächste Frage: Verhalten bei Wegfall der Spulenspannung und Rückstellfeder. Tatsächlicher Gerätetyp weiterhin unbekannt.

## Frage 3 – Abschalten
Nutzer nennt Spannungsspitze beim Abschalten, parallel zur Spule geschalteten Varistor als Schutzglied sowie Rückstellung des Ankers durch Feder. Sehr gut. Ergänzt: Magnetfeld bricht zusammen, Selbstinduktion, Schließer öffnen, Öffner schließen. Geeignetes Schutzglied nach Spulentyp und Hersteller auswählen; tatsächliches Q1-Zubehör nicht bestätigt. Nächste Frage: Freilaufdiode bei 24 V DC, Polarität und Verhalten beim Ein-/Ausschalten. Zeitstand: bisher zügige Antworten, tatsächliche Lernminuten nicht erfasst.

## Frage 4 – Freilaufdiode
Nutzer erklärt Lenzsche Regel, Stromkreislauf aus Spule und Diode und Abbau der magnetischen Energie durch Wärme richtig. Ergänzung: Kathode an Plus, Anode an Minus, im Normalbetrieb sperrt Diode zur Vermeidung eines Kurzschlusses; beim Abschalten kehrt sich die Spulenspannung um, ursprüngliche Stromrichtung durch Spule bleibt zunächst erhalten, Diode leitet und Strom klingt ab. Geschütztes Betriebsmittel nur teilweise benannt: hauptsächlich ansteuerndes Schaltelement (SPS-Ausgang bzw. Relaiskontakt). Bewertung gut, Schutzaufgabe und Polarität nochmals prüfen. Konkrete Ausgangsbeschaltung und tatsächliches Schutzglied noch nicht bestätigt. Nächste Frage: Haupt-/Hilfskontakte und Spulenanschlüsse Q1.

## Frage 5 – Anschlussbezeichnungen
Nutzer nennt A1/A2 Spule, 1–2/3–4/5–6 Hauptkontakte, gewöhnliche Hilfskontakte mit Endziffern 1/2 Öffner und 3/4 Schließer korrekt. 4/4, sehr gut. Präzisierung: Nummerierungsregel im Kontext üblicher Schützkontakte, nicht pauschal für alle Geräte; Kontaktbelastbarkeit nach Datenblatt. Nächste Frage 6: Gebrauchskategorien AC-1, AC-3, AC-4 und Auswahl für normalen Direktanlauf eines Kurzschlussläufermotors. Tatsächlicher Q1-Typ noch unbekannt. Lerntempo qualitativ gut, Minuten nicht erfasst.

## Frage 6 – Gebrauchskategorien
Nutzer erkennt AC-1 (Heizung, geringe Induktivität) und AC-3 (normaler Motor) im Ansatz richtig, interpretiert Kategorien aber als Abstufung der Induktivität bzw. Anlaufstromhöhe; AC-2 und AC-4 nicht sicher. AC bedeutet Wechselstrom. AC-1 nicht/schwach induktive Lasten; AC-2 Schleifringläufermotor Anlassen/Ausschalten; AC-3 Kurzschlussläufer Anlassen und Ausschalten im Lauf; AC-4 Kurzschlussläufer Anlassen, Gegenstrombremsen, Reversieren bzw. Tippbetrieb (Schalten hoher Motorströme). AC-3 für normalen Direktanlauf M1. Bewertung teilweise richtig, gezielte Wiederholung. Beispielhafte Anlaufströme nicht als allgemeine feste Faktoren darstellen. Richtungswechsel nach Stillstand nicht automatisch AC-4. Quelle: https://www.se.com/uk/en/faqs/FA23926/ ; https://productinfo.se.com/tesysgigainstallationguide/tesys-giga-series-giga-contactors-and-giga-thermal-overload-relays-installation-guide/German/TeSys%E2%84%A2%20Giga%20Series%20Giga%20Contactors%20and%20Giga%20Thermal%20Overload%20Relays%20Installation%20Guide_de_0000736823.xml/%24/PanGu_LoadsCPT_de_0000736836 . Kontrollfrage AC-3 vs AC-4: hoher Anlaufstrom einschalten vs auch abschalten, Tippbetrieb. Zeitstand qualitativ weiterhin gut, Minuten nicht erfasst.

## Kontrollfrage 6.1 – AC-3/AC-4
Nutzer erklärt höhere Ströme beim Schalten, Lichtbogen und Kontaktverschleiß korrekt. Sehr gut; entscheidender Unterschied AC-4 schaltet auch hohe Motorströme ab, AC-3 normalerweise Betriebsstrom. Verständnis gesichert, Kategorien AC-1/AC-2 später frei abrufen. Nächste Frage 7: Bemessungsbetriebsstrom abhängig von Gebrauchskategorie; fiktives Datenblatt AC-1 25 A, AC-3 9 A bei 400 V; Motor 12 A im normalen Direktanlauf, Eignung hinsichtlich Betriebsstrom. Tatsächlicher Gerätetyp unbekannt. Lernzeit nicht gemessen.

## Frage 7 – Dimensionierung
Nutzer erkennt korrekt, dass 12 A den AC-3-Bemessungsbetriebsstrom 9 A überschreiten, und erklärt höheren AC-1-Wert durch geringere Anlaufstrombeanspruchung. 2/2, sehr gut im Grundprinzip. Ergänzt: geringere induktive Schaltbeanspruchung bei AC-1, passende Gebrauchskategorie und Spannung berücksichtigen. Nächste Frage 8: Spulenbemessungssteuerspeisespannung Uc, 24 V DC gegenüber 230 V AC, Unterscheidung von Ue. Fiktive Werte, tatsächlicher Q1-Typ noch unbekannt. Lernzeit nicht gemessen.

## Frage 8 – Spulenspannung
Nutzer erkennt Uc als Steuerspannung, Ue als Betriebsspannung des Hauptstromkreises und fehlende Eignung einer 230-V-AC-Spule für 24 V DC. 3/3 für Kernaussagen. Präzisierung: 230-V-AC-Spule zieht an 24 V DC normalerweise nicht an; Beschädigung der SPS insbesondere bei unzulässiger Fremdspannung am Ausgang. Eignung der Spule nach Spannungsart und Herstellerdaten prüfen. Nächste Frage 9: Schutzaufgabe MSS gegenüber Schütz und Verhalten bei verschweißtem Hauptkontakt. Tatsächlicher Q1-Typ noch unbekannt. Lernzeit nicht gemessen.

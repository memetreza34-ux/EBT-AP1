# A3 – Drehstrom-Asynchronmotor M1
Stand 09.12.2026. A1 MSS und A2 Q1 theoretisch weitgehend abgeschlossen; Wiederholungspunkte und praktische Nachweise bleiben offen. Qualitativ im Wochenplan, tatsächliche Lernzeit nicht gemessen. M1 als nächstes Thema; Vorwissen zuerst abfragen, keine Lösung vor Antwort, Erklärungen mit Beispielen, nach Themenabschluss Lern- und Zeitbilanz. Bisher dokumentierte M1-Daten: 400 V Δ, 3,25 A, 1,5 kW, 2860 min⁻¹, 50 Hz, cos phi 0,85; konkretes Herstellerdatenblatt noch nicht bestätigt. Themen: Aufbau, Drehfeld, Schlupf, Typenschild, Stern/Dreieck, Leistung, Drehmoment, Anlauf, Fehlersuche, konkrete Einbindung und Prüfung.
## Frage 1 – Aufbau und Funktion
Wie entsteht die Drehbewegung? Aufgabe Stator und Rotor erklären. Antwort offen.

## Frage 1 – Antwort und Vertiefung
Nutzer kennt das Funktionsprinzip noch nicht. Lernlücke offen. Erklärung: Stator feststehend mit Wicklungen, Rotor drehbar mit Welle. Drei um 120 Grad phasenverschobene Ströme erzeugen mit räumlich angeordneten Statorwicklungen ein Drehfeld. Relativbewegung induziert Spannung und Strom im kurzgeschlossenen Käfig; Wechselwirkung der Magnetfelder erzeugt Drehmoment. Kurzschlussläufer braucht keinen eigenen Versorgungsanschluss. Beispiel: berührungslose magnetische Mitnahme, Rotor bleibt im motorischen Lastbetrieb hinter Drehfeld zurück. Nächste Kontrollfrage: Warum fließt im Rotor Strom, obwohl keine Versorgungsleitung angeschlossen ist? Keine Lösung vor Nutzerantwort. Tatsächlicher Motortyp/Herstellerdatenblatt und praktische Prüfung offen; Lernzeit nicht erfasst.

## Vertiefte Leseerklärung – Motorprinzip
Auf Nutzerwunsch ausführlicher: Stator drei Wicklungsstränge; zeitliche Phasenverschiebung 120° und räumliche Wicklungsanordnung erzeugen Drehfeld. Kurzschlussläufer mit leitfähigen Rotorstäben (Al/Cu) und Kurzschlussringen bildet geschlossene Strompfade. Relativbewegung des Drehfeldes induziert Spannung und Strom; Wechselwirkung erzeugt Kraft/Drehmoment. Lenzsche Regel: Drehmoment wirkt der Relativbewegung entgegen, Rotor folgt Drehfeld. Bei synchroner Drehzahl im idealisierten stationären Betrieb keine Induktion durch Grunddrehfeld und kein elektromagnetisches Drehmoment; unter motorischer Last daher Schlupf. Beispiel M1 bei 50 Hz und einem Polpaar: Synchrondrehzahl 3000/min, Nenndrehzahl 2860/min, Differenz 140/min, Schlupf 4,67 %. Polpaarzahl aus bisherigen Motordaten abgeleitet, reales Datenblatt noch offen. Kontrollfrage weiterhin: Warum Strom ohne Rotoranschluss? Lernzeit nicht gemessen.

## Vertiefung – mechanischer Aufbau und Kraftentstehung
Nutzer möchte Stator, Läufer, vollständigen Aufbau und reales Drehprinzip genauer lesen. Typischer Käfigläufermotor: Gehäuse, Statorblechpaket mit isolierten Kupferwicklungen (U1/U2, V1/V2, W1/W2), Rotorblechpaket mit leitfähigen Stäben und Kurzschlussringen, Welle, Lager, Lagerschilde, Luftspalt, Klemmenkasten, typische Lüfter/Kühlrippen. Dünne isolierte Bleche reduzieren Wirbelstromverluste. Drei zeitlich phasenverschobene Ströme und räumlich versetzte Wicklungsachsen ergeben rotierendes Feld; Stator bleibt fest. Induzierte Spannung durch Relativbewegung, Strom im Käfig, Lorentzkraft auf stromführende Stäbe im Feld, Drehmoment an Welle. Lenzsche Regel: Drehmoment wirkt Relativbewegung entgegen. Keine direkte elektrische Versorgung des Käfigs; elektromagnetische Energieübertragung über Luftspalt. M1 Beispiel 50 Hz, ein Polpaar aus Nenndrehzahl abgeleitet: 3000/min synchron, 2860/min bei Nennlast, 140/min Differenz, 4,67 % Schlupf. Bei Laststeigerung innerhalb stabilen motorischen Betriebs sinkt Drehzahl, Schlupf steigt, Rotorstrom/Drehmoment steigen bis neuem Gleichgewicht; bei Überlast kann Motor kippen/stillstehen und überhitzen. Beispiel Säge: im Leerlauf nahe Synchrondrehzahl, beim Schneiden mehr Last; keine tatsächlichen Leerlauf-/Lastmesswerte vorhanden. Zwei Außenleiter tauschen kehrt Drehfeld und Drehrichtung um, nur spannungsfrei nach sicheren Arbeitsverfahren. Quellen https://www.kollmorgen.com/de-de/developer-network/asynchronmotoren-allgemeines ; https://info.sycotec.eu/asynchronmotor/ ; https://mechatronik-automatisierung.com/antriebe/asynchronmaschine/drehstrom-asynchronmotor-aufbau-und-funktion/ . Konkreter Herstelleraufbau und praktische Prüfung noch nicht nachgewiesen. Kontrollfrage weiterhin offen: Warum fließt im Rotor ohne externen Anschluss Strom und wie entsteht Drehmoment? Lernzeit nicht gemessen.

## Verständnisfrage – drei Spulen und Drehfeld
Nutzer dachte, die drei Spulen bewegen sich bzw. sind um 120° versetzt und erzeugen dadurch das Magnetfeld. Korrektur/Vertiefung: Statorwicklungen sind fest; ihre Wicklungsachsen sind räumlich versetzt (bei der vereinfachten 2-poligen Darstellung 120 elektrische/mechanische Grad). Drei Ströme sind zeitlich um 120° phasenverschoben. Jede Wicklung erzeugt ein zeitlich veränderliches Magnetfeld; vektorielle Überlagerung ergibt ein resultierendes Magnetfeld, dessen Richtung kontinuierlich rotiert. Nicht die Spulen bewegen sich. Rotor in der Mitte wird durch Induktion, Rotorstrom und elektromagnetische Kraft/Drehmoment mitgenommen. Lernlücke: Nutzer braucht noch anschauliche Erklärung der zeitlichen Überlagerung und ggf. Momentaufnahme der drei Phasen. Noch keine Verständnisfrage gestellt nach der Erklärung.


## Verständnisfrage: Zusammenhang zwischen Stator außen und Rotor innen

Einfache Erklärung:
- Stator außen: feststehender Eisenkern mit Kupferwicklungen. Drehstrom in den Wicklungen erzeugt ein umlaufendes Magnetfeld.
- Rotor innen: drehbarer Eisenkern mit leitenden Rotorstäben, die an den Enden durch Kurzschlussringe verbunden sind (Käfigläufer).
- Zwischen Stator und Rotor liegt ein kleiner Luftspalt; beide berühren sich nicht.
- Das umlaufende Magnetfeld des Stators durchsetzt den Rotor und induziert Spannung bzw. Strom in dessen kurzgeschlossenen Leiterstäben.
- Der Rotorstrom erzeugt ein eigenes Magnetfeld. Die magnetische Wechselwirkung mit dem Stator-Drehfeld erzeugt Drehmoment und setzt den Rotor samt Welle in Bewegung.
Merksatz: Außen erzeugt der Stator das Drehfeld; innen wird im Rotor Strom induziert, wodurch Drehmoment entsteht. Im Rotor sitzt kein gewöhnlicher Dauermagnet.


## Vertiefung: Woher kommt der Rotorstrom? Eisenkern vs. Rotorstäbe

- L1/L2/L3 speisen nur die Statorwicklungen. Es gibt keine direkte elektrische Zuleitung zum Käfigläufer.
- Der Stator-Drehfluss bewegt sich relativ zu den Rotorstäben. Diese Änderung des magnetischen Flusses induziert eine Spannung in den leitenden Rotorstäben (Faradaysches Induktionsgesetz).
- Die Rotorstäbe sind durch Kurzschlussringe an beiden Enden elektrisch verbunden. Dadurch entsteht ein geschlossener Stromkreis, in dem Rotorstrom fließen kann.
- Der Rotor-Eisenkern aus lamelliertem Elektroblech führt/bündelt den magnetischen Fluss und unterstützt die magnetische Kopplung. Er ist nicht der vorgesehene Strompfad des Käfigläuferstroms.
- Merksatz: Eisenkern führt den magnetischen Fluss; Rotorstäbe und Kurzschlussringe führen den induzierten Rotorstrom.
- Induktion tritt auf, weil das Stator-Drehfeld sich relativ zu den Rotorstäben bewegt. Bei Stillstand des Rotors ist diese Relativbewegung besonders groß; im Betrieb bleibt wegen des Schlupfs eine kleinere Relativbewegung bestehen.


## Verständnis: Warum dreht sich das Stator-Magnetfeld?

- Eine einzelne Spule erzeugt ein Magnetfeld, dessen Richtung/Stärke sich mit dem Wechselstrom ändert; eine einzelne Spule allein erzeugt noch kein gleichmäßig umlaufendes Drehfeld.
- Im Drehstrommotor sind drei Wicklungssysteme (U, V, W) räumlich versetzt im Stator angeordnet.
- Die drei Phasenströme sind zeitlich um 120° gegeneinander verschoben. Dadurch ändern sich die drei Magnetfelder zeitlich versetzt.
- Die drei Magnetfelder überlagern sich zu einem resultierenden Magnetfeld. Dessen Richtung wandert kontinuierlich rund um den Stator: das Drehfeld.
- Die Wicklungen und der Stator bleiben mechanisch fest. Nur das resultierende Magnetfeld bewegt sich.
- Merksatz: Drei räumlich versetzte Wicklungssysteme + drei zeitlich um 120° versetzte Ströme = umlaufendes Magnetfeld.


## Verständnisfortschritt: Wechselspannung, Drehfeld und Rotorbewegung

Der Lernende fasst zusammen, dass Wechselspannung ein sich ständig änderndes Magnetfeld erzeugt und diese Wirkung die Bewegung verursacht. Präzisierung:
- Eine einzelne Wechselstromwicklung erzeugt ein zeitlich wechselndes Magnetfeld, aber nicht allein das gleichmäßig umlaufende Drehfeld.
- Erst drei räumlich versetzte Stator-Wicklungssysteme, gespeist mit drei zeitlich um 120° versetzten Phasenströmen, erzeugen das umlaufende Stator-Drehfeld.
- Das Drehfeld induziert Spannung und Strom in den kurzgeschlossenen Rotorstäben.
- Die Wechselwirkung der Magnetfelder von Stator und Rotor erzeugt das Drehmoment, das den Rotor antreibt.


## Verständnis: Wandert das Magnetfeld dort entlang, wo es am stärksten ist?

Präzisierung zur Vorstellung des Lernenden:
- Alle drei Stator-Wicklungssysteme erzeugen gleichzeitig Magnetfelder.
- Diese einzelnen Magnetfelder addieren sich vektoriell zu einem resultierenden Magnetfeld.
- Nicht einfach das jeweils stärkste einzelne Spulenfeld springt zur nächsten Spule. Vielmehr ändert sich die Richtung des resultierenden Gesamtfeldes kontinuierlich.
- Der resultierende Nord-/Südpol bzw. die Achse des Gesamtfeldes dreht sich im Statorumfang.


## Verständnis: Wo ist der Verbraucher im Rotorstromkreis?

- Der Käfigläufer hat keinen extern angeschlossenen Verbraucher wie eine Lampe. Rotorstäbe und Kurzschlussringe bilden einen geschlossenen, induktiv gespeisten Stromkreis.
- Die Rotorstäbe und Ringe besitzen elektrischen Widerstand. Dadurch entstehen Rotor-Kupferverluste und Wärme.
- Der Rotorstrom ist zugleich notwendig, um das Rotor-Magnetfeld aufzubauen. Die Wechselwirkung mit dem Stator-Drehfeld erzeugt Drehmoment.
- Elektrische Energie wird im Motor in mechanische Energie an der Welle umgewandelt; ein Teil geht als Verluste (u. a. Wärme) verloren.
- Der mechanische Verbraucher ist z. B. das Sägeblatt bzw. die Maschine, die über die Welle angetrieben wird. Es ist nicht der elektrische Verbraucher im Rotorstromkreis.
- Merksatz: Rotorstäbe/Kurzschlussringe bilden den induzierten elektrischen Stromkreis; die Last an der Welle nimmt die mechanische Leistung auf.


## Verständnis: Wie wird der Rotor magnetisch und wer treibt wen an?

- Im Rotor wird durch das Stator-Drehfeld Spannung in den leitenden Rotorstäben induziert.
- Weil die Rotorstäbe durch Kurzschlussringe geschlossen sind, fließt Rotorstrom.
- Jeder stromdurchflossene Leiter erzeugt ein Magnetfeld. Die Rotorströme erzeugen daher ein resultierendes Rotor-Magnetfeld.
- Das Rotorfeld ist kein Dauermagnetfeld eines Permanentmagneten; es entsteht durch den induzierten Strom.
- Das Rotor-Magnetfeld wechselwirkt mit dem Stator-Drehfeld. Daraus entsteht Drehmoment, das den Rotor und die mit ihm verbundene Welle antreibt.
- Die Säge bzw. das Sägeblatt ist über die Welle mechanisch gekoppelt und dreht mit.
- Rollen klar trennen: Stator = feststehend und erzeugt das Drehfeld; Rotor = dreht und setzt die elektromagnetische Wirkung in mechanische Drehbewegung um. Der Stator ist nicht bloß eine Halterung.
- Der Rotor läuft im Motorbetrieb etwas langsamer als das Stator-Drehfeld (Schlupf); er kann das Drehfeld nicht dauerhaft exakt einholen, sonst würde keine Spannung mehr induziert.


## Verständnis: Rotor folgt dem Takt des Stator-Drehfelds

Der Lernende beschreibt zutreffend: Das Stator-Drehfeld gibt den Takt bzw. die Drehzahl vor, der Rotor folgt ihm, bleibt aber etwas zurück.
Präzisierung:
- Das Drehfeld läuft mit der Synchrondrehzahl; der Rotor läuft im Motorbetrieb in gleicher Richtung, aber etwas langsamer.
- Diese Differenz heißt Schlupf und erzeugt die Relativbewegung zwischen Drehfeld und Rotorstäben.
- Ohne Relativbewegung (Rotor exakt auf Synchrondrehzahl) würde im idealen Asynchronmotor keine Rotor-EMK und kein Rotorstrom mehr induziert; das elektromagnetische Drehmoment würde verschwinden.
- Merksatz: Der Rotor folgt dem Drehfeld, holt es im Motorbetrieb aber nicht ganz ein. Der Schlupf hält die Induktion und damit das Drehmoment aufrecht.


## Klärung: Bewegt sich der Stator oder das Magnetfeld?

- Der Stator ist der feststehende Teil des Motors. Er ist im Motorgehäuse befestigt und dreht sich nicht.
- Auch die Kupferwicklungen und das Statorblechpaket bleiben mechanisch an ihrem Platz.
- Nur das resultierende Magnetfeld (Drehfeld), das durch die drei phasenverschobenen Wicklungsströme entsteht, wandert rund um den Stator.
- Der Rotor ist dagegen ein mechanisches Bauteil: Er dreht sich tatsächlich im Inneren des feststehenden Stators.
- Merksatz: Stator steht still, sein Magnetfeld dreht sich; der Rotor dreht sich mechanisch.


## Verständnis: Warum heißt es Asynchronmotor und sind alle Motoren so?

- Nicht alle Elektromotoren funktionieren nach dem Asynchronprinzip. Es gibt unter anderem Asynchronmotoren, Synchronmotoren und Gleichstrommotoren.
- Beim Asynchronmotor dreht sich der Rotor im motorischen Betrieb etwas langsamer als das Stator-Drehfeld. Die Drehzahlen sind nicht gleich; diese Differenz heißt Schlupf.
- Beispiel M1 (bei angenommener Polpaarzahl 1): Drehfeld-Synchrondrehzahl 3000 min⁻¹ bei 50 Hz; Nenndrehzahl des Rotors 2860 min⁻¹; Differenz 140 min⁻¹.
- Der Schlupf ist nötig: Bei exakt gleicher Drehzahl von Rotor und Drehfeld gäbe es im idealisierten stationären Betrieb keine Relativbewegung, keine induzierte Rotorspannung und kein elektromagnetisches Drehmoment.
- Beim Synchronmotor dreht der Rotor im stationären Betrieb mit der Synchrondrehzahl des Drehfelds, z. B. durch Permanentmagnete oder eine erregte Rotorwicklung.
- Ein klassischer Gleichstrommotor nutzt Gleichspannung und bei der Bürstenausführung Bürsten und Kommutator zur Stromübertragung/Umschaltung.
- Merksatz: Asynchron = Rotor läuft nicht exakt synchron zum Drehfeld; synchron = Rotor läuft mit der Drehfelddrehzahl.


## Mündliche AP1-Erklärung – Funktionsablauf und Begriff Asynchronmotor

Der Lernende kann den Ablauf inzwischen in eigenen Worten wiedergeben: L1/L2/L3 speisen die Statorwicklungen; die drei Phasenströme sind zeitlich um 120° verschoben; die räumlich versetzten Wicklungen erzeugen zusammen ein rotierendes resultierendes Magnetfeld; dieses induziert Spannung und Strom in den kurzgeschlossenen Rotorstäben; Rotorstrom erzeugt ein Rotor-Magnetfeld; die Wechselwirkung mit dem Stator-Drehfeld erzeugt Drehmoment; Rotor und Welle treiben die Last an.

Präzise Korrekturen für die mündliche Prüfung:
- Nicht der Stator dreht sich, sondern das Magnetfeld im feststehenden Stator.
- Der Rotor läuft im motorischen Betrieb etwas langsamer als das Drehfeld. Die Differenz heißt Schlupf.
- Der Schlupf ist erforderlich, damit das Drehfeld sich relativ zu den Rotorstäben bewegt und weiterhin Rotorspannung/-strom induziert werden. Ohne Rotorstrom entsteht im idealisierten stationären Betrieb kein elektromagnetisches Drehmoment.
- Nicht sagen, der Rotor würde bei fehlendem Schlupf sofort mechanisch „gar nicht mehr drehen“. Präziser: Das antreibende elektromagnetische Drehmoment würde verschwinden; unter Last würde der Rotor langsamer werden, wodurch wieder Schlupf und Induktion entstehen.
Prüfungsantwort: Drei Außenleiter speisen drei räumlich versetzte Statorwicklungen mit zeitlich um 120° verschobenen Strömen. Die Magnetfelder überlagern sich zum Drehfeld. Dieses induziert Spannung und Strom im kurzgeschlossenen Rotor. Die Wechselwirkung der Magnetfelder erzeugt Drehmoment und treibt Rotor, Welle und Last an. Asynchron heißt der Motor, weil der Rotor etwas langsamer als das Drehfeld läuft; diese Differenz ist der Schlupf.


## Vergleich: Asynchronmotor und Synchronmotor

- Synchronmotor: Der Rotor besitzt ein eigenes Magnetfeld, z. B. durch Permanentmagnete (Dauermagnete) oder durch eine elektrisch erregte Rotorwicklung. Es gibt auch Synchronmotoren mit Reluktanzprinzip.
- Das Rotor-Magnetfeld koppelt sich an das rotierende Stator-Drehfeld. Im stationären Betrieb dreht sich der Rotor mit exakt derselben Drehzahl wie das Drehfeld: Synchrondrehzahl, Schlupf = 0.
- Asynchronmotor mit Käfigläufer: Das Rotor-Magnetfeld entsteht erst durch induzierten Rotorstrom. Dafür ist Relativbewegung zwischen Drehfeld und Rotor nötig; im Motorbetrieb läuft der Rotor daher etwas langsamer als das Drehfeld (Schlupf > 0).
- Nicht verwechseln: „Synchronmotor = immer Dauermagnet“ ist falsch. Dauermagnete sind eine häufige Bauart, aber keine Voraussetzung für jeden Synchronmotor.
- Merksatz: Synchronmotor – Rotorfeld ist vorhanden/erregt und läuft synchron mit dem Drehfeld. Asynchronmotor – Rotorfeld wird induziert und benötigt Schlupf.


## Typenschild M1 – erster Wissenscheck

Antwort des Lernenden:
- 400 V Δ = Bemessungsspannung bei Dreieckschaltung – richtig.
- 3,25 A = Bemessungsstrom – richtig.
- 1,5 kW = mechanische Bemessungsleistung / abgegebene Nennleistung an der Welle – richtig.
- 2.860 min⁻¹ = Nenndrehzahl – richtig.
- 50 Hz = Netzfrequenz; bei Wechselstrom 50 Perioden je Sekunde – richtig (umgangssprachlich „Schwingungen“).
- cos φ = 0,85 = Leistungsfaktor – richtige Grundidee; nicht mit dem Phasenverschiebungswinkel φ verwechseln. φ ist der Winkel zwischen Spannung und Strom; cos φ ist dessen Kosinus.
Bewertung: 5 Angaben sicher richtig, cos φ teilweise richtig; Begriff Leistungsfaktor präzisieren.


## Verständnisfrage – elektrische Aufnahmeleistung und mechanische Abgabeleistung

Frage: Wenn der Motor 1,5 kW mechanisch abgibt, muss er dann genau 1,5 kW elektrische Leistung aufnehmen?

Antwort des Lernenden: Nein, es gibt Verluste; Energie geht beispielsweise als Wärme verloren.

Bewertung: Grundprinzip richtig. Fachlich heißt es hier „Verluste“ statt „Toleranzen“.

- P₂ = mechanische Abgabeleistung an der Motorwelle (hier 1,5 kW laut Typenschild).
- P₁ = elektrische Wirkleistung, die der Motor aus dem Netz aufnimmt.
- P₁ ist größer als P₂, weil ein Teil der aufgenommenen Leistung im Motor durch Verluste abgegeben wird.
- Beispiele: Kupferverluste in den Wicklungen (Erwärmung), Eisenverluste im Blechpaket und mechanische Verluste durch Lagerreibung/Lüfter.
- Wirkungsgrad: η = P₂ / P₁; daher ist η kleiner als 1.

Merksatz: Die elektrische Aufnahmeleistung ist größer als die mechanische Abgabeleistung, weil im Motor Verluste entstehen. Lernzeit nicht gemessen.


## Wirkungsgrad – Wissenscheck 11.12.2026
Übungsannahme P1 = 1,8 kW, P2 = 1,5 kW. Lernender nennt korrekt 1,5 / 1,8 × 100. Ergebnis 83,33 %, Verlustanteil 16,67 %. Rechenweg vollständig richtig. P1 ist hier ein hypothetischer Übungswert, kein bestätigter Motormesswert. Lernzeit nicht erfasst.


## Schlupf – Wissenscheck 11.12.2026
Bei 3000/min Drehfelddrehzahl und 2860/min Läuferdrehzahl nennt der Lernende korrekt die Differenz 140/min, aber noch nicht den Prozentwert. Teilweise richtig. s = (3000−2860)/3000 × 100 % = 4,67 %. Prozentrechnung zum Schlupf wiederholen. Lernzeit nicht erfasst.


## Belastung und Schlupf – 11.12.2026
Lernender antwortet korrekt: Schlupf wird bei höherer Last größer. Begründung noch nicht selbst genannt. Im stabilen Motorbetrieb sinkt die Läuferdrehzahl bei konstanter Frequenz, Schlupf, Rotorstrom und Drehmoment steigen. Lernzeit nicht erfasst.


## Drehrichtungsumkehr – 11.12.2026
Antwort: Zwei beliebige Außenleiter tauschen. Vollständig richtig. Phasenfolge und Drehfeldrichtung kehren sich um. Umklemmen unter Einhaltung der fünf Sicherheitsregeln. Praktischer Nachweis offen; Lernzeit nicht erfasst.


## Stern-Dreieck-Anlauf – 11.12.2026
Lernender antwortet korrekt mit Ja bei 400 V Δ und 400 V Netz; Begründung fehlt. Grundsätzlich möglich bei sechs zugänglichen Wicklungsanschlüssen und geeigneter Last. Stern: ca. 230 V je Wicklung, Dreieck: 400 V. Anlaufstrom und Anlaufmoment reduziert. Konkrete Eignung der Anlage nicht nachgewiesen. Lernzeit nicht erfasst.


## Stern-Dreieck – Gegenbeispiel 11.12.2026
230 V Δ / 400 V Y am 400-V-Netz: Lernender antwortet fälschlich Ja, da 230 V beim Start verfügbar seien. Korrektur: Sternbetrieb ergibt ca. 230 V pro Wicklung und ist der zulässige Dauerbetrieb; Dreieck ergibt 400 V pro Wicklung und damit unzulässige Überspannung. Netzspannung bleibt beim Umschalten unverändert. Lernlücke mit hoher AP1-Relevanz; erneut abfragen. Lernzeit nicht erfasst.


## Stern/Dreieck – erneute Grundlagenklärung 11.12.2026
Lernlücke weiterhin offen: Netzspannung zwischen Außenleitern und Wicklungsspannung werden verwechselt. 230/400-V-Netz: L-N 230 V, L-L 400 V. Motor benötigt gewöhnlich keinen N. Stern: gemeinsamer Sternpunkt, U_W = U_L/sqrt(3), I_L = I_W. Dreieck: jede Wicklung zwischen zwei Außenleitern, U_W = U_L, I_L = sqrt(3)*I_W. Typenschild 230 V Δ/400 V Y: Wicklung 230 V, am 400-V-Netz nur Stern zulässig. 400 V Δ/690 V Y: Wicklung 400 V, am 400-V-Netz Dreieck als Bemessungsbetrieb; Stern als reduzierter Anlauf bei geeigneter Last und sechs Anschlüssen. Anlaufstrom aus dem Netz und Anlaufmoment im Stern näherungsweise ein Drittel des direkten Dreieckanlaufs. Erneute ausführliche Erklärung mit interaktivem Spannungsvergleich. Nächste Kontrollfrage: Welche Spannung bekommt eine einzelne Wicklung eines 400 V Δ/690 V Y Motors im Stern am 400-V-Netz? Lernzeit nicht erfasst.


## Verständnisfortschritt Stern/Dreieck – 11.12.2026
Lernender erkennt selbstständig: Stern teilt Außenleiterspannung durch sqrt(3), Dreieck legt volle Außenleiterspannung an jede Wicklung. Für 230 V Wicklungsspannung benötigt man ca. 400 V Außenleiterspannung im Stern oder 230 V im Dreieck. Grundprinzip richtig; Anwendung auf Typenschild erneut prüfen. Lernzeit nicht erfasst.


## Typenschild-Zuordnung am 690-V-Netz
Lernender meint beide Schaltungen seien zulässig bei 400 V Δ / 690 V Y am 690-V-Netz. Fehler: Spannungsangaben nicht der jeweiligen Schaltung zugeordnet. Stern ca. 398,4 V je Wicklung, zulässig; Dreieck 690 V je Wicklung, unzulässig. Wicklungsbemessung 400 V. Zuordnung weiter üben.


## Stern/Dreieck – erfolgreicher Kontrollversuch
230 V Δ / 400 V Y am 230-V-Drehstromnetz: Lernender wählt korrekt Dreieck und begründet selbstständig mit 133 V im Stern und 230 V im Dreieck. Vollständig richtig. Weitere Anwendung zur Festigung sinnvoll. Lernzeit nicht erfasst.


## Zweck des Stern-Dreieck-Anlaufs
Lernender erkennt korrekt die Reduzierung von Anlaufstrom und Anlaufmoment sowie Umschaltung nach dem Hochlaufen. Beide Anlaufgrößen im Stern näherungsweise ein Drittel gegenüber direktem Dreieckanlauf. Lernzeit nicht erfasst.


## Anlaufstrom – Wissenscheck
Übungswert direkter Dreieckanlauf 30 A. Lernender nennt korrekt 10 A beim Sternanlauf. Näherungsweise I_Y = I_Δ/3 für den Netz-Anlaufstrom desselben Motors. Vollständig richtig. Lernzeit nicht erfasst.


## Umschaltzeitpunkt – Wissenscheck
Lernender erkennt erhöhte Stromaufnahme bei zu früher Umschaltung. Teilweise richtig; längere Hochlaufzeit im Dreieck ist nicht zwingend. Bei niedriger Drehzahl und hohem Schlupf kann Umschaltung hohe Strom- und Drehmomentstöße verursachen. Erst bei ausreichendem Hochlauf umschalten. Lernzeit nicht erfasst.


## Zu langer Sternbetrieb unter hoher Last
Lernender erkennt korrekt Überlastungsgefahr, Erwärmung und mögliche Beschädigung. Bei für Dreieck-Nennbetrieb ausgelegtem Motor kann das reduzierte Drehmoment im Stern bei hoher Last zu Drehzahlabfall, erhöhtem Schlupf, Stillstand und Auslösen des Motorschutzes führen. Bewertung gut. Lernzeit nicht erfasst.


## Wicklungsstrom im Stern
Bei 6 A Außenleiterstrom nennt der Lernende korrekt 6 A Wicklungsstrom. I_L = I_Str im Stern; im symmetrischen Dreieck I_Str = I_L/sqrt(3). Bewertung vollständig richtig. Lernzeit nicht erfasst.


## Wicklungsstrom im Dreieck
Bei 12 A Außenleiterstrom nennt der Lernende korrekt die Division durch sqrt(3). Ergebnis 6,93 A. Rechenansatz richtig. Lernzeit nicht erfasst.


## Drehstrom-Wirkleistung – Wissenscheck
Lernender nennt korrekt P1 = sqrt(3) * 400 V * 3,25 A * 0,85 und fragt nach Stern/Dreieck-Unterschied. Ergebnis ca. 1914 W. Formel gilt bei symmetrischer Belastung in beiden Schaltungen mit Außenleitergrößen; tatsächliche Betriebswerte können sich ändern. P2 = 1,5 kW. Werte aus bisherigen Typenschildangaben, kein Messnachweis. Lernzeit nicht erfasst.


## Scheinleistung – Wissenscheck
Lernender nennt S = U * I, teilweise richtig (einphasig); bei symmetrischem Drehstrom mit Außenleitergrößen fehlt sqrt(3). S = sqrt(3)*400*3,25 = 2251,67 VA. Einheit nicht selbst genannt. Wiederholung erforderlich. Lernzeit nicht erfasst.


## Bedeutung der Blindleistung
Lernender erkennt Zusammenhang zwischen Spulen, Blindleistung und Magnetfeld. Grundgedanke richtig. Korrektur: Reale Spulen nehmen auch Wirkleistung auf (ohmsche Verluste). Induktive Blindleistung steht mit periodischem Energieaustausch zur Magnetisierung in Verbindung, liefert keine nutzbare mechanische Arbeit. Lernzeit nicht erfasst.


## Wirkungsgrad und Verlustleistung
Lernender nennt korrekt P2/P1 = 1,5/1,914. Prozentwert und Verlustleistung fehlen. Mit gerundetem P1: eta = 78,37 %, Pv = 414 W. Bewertung: Ansatz richtig, Aufgabe teilweise vollständig. Lernzeit nicht erfasst.


## Drehmoment – Lernlücke
Lernender kennt Formel noch nicht. M = 9550 * P2[kW] / n[U/min], Ergebnis bei 1,5 kW und 2860 U/min ca. 5,01 Nm. Wiederholen. Auch Umschaltzeit Stern-Dreieck erneut erklärt. Lernzeit nicht erfasst.


## Stern-Dreieck-Verriegelung
Kurzschluss bei gleichzeitigem Einschalten beider Schütze korrekt erkannt. Drehmomentberechnung auf Nutzerwunsch mangels Taschenrechner vorerst zurückgestellt.


## Verriegelungsarten
Lernender kennt Prinzip aus Wendeschützschaltung und nennt digitale Verriegelung. Elektrische Verriegelung über gegenseitige Öffner-Hilfskontakte, mechanische Sperre und programmtechnische SPS-Verriegelung erklärt. Fachbegriffe wiederholen. Bewertung teilweise richtig.


## Phasenausfall im laufenden Betrieb
Lernender erkennt Weiterlaufen, reduziertes Drehmoment, möglichen Stromanstieg in verbleibenden Außenleitern, Erwärmung und schnellere Auslösung bei phasenausfallempfindlichem MSS. Bei hoher Last Stillstand möglich. Bewertung sehr gut (5/5 didaktische Punkte, keine offizielle IHK-Bewertung).


## Phasenausfall beim Anlauf
Kein selbstständiger Anlauf richtig erkannt, Begründung zu geringer Einschaltstrom falsch. Pulsierendes Feld, im ideal symmetrischen Motor kein resultierendes Anlaufmoment; hoher Strom und Erwärmung möglich. Wiederholen.


## Frequenz und Drehzahl
Halbierung der Drehzahl bei 50 auf 25 Hz richtig erkannt. Drehfelddrehzahl exakt halbiert, Läuferdrehzahl abhängig vom Schlupf ungefähr halbiert. Bewertung gut.


## Frequenzumrichter U/f-Kennlinie
Lernender kennt Grund für Spannungsabsenkung noch nicht. Vereinfachte U/f-Steuerung unterhalb Nennfrequenz hält magnetischen Fluss ungefähr konstant. Beispiel 400 V/50 Hz = 200 V/25 Hz = 8 V/Hz. Zu hohe Spannung bei niedriger Frequenz kann Sättigung, erhöhten Magnetisierungsstrom und Überhitzung verursachen. Wiederholen; keine konkreten FU-Parameter verifiziert.


## Eigenkühlung bei niedriger Drehzahl
Lernender verwechselt Kühlungsproblem mit U/f-Verhältnis. Wellenlüfter fördert bei niedriger Drehzahl weniger Kühlluft; bei entsprechender Last Überhitzung möglich. Fremdlüfter als unabhängige Kühlung erklärt. Wiederholen.


## Hauptbaugruppen des Frequenzumrichters
Antwort vermutlich Freilaufdiode, Gleichrichter und Transistor. Gleichrichter richtig; Bauteile und Baugruppen unterscheiden. Typischer Spannungszwischenkreis-FU: Gleichrichter AC/DC, Gleichspannungszwischenkreis mit Kondensatoren, Wechselrichter DC/AC mit Leistungstransistoren. Bewertung teilweise richtig, wiederholen.


## Zwischenkreiskondensatoren
Speicherfunktion richtig erkannt. Glättung und Stabilisierung der Zwischenkreisspannung ergänzt. Gefährliche Restspannung nach Abschaltung beachten. Bewertung gut.


## Sicherheit am Frequenzumrichter
Restenergie und notwendige Entladezeit richtig erkannt. Herstellervorgaben, Sicherung gegen Wiedereinschalten und Feststellen der Spannungsfreiheit ergänzt. Bewertung gut. Gerätespezifische Entladezeit nicht verifiziert.


## Vorteile Frequenzumrichter gegenüber Stern-Dreieck
Lernender konnte Vorteile nicht nennen. Drehzahlregelung, kontrollierter Anlaufstrom, sanftes Anfahren/Abbremsen, anwendungsabhängige Energieeinsparung und Drehrichtungsänderung erklärt. Wiederholen. Allgemeiner Vergleich, keine gerätespezifischen Daten.


## IP55
Erste Ziffer Fremdkörper, zweite Wasser richtig zugeordnet. Berührungsschutz und konkrete Bedeutung ergänzt: staubgeschützt, vollständiger Berührungsschutz, Schutz gegen Strahlwasser. Nutzer hat Tabellenbuch gerade nicht zur Hand; genaue Buchseite nicht geprüft.


## Körperschluss am Motor
Körperschluss korrekt erkannt. PE ermöglicht Fehlerstrompfad und automatische Abschaltung bei erfüllten Abschaltbedingungen. Schutzfunktion in Antwort noch nicht erläutert.


## Isolationsmessung Motor
500 V DC richtig genannt; Messpunkte nicht eindeutig. Wicklungen gegen PE/Gehäuse, Isolationsmessgerät, MΩ. Freischalten, empfindliche Elektronik trennen, Herstellervorgaben beachten. Bewertung teilweise richtig.


## Bewertung Isolationswiderstand
Motor 1 mit 200 MΩ richtig als besser erkannt; hoher Isolationswiderstand begrenzt Fehlerstrom. Motor 2 mit 0,2 MΩ unterschreitet üblichen Anlagenprüfwert 1 MΩ. Herstellervorgaben für einzelne Motoren gesondert beachten. Bewertung gut.


## Wicklungswiderstand und Unterbrechung
Lernender deutet OL bei W1-W2 fälschlich als Durchgang. OL bedeutet Messbereichsüberschreitung; bei den gegebenen Vergleichswerten 4,2 Ohm an U und V ist eine Unterbrechung im W-Wicklungskreis naheliegend, Messkontakt prüfen. Nahezu null Ohm allein beweist keinen Wicklungskurzschluss. Wiederholen.


## Verdacht auf Windungsschluss
Lernender erkennt Durchgang aller Wicklungen und möglichen Kurzschluss bei 0,5 Ohm gegenüber zweimal 4,2 Ohm. Fachbegriff Windungsschluss ergänzt. Widerstandsabweichung ist ein Hinweis, kein sicherer Nachweis. Bewertung gut.


## Fehlerarten am Motor
Windungsschluss und Körperschluss richtig erkannt, Isolierlack korrekt erwähnt. Wicklungsschluss zwischen unterschiedlichen Wicklungen erklärt. Körperschluss ist Kontakt zum leitfähigen Gehäuse, nicht zwingend direkt zum PE. Funken sind nicht zwingend. Bewertung 2/3 als Lernbewertung.


## PTC und NTC
Lernender nennt positiven und negativen Temperaturkoeffizienten sowie korrekt steigenden PTC- und sinkenden NTC-Widerstand bei steigender Temperatur. Nichtlineare Kennlinien grundsätzlich erkannt. Motorschutz-PTC mit steilem Widerstandsanstieg im Ansprechbereich erklärt; Kennlinien bauteilabhängig. Bewertung sehr gut.


## PTC als zusätzlicher Motorschutz
Zusätzlichen Schutz und Widerstandsanstieg erkannt, jedoch Strom- und Temperaturüberwachung verwechselt. PTC erfasst Wicklungstemperatur direkt, auch bei mangelhafter Kühlung ohne Überstrom. Auswertegerät veranlasst Abschaltung. Bewertung teilweise richtig.


## Energieeffizienzklassen
Lernender gibt an, IE-Klassen noch nicht zu kennen. IE1 bis IE5, Zusammenhang mit Wirkungsgrad, Energieaufnahme, Verlustleistung und Betriebskosten erklärt. Beispielwerte 75 und 90 Prozent illustrativ, keine IE-Grenzwerte. Grenzwerte abhängig von Motorleistung, Polzahl und anwendbarer Norm. Wiederholen.


## IE-Klassen – Kontrollfrage
IE4 gegenüber IE2 richtig gewählt; geringerer Energieverbrauch, Betriebskosten, Verlustleistung und Verlustwärme bei vergleichbaren Motoren und gleicher mechanischer Leistung richtig genannt. Grundprinzip verstanden. Bewertung sehr gut.


## Motorbetriebsarten
Lernender kennt Betriebsarten noch nicht. S1 Dauerbetrieb, S2 Kurzzeitbetrieb mit ausreichender Abkühlung, S3 periodischer Aussetzbetrieb ohne wesentlichen thermischen Einfluss des Anlaufs erklärt. S4–S10 Überblick; S1–S3 als didaktische Lernpriorität, keine offizielle IHK-Gewichtung. Tabellenbuchseite nicht geprüft.


## S2 Kontrollfrage
30 Minuten Betrieb und anschließend Ausschalten richtig erkannt. Abkühlung bis annähernd Umgebungstemperatur ergänzt. Bewertung gut.


## S3 Einschaltdauer
40 % von 10 Minuten als 4 Minuten erkannt, aber Ein- und Ausschaltdauer verwechselt. Richtig: 4 min ein, 6 min aus. ED = t_ein/(t_ein+t_aus)*100 %. Bewertung teilweise richtig, wiederholen.


## S3 Kontrollfrage
60 % ED bei 10 min: 6 min ein, 4 min aus vollständig richtig. Bewertung sehr gut.


## Statorblechpaket und Wirbelströme
Geringere Erwärmung erkannt und mit besserer Wärmeverteilung oder Kühlung erklärt. Der entscheidende Punkt ist, dass im Eisen weniger Wärme entsteht. Das wechselnde Magnetfeld induziert Wirbelströme. Die Isolierung zwischen den dünnen Blechen unterbricht große Stromschleifen und verringert die Wirbelstromverluste. Den Unterschied zwischen Wärmeentstehung und Wärmeabfuhr wiederholen.

Zum Vergleich mit dem massiven Eisenblock wurde nachgefragt, warum die Blechdicke wichtig ist. In einem dünnen, isolierten Blech umschließen die Stromschleifen bei gleicher Feldrichtung eine kleinere Fläche. Dadurch sinken die induzierte Spannung je Schleife und die Wirbelstromverluste.

## Schrägstellung der Läuferstäbe – 17.12.2026
Zusammenhang mit dem Magnetfeld und einem besseren Motorlauf erkannt. „Effizienter“ ist zu ungenau. Durch die Schrägstellung laufen die Abschnitte einer Läufernut zeitlich versetzt an einem Statorzahn vorbei. Die Schwankungen der Magnetkräfte gleichen sich teilweise aus. Das Drehmoment schwankt weniger, der Motor läuft ruhiger und leiser. Ein höherer Wirkungsgrad folgt daraus nicht automatisch.

## Kurzschlussringe am Käfigläufer – 17.12.2026
Die Aufgabe der Ringe richtig erklärt. Sie verbinden die Läuferstäbe an beiden Enden elektrisch und schließen so die Stromkreise. Dadurch kann die im Läufer induzierte Spannung einen Strom treiben. Auch das entstehende Läufermagnetfeld wurde erkannt. Für die Prüfung noch Drehmoment und Drehzahl unterscheiden. Das Zusammenwirken von Läuferstrom und Statordrehfeld erzeugt ein Drehmoment. Überwiegt es das Gegenmoment, beschleunigt der Läufer und seine Drehzahl steigt.

## Synchrondrehzahl beim Asynchronmotor – 17.12.2026
Richtig erkannt, dass bei gleicher Drehzahl und Drehrichtung von Läufer und Statordrehfeld der Schlupf null ist. Im vereinfachten Modell entfallen die induzierte Läuferspannung, der Läuferstrom und damit das elektromagnetische Drehmoment. Dass der Motor aus eigener Kraft wegen der Verluste etwas langsamer läuft, wurde ebenfalls erkannt. Entscheidend für die Induktion ist die Relativbewegung zwischen Drehfeld und Läufer. Sie besteht auch bei konstanter Drehzahl unterhalb der Synchrondrehzahl. Ein erneuter Anlauf ist dafür nicht nötig.

## Negativer Schlupf und Generatorbetrieb – 17.12.2026
Negativen Schlupf, induzierte Läuferspannung und Läuferstrom richtig erkannt. Die Relativbewegung und die Rolle des Magnetfelds waren noch unklar. Beispiel bei gleicher Drehrichtung mit 3 000 min⁻¹ Drehfelddrehzahl und 3 100 min⁻¹ Läuferdrehzahl. Der Läufer überholt das Drehfeld um 100 Umdrehungen pro Minute. Aus Sicht des Läufers wandert das Feld jetzt rückwärts. Das Feld induziert weiterhin eine Spannung. Der Läuferstrom wirkt mit dem Feld zusammen und erzeugt nach der Lenz’schen Regel ein bremsendes Drehmoment. Die Maschine arbeitet als Asynchrongenerator und wandelt mechanische in elektrische Energie um. Nur bei gleicher Drehzahl und Drehrichtung ist die Relativbewegung null.

## Bremsenergie beim Absenken einer Kranlast – 17.12.2026
Die Antwort bezog sich auf die Erwärmung des Motors. Ob er sich weniger erwärmt, lässt sich aus dem Generatorbetrieb allein nicht ableiten. Die sinkende Last treibt den Motor an. Er wandelt einen Teil der Lageenergie in elektrische Energie um. Ein rückspeisefähiger Frequenzumrichter kann sie ins Netz zurückführen, sodass andere Verbraucher sie nutzen können. Eine weitere Möglichkeit ist die Umwandlung der Bremsenergie in Wärme in einem Bremswiderstand. Rückspeisung und Wärmeabgabe unterscheiden und wiederholen.


## Generatorisches Bremsen – Zwischenkreisüberspannung, 21.12.2026
Frage: Was passiert bei starkem Bremsen ohne Rückspeisemöglichkeit und ohne Bremswiderstand? Antwort: Energie werde in Gleichstrom umgewandelt und zurückgespeist. Teilweise richtig: Energie kann über Gleichrichtung in den DC-Zwischenkreis gelangen, aber ohne rückspeisefähige Netzeinspeisung ist eine Rückspeisung ins Netz nicht möglich. Die Bremsenergie lädt Zwischenkreiskondensatoren, die Gleichspannung steigt; bei zu hoher Spannung schaltet der Frequenzumrichter typischerweise wegen Überspannung ab. Merksatz: Ohne Energieabfuhr steigt beim generatorischen Bremsen die Zwischenkreisspannung. Wiederholung erforderlich.


## Kontrollfrage Diodengleichrichter und Rückspeisung – 21.12.2026
Antwort: Energie kann wegen der Dioden nur in eine Richtung fließen. Bewertung: richtig für den üblichen nicht rückspeisefähigen Diodengleichrichter. Dioden sperren Rückfluss vom Gleichspannungszwischenkreis zum Netz; bei generatorischem Bremsen und ohne Bremswiderstand/andere Energieabfuhr lädt die Energie den Zwischenkreis auf, Spannung steigt, ggf. Überspannungsabschaltung. Rückspeisefähige Umrichter besitzen dafür eine geeignete aktive Netzeinspeisung. Verständnis verbessert.


## Bremswiderstand am Frequenzumrichter – 21.12.2026
Antwort: Der Bremswiderstand regelt die aus dem DC-Zwischenkreis kommende Energie. Teilweise richtig: Zusammenhang mit dem Zwischenkreis erkannt, aber die Energieumwandlung fehlte. Ein Bremschopper schaltet bei Bedarf den Bremswiderstand zu; dieser wandelt überschüssige elektrische Bremsenergie in Wärme um und begrenzt so den Anstieg der Zwischenkreisspannung. Der Widerstand selbst regelt nicht aktiv. Kontrollfrage zur Energieumwandlung sinnvoll.


## Dimensionierung Bremswiderstand – 21.12.2026
Antwort: Der Widerstand soll sich gut abkühlen lassen und elektrische Energie in Wärme umwandeln können. Bewertung richtig. Präzisierung: Auslegung nach anfallender Bremsleistung, Energie und Einschaltdauer; Wärmeabfuhr muss Überhitzung vermeiden. Elektrischer Widerstandswert und zulässige Chopper-/Umrichterdaten sind ebenfalls einzuhalten. Lernfortschritt: Energieumwandlung und Wärmeabfuhr verstanden.


## Bremswiderstand versus rückspeisefähiger Frequenzumrichter – 21.12.2026
Antwort: Bremswiderstand wandelt Bremsenergie in Wärme, rückspeisefähiger Umrichter führt sie als Strom zurück. Bewertung richtig. Präzisierung: In beiden Fällen ist der mechanisch angetriebene Motor generatorisch; Unterschied ist die Behandlung der erzeugten elektrischen Energie. Bremswiderstand setzt sie in Wärme um, rückspeisefähiger Umrichter speist sie bei geeigneter Anlage ins Stromnetz zurück. Thema verstanden.


## Hoher Anlaufstrom beim Asynchronmotor – 21.12.2026
Frage: Warum nimmt der Asynchronmotor beim Einschalten deutlich mehr Strom als im Nennbetrieb auf? Antwort: wegen des Drehmagnetfelds. Bewertung teilweise richtig: Das Drehfeld gehört zur Erklärung, entscheidend ist der Schlupf s=100 % bei Rotorstillstand. Hohe Relativgeschwindigkeit induziert eine Rotor-EMK und Rotorströme; diese werden elektromagnetisch auf den Stator zurückgewirkt, sodass hoher Netz-Anlaufstrom fließt. Beim Hochlaufen sinkt der Schlupf und üblicherweise der Strom. Wiederholung empfohlen.


## Kontrollfrage Anlaufschlupf – 21.12.2026
Drehfelddrehzahl 1500 min⁻¹, Rotorstillstand. Antwort 100 %. Richtig. s=(1500 min⁻¹−0 min⁻¹)/(1500 min⁻¹)·100 %=100 %. Anlaufschlupf verstanden.


## Blockierter Rotor – 22.12.2026
Antwort: Motor würde sich stark erwärmen. Richtig. Bei direkter Netzversorgung bleibt der Schlupf bei 100 %, hoher Strom fließt dauerhaft, Eigenlüftung durch wellengekoppelten Lüfter fehlt. Gefahr thermischer Schäden an der Wicklungsisolierung. Zusammenhang verstanden; Ursache hoher Strom ergänzen.


## Motorschutz bei blockiertem Rotor – 22.12.2026
Antwort: thermischer Auslöser. Richtig für länger anhaltenden Überstrom unterhalb der magnetischen Auslöseschwelle. Thermisch: Überlastschutz; elektromagnetisch: Kurzschlussschutz. Zuordnung verstanden.


## Anlaufstrom und Auslöseverzögerung – 22.12.2026
Antwort: Auslösung erst nach etwa zwei Sekunden. Teilweise richtig: thermische Trägheit verstanden, aber keine feste Auslösezeit. Auslösung abhängig von Strom, Vorwärmung und Kennlinie. Magnetische Schwelle muss oberhalb des normalen Anlaufstroms liegen. Wiederholung: stromabhängige Auslösezeit.


## Einstellung Motorschutzschalter – 22.12.2026
Antwort: Anlaufstrom höher als Betriebsstrom, wird wegen Zeitverzögerung toleriert. Richtig; Einstellung auf Anlaufstrom würde ausreichenden Überlastschutz verhindern. Bei direkter Anordnung in der Netzzuleitung Einstellung nach Motornennstrom und Herstellerangaben. Zusammenhang verstanden.

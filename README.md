# MarioRedCard – Aufstellungsberater

MarioRedCard berechnet die beste Startelf für den nächsten Bundesliga-Spieltag. Die App prognostiziert die Punkte jedes
Bundesliga-Spielers und stellt daraus die stärkste Elf für dein Budget zusammen – in Arena-Ligen und aus deinem
eigenen Kader.

**Website und Download:** https://Jahhhhhn.github.io/marioredcard/

![MarioRedCard im Demo-Modus](screenshot.png)

## Funktionen

- **Beste Startelf** – exakte Optimierung über alle erlaubten Formationen, mit Budget, Vereinslimit und festen Spielern
- **KI-Punkteprognose** – Startelf-Chance und Punkte je Spieler, aus Spielhistorie, Form, Wettquoten und Ligainsider
- **Fünf Risiko-Stufen** – von „Sicher“ (konstante Spieler) bis „Riskant“ (höchstes Potenzial nach oben)
- **Arena-Ligen und Challenges** – Elf aus allen Spielern zu Arena- bzw. Challenge-Preisen
- **Transferplan & Tipps** – Verkaufsplan bei Minus auf dem Konto, kurzfristige Transfertipps
- **Marktwert-Prognose** – wie sich Marktwerte in den nächsten Tagen entwickeln

## Download

| System | Datei |
|---|---|
| Windows 10/11 | [MarioRedCard-Windows.zip](https://github.com/Jahhhhhn/marioredcard/releases/latest/download/MarioRedCard-Windows.zip) |
| Mac mit Apple-Chip (M1 …) | [MarioRedCard-macOS-AppleSilicon.zip](https://github.com/Jahhhhhn/marioredcard/releases/latest/download/MarioRedCard-macOS-AppleSilicon.zip) |
| Mac mit Intel-Chip | [MarioRedCard-macOS-Intel.zip](https://github.com/Jahhhhhn/marioredcard/releases/latest/download/MarioRedCard-macOS-Intel.zip) |

Java ist schon enthalten. Nach dem ersten Start aktualisiert sich die App selbst.

### Installieren

**Windows:** Zip entpacken, `MarioRedCard\MarioRedCard.exe` starten. Meldet Windows „Der Computer wurde geschützt“:
„Weitere Informationen“ → „Trotzdem ausführen“.

**Mac:** Zip doppelklicken, `MarioRedCard.app` in „Programme“ ziehen und einmal öffnen. macOS blockiert die App beim
ersten Mal: Systemeinstellungen → Datenschutz & Sicherheit → „Dennoch öffnen“.

Die Warnungen erscheinen, weil die App nicht kostenpflichtig bei Microsoft bzw. Apple signiert ist.

## Sicherheit & Datenschutz

- Deine Zugangsdaten gehen verschlüsselt **nur an den Spielbetreiber**, an keinen anderen Server.
- Gespeichert werden sie nur auf deinem Computer – und nur, wenn du „Angemeldet bleiben“ wählst. „Abmelden“ löscht sie.
- Updates sind digital signiert; die App installiert keine Updates ohne gültige Unterschrift.
- Keine Werbung, keine Analyse-Dienste, keine Cookies.
- Tipp: Nutze für das Managerspiel ein Passwort, das du nirgends sonst verwendest.
- Datenschutzerklärung: https://Jahhhhhn.github.io/marioredcard/datenschutz.html

## Versionen

Die App aktualisiert sich beim Start selbst. Große Updates lädt sie im Hintergrund – dann ist die neue Version ab dem
nächsten Start da.

### 1.0.26 – 30.12.2026
- **Gebotsaufschlag in Euro:** Die App lernt jetzt, wie viele Euro über Marktwert in deiner Liga bezahlt werden, statt mit Prozenten zu rechnen.
- **Gebotsberater gedeckelt:** Er rät höchstens zum Marktwert plus dem in deiner Liga üblichen Aufschlag, außer das Mindestgebot liegt höher.

### 1.0.25 – 30.12.2026
- **Warten statt sofort kaufen:** Die Beratung rät nur noch zum Kauf, wenn bis zum Aufstellungsschluss nichts Besseres zu erwarten ist. Weit vor dem Schluss heißt es deshalb meistens „warten“; in den letzten 48 Stunden entfällt das.
- **Rat zu deinen Geboten:** zurückziehen, senken, erhöhen oder so lassen – im Profil und unter „Diese Woche“. Ändern musst du das Gebot in der Kickbase-App.
- **maxWert im Profil:** was ein Spieler nach seiner Leistung wert ist.
- **Ranglisten im Spieler-Tab:** Aktuell, Langfristig, Schnäppchen und Marktwert steigt.

### 1.0.24 – 28.12.2026
- **Marktwert-Kurve 14 Tage:** Die Prognose im Spielerprofil reicht jetzt zwei Wochen statt einer. Für Tag 8 bis 14 gibt es ein eigenes Modell, das bei Tag 14 deutlich genauer ist als das bloße Weiterführen der ersten Woche. Das Band zeigt weiter, wo der Wert zu etwa 80 % liegt.

### 1.0.23 – 28.12.2026
- **Marktwert-Kurve mit Prognose:** Im Spielerprofil läuft die Kurve jetzt gestrichelt 7 Tage weiter, dazu ein Band, in dem der Marktwert voraussichtlich zu etwa 80 % liegt. Je weiter weg, desto breiter das Band.

### 1.0.22 – 28.12.2026
- **Neue Prognose (neuronales Netz):** Die Zahl für das nächste Spiel ist jetzt die mit der höchsten Chance, höchstens 30 Punkte daneben zu liegen. Profil und Tooltip zeigen diese „Chance auf ±30 Pkt“. In Tests liegt sie bei allen Kaderspielern deutlich öfter richtig als vorher (66 % statt 60 %). Die Elf-Summe und die Elfwahl bleiben praktisch gleich.
- **Bessere Startchance:** Die Kickbase-Startelfprognose zählt mit, je Verein stehen genau ein Torwart und zehn Feldspieler. Gesperrte Spieler (Rot, Gelb-Rot, fünfte Gelbe) haben 0 % und Rückkehrer werden realistischer bewertet.
- **Mehr Daten für die KI:** Sie lernt zusätzlich aus der Punkte-Aufschlüsselung früherer Spiele und aus Spielwerten je Spiel (erwartete Tore, Schüsse, Chancen, Zweikämpfe, Form des Vereins). Der mittlere Fehler sinkt dadurch um etwa 0,2 bis 0,4 Punkte.
- **Klassisch: Transferplan** über mehrere Spieltage und **Classic Rating** (1–100) im Spieler-Tab. **maxWert** zeigt, welchen Marktwert ein Spieler nach Leistung hätte (Spalte standardmäßig aus).
- **Chance auf die angezeigten Punkte** steht im Tooltip und im Profil. Die Risiko-Stufen richten sich danach.
- **Spieler-Tab:** Filter nach Preis und Verein.
- **Torabhängige Spieler:** Das Profil zeigt beide Fälle, ohne und mit Tor.
- **Spieltag-Tab:** Alternativen auf Startelfplätzen erscheinen auch auf der Bank.
- **Schneller Start:** Spielhistorien, Aufschlüsselungen und Marktwerte kann die App aus einem gemeinsamen Datenarchiv holen, wenn dort ein Zugang hinterlegt ist. Sonst läuft alles wie bisher.

### 1.0.21 – 19.12.2026
- **Neue Prognosezahl:** Die Zahl auf Karten, Bank und Tabellen berücksichtigt jetzt gleichzeitig Startchance, Einwechslung und Ausfallrisiko und liegt bewusst etwas unter dem Durchschnitt. Sie trifft in Tests häufiger auf ±40 Punkte (69 % statt 65 %). Die Elf-Summe und die Elfwahl bleiben beim Durchschnitt.
- **Neuer Tab „Tabelle“:** Alle Manager einer Liga als Linien im Diagramm – Punkte je Spieltag, Schnitt, Gesamtpunkte, Teamwert und Platz. Namen erscheinen sofort beim Darüberfahren, ein Klick auf die Legende blendet Manager aus. Auch für die Arena (ohne Teamwert).
- **Aktualisieren-Knopf** oben rechts neben dem Prognose-Stand lädt die Daten neu.
- **Arena:** Beim ersten Öffnen ist sofort die ausgewogene Elf aufgestellt – der leere Startbildschirm entfällt. Der Filter sitzt jetzt als Trichter oben rechts auf dem Spielfeld.
- **Spieltag-Tab:** Gezeigt werden nur die Spiele des aktuellen bzw. unter der Woche des kommenden Spieltags, nicht mehr das nächste Spiel jedes Vereins.
- **Voraussichtliche Startelf:** Formationen wie 4-2-3-1, 4-1-4-1 und 4-3-2-1 werden jetzt erkannt und angezeigt.
- **Spielerprofil:** Die Karte „Prognose nächster Spieltag“ ist neu geordnet – Torhüter sehen keinen Scorer-Wert mehr, dafür steht bei jedem Spieler, wo er seine Punkte holt.
- **Leistungsleiste:** Kleine Symbole in den Balken zeigen Tore, Vorlagen, gehaltene Elfmeter und „zu null“ (Torhüter), einzeln übereinander.
- **Trikot-Figur:** Das Vereinswappen sitzt jetzt anstelle des Kopfes und ist so groß wie möglich.

### 1.0.20 – 18.12.2026
- **Filter in Arena und Challenges:** Über den neuen Knopf „Filter“ unten rechts auf dem Feld legst du fest, welche Vereine (per Haken) und welche einzelnen Spieler (per Suche) bei der Berechnung ignoriert werden. Die Auswahl wird je Liga bzw. Challenge gespeichert.

### 1.0.19 – 18.12.2026
- **MLS-Challenge:** Die MLS-Cup-Playoffs-Challenge (neue Elf je Spieltag) erscheint jetzt in der Liga-Auswahl und wird wie die anderen Challenges berechnet – mit Kapitän und höchstens 3 Spielern je Verein.

### 1.0.18 – 18.12.2026
- **Neue Trikots:** Die Spielerfiguren tragen detailliertere Vereinstrikots mit Mustern, Ärmeln und Falten; Torwärte haben eigene Trikots mit Handschuhen.
- **Spieltag-Tab:** Jede Kartenhälfte füllt sich in der Vereinsfarbe – je weniger gute Prognosen ein Verein hat, desto niedriger der Füllstand und desto tiefer sitzt das Wappen.

### 1.0.17 – 11.12.2026
- **Spieltag auf einen Blick:** Alle Spiele passen ohne Scrollen auf eine Seite, die Wappen füllen ihre Kartenhälfte.
- **Mehr Platz im Spieltag-Tab:** Die linke Leiste ist dort eingeklappt. Fährst du mit der Maus an den linken Rand,
  gleitet die Liga-Auswahl herein.

### 1.0.16 – 11.12.2026
- **Neuer Tab „Spieltag“:** alle Spiele des nächsten Spieltags als Karten in Vereinsfarben. Ein Klick zeigt Siegchancen
  und beide voraussichtlichen Aufstellungen nebeneinander, mit Punkten unter jedem Spieler und der Bank.
- **Trikots statt Fotos:** Spieler erscheinen als Figur im Trikot ihres Vereins.
- **„Unersetzbar“ rechnet mit deinen Mitspielern:** Je mehr Manager in der Liga, desto seltener bekommst du den besten
  freien Spieler – das fließt jetzt ein.
- **Neues Logo** und aufgeräumte Oberfläche: Die Umschaltung Einfach/Profi ist weg, die App zeigt immer alles.

### 1.0.15 – 10.12.2026
- **Nur noch Berater:** MarioRedCard rechnet und empfiehlt. Aufstellen, bieten und Challenges beitreten machst du
  selbst im Spiel. Spielerfotos gibt es nicht mehr.
- **Ligen:** Bundesliga, 2. Bundesliga, La Liga, Frauen-Bundesliga und MLS, dazu Challenges und Arena-Ligen.

## Was liegt in diesem Repository?

Dieses Repository enthält nur die Website (GitHub Pages), die signierten Update-Dateien der App (`updates/`) und die
Download-Pakete (Releases). Der Quellcode liegt nicht hier.

## Hinweis

MarioRedCard ist ein privates Hobbyprojekt und steht in keiner Verbindung zu einem Spielbetreiber. Schrift: Poppins
(SIL Open Font License, `fonts/OFL.txt`).

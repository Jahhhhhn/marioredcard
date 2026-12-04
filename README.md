# MarioRedCard – Kickbase-Aufstellungsberater

MarioRedCard berechnet die beste Startelf für den nächsten Kickbase-Spieltag. Die App prognostiziert die Punkte jedes
Bundesliga-Spielers und stellt daraus die stärkste Elf für dein Budget zusammen – in Arena-Ligen und aus deinem
eigenen Kader.

**Website und Download:** https://Jahhhhhn.github.io/marioredcard/

![MarioRedCard im Demo-Modus](screenshot.png)

## Funktionen

- **Beste Startelf** – exakte Optimierung über alle erlaubten Formationen, mit Budget, Vereinslimit und festen Spielern
- **KI-Punkteprognose** – Startelf-Chance und Punkte je Spieler, aus Spielhistorie, Form, Wettquoten und Ligainsider
- **Fünf Risiko-Stufen** – von „Sicher“ (konstante Spieler) bis „Riskant“ (höchstes Potenzial nach oben)
- **Arena-Ligen** – Elf aus allen Spielern zu Arena-Preisen, mit einem Klick in Kickbase aufstellen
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

- Deine Kickbase-Zugangsdaten gehen verschlüsselt **nur an Kickbase**, an keinen anderen Server.
- Gespeichert werden sie nur auf deinem Computer – und nur, wenn du „Angemeldet bleiben“ wählst. „Abmelden“ löscht sie.
- Updates sind digital signiert; die App installiert keine Updates ohne gültige Unterschrift.
- Keine Werbung, keine Analyse-Dienste, keine Cookies.
- Tipp: Nutze für Kickbase ein Passwort, das du nirgends sonst verwendest.
- Datenschutzerklärung: https://Jahhhhhn.github.io/marioredcard/datenschutz.html

## Versionen

Die App aktualisiert sich beim Start selbst. Hier steht, was mit welcher Version dazukam – die neueste oben.

### 1.0.11 – 04.12.2026
- **Schnellerer Start:** Das KI-Modell wird gespeichert statt bei jedem Start neu trainiert – meist rund 4 statt
  14 Sekunden. Neu trainiert wird nur, wenn neue Spielergebnisse da sind oder ein Update kam.
- Die Spielhistorie der Spieler wird nur noch neu geladen, wenn ihr Verein gespielt hat (bis Montag 23:59 nach dem
  Spiel, solange Kickbase Punkte korrigiert). Die Prognosen bleiben dabei exakt gleich.

### 1.0.10 – 04.12.2026
- Sicherheit: Vereinswappen werden nur noch über HTTPS geladen und sicher zwischengespeichert; Passwort- und
  Anmeldedatei sind auf dem Mac nur noch für deinen Benutzer lesbar.
- Aktuelle Bibliotheken mit Sicherheitskorrekturen (JavaFX 21.0.13, Jackson 2.18.12).

### 1.0.9 – 04.12.2026
- Fairere Spielerbewertung: Ältere Saisons zählen je Jahr nur noch halb so viel, Einträge ohne Einsatzminuten gar
  nicht mehr. Alte Bankspiele ziehen einen Spieler nicht mehr herunter, ein Aufwärtstrend zählt stärker
  (z. B. bewertet „Sicher“ Torhüter Batz jetzt deutlich besser).

### 1.0.8 – 04.12.2026
- Die Summe der Elf zeigt groß den **erwarteten Durchschnitt** und klein den vorsichtigen Wert – die alte Anzeige lag
  rund 30 % unter den tatsächlich erzielten Punkten.

### 1.0.7 – 20.11.2026
- Risiko-Stufe „Riskant“ setzt auf Spieler mit hohem Potenzial nach oben statt auf reine Scorer-Abhängigkeit.
- Genauere Wahrscheinlichkeit, dass ein Spieler als Joker eingewechselt wird.

### 1.0.6 – 19.11.2026
- **Transferplan** im klassischen Modus: Verkäufe und Käufe vom Transfermarkt werden gemeinsam mit der Elf geplant,
  auch ohne Minus auf dem Konto.
- **Gebote** direkt aus dem Spielerprofil abgeben, ändern oder zurückziehen; der Transfermarkt aktualisiert sich alle
  2 Minuten.
- Spieler außerhalb des Kaders lassen sich zur Probe dazunehmen, als wären sie gekauft.
- Verletzungs- und Statustexte werden gelesen und fließen in die Einsatzchance ein.
- Ligainsider und eigenes Modell werden für die Startelf-Chance besser kombiniert.
- Marktwert-Prognosen in Euro statt Prozent.

### 1.0.5 – 13.11.2026
- Automatische Neuanmeldung, wenn Kickbase die Sitzung beendet (Fehler 403).
- Reicht das Geld für einen Transfertipp nicht, schlägt die App passende Verkäufe von der Bank vor.

### 1.0.4 – 13.11.2026
- Kaufpreise werden aus den Transfers deiner Liga gelernt; Angebote von Mitspielern gelten als verhandelbar.
- Überarbeitete Darstellung der Transfertipps.

### 1.0.3 – 13.11.2026
- Neuer **Tipps-Tab**: jeder Kaderspieler bekommt eine Kategorie (z. B. Kernspieler, Beobachten, Sofort verkaufen),
  dazu kurzfristige Transfertipps, die zu deinem Budget passen.

### 1.0.2 – 13.11.2026
- Ersetzbarkeit jedes Spielers als Wert von 1 bis 100 – verglichen mit dem besten freien Spieler seiner Position.
- Bessere Prognose für den Rest der Saison.

### 1.0.1 – 07.11.2026
- Arena: Abzüge für drei Spieler eines Vereins und für Gegner im selben Spiel (je nach Risiko-Stufe).
- Gespeicherte Aufstellung aus Kickbase laden.
- Nach Spielende zählen die echten Punkte statt der Prognose.

### 1.0.0 – 06.11.2026
- Erste Version: beste Startelf für Arena und klassische Ligen, KI-Punkteprognose, fünf Risiko-Stufen, Aufstellen
  per Klick, Anmeldung mit eigenem Kickbase-Konto oder Demo-Modus, automatische Updates.

## Was liegt in diesem Repository?

Dieses Repository enthält nur die Website (GitHub Pages), die signierten Update-Dateien der App (`updates/`) und die
Download-Pakete (Releases). Der Quellcode liegt nicht hier.

## Hinweis

MarioRedCard ist ein privates Hobbyprojekt und steht in keiner Verbindung zu Kickbase. Schrift: Poppins
(SIL Open Font License, `fonts/OFL.txt`).

# IPSC Trainings-Bibliothek

Eine Web-App für IPSC-Schützen: Übungen finden, Aufbau ansehen, mit Par-Timer trainieren und Ergebnisse auswerten. Läuft im Browser und offline, ohne Anmeldung.

**App öffnen:** https://mrkokori.github.io/ipsc-training/

## Funktionen

- **Übungsbibliothek** mit 19 Standard-Übungen (Ziehen, Magazinwechsel, Zielwechsel, Bewegung, starke/schwache Hand, Startpositionen) und eigenen Trainings
- **Stage-Editor im Vollbild** mit Zoom, Raster in Metern und frei wählbarer Stagegröße. Elemente lassen sich auswählen, verschieben, drehen, duplizieren und umbenennen
- **Alle gängigen Stage-Elemente:** Target, Mini-Target, No-Shoot, Hardcover, Pendler, Up-Down, Mover, Drop Turner und Clamshell mit Auslöser, Plate, Popper, Mini-Popper, Metall-No-Shoot, Fault Line, Wand, Port, Tür, Box, Fass, Tisch, Sessel, Laufweg und Freitext
- **Suche und Favoriten**
- **Par-Timer** mit zufälliger Startverzögerung, Par-Signal und mehreren Durchgängen
- **Ergebnisse nach IPSC-Wertung** (Major/Minor, Miss, No-Shoot, Procedural) mit Hit-Factor, Bestwert, Durchschnitt, A-Quote und Verlaufsdiagramm
- **Teilen** per Link, QR-Code oder Datei, Skizze als Bild speichern
- **Stagebriefing** über jeder Skizze: Papierziele, Popper, Plates, Mindestschusszahl, Kursart (Short/Medium/Long Course) und nötige Magazinwechsel
- **Schussplan** direkt in der Skizze: Reihenfolge der Ziele und Magazinwechsel, mit Warnung, wenn ein Magazin nicht reicht
- **Match-Analyse:** Stage-Ergebnisse eintragen, Punktverlust nach C, D, Miss, No-Shoot und Procedural, Prozent vom Stagesieger und passende Übungsempfehlungen
- **Trainings-Match** für die Gruppe: Stages mit Anzahl Papier- und Stahlzielen anlegen, Schützen eintragen (nur Namen, die anderen brauchen die App nicht; frühere Schützen werden samt Division und Power Factor vorgeschlagen) und wie in PractiScore Zeit, A/C/D/M/NS/NPM pro Ziel und Procedurals antippen. Die App rechnet Punkte, Hit-Factor und Stagepunkte (bester HF = volle Punkte), zeigt die Rangliste gesamt und pro Stage, optional nach Division, teilt das Ergebnis als Text (z.B. in die WhatsApp-Gruppe) und übernimmt das eigene Ergebnis in die Match-Analyse
- **Scorer-Training** im Stil von PractiScore 2: zufälliges Übungsmatch mit zwei Stages (Short/Medium/Long Course) und 1–3 Schützen. Nach „Start“ sagt der RO die Zeit an und zeigt Ziel für Ziel die Treffer mit Handzeichen (No-Shoot, NPM und Procedurals werden angesagt, Stahl sieht man), der Scorer tippt wie in PractiScore 2 ein, prüft im Review und bestätigt mit Approve. Danach zeigt die App jeden Fehler, führt eine Statistik (fehlerfrei-Quote, häufigste Verwechslungen) und bringt häufige Fehler öfter. Drei Stufen: Lernen, Match, Profi; optional Sprachausgabe
- **Trainingspläne:** drei Vorlagen (Trockentraining, Match-Vorbereitung, Scharfschießen) und eigene Pläne mit Fortschritt
- **Schusserkennung per Mikrofon (Beta)** im Par-Timer: erster Schuss, Splits und Zeit direkt ins Ergebnis übernehmen – die Audiodaten bleiben auf dem Gerät
- **Trainingstagebuch** mit Scharf- und Trockentraining, Munitionsverbrauch pro Monat und Jahr
- **Regel-Quiz Handgun** nach den IPSC Handgun Rules (Jan 2026): 234 Einzelfragen und 12 Mehrfachauswahl-Fragen, die bei jedem Durchgang neu zusammengestellt werden. Filter nach Kapitel und Fragetyp, Erklärung mit Regelnummer, „Nur meine Fehler“ üben
- **Ziele zum Ausdrucken** fürs Trockentraining, maßstabsgetreu verkleinert
- **Heller Modus und große Schrift** für draußen am Stand
- **Export und Import** aller Daten als JSON-Datei, Ergebnisse zusätzlich als CSV für Excel

## Datenschutz

Alle Trainings, Ergebnisse und Einstellungen werden ausschließlich lokal im Browser gespeichert. Es gibt keinen Server und kein Tracking. Deshalb regelmäßig über „Alles exportieren“ sichern. Auf dem iPhone die App am besten über *Teilen → Zum Home-Bildschirm* hinzufügen.

## Aufbau

| Datei | Inhalt |
|---|---|
| `index.html` | Seitenstruktur |
| `app.js` | gesamte App-Logik |
| `style.css` | Gestaltung |
| `data/drills.js` | Standard-Übungen |
| `data/rules-quiz.js` | Fragenkatalog des Regel-Quiz (IPSC Handgun Rules) |
| `lib/qrcode.js` | QR-Code-Erzeugung (Fremdbibliothek, MIT-Lizenz) |
| `sw.js` | Service Worker für Offline-Betrieb |
| `tests/run-tests.js` | automatische Tests |
| `LICENSE` | Lizenz (alle Rechte vorbehalten) |
| `THIRD_PARTY_NOTICES.md` | Lizenzen der Fremdbestandteile |

## Entwicklung

Tests lokal ausführen (Node.js 22 oder neuer):

```bash
npm install
npm test
```

Auf GitHub laufen die Tests bei jedem Commit automatisch (Tab **Actions**).

**Neue Version veröffentlichen:** Die Versionsnummer in `app.js` (`APP_VERSION`) und in `sw.js` (`VERSION`) gleichzeitig erhöhen. Nur dann bekommen bestehende Nutzer den Hinweis „Neue Version verfügbar“, und der Offline-Cache wird erneuert. Die Tests prüfen, dass beide Nummern übereinstimmen.

## Sicherheit

Die App ersetzt keine Sicherheitsunterweisung. Es gelten immer die Standregeln und die IPSC-Regeln. Trockentraining nur ohne Munition im Raum.

## Lizenz

© 2026 Dominic (mrkokori). **Alle Rechte vorbehalten**, siehe [LICENSE](LICENSE). Der Code ist öffentlich einsehbar, darf aber ohne Zustimmung nicht kopiert oder weiterverwendet werden.

Ausgenommen sind Bestandteile Dritter, siehe [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md):

- `lib/qrcode.js`: QR Code Generator for JavaScript, © 2009 Kazuhiko Arase, MIT-Lizenz

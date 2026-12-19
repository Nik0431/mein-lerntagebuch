# Tag 7 – Samstag, 19.12.2026

## Meine erste Live-App über Git – und der erste echte Code für meine Agenten

**Kurz gesagt:** Seit Tag 6 (umfasst den Freitag ab Mittag und den Abend) habe ich zwei Dinge zum ersten Mal gemacht. Im Bootcamp ging eine App nur über GitHub live: Ich habe nichts mehr selbst hochgeladen, ein Merge hat gereicht. Und für meinen „Digitalen Mitarbeiter“ ist aus zehn Entscheidungen der erste echte Code geworden, mit 131 Tests und einem ersten Durchlauf durch die ganze Kette.

---

## Was habe ich gemacht?

### 1. Bootcamp: Vom Laptop zur Live-App (Hausaufgabe M2.4.1)

- Den Fork mit `git clone` auf den Mac geholt, nicht als ZIP. Dem ZIP fehlt die Verbindung zu GitHub, damit gehen keine Branches und Pull Requests.
- Lokal gestartet, mein Motto und eine erfundene Adresse in die `.env` eingetragen.
- Dieselben Werte bei **Vercel** eingetragen. Vercel kennt meine `.env` nicht, weil Git sie nie hochlädt. Danach wurde der rote Build grün.
- Eine kleine Funktion gebaut: Mein Motto erscheint jetzt **Buchstabe für Buchstabe** mit blinkendem Cursor. Gebaut auf einem eigenen Branch, dann Pull Request.
- Beim Pull Request hat Vercel von selbst eine **Vorschau** (Preview) gebaut. Nach dem Merge hat Vercel von selbst die **Live-Seite** neu gebaut.
- Link, Screenshot und Pull Request stehen auf dem Miro-Board.

### 2. Der Ablauf wird Standard

Die neue Präsentation zu Deployment habe ich als lesbare Datei abgelegt. Den Ablauf „lokal starten → Werte eintragen → Vercel → Feature auf eigenem Branch → Pull Request → Merge → aufräumen“ hat Claude in meine Bootcamp-Regeln übernommen. Bei künftigen Aufgaben dieser Art gehen wir genauso vor.

### 3. Mein Tagebuch auf Miro

Alle Tagebuch-Einträge stehen jetzt auch als Spalten auf dem Miro-Board, damit man sie dort lesen kann, ohne GitHub zu öffnen.

### 4. Digitaler Mitarbeiter: Zwei Entscheidungen und eine zweite Gegenprüfung

- **010 Ergebnisdateien:** Feste Vorlagen dafür, wie die Agenten ihre Ergebnisse ablegen.
- Die zweite Gegenprüfung durch Codex fand 10 Befunde, alle mit mir entschieden. Zwei Fehler vom selben Tag fand erst die zweite KI.
- **MVP-Ziel:** Ich habe gemerkt, dass mein MVP kein Ende hatte. Jetzt ist es klar: Der erste Testfall läuft einmal durch die ganze Kette und wird geprüft.

### 5. Digitaler Mitarbeiter: Der erste Code

Nach einem Bauplan in Schritten ist abends der erste Code entstanden:

- Projektgerüst mit Tests
- Anschluss an das KI-Modell, mit Schutz für den Schlüssel
- Auftragsakte mit Protokoll, das jede nachträgliche Änderung verrät
- feste Liste, was ein Agent tun darf
- Kostenbremse je Auftrag und ein Not-Aus
- die **Sandbox** (der abgeschlossene Raum für den Bau-Agenten), samt einer Probe mit 27 Ausbruchsversuchen, die alle abgewehrt wurden
- automatische Prüfung der Ergebnisse und ein KI-Prüfer als zweite Stufe
- zum Schluss die **Gesamtkette** von der Freigabe bis zur Abnahme

Am Ende: 131 Tests grün und ein Probelauf bis „abgeschlossen“.

---

## Was habe ich gelernt?

- **Live gehen ist ein Merge:** Ist ein Projekt mit GitHub verbunden, stellt der Merge es online. Ich muss nichts mehr selbst hochladen.
- **Werte gehören an zwei Orte:** In die `.env` für meinen Mac und zu Vercel fürs Internet, dort für alle Umgebungen, sonst scheitert die Vorschau.
- **Build-Logs von unten lesen:** Die erste Zeile mit „Error“ nennt das Problem.
- **Ein Projekt braucht ein prüfbares Ende:** „Code geschrieben“ reicht nicht, „einmal durch die Kette gelaufen“ schon.
- **Erst der echte Durchlauf zeigt Lücken:** Ein Probelauf mit echter Sandbox scheiterte an einem fehlenden Zwischenspeicher. Die Tests mit Attrappen hatten das nicht gezeigt.
- **Stand gehört in eine Datei, nicht in den Chat:** Ein voller Chat kann jederzeit enden. Der nächste Handgriff steht deshalb im Bauplan.

---

## Welche Probleme hatte ich – und wie habe ich sie gelöst?

| Problem | Lösung |
|---|---|
| Der ZIP-Ordner hatte keine Verbindung zu GitHub. | Den Fork neu mit `git clone` geholt. |
| Ich habe `cp .env.example .env` im falschen Ordner eingegeben. | Erst mit `cd` in den Projektordner wechseln, dann kopieren. |
| Die Vorschau des Pull Requests brach ab: Adresse fehlt. | Die Variablen bei Vercel galten nur für Production. Preview ergänzt, neu gebaut. |
| Mein MVP hatte kein klares Ende. | MVP-Ziel als Nachtrag zur Entscheidung 001. |
| Die Sandbox konnte keine Excel-Datei speichern. | Eigener Zwischenspeicher in der Sandbox, danach Ausbruch-Probe wiederholt: alles dicht. |

---

## Rückblick auf sieben Tage

Sieben Einträge, sieben Pull Requests. Am Anfang war der Git-Ablauf neu für mich. Jetzt ist er Routine, und eine App geht mit einem Klick live. Am meisten gelernt habe ich dort, wo etwas nicht geklappt hat: beim Drucker, beim roten Build, beim fehlenden Zwischenspeicher.

---

## Was als Nächstes kommt

- Den ersten echten Lauf meiner Agenten mit dem richtigen KI-Modell.
- Das Tagebuch ist mit Tag 7 als Pflicht erfüllt.

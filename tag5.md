# Tag 5 – Donnerstag, 17.12.2026

## Fünf Entscheidungen, ein Bautagebuch – und eine Regel gegen KI-Meinungen

**Kurz gesagt:** Seit Tag 4 (umfasst den Mittwochnachmittag und -abend) hat mein Projekt „Digitaler Mitarbeiter“ sein Fundament bekommen: fünf feste Entscheidungen, Rollenbeschreibungen für die ersten drei Agenten und ein Bautagebuch. Zweimal habe ich dabei selbst einen Denkfehler im Plan entdeckt.

---

## Was habe ich gemacht?

### 1. Fünf Entscheidungen getroffen

Jede Entscheidung steht in einer eigenen Datei, mit Frage, Entscheidung und Begründung. Claude schreibt den Text, ich entscheide.

- **001 Erster Testfall:** Geplant war „Belege → Excel“. Mein Realitätscheck: Würde ein echter Kunde dafür ein eigenes Programm wollen? Nein, dafür gibt es fertige Software. Stattdessen testen wir ein **Lücken-Szenario**: eine Aufgabe, die keine Standardsoftware abdeckt.
- **002 Stern-Architektur:** Die Agenten reden nie direkt miteinander, sondern nur über eine zentrale Steuerung aus normalem Programmcode. Eine Zweitmeinung von Codex hat vier echte Lücken im Entwurf aufgedeckt.
- **003 Zuschauen und Kommunikation:** Ich kann jedem Agenten bei der Arbeit zusehen, spreche aber nur mit einem: dem Plattform-Manager. Die Idee eines Gruppenchats mit allen Agenten habe ich geprüft und verworfen.
- **004 Sicherheitsgrundsätze:** Neun harte Regeln für alle Agenten, „wie im Arbeitsvertrag“. Grundidee: Wir verlassen uns nicht darauf, dass sich Agenten richtig verhalten, sondern bauen so, dass falsches Verhalten gar nicht erst möglich ist.
- **005 Meldestelle:** Meine eigene Idee. Agenten dürfen melden, wenn eine Regel sie behindert oder sie einen Verbesserungsvorschlag haben, ohne dass daraus ein Schlupfloch wird.

### 2. Agentenkarten

Für die ersten drei Agenten (Plattform-Manager, Bau-Agent, Prüfer) gibt es jetzt je eine Karte: Was darf er, was darf er nicht, wann braucht er eine Freigabe, mit wem spricht er.

### 3. Erst bauen, dann Interview

Als Nächstes war ein Interview-Ablauf geplant. Ich habe gefragt: Ist ein Interview sinnvoll, wenn ich als Testkunde das Ergebnis schon kenne? Nein. Deshalb gibt es jetzt zuerst eine **Vorlage für Bauaufträge** und den ersten Bauauftrag, von Hand geschrieben. Das Interview kommt später.

### 4. Ein Bautagebuch fürs Projekt

Neben diesem Lerntagebuch hat das Projekt jetzt ein eigenes **Bautagebuch**. Jeder Arbeitsblock bekommt einen Eintrag: Anlass, Ergebnis, und wenn nötig **Kehrtwende** (was verworfen wurde und warum) und **Lehre** (was wir in der Zusammenarbeit lernen). Einträge werden nie gelöscht.

### 5. Eine Regel gegen Verzerrung durch KI-Meinungen

Ich habe mich gefragt, ob die vielen ungefragten Empfehlungen in den Codex-Recherchen mein Bild verzerren. Gezählt: In einer einzigen Recherche standen 231 Stellen mit Meinung. Neue Regeln:
- Codex sammelt seine Einschätzungen am Ende, getrennt von den Fakten.
- Eine Entscheidung darf nie allein auf einer KI-Meinung beruhen.

### 6. Gedächtnis aufgeräumt

Ich wollte wissen, ob unser Regelwerk zu aufwendig wird. Ergebnis der Messung: Die Notizen für Claude hatten sich gedoppelt und wuchsen immer weiter. Jetzt sind es 12 statt 19 Notizen und rund 40 % weniger Text. Gelöscht wurde nichts, Altes liegt im Archiv. Neue Regel: **ein Ort je Information.**

### 7. Drei neue Recherchen

Die letzten drei Grundlagen-Recherchen sind da und im Wegweiser eingetragen: Rechte und Zuverlässigkeit im Agentennetzwerk, Kontrollprinzipien für Agentensysteme und ein Coding-Agent mit kleinem, lokalem KI-Modell.

---

## Was habe ich gelernt?

- **Realitätscheck schlägt Planung:** Die Frage „Würde ein echter Kunde das wollen?“ hat den ersten Testfall gekippt, zu Recht.
- **Eine Zweitmeinung findet echte Lücken:** Eine zweite KI hat Schwachstellen gesehen, die der ersten nicht aufgefallen waren.
- **KI-Ergebnisse auch auf ihre Form prüfen:** Nicht nur „stimmt das?“, sondern auch „wo ist das eine Meinung, die sich als Fakt tarnt?“.
- **Notizen ersetzen, nicht stapeln:** Sonst wird jede Übergabe-Notiz zum zweiten Tagebuch.
- **Sicherheit baut man ein:** Regeln im Code sind verlässlicher als Bitten im Text.
- **Ich darf Pläne hinterfragen:** Zweimal habe ich einen Planfehler gefunden, den die KI nicht gesehen hatte.

---

## Welche Probleme hatte ich – und wie habe ich sie gelöst?

| Problem | Lösung |
|---|---|
| Der erste Testfall war zu leicht und am Markt vorbei. | Realitätscheck, neuer Testfall als Lücken-Szenario. |
| Ein Interview hätte nichts gebracht, weil ich das Ergebnis schon kannte. | Reihenfolge gedreht: erst bauen, dann Interview. |
| Eine Antwort von Claude mit Tabelle und vielen Varianten war mir zu schwammig. | Neue Absprache: eine klare Empfehlung statt vieler Möglichkeiten. |
| Zu viele Meinungen in den Recherchen. | Meinungen ans Ende, Entscheidungen nie allein auf KI-Meinung. |
| Die Notizen für Claude wurden immer länger. | Aufgeräumt, archiviert und die Regel „ein Ort je Information“. |
| Später nicht mehr nachvollziehbar, warum etwas so entschieden wurde. | Bautagebuch mit Kehrtwenden und Lehren. |

---

## Was als Nächstes kommt

- Den ersten Bauauftrag an den Bau-Agenten geben.
- Tag 6 im Tagebuch.

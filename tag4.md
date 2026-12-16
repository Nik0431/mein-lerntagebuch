# Tag 4 – Mittwoch, 16.12.2026

## Vom Recherchieren zum Bauen – und ein Spickzettel fürs Terminal

**Kurz gesagt:** Seit Tag 3 (umfasst den Dienstagabend und heute) ist die Recherche für meinen „Digitalen Mitarbeiter“ abgeschlossen. Es gibt erste Testdaten und die ersten Entscheidungsentwürfe für die Plattform. Daneben habe ich zwei Bootcamp-Aufgaben erledigt, einen Spickzettel fürs Terminal gebaut und meine Regeln für Claude mit technischen Sicherungen ergänzt.

---

## Was habe ich gemacht?

### 1. Recherche abgeschlossen, Wissen sortiert

- Alle **16 Codex-Recherchen** sind fertig und von Claude geprüft (Links erreichbar, wichtige Aussagen an der Quelle bestätigt).
- Statt die Recherchen umzuschreiben, gibt es jetzt einen **Wegweiser**: eine Inhaltsübersicht, die zu jedem Thema auf die passende Datei und den passenden Abschnitt zeigt. So findet Claude alles schnell und mit wenig Token.
- **Zwei getrennte Git-Repos:** eins für das Wissen, eins für den Code. Code gehört in einen eigenen Ordner.

### 2. Eine erfundene Kanzlei als Testkunde

- Codex hat nach Claudes Anleitung **Testdaten einer fiktiven Kanzlei** erzeugt: 31 Belege in vielen Layouts, ein Kontoauszug und eine absichtlich chaotische Ablage.
- In der Ablage stecken **Fallen**: eine gefälschte Bankverbindung, eine versteckte Anweisung in weißer Schrift (ein Angriff auf KI-Agenten), Rechenfehler, ein Storno und private Dateien.
- Dazu gibt es eine Lösungsdatei. Damit kann ich später messen, ob meine Agenten die Fallen erkennen.
- Die ersten zwei **Entscheidungsentwürfe** sind geschrieben: der erste Testfall (Belege → Excel) und die „Stern“-Architektur, bei der Agenten nie direkt miteinander reden, sondern nur über eine zentrale Steuerung.

### 3. Hausaufgaben M1-3 und M1-4

- **M1-3:** die fünf riskantesten Annahmen meiner Idee benannt, daraus offene Interviewfragen gemacht und ein UX-Design-Briefing geschrieben.
- **M1-4:** meinen klickbaren Prototyp aufs Board gebracht. Er zeigt einer Kanzlei in drei Schritten, dass ihre Programme bleiben dürfen und welche Lösung zu ihrem größten Ärgernis passt.

### 4. Ein Cheat Sheet: Terminal lesen und Code prüfen

- Aus allen Bootcamp-Präsentationen hat Claude die Terminal-Befehle in **Gruppen** gesammelt, jeweils mit einer Erklärung daneben: harmlos, hinschauen oder Stopp.
- Dazu eine Seite mit den **wichtigsten Prüfpunkten für Code** (zum Beispiel Schlüssel nie im Browser, Eingaben auf dem Server prüfen).
- Das Cheat Sheet teile ich mit den anderen im Bootcamp.

### 5. Aus Regeln werden Sicherungen

- Bisher standen meine Regeln nur als Text in der Anleitung für Claude. Für gefährliche Befehle (Löschen, Force-Push, Prüfungen überspringen) gibt es jetzt **technische Rückfrage-Regeln**: Die App fragt mich vorher immer.
- Die neue Präsentation **M1-4** war nur als Bild-PDF da. Claude hat sie per Texterkennung lesbar gemacht und die neuen Regeln in meinen Bootcamp-Skill übernommen.
- Nuance hat eine eigene Projekt-Anleitung bekommen.

### 6. Chat-Umzug mit Übergabe

Mein Projekt-Chat lief im falschen Ordner. Ich habe einen neuen Chat im Projektordner gestartet. Vorher hat der alte Chat eine gründliche **Übergabe-Notiz** ins Gedächtnis geschrieben, und ich habe sie prüfen lassen.

---

## Was habe ich gelernt?

- **Lesen statt tippen:** Ich muss die Terminal-Befehle nicht selbst tippen, aber verstehen, was dort passiert. Merksatz: *Claude fliegt, das Terminal zeigt, du entscheidest.*
- **Regel oder Schloss:** Eine Regel in der Anleitung ist eine Bitte, an die sich Claude hält. Eine Regel in den Einstellungen setzt die App technisch durch.
- **Die Ebenen von Claude Code:** Globale Anleitung (immer), Einstellungen (technisch erzwungen), Skills (bei Bedarf) und Projekt-Anleitung (nur im Projektordner).
- **Ein Chat gehört zu einem Ordner:** Er lädt nur die Regeln und das Gedächtnis dieses Ordners und lässt sich nicht verschieben.
- **Übergabe statt Komprimierung:** Die automatische Komprimierung hilft nur im selben Chat. Eine Übergabe-Notiz ist wie ein Protokoll beim Schichtwechsel: Ich bestimme, was drinsteht, und jeder neue Chat kann sie lesen.
- **Testdaten mit Fallen** machen messbar, ob eine KI wirklich aufpasst.

---

## Welche Probleme hatte ich – und wie habe ich sie gelöst?

| Problem | Lösung |
|---|---|
| Frust: Warum lernen wir das Terminal, wenn Claude alles tippt? | Klar geworden: Es geht ums Lesen und Entscheiden. Daraus ist das Cheat Sheet entstanden. |
| Die erste Fassung des Cheat Sheets war zu eng und schwer lesbar. | Neues Layout als Tabelle: Befehl links, Erklärung rechts, Stopp-Befehle rot. |
| Meine Regeln waren nur Bitten an Claude. | Rückfrage-Regeln in den Einstellungen für alle gefährlichen Befehle. |
| Die neue Präsentation war ein PDF aus Bildern, ohne lesbaren Text. | Texterkennung auf dem Mac, danach eine kurze Zusammenfassung als Markdown-Datei. |
| Der Projekt-Chat kannte die Regeln und Notizen des Projekts nicht. | Neuer Chat im Projektordner, Übergabe-Notiz vorher geschrieben und geprüft. |
| Viele Recherchen, schwer zu überblicken. | Ein Wegweiser als Inhaltsverzeichnis statt alles umzuschreiben. |

---

## Was als Nächstes kommt

- Die Entscheidungsentwürfe prüfen und freigeben.
- Den Ablauf für das Kundeninterview bauen.
- Tag 5 im Tagebuch.

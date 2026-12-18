# Tag 6 – Freitag, 18.12.2026

## Gute Chefs für Agenten, eine Sandbox – und eine Gegenprüfung vor dem ersten Code

**Kurz gesagt:** Seit Tag 5 (umfasst den Donnerstag und den Freitagmorgen) hat mein Projekt „Digitaler Mitarbeiter“ vier neue Entscheidungen bekommen, von der Frage „Wie behandle ich meine Agenten?“ bis zur Frage „In welchem abgeschlossenen Raum arbeiten sie?“. Bevor die erste Zeile Code entsteht, hat eine zweite KI alle neun Entscheidungen gegengeprüft. Nebenbei habe ich im Bootcamp ein Projekt geforkt und mit Vercel verbunden.

---

## Was habe ich gemacht?

### 1. Wie ein guter Chef: „Offene Tür“ und gute Arbeitsbedingungen

Meine Idee: Die Haltung eines guten Chefs gilt auch für Agenten.
- Die „Meldestelle“ heißt jetzt **„Offene Tür“**. Agenten dürfen ohne Erwartung sagen, wenn etwas hakt. Ich lese die Meldungen gesammelt und antworte der Rolle durch Taten oder mit einer kurzen Rückmeldung in eigenen Worten.
- **006 Gute Arbeitsbedingungen:** sieben Grundsätze, zum Beispiel freundlicher Umgangston, gutes Werkzeug, „Nicht-Können ist in Ordnung“, Feierabend und Rückschau.
- Ein **Einsatzzähler** zeigt jedem Agenten, wie oft seine Rolle im Einsatz war und wie viele Hinweise umgesetzt wurden. So weiß er, dass er Teil des Ganzen ist.

### 2. Eine Sandbox für den Bau-Agenten (007)

Der Bau-Agent soll Code schreiben und ausführen, aber nicht an meinen Mac herankommen. Dafür bekommt er eine **Sandbox**: einen abgeschlossenen Raum auf meinem Rechner, gebaut mit dem Werkzeug **Podman**. Dazu gehören zwei Wände, vier Sicherungen und eine Probe, ob die Wände halten. In die Sandbox kommt nur Code, keine meiner Dateien.

### 3. Bau-Agent und Paketliste (008, 009)

- **008:** Der Bau-Agent läuft über ein eigenes Konto mit fünf Kostenbremsen. Das Gerüst drumherum (die „Harness“) bauen wir selbst.
- **009 Paketliste:** Festgelegt ist, welche Werkzeuge in der Sandbox liegen dürfen, mit festen Versionen.

### 4. Frischecheck vor jeder Entscheidung

Vor jeder Festlegung prüfen wir, ob unser Wissen noch aktuell ist. Das hat sich sofort gelohnt: Die geplante Python-Version gibt es für den Mac nicht mehr als Installer, und ein wichtiges Paket hatte am selben Tag ein Update bekommen.

### 5. Gegenprüfung durch eine zweite KI

Vor dem ersten Code habe ich alle neun Entscheidungen unabhängig von Codex gegenprüfen lassen, nach dem Vier-Augen-Prinzip. Ergebnis: 15 Befunde, alle entschieden und eingearbeitet, zum Beispiel ein Not-Aus und feste Kostengrenzen. Codex fand dabei auch Fehler, die Claude selbst gemacht hatte.

### 6. Vorbereitung für den ersten Code (Freitagmorgen)

Die Werkzeuge sind installiert und geprüft. Nachgewiesen ist, dass die Sandbox keinen Zugriff auf meine Ordner hat. Neu ist eine **Prüfliste mit 12 Meilensteinen**, die ich freigegeben habe.

### 7. Bootcamp: Fork & Deploy mit Vercel

Im Bootcamp-Workshop habe ich das Kurs-Repo unter meinen Namen **geforkt** (eine eigene Kopie auf GitHub) und mit **Vercel** verbunden (der Dienst, der Webseiten baut und online stellt). Dabei habe ich gelernt, dass zwei Dinge getrennt sind:
- die Anmeldung bei Vercel über GitHub
- die Erlaubnis, die Repos zu sehen

Die Erlaubnis habe ich nur für dieses eine Repo erteilt. Der erste Build ist absichtlich abgebrochen, weil eine Einstellung fehlt. Die kommt in der Abendsession.

---

## Was habe ich gelernt?

- **Belohnung kann schaden:** Wer Agenten für Erfolg belohnt, bekommt vorgetäuschten Erfolg („Reward Hacking“). Deshalb gibt es keine Prämien und keinen Erfolgszähler.
- **Bekannte Begriffe statt eigener Bilder:** „Sandbox“ habe ich sofort verstanden, die „Wände 0–5“ nicht.
- **Frisch prüfen am Entscheidungstag:** Wissen veraltet schnell, auch über Nacht.
- **Vier Augen vor dem Bau:** Eine zweite KI findet Fehler, die der ersten nicht auffallen.
- **Wenig Rechte vergeben:** Vercel sieht nur das Repo, das es braucht.
- **Ein roter Fehler kann gewollt sein:** Bei einem Build-Log ans Ende springen und die erste Zeile mit „Error“ lesen.

---

## Welche Probleme hatte ich – und wie habe ich sie gelöst?

| Problem | Lösung |
|---|---|
| Ich habe die nummerierten „Wände“ als Schichten missverstanden. | Umbenannt in „Sandbox“ und als verschachtelte Grenzen mit Bild erklärt. |
| Eine Werkzeugliste stammte nur aus dem Wissen der KI. | Breite Suche. Dabei tauchte Podman auf, das vorher in keiner Recherche stand. |
| Die geplante Python-Version gibt es für den Mac nicht mehr. | Frischecheck gefunden, auf die neuere Version gewechselt. |
| Eigene Fehler in den Entscheidungen. | Gegenprüfung durch Codex, 15 Befunde eingearbeitet. |
| Vercel zeigte mein Repo nicht an. | Die Vercel-App auf GitHub installiert, nur für das eine Repo. |

---

## Was als Nächstes kommt

- Den ersten Code-Lauf des Bau-Agenten in der Sandbox.
- Abendsession: Einstellungen in Vercel eintragen und das Projekt live bauen.
- Tag 7 im Tagebuch – der letzte Pflichttag.

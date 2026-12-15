# Tag 3 – Dienstag, 15.12.2026

## Recherche mit System, Skills verstehen – und ein Blick auf meine Schlüssel

**Kurz gesagt:** Seit Tag 2 (umfasst Montag und heute) habe ich die Recherche für mein Projekt „Digitaler Mitarbeiter“ auf ein festes System umgestellt, mich mit **Skills** in Claude Code beschäftigt und das Bootcamp-Framework **BMAD** vorbereitet. Außerdem habe ich gelernt, wie man eine offene Frage einfach selbst testet, statt zu raten.

---

## Was habe ich gemacht?

### 1. Ein Rechercheplan statt Einzelaufträgen

- Claude hat das ganze Projekt durchgesehen und **15 Recherchebereiche** in drei Prioritätsstufen vorgeschlagen. Den Plan haben wir als Datei im Recherche-Ordner abgelegt.
- Einen Bereich habe ich ergänzt und hochgestuft: **Wartung, Betrieb und Updates** – wer kümmert sich später darum, dass alles läuft?
- Dann zwei getrennte Listen: **Was jetzt sinnvoll ist** zu recherchieren – und **was wir erst beachten müssen, wenn wir an den Punkt kommen**.

### 2. 16 fertige Aufträge für Codex

- Aus dem Plan sind **16 Recherche-Aufträge** für Codex entstanden, jeweils mit Arbeitsregeln, Projektkontext und Anleitung – abgelegt in einem eigenen Ordner.
- Wichtige Grundsatzentscheidung dabei: Branchen-Besonderheiten sind die **höchste Stufe** obendrauf, nicht der Standard für alle.
- Drei Aufträge sind schon gelaufen und von Claude geprüft: alle Links erreichbar (200, 101 und 106 Stück), wichtige Aussagen direkt an der Quelle bestätigt.
- Idee für später: das ganze Wissen in **Obsidian** (eine Notiz-App mit verlinkten Markdown-Dateien) übersichtlich machen.

### 3. Regeln aufgeräumt

Meine globale Anleitung für Claude und der Bootcamp-Skill haben sich an einer Stelle widersprochen (der allererste Commit eines bestehenden Projekts). Das ist jetzt angeglichen.

### 4. BMAD vorbereitet – und getestet, wo Skills wirken

- **BMAD** ist ein Framework mit festen Rollen (Analyst, Produktmanager, Architekt, Entwickler), das ich für Nuance und den Digitalen Mitarbeiter nutzen möchte. Es kommt inzwischen als **Skills** für Claude Code.
- Offene Frage: Wenn ich es im Überordner installiere – sehen Chats in den Projekt-Unterordnern es dann auch?
- Statt zu raten, haben wir es **getestet**: einen Probe-Skill in einen Elternordner gelegt und je eine Claude-Sitzung im Elternordner und im Unterordner gestartet. Ergebnis: **Beide sehen den Skill.**
- Installiert ist BMAD noch nicht – erst will ich entscheiden, wo genau.

### 5. Wo liegt eigentlich mein API-Schlüssel?

Ich habe mich gefragt, wo in GitHub mein Schlüssel für Nuance liegt. Antwort: **gar nicht – und das ist richtig so.** Geprüft:

- Im Repo liegt nur `.env.example` (die Vorlage ohne echten Wert).
- Der echte Schlüssel liegt nur lokal in `.env.local` – und die ist per `.gitignore` gesperrt.
- In der gesamten Git-Geschichte gibt es keinen Treffer für ein Schlüssel-Muster.
- Für die Online-Version liegt der Schlüssel als Secret bei Vercel.

---

## Was habe ich gelernt?

- **Erst planen, dann recherchieren:** Ein Rechercheplan mit Prioritäten verhindert, dass man sich verzettelt. Zwei Listen („jetzt“ und „später beachten“) machen den Kopf frei.
- **Gute Aufträge für eine KI sind eigenständig:** Codex kennt meinen Kontext nicht. Jeder Auftrag braucht deshalb Regeln, Hintergrund und ein klares Ziel.
- **Skills** sind Bausteine mit Anleitungen, die Claude bei Bedarf lädt. Skills in einem Ordner gelten auch für alle Unterordner.
- **Testen statt raten:** Bei einer unsicheren technischen Frage ist ein kleiner Test oft schneller und sicherer als eine Vermutung.
- **Schlüssel gehören nie zu GitHub:** `.env` bleibt lokal, ins Repo kommt nur die Vorlage `.env.example`, online kommt der Schlüssel in den Secret Manager der Plattform.
- **Nutzungslimits gibt es auch pro Woche:** Ein Chat blieb mitten in der Frage stehen, bis das Wochenlimit zurückgesetzt war.

---

## Welche Probleme hatte ich – und wie habe ich sie gelöst?

| Problem | Lösung |
|---|---|
| Zu viele Recherche-Ideen, kein Überblick. | Rechercheplan mit 15 Bereichen und Prioritäten, dazu zwei Listen „jetzt“ und „später“. |
| Die Auftragsnamen (K1, G1 …) haben mich verwirrt – was kopiere ich jetzt in Codex? | Claude gibt mir pro Schritt genau den einen Text, den ich kopieren und einfügen kann. |
| Widerspruch zwischen meiner globalen Anleitung und dem Bootcamp-Skill. | Beide Dateien angeglichen, sodass sie dasselbe sagen. |
| Unklar, ob BMAD im Überordner auch in den Projekten wirkt. | Mit einem Probe-Skill getestet: Ja, Unterordner sehen ihn. |
| Ich wusste nicht, wo mein API-Schlüssel liegt – und ob er auf GitHub gelandet ist. | Geprüft: nicht auf GitHub, nur lokal (ignoriert) und als Secret bei Vercel. |
| Ein Chat brach wegen des Wochenlimits ab. | Abgewartet, bis das Limit zurückgesetzt war – und wichtige Fragen in einem anderen Chat weitergeführt. |

---

## Was als Nächstes kommt

- Entscheiden, wo BMAD installiert wird, und es einrichten.
- Die restlichen Codex-Aufträge laufen lassen und prüfen.
- Tag 4 im Tagebuch.

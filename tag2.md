# Tag 2 – Sonntag, 13.12.2026

## Zwei KIs im Team, ein Recherche-Nachschlagewerk – und ein Drucker, der wieder druckt

**Kurz gesagt:** Heute ging es weniger um Code und mehr ums **Arbeiten mit KI-Werkzeugen**: Ich habe zwei KIs (Codex und Claude) zusammenarbeiten lassen, ein großes Recherche-Nachschlagewerk aufgebaut, einen 71-seitigen PDF-Report erstellen lassen – und nebenbei ein echtes Technikproblem gelöst. (Umfasst auch den Abend von Tag 1.)

---

## Was habe ich gemacht?

### 1. Lerntagebuch eingerichtet (Abend von Tag 1)

- Dieses Repo angelegt: README, `.gitignore`, Tag 1 auf einem eigenen Branch, Pull Request, selbst gemergt.
- Link zum Repo auf dem Miro-Board der Aufgabe eingetragen.
- Eine **geplante Aufgabe** in der Claude-App angelegt: Sie erinnert mich bis Tag 7 jeden Abend um 19 Uhr an den nächsten Eintrag.

### 2. Zwei KIs als Team: Codex recherchiert, Claude prüft

Für mein Projekt „Digitaler Mitarbeiter“ brauchte ich eine gründliche Rechtsrecherche (Datenschutz, KI-Verordnung, Branchenregeln).

- **Codex** (ein anderes KI-Werkzeug) hat die Fleißarbeit gemacht und die Ergebnisse als Markdown-Dateien in einen gemeinsamen Ordner geschrieben.
- **Claude** hat jede Lieferung gelesen und geprüft: Stichproben der Quellen (178 von 182 Links erreichbar), Rechnungen nachgerechnet, Lücken gesucht.
- Aus den Lücken hat Claude **Ergänzungsaufträge** für Codex geschrieben – so ging es mehrere Runden hin und her.
- Drei Beispiel-Branchen habe ich zusätzlich durchgespielt, um zu sehen, welche Regeln dort noch dazukommen.

### 3. Ein Nachschlagewerk statt Datei-Chaos

Statt die Codex-Dateien einfach liegen zu lassen, haben wir sie zu einem **Nachschlagewerk** zusammengeführt: 15 Kapitel von „Datenschutz-Grundlagen“ bis „Zeitleiste und Fristen“, plus eine Ideenliste. Neue Fragen schlägt Claude zuerst dort nach.

### 4. Server für lokale KI verglichen

Frage: Kann eine KI auch komplett auf eigener Hardware laufen statt in der Cloud?

- Ein günstiger VPS (gemieteter virtueller Server) ohne Grafikkarte reicht dafür nicht.
- Eigene Hardware: ein komfortabler Mac Studio kostet rund 4.100 €.
- Zur Miete: GPU-Server in der EU ab ca. 184–214 € netto im Monat (Preise teils aus Pressemitteilungen).

### 5. Großer Recherche-Report als PDF

Einen umfangreichen Recherche-Auftrag (Marken- und Trendrecherche aus der Mode) hat Claude mit mehreren Recherche-Helfern parallel abgearbeitet. Ergebnis: ein **PDF-Report mit 71 Seiten**, 14 Kapiteln und 278 klickbaren Quellen – dazu eine **5-seitige Zusammenfassung** mit den Key Takeaways.

### 6. Miro-Flowchart

Für eine Wochenendplanung hat Claude mir einen Flowchart direkt auf ein Miro-Board gezeichnet – 11 Schritte mit zwei Ja/Nein-Fragen. Danach umgestaltet: andere Schrift, Grün und Rosa.

### 7. Ordnung in meinen Projekten

Entschieden: Hausaufgaben und dieses Tagebuch laufen im Überordner. Meine drei echten Projekte – Nuance, Digitaler Mitarbeiter und die Jagd-App – bleiben sauber getrennt, jedes mit eigenem Ordner, eigenem Gedächtnis und eigenen Chats.

---

## Was habe ich gelernt?

- **KI prüft KI:** Eine KI kann viel Fleißarbeit liefern, aber nicht alles stimmt. Codex hatte eigene Empfehlungen manchmal als „belegt“ markiert. Deshalb: immer eine zweite Prüfung mit Stichproben.
- **Gemeinsamer Ordner als Schnittstelle:** Zwei Werkzeuge, die sich nicht kennen, können trotzdem zusammenarbeiten – über Dateien in einem gemeinsamen Ordner. Wichtig: Codex kennt den Kontext nicht, also muss jeder Auftrag für sich allein verständlich sein.
- **Nutzungslimits einplanen:** Sowohl Codex als auch Claude haben Limits. Große Aufträge liefen deshalb in Etappen weiter, nachdem das Limit zurückgesetzt war.
- **Datenschutz-Einstellungen hängen am Konto:** In einem Organisations-Konto entscheidet der Admin, nicht ich, ob Daten fürs Training genutzt werden dürfen.
- **Lokale KI braucht eine Grafikkarte (GPU):** Ein normaler Server reicht nicht – das ist eine Kostenfrage: einmal Hardware kaufen oder monatlich mieten.
- **Fehler eingrenzen statt raten:** Beim Drucker lag es nicht am WLAN, sondern am Treiber. Schritt für Schritt prüfen, was funktioniert und was nicht, findet die Ursache.

---

## Welche Probleme hatte ich – und wie habe ich sie gelöst?

| Problem | Lösung |
|---|---|
| Mein Mac konnte seit Langem nicht drucken, das iPad schon (4–5 Stunden erfolglos probiert). | Ursache gesucht: Das iPad druckte direkt über das eigene WLAN des Druckers, der Drucker war gar nicht im Heim-WLAN. |
| Der Versuch, den Drucker per WPS-Taste zu koppeln, hat mein WLAN lahmgelegt. | Router neu gestartet, dann den Drucker über seine Einrichtungsseite „Heimnetz einrichten“ ins Heim-WLAN gebracht. |
| Auch im WLAN hingen die Druckaufträge. | Der Epson-Treiber selbst war das Problem. Lösung: ein neuer Drucker-Eintrag mit Apples **AirPrint** – funktioniert. Die alten Einträge habe ich danach aufgeräumt. |
| Die Codex-Recherche war gut, aber unvollständig und teilweise zu sicher formuliert. | Claude hat geprüft, Lücken benannt und gezielte Ergänzungsaufträge geschrieben. |
| Viele einzelne Recherche-Dateien, schwer zu überblicken. | Zusammengeführt zu einem Nachschlagewerk mit Inhaltsverzeichnis. |
| Der Flowchart war auf dem Miro-Board „nicht da“. | Board neu geladen – er lag in der Mitte des Boards. |
| Ich war verwirrt, wo welches Wissen liegt (Chats, Gedächtnis, Ordner). | Geklärt: Grundregeln gelten überall, Projektwissen liegt im jeweiligen Projektordner, der Chatverlauf nur im Chat. |

---

## Was als Nächstes kommt

- Den Ergänzungsauftrag an Codex schicken und das Ergebnis prüfen.
- Am Nuance-Projekt weiterarbeiten.
- Tag 3 im Tagebuch.

# Tag 1 – Samstag, 12.12.2026

## Nuance bekommt „Teile finden“ – und mein erster kompletter Git-Ablauf

**Projekt:** Nuance – meine Web-App für Mode-Inspiration. Man fotografiert einen Look, und Nuance zeigt die Farbpalette, die Merkmale und Tags in Mode-Fachsprache und sammelt alles auf eigenen Moodboards. Gebaut mit Next.js, online über Vercel, die KI-Analyse macht Claude Haiku. Programmiert habe ich zusammen mit Claude Code als „Pair-Programmer“.

**Kurz gesagt:** Heute habe ich eine neue Funktion von der Recherche bis online durchgezogen – und dabei zum ersten Mal den ganzen Git-Weg gemacht: Branch → Commits → Sicherheits-Check → Push → Pull Request → Merge → online.

---

## Was habe ich heute gemacht?

### 1. Recherche: Wie hilft Nuance, die Teile eines Looks zu finden?

Ich wollte, dass man aus einem Foto direkt zu ähnlichen Kleidungsstücken kommt. Verglichen habe ich drei Ideen mit Aufwand, Kosten und rechtlichen Grenzen. Meine Bedingung: **Es muss zu 100 % legal sein.**

- **Suchlinks** zu Vinted, Kleinanzeigen und eBay: Nuance öffnet die Suche beim Anbieter, die Ergebnisse sieht man dort. Legal und kostenlos.
- **Top-3-Ergebnisse direkt in Nuance anzeigen:** Das wäre automatisches Auslesen fremder Seiten (Scraping). Das verbieten die Regeln von Vinted und Kleinanzeigen – also nein.
- Nur eBay hat eine offizielle Such-Schnittstelle (API).

**Entscheidung:** Suchlinks. Die Treffer ganz oben beim Anbieter sind faktisch die Top-Treffer.

### 2. Neue Funktion „Teile finden“

- Die KI (Haiku) nennt jetzt zu jedem Look die einzelnen Kleidungsstücke, jeweils mit einem passenden Suchbegriff.
- Pro Teil gibt es einen Knopf **„Gebraucht bei Vinted ↗“**, der die Vinted-Suche öffnet.
- Getestet mit vier eigenen Testfotos: 13 Teile erkannt, etwa 10 davon passend. Schwächen gab es bei der Art des Teils (z. B. „Trenchcoat“ statt „Mantel“, ein Overall wurde in zwei Teile zerlegt).
- Das erste Teil ist automatisch ausgewählt, damit klar ist, dass man die Teile antippen kann.

### 3. Auch neue Kleidung finden: s.Oliver und comma

- Ich habe prüfen lassen, ob s.Oliver eine offene Schnittstelle hat: nein. Legal sind nur Suchlinks zum Antippen oder ein offizieller Produkt-Feed über ein Partnerprogramm (mit Bewerbung).
- Geprüft wurden alle sieben Marken der s.Oliver Group und zusätzlich Closed. Ergebnis: Eine **automatische** Vorab-Suche ist nirgends erlaubt, ein Suchlink für Menschen schon.
- Eingebaut: unter „Gebraucht bei Vinted“ der Bereich **„Neu bei“** mit s.Oliver und comma. Closed habe ich wieder herausgenommen.

### 4. Ein Schalter statt zwei Versionen

Ich brauche s.Oliver und comma nur für eine Vorführung. Die normale Version soll nur Vinted zeigen. Statt zwei getrennte App-Versionen zu pflegen (Gefahr von Merge-Konflikten), gibt es jetzt einen **Schalter „Auch neu suchen“**:

- Anfangs aus, beim Antippen erscheinen s.Oliver und comma, die Einstellung bleibt gespeichert.
- Die ganze Funktion ist ein eigener Baustein (`lib/neu-suchen.ts`) und lässt sich mit **einer Zeile** in `lib/suchlinks.ts` komplett abschalten.

### 5. Kleinere Verbesserungen

- **Damen/Herren-Filter:** Die Shop-Links suchen passend zur Abteilung des Looks (Women, Men oder Unisex).
- **6 statt 10 Tags:** weniger, aber treffender – auch bei alten Looks.
- Größere Shop-Knöpfe, feine Linienpfeile statt Emoji, der Schalter rutscht jetzt sauber von links nach rechts.

### 6. Testen auf dem iPhone im WLAN

Die Testversion läuft auf meinem Mac (`npm run dev`). Im selben WLAN kann ich sie über die Adresse des Macs auch auf dem iPhone öffnen – so habe ich den Wechsel zwischen Nuance und den Shops echt ausprobiert, bevor irgendetwas online ging.

### 7. Der komplette Git-Ablauf

| Schritt | Was passiert ist |
|---|---|
| Branch | Alle Arbeit lief auf dem Branch `agent/vinted-suche`, `main` blieb unberührt. |
| Anschauen | Jede Änderung habe ich zuerst in der laufenden App angesehen. |
| Commits | 9 kleine Commits mit `feat:` / `fix:`, je eine Idee pro Commit. |
| Sicherheits-Check | Vor jedem Push: keine `.env`-Datei, keine Schlüssel im Code – alles grün. |
| Push | Den Branch zu GitHub hochgeladen, ohne zu mergen. |
| Pull Request | PR #1: `agent/vinted-suche` → `main`. |
| Merge | Selbst auf GitHub gemergt. |
| Zurück | `git switch main` und `git pull` – Mac und GitHub sind gleich. |
| Online | `npx vercel --prod` – die neue Version ist live. |

Die Commits des Tages:

```text
6d56c7f feat: Haiku nennt die Teile eines Looks mit Vinted-Suchbegriff
c534688 feat: Teile finden – Suchlink zu Vinted pro Kleidungsstück
f0ffd54 feat: erstes Teil in „Teile finden“ vorausgewählt
0757855 feat: Shop-Knöpfe für s.Oliver und comma
d38e204 feat: 6 statt 10 Tags
8ce6abd feat: Shop-Links filtern nach Damen oder Herren
c513e49 fix: iPhone im WLAN kann die Testversion bedienen
8e31a3d feat: Schalter „Auch neu suchen“ für s.Oliver und comma
412ff63 fix: Pfeile in „Teile finden“ als feine Linie statt Emoji
8fad317 Merge pull request #1 from Nik0431/agent/vinted-suche
```

---

## Was habe ich gelernt?

- **Suchlink vs. Scraping:** Ein Suchlink öffnet nur die Suche beim Anbieter – das ist erlaubt. Ergebnisse automatisch in die eigene App zu holen, ist Scraping und bei den meisten Shops verboten. Vorher die Regeln prüfen!
- **Pull Request ≠ `git pull`:** `git pull` holt Änderungen von GitHub auf den Mac. Ein Pull Request ist ein Antrag auf GitHub, einen Branch in `main` zu übernehmen – mit Übersicht, was sich ändert.
- **Push heißt nicht Merge:** Ein gepushter Branch liegt auf GitHub, `main` bleibt unverändert, bis ich merge. Ich kann auf dem Branch einfach weiterarbeiten.
- **Meine feste Reihenfolge:** anschauen → committen → Pull Request → ich merge → zurück auf `main` → erst dann online.
- **Warum erst mergen, dann online:** `npx vercel --prod` lädt hoch, was gerade auf dem Mac liegt – egal auf welchem Branch. Wer vorher online stellt, bringt ungeprüfte Arbeit live.
- **Ein Schalter ist oft besser als zwei Versionen:** ein Code, eine Wahrheit, keine Merge-Konflikte.
- **Testen im WLAN:** Die Testversion auf dem Mac ist auch vom iPhone erreichbar – aber Next.js erlaubt das erst nach einer Freigabe.

---

## Welche Probleme hatte ich – und wie habe ich sie gelöst?

| Problem | Lösung |
|---|---|
| Die Teile-Knöpfe sahen aus wie Tags – niemand fand den Vinted-Link. | Das erste Teil ist automatisch ausgewählt, dazu ein kurzer Hinweis. |
| Auf dem iPhone war die Testversion „wie ein Foto“: nichts ließ sich antippen. | Next.js blockiert fremde Geräte im Entwicklungsmodus. Eine Freigabe (`allowedDevOrigins`) in `next.config.ts` und ein Neustart von `npm run dev` haben es gelöst. Online hat das keinen Einfluss. |
| Der Suchlink zu Closed zeigte eine Fehlerseite. | Closed hat kein offizielles Suchformat und sperrt Programme aus – ich habe es herausgenommen. |
| s.Oliver und comma nur für eine Vorführung, die normale Version nur mit Vinted. | Kein zweiter Branch, sondern ein Schalter im Code, der sich mit einer Zeile abschalten lässt. |
| Der Schalter bewegte sich nicht, der Punkt saß schief. | Schalter neu gebaut: Punkt mittig, rutscht beim Antippen nach rechts. |
| Die KI erkennt die Art eines Teils nicht immer richtig. | Bewusst akzeptiert: Nuance ist ein kleines Spaß-Projekt, kleine Fehler sind okay. |

---

## Wo Nuance insgesamt steht

Was die App inzwischen kann (gebaut seit dem 7.12.):

- **Foto machen oder aus der Galerie wählen**, danach startet die Analyse auf Knopfdruck („Let Nuance look“) oder wird für später geparkt.
- **Farbpalette direkt im Browser** berechnet (k-Means). Vorher wird die Person freigestellt (MediaPipe, läuft lokal), damit nur die Kleidung zählt und nicht der Hintergrund.
- **Datenschutz:** Die eingebauten Messdaten der Freistell-Bibliothek habe ich per Sicherheitsregel (CSP) gesperrt.
- **KI-Analyse mit Claude Haiku** über den eigenen Server – der Schlüssel liegt nur dort, mit Tageslimit und sichtbarem Zähler.
- **Texte in Mode-Fachsprache**, lebendige Farbnamen, kreative Überschriften, nur sicher Erkennbares wird beschrieben.
- **Speichern nur auf dem Gerät** (ohne Login): „Zuletzt“, „Alle Looks“ mit Tag-Filter, Favoriten, eigene Moodboards mit Gesamtpalette, Filter nach Women/Men.
- **Einführung für Menschen ohne IT-Erfahrung:** „Sofort ausprobieren“ oder Schritt für Schritt als App installieren – für iPhone und Android.
- **Online auf Vercel** als Web-App mit eigenem Icon auf dem Home-Bildschirm.
- **Seit heute:** „Teile finden“ mit Vinted und dem Schalter „Auch neu suchen“.

## Was als Nächstes kommt

- Den erledigten Branch `agent/vinted-suche` aufräumen.
- Die Android-Version auf einem echten Android-Handy testen lassen.
- Tag 2 im Tagebuch – auf einem neuen Branch.

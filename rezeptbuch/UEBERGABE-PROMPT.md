# Übergabe-Prompt: Weiterarbeiten an der Rezept-App + Obsidian nachtragen

Stand: 13.12.2026, ca. 22 Uhr. Kommt aus einer Cloud-Sitzung, die keinen Zugriff auf den Obsidian-Vault hatte. Du (neuer Chat) hast Vault-Zugriff. Bitte arbeite die Aufgaben unten der Reihe nach ab.

---

## Deine Aufgaben

1. **Obsidian nachtragen** (Vault: `C:\Users\finnb\OneDrive\Obsidian Vault`)
   - Die zwei Gesprächsnotizen aus Abschnitt „Obsidian-Notizen“ unten unter `Gespräche/` anlegen (Text 1:1 übernehmen, Dateinamen wie angegeben).
   - Beide in `Gespräche/Gespräche.md` eintragen (Einträge stehen unten).
   - Projektnotiz „Rezeptbuch-App“ anlegen bzw. aktualisieren (Stand, Entscheidungen, nächste Schritte aus diesem Dokument). Falls es Tool-Notizen gibt (z. B. Blender, Netlify, Open Food Facts, Playwright), kurz ergänzen.
   - Keine Passwörter oder Schlüssel speichern.
   - Danach in einem Satz sagen, was wo gespeichert wurde.
2. **Rezept-App fertig bauen** nach dem Plan unten (Code liegt auf GitHub, siehe „Wo der Code liegt“).
3. Alles testen, bevor du „fertig“ meldest. Sag ausdrücklich, was du nicht prüfen konntest.

---

## Ursprünglicher Wunsch (Original)

> Ich möchte eine App auf dem Handy wo ich mir Rezepte schön aufgelistet mit Bildern und Mengenangaben mache, benutze dafür maximal und ultracode für das beste Ergebnis. Ich will kein Weblink, sondern eine richtige App, die perfekt flüssig läuft. Starte mit einem Snack mit Joghurt und Haferflocken für abends.

## Wichtige Entscheidungen bisher

- **Handy = iPhone.** Die Bildschirmaufnahme aus demselben Chat war 1170×2532 mit iOS-Statusleiste (iPhone 12/13/14-Größe).
- **Warum keine App-Store-App:** Eine echte native iOS-App braucht einen Mac mit Xcode und zum Installieren ein Apple-Developer-Konto (99 €/Jahr) oder Sideloading mit 7-Tage-Ablauf. Der PC ist Windows. Deshalb Plan: **installierbare Web-App (PWA) für den Home-Bildschirm**: eigenes Icon, Vollbild ohne Browserleiste, läuft offline, Daten bleiben auf dem Gerät. Einmal in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Später optional mit Capacitor zur nativen App verpackbar.
- Dem Nutzer ehrlich erklären, warum es eine Home-Bildschirm-App ist (er wollte ausdrücklich „keinen Weblink“).
- „Ultracode“ war in der Cloud-Sitzung nicht verfügbar (Einstellung `ultracode_unavailable`), Denkstufe war „max“.
- Hosting-Plan: Netlify (der Nutzer hat Netlify schon, z. B. für „punktlandung“). Neuer Seitenname neutral, ohne echten Namen, z. B. `rezeptbuch-app-xxxx`.
- Der Nutzer mag **sehr flüssige Übergänge** (siehe Lernzentrale: „Thema wächst aus der Karte, Zurück schrumpft es in die Karte“). Das ist hier zentral.

## Wo der Code liegt

- GitHub: `Diox-F/lernzentrale`, Branch `claude/upbeat-gates-k3xy0n`, Ordner `rezeptbuch/`.
  (Liegt vorerst im Lernzentrale-Repo, weil die Cloud-Sitzung nur dieses Repo nutzen durfte. Gerne in ein eigenes Repo umziehen, Nutzer vorher fragen.)
- Einrichten: `cd rezeptbuch && npm install && npm test`
- Technik: Vite 6, Vanilla-JS (ES-Module, kein Framework), Icons aus `lucide-static` (ISC-Lizenz, in den Einstellungen nennen).

## Was schon fertig und getestet ist

- `src/lib/quantity.js`: Zutatenzeilen parsen („150 g Naturjoghurt, gut gekühlt“, „2–3 EL“, „1½ TL“, „eine Prise“, „ca. 200 ml“), Einheiten mit Einzahl/Mehrzahl (Prise/Prisen, Dose/Dosen …), Skalieren nach Portionen mit sinnvollem Runden, g↔kg und ml↔l, Brüche (½ ⅓ ¼ ¾ ⅛), Einzahl/Mehrzahl bei Namen (1 Ei / 2 Eier), Zeiten in Schritten finden („5 Minuten“ → Timer), Uhrzeit-Format.
- `src/lib/shopping.js`: Einkaufsliste zusammenführen (gleicher Name + passende Einheit wird addiert, Ei/Eier wird erkannt, abgehakte Einträge bleiben getrennt), Sortierung, Text zum Teilen.
- `tests/unit/*.test.mjs`: **11 Tests, alle grün** (`npm test`).
- `src/seed.js`: Startrezept fertig (siehe unten), Parsing geprüft.
- `data/`: Nährwert-Abfrage (`off-abfrage.py`), Mediane pro 100 g, Ergebnis pro Portion.

## Was noch fehlt (Plan)

**Speicher und Grundgerüst**
- IndexedDB (`src/lib/db.js`): Stores `recipes`, `images`, `shopping`, `kv`. Bilder als **ArrayBuffer + MIME-Typ** speichern (nicht als Blob, ältere iOS-Versionen hatten Probleme mit Blobs in IndexedDB). `navigator.storage.persist()` anfragen.
- Fotos (`src/lib/images.js`): Datei → Vollbild max. 1600 px (JPEG 0,84) + quadratisches Vorschaubild 640 px (JPEG 0,8). Alle Bilder quadratisch anzeigen (object-fit: cover).
- Startrezept beim ersten Start anlegen (Bild aus `public/seed/`).
- Service Worker mit Precache aller Build-Dateien (Liste beim Build erzeugen) → offline nutzbar. Update-Hinweis als kleiner Toast.
- Manifest + iOS-Meta: `display: standalone`, Icons 180/192/512 + maskable, Splash-Screens (`apple-touch-startup-image`) für gängige iPhone-Größen, `apple-mobile-web-app-status-bar-style: default` plus `theme-color` je Hell/Dunkel (bei „black-translucent“ wäre die Statusleisten-Schrift im hellen Design weiß und unlesbar). Pinch-Zoom und Doppeltipp-Zoom sperren, Eingabefelder mindestens 16 px Schrift.

**Oberfläche (iOS-Stil, warme Farben)**
- Farben hell: Hintergrund #F6F2EC, Karten #FFFFFF, Text #1D1B19, Akzent Terrakotta #E8603C. Dunkel: #121110 / #1D1B1A / #F4EFE9 / #FF7B52. Systemschrift, Rezepttitel in `ui-serif` (New York).
- Tab-Leiste: **Rezepte**, **Einkaufsliste**, **Einstellungen**. Tipp auf aktiven Tab scrollt nach oben.
- Rezepte: großer Titel, der beim Scrollen in eine kleine Leiste mit Blur übergeht; Suchfeld; Kategorie-Chips (Alle, Favoriten, …); Karten im 2-Spalten-Raster, neuestes Rezept groß oben; Herz-Knopf auf der Karte; „+“ für neues Rezept.
- Detail: quadratisches Titelbild, Kategorie, Titel, Beschreibung, Infos (Zeit, Portionen, kcal), Zutaten mit **Portionen-Stepper (Mengen rechnen live um)**, Zutaten abhakbar, „Auf die Einkaufsliste“, Zubereitungsschritte mit Timer-Chips, Tipps, Nährwerte pro Portion, unten Knopf „Jetzt kochen“.
- **Übergang Karte → Detail als Zoom** (Bild wächst aus der Karte, wie App-Store-„Heute“-Karten), zurück schrumpft es in die Karte. Nur `transform`/`opacity` animieren (flüssig). Zurück per Wischgeste vom linken Rand **und** Herunterziehen ganz oben: Seite folgt dem Finger, wird kleiner, beim Loslassen zurück in die Karte. Touch-Events mit `passive: false`, Entscheidung beim ersten `touchmove`.
- Editor als Sheet von unten (Hintergrund skaliert leicht), Herunterziehen zum Schließen mit Rückfrage bei Änderungen. Zutaten als Textzeilen, die automatisch geparst werden (Enter = neue Zeile, Einfügen mehrerer Zeilen teilt automatisch). Schritte als wachsende Textfelder. Kategorie, Zeit, Portionen, Tipps, optionale Nährwerte, Foto (Kamera/Mediathek über `<input type=file accept=image/*>`), Löschen.
- Kochmodus: Vollbild, ein Schritt pro Seite (Wischen), Timer mit Ton, Bildschirm bleibt an (Wake Lock), Zutaten-Übersicht.
- Einkaufsliste: abhaken (wandert nach unten), nach links wischen zum Löschen, eigene Einträge per Freitext, „Erledigte löschen“, Teilen als Text.
- Einstellungen: Hell/Dunkel/System, Backup exportieren/importieren (JSON mit Bildern, über Teilen-Menü), Speicherbelegung, Startrezept wiederherstellen, Installationsanleitung, Lizenzen.
- Extras: Lange drücken auf Karte → Kontextmenü (Öffnen, Favorit, Bearbeiten, Teilen, Löschen); Haptik auf iOS 18+ über verstecktes `<input type="checkbox" switch>`-Label-Klick; Hinweis-Banner, wenn die App nicht vom Home-Bildschirm gestartet wurde.

**Bilder**
- Rezeptfoto „Joghurt mit Haferflocken & Beeren“: Plan war ein fotorealistisches Bild per Blender (`pip install bpy==5.3.1`, läuft mit Python 3.13, CPU-Rendering mit Cycles): Draufsicht, Keramikschale, Joghurt, Haferflocken, Heidelbeeren, Walnüsse, Honigfaden, Zimt, Holztisch, weiches Licht. Falls das nicht gut aussieht: sauberes Illustrations-SVG. Ausgabe `public/seed/joghurt-hafer.jpg` (1600×1600) + `-thumb.jpg` (640×640).
- App-Icon (warmer Verlauf, helles Schalen-/Kochbuch-Motiv) und Splash-Screens, z. B. mit Playwright/Chromium aus SVG rendern.

**Testen (Pflicht vor „fertig“)**
- Unit-Tests grün halten.
- Playwright mit iPhone-Emulation (Chromium): erster Start legt Startrezept an, Detail öffnen/schließen, Portionen ändern, abhaken, Einkaufsliste, neues Rezept mit Foto anlegen/bearbeiten/löschen, Favorit, Suche, Backup hin und zurück, Offline-Neustart, Wischgesten, Hell/Dunkel-Screenshots ansehen, Bildrate während der Übergänge messen.
- Nicht prüfbar ohne echtes iPhone: echtes Safari/WebKit-Verhalten, Haptik, Statusleiste, Installation auf dem Home-Bildschirm → dem Nutzer so sagen.

**Veröffentlichen**
- Netlify: neues Projekt, `dist/` hochladen. Danach Link + Anleitung (Safari → Teilen → „Zum Home-Bildschirm“) an den Nutzer.

---

## Startrezept (fertig, steht in `src/seed.js`)

**Joghurt mit Haferflocken & Beeren** · Snack · Abends, Schnell, Vegetarisch · 1 Portion · 5 Min.

Der schnelle Abendsnack: cremiger Joghurt, nussig geröstete Haferflocken, Heidelbeeren und ein Hauch Zimt. In 5 Minuten fertig.

Zutaten (1 Portion):
- 150 g Naturjoghurt (3,5 % Fett), oder Skyr für mehr Eiweiß
- 30 g Haferflocken, zart
- 50 g Heidelbeeren, frisch oder TK (aufgetaut)
- 1 TL Honig, oder Ahornsirup
- 10 g Walnusskerne, grob gehackt
- 1 Prise Zimt

Zubereitung:
1. Haferflocken in einer Pfanne ohne Fett bei mittlerer Hitze 2–3 Minuten rösten, bis sie duften und leicht goldbraun sind. Kurz abkühlen lassen. (Optional – ungeröstet geht auch.)
2. Joghurt in eine Schale geben und mit dem Zimt glatt rühren.
3. Haferflocken darüberstreuen oder unterheben. Wer es weicher mag, lässt alles 5 Minuten quellen.
4. Heidelbeeren und Walnüsse darauf verteilen, mit Honig beträufeln und sofort genießen.

Tipps: Mehr Eiweiß mit Skyr/Magerquark · Knuspriger, wenn die Haferflocken erst direkt vor dem Essen darauf kommen · TK-Beeren nachmittags in den Kühlschrank stellen.

**Nährwerte pro Portion (Richtwerte):** ca. 335 kcal · 13 g Eiweiß · 35 g Kohlenhydrate (davon 17 g Zucker) · 15 g Fett · 5 g Ballaststoffe.
Berechnet per Skript aus Medianwerten von Open Food Facts (deutsche Produkte; Joghurt 3,0–4,0 % Fett n=51, Haferflocken n=92, Heidelbeeren n=51, Honig n=83, Walnüsse n=90, Zimt n=13). Annahmen: 1 TL Honig ≈ 7 g, 1 Prise Zimt ≈ 0,3 g. Genauer Wert: 334,1 kcal.

---

## Obsidian-Notizen (fertig zum Speichern)

### Datei 1: `Gespräche/2026-12-13 ASCII-Silvesternacht Video.md`

```markdown
---
datum: 2026-12-13
tags: [gespräch, python, animation, ascii-art, video]
projekt: "[[ASCII-Animationen]]"
---
# ASCII-Silvesternacht (Video nachgebaut)

## Wunsch
- Bildschirmaufnahme (Reel) geschickt: Python-Skript rendert eine Winternacht als ASCII-Zeichen (Feuerwerk, Stadt, Weihnachtsbaum, Schnee), unten läuft der Code mit.
- Frage: „Bekommst du das so hin?“

## Verlauf
- Video in Einzelbilder zerlegt und angesehen (Stil: farbige Zeichen auf Schwarz, Code-Fenster mit „running 24 fps“).
- Eigenes Skript `letzte_nacht.py` geschrieben (numpy + Pillow + ffmpeg), eigener Code, nicht abgeschrieben.
- Inhalt: Himmel mit Wolken und Sternen, 11 Raketen pro Schleife (Peony, Ring, Willow, Crackle), Stadt mit Fenstern, die an- und ausgehen, rote Antennenlichter, Laternen, Weihnachtsbaum mit Lichterkette und Stern, Schnee.
- Ergebnis: `letzte_nacht.mp4` (1080x1920, 20 s, oben Animation, unten scrollt der Code) und `letzte_nacht_ohne_code.mp4` (nur Animation). Dateien liegen im Claude-Chat vom 13.12.2026.
- Aufruf: `python letzte_nacht.py`, `--clean` (ohne Code), `--vorschau 0,90,180` (PNG-Einzelbilder).

## Wichtige Hinweise
- Animation läuft in einer nahtlosen 10-s-Schleife (240 Bilder bei 24 fps).
- Kein Ton drin. Musik in Instagram/CapCut drunterlegen; Originalsong wegen Urheberrecht nicht eingebaut.
- Benötigt: Python 3, numpy, Pillow, ffmpeg im PATH. Render dauert ca. 1 Minute pro Video.

## Fehler und Lehren
- Fehler 1: Schneeflocken konnten aus dem Raster laufen (Absturz, Index 154). Ursache: Bildbreite 1080 statt Rasterbreite 1078 als Grenze. Behoben. Lehre: Grenzen immer aus dem Raster ableiten, nicht aus der Videogröße.
- Fehler 2: Blaue Klötze im Himmel. Ursache: Himmelshelligkeit wurde negativ, dadurch kaputte Farbmischung. Behoben (Helligkeit auf ≥ 0 begrenzt), danach per Skript geprüft: 0 Farbfehler. Lehre: Werte vor dem Mischen begrenzen.
- Feuerwerk sah zuerst wie gefüllte Kugeln aus → Funken jetzt meist auf dem Rand, ergibt Strahlen.
- Code-Zeilen waren im Code-Fenster abgeschnitten → Schrift kleiner, lange Zeilen gekürzt.

## Offen
- Nicht als ganzes Video am Handy angesehen, nur Einzelbilder geprüft; Skript nur unter Linux getestet, nicht unter Windows.
- Wunsch prüfen: eigene Texte (z. B. „Frohes neues Jahr 2027“) ins Bild, andere Farben, Musik.
```

### Datei 2: `Gespräche/2026-12-13 Rezept-App (Start).md`

```markdown
---
datum: 2026-12-13
tags: [gespräch, app, rezepte, pwa, iphone]
projekt: "[[Rezeptbuch-App]]"
---
# Rezept-App fürs iPhone (Start)

## Wunsch
- App fürs Handy, in der ich Rezepte schön aufgelistet mit Bildern und Mengenangaben anlege.
- Keine Weblink-Lösung, sondern „richtige App“, perfekt flüssig. Maximal und „ultracode“.
- Erstes Rezept: Snack mit Joghurt und Haferflocken für abends.

## Verlauf
- Prompt mit dem Prompt-Optimizer geordnet (Task, Anforderungen, Leitplanken, Ergebnis).
- Handy als iPhone erkannt (Bildschirmaufnahme 1170x2532, iOS-Statusleiste).
- Entscheidung: installierbare Home-Bildschirm-App (PWA) statt App-Store-App, weil ohne Mac/Xcode und Apple-Developer-Konto keine native iOS-App installierbar ist. Fühlt sich wie eine App an: eigenes Icon, Vollbild, offline.
- Projekt `rezeptbuch/` angelegt (Vite, Vanilla-JS), Code auf GitHub: Diox-F/lernzentrale, Branch `claude/upbeat-gates-k3xy0n`.
- Fertig: Mengen-Logik (Parsen, Skalieren nach Portionen, Brüche, Einheiten, Einzahl/Mehrzahl), Einkaufslisten-Logik, 11 Unit-Tests grün, Startrezept ausgearbeitet, Nährwerte berechnet.
- Startrezept „Joghurt mit Haferflocken & Beeren“: 150 g Naturjoghurt, 30 g Haferflocken, 50 g Heidelbeeren, 1 TL Honig, 10 g Walnüsse, 1 Prise Zimt; 5 Min.; ca. 335 kcal, 13 g Eiweiß, 35 g KH, 15 g Fett, 5 g Ballaststoffe pro Portion.

## Wichtige Hinweise
- Installation später: Link in Safari öffnen → Teilen → „Zum Home-Bildschirm“.
- Daten bleiben nur auf dem iPhone → Backup-Funktion (Export/Import) ist eingeplant.
- „Ultracode“ war in der Cloud-Sitzung nicht verfügbar; Denkstufe „max“ war aktiv.
- Cloud-Sitzung hatte keinen Zugriff auf den PC-Ordner (Liste freigegebener Ordner war leer) → Übergabe per Prompt an einen Chat mit Vault-Zugriff.

## Fehler und Lehren
- Unit-Test erwartete „10,5 g“ für 7 g Hefe × 1,5, die Rundung ergab „11 g“. Rundungsregel verfeinert (unter 25 g auf 0,5 genau). Lehre: Rundungsregeln mit kleinen Grammmengen testen (Hefe, Gewürze).
- Open Food Facts lieferte bei Haferflocken einmal Fehler 503 → erneut abgefragt, dann n=92 Produkte. Lehre: externe Abfragen mit Wiederholung bauen.

## Offen
- App-Oberfläche, Speicher (IndexedDB), Offline-Modus, Rezeptfoto (Blender-Render), Icon, Splash-Screens, E2E-Tests, Veröffentlichung auf Netlify.
- Nicht prüfbar ohne echtes iPhone: Safari-Verhalten, Haptik, Statusleiste, Home-Bildschirm-Installation.
- Klären: Code in eigenes Repo „rezeptbuch“ umziehen?
```

### Einträge für `Gespräche/Gespräche.md`

```markdown
- [[2026-12-13 ASCII-Silvesternacht Video]] – ASCII-Animation (Feuerwerk, Stadt, Baum, Schnee) als Reel nachgebaut, 2 Videos + Skript
- [[2026-12-13 Rezept-App (Start)]] – Rezept-App fürs iPhone begonnen (PWA), Mengen-Logik + Startrezept fertig, UI offen
```

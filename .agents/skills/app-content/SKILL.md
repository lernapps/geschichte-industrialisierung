---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app



## Curriculum

Geschichte, Strang `geschichte/revolutionen` der Lernlandkarte (https://lernapps.net/apps/map/geschichte/). Keine Klassenstufe in Texten. Orientierung: Lehrpläne HE, BY, NW laut `.vibe/research-geschichte.md` in lernapps/apps (von hier nicht gelesen, ungeprüft). Die Karte gilt vor dem Lehrplan.

## Competencies

Kapitel `maschinen` (src/maschinen/): `recap` (merkantilismus, Wiederholung), `england` (industrialisierung-england: Ich kann erklären, warum die Industrialisierung in England begann), `dampfmaschine-eisenbahn` (dampfmaschine-und-eisenbahn), `deutschland` (industrialisierung-deutschland). Kapitel `fabrikstadt`: `fabrikarbeit`, `verstaedterung`, `soziale-frage`. Kapitel `antworten`: `antworten` (antworten-auf-die-soziale-frage), `sozialismus` (sozialismus-und-kommunismus). Übungs-ids tragen das Seitenkürzel: `england-*`, `dampf-*`, `de-*`, `fa-*`, `vs-*`, `sf-*`, `aw-*`, `sk-*`.

## Content structure

Jede Seite: Section `einstieg` (Leitfrage oder Ziel, Stimmen, Bild), erklärende Sections, `uebung` mit mindestens vier Übungen von Erkennen bis Anwenden, am Kapitelende `rueckblick` oder `urteil`. Erste Seite jedes Kapitels: `ZeitstrahlAnzeige` (G-01). Quellen: `quote` mit Herkunft plus Quellenkärtchen als `table` mit `rowHeaders`. Stimmen als `text` „**Name** (Rolle, erfunden): …“. Figuren: Familie Brandt (Wilhelm, Anna, Karl, Lina), Fabrikbesitzer Feldmann, Pfarrer Lenz, alle erfunden. Gegenwartsbezug: Section `heute` auf `sozialismus`.

## Terminology

„du“ (de) und „you“ (en), einfache Sprache. Fachwörter beim ersten Vorkommen auf jeder Seite erklären und einmal als `definition` ins Glossar: Industrialisierung, Kolonie, Rohstoff, Kapital, Dampfmaschine, Lokomotive, Zollverein, Verstädterung, Mietskaserne, Schlafgänger, Soziale Frage, Gewerkschaft, Streik, Sozialismus, Kommunismus, Proletariat. Ein Begriff nur einmal definieren. Jahre: „1850“, „19. Jahrhundert“. Zahlen sind gerundet und heißen „rund“.

## Exercise patterns

Ordnen (`ordering`) ohne Zahl in den Optionen (Beispiel `dampf-ablauf`); Zuordnen (`matching`, Beispiel `aw-zuordnen`, mit Bild `dampf-teile`); Begründung wählen (`multiple-choice`, `england-gruende`); Statistik lesen (`number` mit `mistakes`, `england-kohle`, `de-netz`); Wahr/falsch mit Grund (`true-false`); Urteil (`single-choice` `aw-urteil`, `de-urteil`, `sf-urteil`). Falsche Optionen sind gleich lang und glaubhaft.

## Figures

Eigene SVG ohne Text in `src/images/` (Generator nicht im Repo): `dampfmaschine-1/2.svg`, `industriestadt-1/2.svg`, gezeigt als `labelled-figure`; Quelle „eigene Zeichnung“, CC0-1.0. Karte: `KarteAnzeige` (G-02, Kopie aus lernapps/geschichte-griechenland, Commit fd1543a) mit Grundkarte Europa (`src/data/europa-grundkarte.yaml`, aus lernapps/geschichte-frankenreich 41bbcaf) und `eisenbahn-gebiete.yaml`/`eisenbahn-orte.yaml`: Strecken stark vereinfacht als gerade Verbindungen. Zeitstrahl: `ZeitstrahlAnzeige` (G-01, Kopie aus geschichte-zeit-und-quellen 1c37655); der Balkenname muss kurz sein, sonst läuft er bei 360 px über.

## Components

One line per component: name, page that introduces it (small scene: what you see, what you operate), use, terms, labels. Later pages only give the task.

- Zeitstrahl (`ZeitstrahlAnzeige`): introduced on `england`; view only. Terms „Zeitstrahl“/"timeline", „Epoche“, „Balken“. Labels „Maßstab: großer Zeitstrahl“, „Ausschnitt“, „Eingetragen“, „Davor schon eingetragen“; earlier mark only Absolutismus (from the recap).
- Karte (`KarteAnzeige`): introduced on `deutschland`; tap a year button (1835, 1840, 1850, 1870). Terms „Karte“/"map", „Strecke“, „Netz“, „Orte“. Labels: thick border and „(neu)“ for what was added, letters A–D on narrow screens.
- Schaubild (`labelled-figure`, own drawings): introduced on `dampfmaschine-eisenbahn`; view only. Numbers in circles are „Marken“/"markers", list below the picture; red dot = turn of the wheel. Same label for the same building on every page („Zeche (Kohlebergwerk)“).
- Kurve: none in this app.

## Sources

Historische Bilder (Fotos, Gemälde) liegen als Originale in `src/images/*.jpg` mit Nachweis (Quelle, Urheber, `gemeinfrei`); aus `vorgaben/bilder/geschichte-industrialisierung/`. Eine gezeichnete historische Person ist nicht erlaubt. Das US-Foto der Spinnerin (Hine, 1908) steht ausdrücklich als US-Foto in der Unterschrift. Das Foto eines Berliner Hinterhofs von 1952 (CC BY-SA) ist nicht eingebaut.

Lernlandkarte Geschichte; Fachliteratur aus dem Gedächtnis (Zollverein 1834, Nürnberg–Fürth 1835, Regulativ 1839, Manifest 1848). Fabrikordnung und alle Figuren sind erfunden und so gekennzeichnet; das Regulativ ist eigene Nacherzählung; das Manifest ist im deutschen Wortlaut zitiert (gemeinfrei). Ungeprüft: Streckeneröffnungen der Karte, Einwohner- und Kohlezahlen (gerundet), Zahl der Kinder in Kinderarbeit heute („mehr als 100 Millionen“).

## Adding a chapter or round

1. Kompetenz in der Karte suchen. 2. Ordner `src/<kapitel>/` mit `chapter.yaml`, Kapitel in `src/app.yaml` listen. 3. Seitendatei de/en nach dem Muster von `src/maschinen/england.yaml`. 4. Texte in Flow-Maps mit „: “ oder „, “ in Anführungszeichen setzen. 5. `npx vp check --fix`, `npx vp build`, `npx --no -- lernapps check`. 6. Commit.

## Rules learned from mistakes

- Texte mit „: “ oder „, “ in Flow-Maps immer in Anführungszeichen (YAML-Fehler).
- Balkenname des Zeitstrahls kurz halten (Überlauf bei 360 px).
- Tabellenzellen und `source` brauchen beide Sprachen als Map.
- `ordering` ohne Ziffern in den Optionen.
- Eine Übung zielt nur auf einen Fehler, den dieselbe Seite vorher erklärt hat (auch Rechenwege wie „wie viel mehr“ und „wie viele Male“).
- Nichts zeigen, was die Seite weder braucht noch erklärt (Marken auf dem Zeitstrahl, Fachwörter in Optionen).

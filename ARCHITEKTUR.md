# Architektur des Bildtafel-Designers

Für alle, die am Code weiterarbeiten. Was das Programm kann, steht in der [README](README.md); die Bedienung erklärt die Kurzanleitung in der App (Knopf „?“).

## Dateien

| Datei | Inhalt |
|---|---|
| `ImageDesigner.html` | die ganze App: HTML, CSS und ein Skript, ohne Build-Schritt und ohne externe Bibliotheken |
| `index.html` | leitet auf `ImageDesigner.html` weiter (für die Installation als App) |
| `sw.js` | Service Worker: hält die App offline verfügbar. **Bei jeder Änderung an den Dateien `VERSION` erhöhen.** |
| `manifest.webmanifest`, `icons/` | Installation als App, „Öffnen mit“ für Bilder und Projektdateien |

Das Skript ist in Abschnitte gegliedert (`/* ---------- Name ---------- */`); ihre Reihenfolge steht als Inhaltsverzeichnis am Anfang des Skripts.

## Das Prinzip in einem Bild

```mermaid
flowchart LR
  subgraph Bedienung
    L["Links: Standardstil<br/>Felder mit data-k"] -->|schreibt| S
    R["Rechts: Auswahl<br/>Felder mit data-b / data-s"] -->|schreibt| P
    W["Werkzeuge<br/>Maus und Tastatur"] -->|schreibt| P
  end
  subgraph Zustand ST
    S["S: Standardwerte"]
    P["panels: Platzhalter<br/>mit Texten, Insets, Annotationen"]
    I["imgs: Kalibrierung, Zuschnitt"]
  end
  ST2(("buildOps()")) --> O["Zeichenliste ops"]
  S --> ST2
  P --> ST2
  I --> ST2
  O --> C["drawOps: Vorschau, PNG, TIFF, JPG, Word"]
  O --> V["buildSVG: SVG, PDF über Drucken"]
  P -. "commit()" .-> H["Rückgängig, IndexedDB, Projektdatei"]
```

Die App ist im Kern eine **reine Funktion vom Zustand zur Zeichenliste**. Jede Änderung schreibt in den Zustand und ruft `render()` auf; die Vorschau wird jedes Mal komplett neu gezeichnet. Es gibt keine Objekte, die sich selbst zeichnen, und keinen Zustand im DOM.

## Zustand

```text
ST = {
  S:      { figW, gap, lblSize, sbColor, anColor, … }   // Standardwerte, Vorgaben in DEF
  L:      { mode: 'smart' | 'cells' | 'free', cols, rows, cells }   // cells: Vorlage oder Raster
  panels: [ { id, x, y, w, h,                          // Platzhalter in Figurpixeln
              img, zoom, cx, cy, fit, adj,              // Grundbild darin
              base: { name, tint, on, leg, legName },   // Angaben zum Grundbild als Schicht
              layers: [ { id, img, name, on, op, blend, tint, adj, t: [a, b, c, d, e, f], leg, legName } ],
              legOn, legCorner,                         // Farblegende
              label, sb: { on, val, unit },             // Inhalt
              st: { … }, fix: { … },                    // eigener Stil, fixierter Stand (siehe unten)
              texts:   [ { id, text, corner, align, st, fix } ],
              insets:  [ { id, src: 'region' | 'image', region | img, corner, st, fix } ],
              annots:  [ { id, type, p: [[x, y], …], text?, t?, side?, r?, st, fix } ] } ],   // p in Bildpixeln
  imgs:   { [id]: { name, mpp, dim, crop, bar, hideBar, … } }
}
IMG = Map(id → { w, h, full, prev, blob, meta })   // die Pixel, nicht in ST
```

- `ST` ist reines JSON. Rückgängig, Speichern im Browser und die Projektdatei kopieren es vollständig; die Pixel liegen getrennt in `IMG`.
- Daneben gibt es nur Zustand der Bedienung: Auswahl (`sel`, `msel`, `selItem`), Werkzeug (`mode`, `atool`), Ansicht (`zoom`, `VT`) und den laufenden Ziehvorgang (`drag`).
- **Koordinaten:** Die Abbildung rechnet in CSS-Pixeln zu 96 dpi (`PT` = pt → px, `MM` = mm → px). Annotationen und Inset-Ausschnitte stehen in **Bildpixeln**, damit sie beim Verschieben und Zoomen des Bildes mitwandern; `geom(p)` liefert `toFig` und `toImg` für die Umrechnung.

## Ebenen

- Das **Grundbild** (`p.img`) bestimmt alles Geometrische: Lage und Zoom im Platzhalter (`geom`), Kalibrierung und Maßstab, Annotationen und Inset-Ausschnitte (in seinen Pixeln).
- Jede **Ebene** sitzt über die Matrix `t` auf dem Grundbild: Ebenen-Pixel → Grundbild-Pixel. `figMatrix(g, t)` setzt sie mit `geom` zu Ebenen-Pixel → Figurpixel zusammen; `layerGeo()` liefert Umriss, Griffe und die Umkehrung für die Maus. Eine allgemeine Matrix statt Lage/Maßstab/Drehung erlaubt es, Ebenen exakt zu verketten und umzukehren (`makeBase`, Drehen des Grundbilds).
- `defaultT()` legt neue Ebenen ohne Verzerrung mittig an: eingepasst in die sichtbare Fläche des Grundbilds bzw. bei zwei kalibrierten Bildern im gleichen Maßstab; `fitSim()` passt aus Passpunkten eine Ähnlichkeitstransformation an. `tParts()`/`tFrom()` übersetzen zwischen Matrix und den Zahlenfeldern.
- **Zeichnen:** `imageOps()` liefert Grundbild (`img`) und Ebenen (`limg` mit Matrix, Mischmodus, Deckkraft). Mit Ebenen steckt alles in einer Gruppe `comp`: Auf dem Canvas wirken die Mischmodi darin, im SVG wird sie flach als ein PNG eingebettet.
- **Einfärben** (`tint`) rechnet in `imgSource()`: Intensität = hellster Kanal, mal Farbe. Die Legendenfarbe einer nicht eingefärbten Map schätzt `autoColor()`.
- Ebenen-Einstellungen sind Inhalt, kein Stil: Sie gehören nicht zum Stilsystem.
- **Zuschneiden** (`cropMode`, Strg kehrt um): `keepImage(p, g0)` setzt Zoom und Bildmitte so, dass das Bild nach einer Größenänderung des Platzhalters in der Abbildung stehen bleibt. `commonCrop()` schneidet Platzhalter, Grundbild und Ebenen-Umrisse (konvex, `clipHalf`) und sucht darin mit `maxRectIn()` das größte Rechteck im Seitenverhältnis des Platzhalters.

## Stilsystem: Standard, eigene Werte, fixiert

Jedes Element folgt dem Standard `S`, bis es einen Wert selbst setzt. Ändert man den Standard, ändern sich alle Elemente mit, die keinen eigenen Wert haben. Diese Eigenschaft ist der Kern des Programms und sein Vorteil gegenüber Inkscape.

```js
sv(k, el, p)   // eigener Wert el.st[k] → fixierter Stand el.fix[k] → fixierter Platzhalter p.fix[k] → Standard S[k]
```

- Beim Zeichnen werden Stilwerte **immer über `sv()` bzw. `svOf(el, p)` gelesen, nie direkt aus `S`**, sonst wirkt ein eigener Wert nicht.
- **Fixieren** kopiert die aktuellen Standardwerte nach `el.fix`. Ein fixierter Platzhalter friert auch seine Texte, Insets und Annotationen ein, deshalb steht `p.fix` in der Kette.
- Neue Elemente werden **ohne** Stilwerte angelegt (`st: {}`), damit sie dem Standard folgen.

### Eine Tabelle für beide Seitenleisten

`F` beschreibt das Eingabefeld je Schlüssel, `KIND` die Zeilen je Elementart. Daraus entstehen:

- links die Standardfelder (`buildStdUI()`, Attribut `data-k`, angebunden wie alle globalen Einstellungen) mit dem Hinweis, wie viele Elemente abweichen (`updStdMarks()`);
- rechts der Block „Aussehen“ des gewählten Elements (`styBlock()`, Attribut `data-s`) mit Markierung je Wert und den Knöpfen ↺, ⇧ und 📌.

| Art | Element | Präfix der Schlüssel |
|---|---|---|
| `lbl` | Label eines Platzhalters | `lbl…` |
| `sb` | Maßstabsbalken eines Platzhalters | `sb…` |
| `frame` | Rahmen und Fläche eines Platzhalters | `frame…`, `panelBg…` |
| `txt` | Textfeld | `txt…` |
| `an` | Annotation | `an…` |
| `ins` | Inset | `ins…` |

**Neue Stileigenschaft hinzufügen:**

1. Vorgabe in `DEF` mit dem Präfix der Art, z. B. `anOpacity: 1`.
2. Eingabefeld in `F`, z. B. `anOpacity: ['num', 0.1, 0, 1]` (Typen: `num`, `color`, `chk`, `sel`).
3. Zeile in `KIND.an.rows`; optional mit einer Bedingung als drittem Eintrag (z. B. nur für Text-Annotationen).
4. Beim Zeichnen mit `v('anOpacity')` bzw. `sv('anOpacity', el, p)` lesen.

Damit funktionieren automatisch: das Feld links und rechts, die Abweichungsanzeige, Fixieren, Rückgängig und das Speichern in Stilen (`sanitizeStyle` prüft gegen `DEF` und die Auswahllisten der linken Felder).

## Zeichenliste

`buildOps()` ergibt `{ ops, W, H, hits }`. `ops` ist eine Liste einfacher Grundelemente in Figurpixeln:

| `k` | Bedeutung |
|---|---|
| `rect` | Rechteck mit Füllung (`fill`, Deckkraft `fa`) und/oder Rand (`stroke`, `sw`, Strichmuster) |
| `img` | Ausschnitt eines Bildes (`sx, sy, sw, sh` in Bildpixeln) in ein Zielrechteck |
| `limg` | Ebene: Bildausschnitt über eine Matrix `m`, mit Mischmodus `blend` und Deckkraft `op` |
| `comp` | Grundbild und Ebenen eines Platzhalters als Gruppe (SVG: ein flaches Bild) |
| `clip` | Gruppe mit rechteckigem Zuschnitt (jeder Platzhalter) |
| `tr` | verschobene, optional gedrehte Gruppe (`rot` in Grad; Seiten-Export, Messbeschriftungen) |
| `path`, `ell`, `text` | SVG-Pfad, Ellipse (optional gedreht, `rot`), Textzeile |

- **Ecken:** Labels, Maßstabsbalken, Insets und Textfelder liefern je ein Element `{ w, h, draw(x, y) }`. `buildOps` stapelt sie pro Ecke, jedes mit seinem eigenen Abstand zum Rand.
- `hits` enthält die Lage von Platzhaltern und Insets für die Trefferprüfung mit der Maus.
- **Ausgabe:** `drawOps()` zeichnet auf ein Canvas (Vorschau, PNG, TIFF, JPG, „Für Word kopieren“), `buildSVG()` schreibt SVG (auch für PDF über Drucken). Neue Grundelemente müssen in **beiden** ergänzt werden.
- In SVG werden Bildausschnitte als `clipPath` mit Transformationsmatrix geschrieben, nicht als verschachteltes `<svg viewBox>`, weil Inkscape dessen Beschnitt ignoriert.
- Eingefügte SVG-Dateien werden für die schnelle Vorschau gerastert (`IMG.prev`, `IMG.full`). Reicht das Raster für die aktuelle Vergrößerung nicht, zeichnet `drawOps()` stattdessen das geladene SVG `IMG.vec`, auch im PNG-/TIFF-Export. Das Original bleibt in `IMG.blob`. `buildSVG()` setzt es mit `inlineSvg()` als `<g>` ein, denn `<image>` mit SVG-Daten behandelt Inkscape als Bild ohne bearbeitbare Pfade. IDs bekommen je Vorkommen ein Präfix, eingebettetes CSS wird auf die Gruppe begrenzt.

## Messungen

Drei Annotationsarten messen im Grundbild: `mline` (Strecke von `p[0]` nach `p[1]`), `mell` (Kreis/Ellipse: `p` = Enden einer Achse, `r` = andere Achse / diese, 1 = Kreis; so ist die Ellipse beliebig gedreht und überlebt Drehen und `makeBase`) und `mang` (Winkel: `p` = Scheitel, Ende Schenkel 1, Ende Schenkel 2; gemessen wird der Innenwinkel). Ein Winkel entsteht in zwei Schritten: Ziehen setzt den ersten Schenkel, danach folgt der zweite dem Zeiger (`drag.t = 'acreate2'`), bis ein Klick ihn festlegt (`finishAngle()`, Esc = `cancelAngle()`).

- **Dimension der Kalibrierung:** `ST.imgs[id].mpp` steht in einer SI-Basiseinheit, `ST.imgs[id].dim` sagt, welche: fehlt es, sind es m/px (Realraum, Einheiten `SB_UNITS`), bei `'inv'` m⁻¹/px (reziproker Raum, z. B. FFT, Einheiten `INV_UNITS`). Umgerechnet und automatisch gewählt (`autoUnit()`) wird nur innerhalb einer Dimension. Gleicher Maßstab (`commonT(dim)`), gleiche Balkenlänge (`sharedLen()` je Dimension) und Ebenen im gleichen Maßstab (`defaultT()`) gleichen nur Bilder derselben Dimension ab. ImageJ-TIFFs mit `unit=1/nm` o. ä. werden beim Laden als reziprok erkannt.
- `measText()` rechnet mit `ST.imgs[p.img].mpp`, ohne Kalibrierung in Pixeln. Reziprok kalibriert zeigt es zusätzlich den Netzebenenabstand (Stilwert `anMInv`): Strecke = Mitte → Reflex, d = 1/g; Kreis = Reflex ↔ Reflex, d = 2/Ø. Winkel sind maßstabsfrei. Eigener Text in `a.text` ersetzt den Wert; `measParts()` liefert die Teile für die Platzhalter `{}` (wie angezeigt), `{l}`, `{d}`, `{a}`.
- Beschriftung: `a.t` ist die Lage (Strecke: Anteil der Länge; Ellipse: Winkel als Anteil einer Umdrehung), `a.side = 'b'` die andere Seite. Seite `'a'` heißt bei eher waagerechten Linien oben, bei eher senkrechten links – unabhängig von der Zeichenrichtung (`measGeo()`). `measLabelPos()` legt den Textkasten an die Linie; `MEAS_BB` merkt sich seine Lage für Auswahl und Ziehen (Griff `k: 'lbl'` in `drag.t = 'anode'`).
- Das Aussehen (Pfeilenden, Schrift, Farbe, Richtung, Abstand, Einheit, Genauigkeit) sind normale `an…`-Stilwerte; Lage, Seite und Text sind Inhalt.

## Bedienung

- **Werkzeuge** (`mode`): `layout`, `image`, `scale`, `annot` (mit `atool`), `inset`, dazu `reg` für Passpunkte (Zustand in `REG`, nicht in `ST`; erst „Fertig“ schreibt einen Schritt für Rückgängig).
- **Auswahl einer Ebene:** `selLayer` (id oder `null` = Grundbild). Mit gewählter Ebene wirkt das Werkzeug Bild nur auf sie.
- **Ziehen:** `pointerdown` legt `drag = { t, … }` an, `pointermove` ändert den Zustand je nach `drag.t`, `pointerup` schließt ab und ruft `commit()` auf.

| `drag.t` | Vorgang |
|---|---|
| `move`, `resize`, `pcreate` | Platzhalter verschieben, skalieren, frei aufziehen (mit Einrasten) |
| `pan`, `iscale` | Bild im Platzhalter verschieben, zoomen |
| `lmove`, `lscale`, `lrot` | gewählte Ebene verschieben, skalieren, drehen (Werkzeug Bild) |
| `inset`, `rcreate`, `rmove` | Inset in eine Ecke ziehen, Ausschnitt aufziehen, verschieben |
| `acreate`, `amove`, `anode` | Annotation zeichnen, verschieben, an einem Griff umformen |
| `measure` | Maßstab nachzeichnen |
| `vpan` | Ansicht verschieben |

- **Rechte Seitenleiste:** `buildProps()` erzeugt sie bei jeder Auswahl neu. Felder mit `data-b="scope:pfad"` schreiben direkt in das Element (`scope`: `p`, `img`, `tx0`, `in0`, `an`), Knöpfe mit `data-act` gehen an `propAction()`.

## Speichern, Rückgängig, ältere Dateien

- `commit()` legt einen JSON-Schnappschuss von `ST` in den Verlauf (Rückgängig/Wiederholen), speichert verzögert in IndexedDB (`saveSoon()`) und markiert das Projekt als geändert. Für Eingaben während des Tippens gibt es `commitSoon()`.
- Die Projektdatei (`.bildtafel.json`) ist `{ app: 'ImageDesigner', version: 1, state: ST, images }` mit allen verwendeten Bildern als Daten-URL.
- Beim Laden bringt `sanitize()` ältere Stände auf den aktuellen Aufbau: `migrateSt()` verschiebt eigene Werte nach `.st` und verwirft Standardwerte, die frühere Versionen beim Anlegen kopiert hatten. `padCompat()` übernimmt den früheren gemeinsamen Randabstand für Labels, Maßstab, Textfelder und Insets. Solche Übergänge immer dort ergänzen, damit alte Projekte unverändert aussehen.

## Konventionen

- Oberfläche, Kommentare und Commit-Texte auf Deutsch.
- Keine externen Bibliotheken; die App muss als einzelne Datei per Doppelklick laufen.
- Kommentare erklären das Warum, nicht das Was.
- Getestet wird von Hand im Browser (Edge/Chrome). Für den SVG-Export lohnt der Gegencheck in Inkscape.

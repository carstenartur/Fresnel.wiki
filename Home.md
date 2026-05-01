Welcome to the Fresnel wiki!

# Technische Berechnungsgrundlagen

Diese Seite beschreibt die wichtigsten technischen Informationen für die Berechnungsfunktionen der Software zur Erzeugung von Fresnel-Linsen, Zonenplatten und Projektionsmustern.

---

## 1. Grundparameter

Wichtige Eingangsgrößen:

- f = Brennweite
- D = Durchmesser
- λ = Wellenlänge (Standard: 550 nm für sichtbares Licht)
- n = Brechungsindex
- dpi = Druckauflösung
- θ = Einfallswinkel des Lichts

---

## 2. Fresnel-Zonenplatte

### Zonenradius

Näherung:
r_m = sqrt(m * λ * f)

Genauer:
r_m = sqrt(m * λ * f + (m² * λ²) / 4)

Parameter:
- r_m = Radius der m-ten Zone
- m = Zonennummer
- λ = Wellenlänge
- f = Brennweite

---

## 3. Binäre Zonenplatte

Berechnung:

zoneIndex = floor(r² / (λ * f))
transparent = zoneIndex % 2 == 0

Eigenschaften:
- einfach zu drucken
- geringere Effizienz (Lichtverlust)

---

## 4. Phasen-Zonenplatte

Phasenverschiebung:

φ = 2π * OPD / λ

Für π-Phasensprung:

Δh = λ / (2 * (n - 1))

Beispiel:
λ = 550 nm, n = 1.5 → Δh ≈ 550 nm

---

## 5. Fresnel-Linse (Höhenprofil)

Optische Weglänge:

OPD(x, y) = sqrt(x² + y² + f²) - f

Höhe:

h(x, y) = OPD(x, y) / (n - 1)

Fresnel-Reduktion:

h_fresnel(x, y) = h(x, y) mod h_max

---

## 6. Schräger Lichteinfall

Vektoren:

- Licht: s = (sx, sy, sz)
- Zielpunkt: P = (px, py, pz)
- Punkt auf Folie: A = (x, y, 0)

Optische Weglänge:

OPD(x, y) = distance(A, P) - dot(A, s)

Phase:

φ(x, y) = 2π * OPD(x, y) / λ

---

## 7. Sonnenstand

Benötigte Eingaben:

- Datum
- Uhrzeit
- Standort (Breite/Länge)
- Fensterausrichtung
- Neigung

Ergebnisse:

- Azimut
- Elevation
- Richtungsvektor der Sonne

---

## 8. Fokus trotz wandernder Sonne

Ansätze:

1. Überlagerung mehrerer Muster  
   + mehrere Sonnenstände abgedeckt  
   - geringere Effizienz

2. Wabenzellen  
   + flexibel  
   - lokal begrenzt

3. Mechanische Nachführung  
   + beste Qualität  
   - komplex

---

## 9. Hexagonale Wabenzellen

Parameter:

- Mittelpunkt (cx, cy)
- Radius R

Jede Zelle kann haben:

- eigene Brennweite
- eigene Richtung
- eigenes Bild
- eigene Sonnenoptimierung

---

## 10. Sub-Zonenplatten

Parameter pro Sub-Element:

- Position
- lokaler Fokus
- Phasenoffset
- Form
- Typ (Amplitude / Phase)

---

## 11. Projektionsbild

Prinzip:

- jeder Bildpunkt → Zielpunkt
- pro Zielpunkt wird ein Muster berechnet
- alle Muster werden überlagert

Formel:

phaseTotal(x, y) = sum(exp(i * φ_k(x, y)) * brightness_k)

Ausgabe:

- Intensität → Rasterung
- binär oder Dithering

---

## 12. Druckauflösung

pixelSize_mm = 25.4 / dpi

Beispiele:

- 300 dpi → ~84.7 µm
- 600 dpi → ~42.3 µm
- 1200 dpi → ~21.2 µm

---

## 13. Minimale Strukturgröße

Zonenbreite:

Δr ≈ λ * f / (2r)

Grenze:

minFeatureSize ≥ 2–4 Pixel

---

## 14. Materialparameter

Wichtige Werte:

- Brechungsindex
- Transparenz
- Streuung
- Absorption
- Schichtdicke

Typische n-Werte:

- Luft: 1.0
- Wasser: 1.33
- Acryl: 1.49
- PET: 1.57
- Glas: 1.45–1.55

---

## 15. Streuschicht (Milchglas)

Effekt:

- reduziert Kontrast
- erzeugt weichere Projektion
- verschlechtert Fokus

Modell:

- Faltung mit Streukern (Blur)

---

## 16. Software-Funktionen (Übersicht)

Die Software sollte mindestens folgende Berechnungen kapseln:

- calculateZonePlate(f, λ)
- calculateFresnelLens(f, n)
- calculatePhasePattern(targetPoints, sunDirection)
- generateHexGrid(cellSize)
- combinePatterns(patterns)
- rasterizeToDPI(pattern, dpi)
- simulateProjection(pattern, environment)

---

## 17. Wichtige Grenzen

- Druckauflösung begrenzt Detail
- Sonnenwinkel verändert Fokus stark
- Überlagerungen reduzieren Effizienz
- Phasenstrukturen schwer druckbar
- reale Materialien streuen Licht

---

## 18. Empfohlene Default-Werte

- λ = 550 nm
- dpi = 600 oder höher
- minFeatureSize = 3 Pixel
- einfache binäre Zonenplatte für erste Version

---

Diese Seite bildet die Grundlage für alle Berechnungsfunktionen der Anwendung.
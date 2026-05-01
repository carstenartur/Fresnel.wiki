# Core Functions

---

## calculateZonePlate

Beschreibung:
Erzeugt eine binäre Fresnel-Zonenplatte.

Inputs:
- wavelength (λ)
- focalLength (f)
- resolution

Output:
- 2D boolean array

Formel:
r_m = sqrt(m * λ * f)

---

## calculateFresnelLens

Beschreibung:
Erzeugt Höhenprofil einer Fresnel-Linse.

Inputs:
- f
- n

Output:
- height map

---

## calculateOPD

Beschreibung:
Berechnet optische Weglänge.

Inputs:
- point (x,y)
- target
- lightDirection

Output:
- OPD-Wert

---

## calculatePhasePattern

Beschreibung:
Erzeugt Phasenverteilung für Zielpunkte.

Inputs:
- targetPoints[]
- sunVector

Output:
- phase map

---

## combinePatterns

Beschreibung:
Überlagert mehrere Muster.

---

## rasterize

Beschreibung:
Konvertiert Float → Druckbild

Diese Seite beschreibt die wichtigsten optischen Berechnungsgrundlagen für Fresnel-Linsen, Fresnel-Zonenplatten, Fensterfolien, Projektionsmuster und hologrammähnliche Anwendungen.

---

## 1. Koordinatensystem

Die Folie liegt in der Ebene:

x-y-plane, z = 0

Ein Punkt auf der Folie:

A = (x, y, 0)

Ein Zielpunkt oder Fokuspunkt:

P = (px, py, pz)

Ein einfallender Lichtstrahl wird als normierter Richtungsvektor beschrieben:

s = (sx, sy, sz)

---

## 2. Dünne-Linsen-Gleichung

Für eine ideale dünne Linse gilt:

1/f = 1/g + 1/b

Dabei ist:

- f = Brennweite
- g = Gegenstandsweite
- b = Bildweite

Für Sonnenlicht kann meistens angenommen werden:

g ≈ ∞

Daraus folgt:

b ≈ f

---

## 3. Abbildungsmaßstab / Vergrößerung

Der Abbildungsmaßstab ist:

M = b / g

Mit Vorzeichenkonvention:

M = -b / g

Bedeutung:

- |M| < 1 → verkleinertes Bild
- |M| = 1 → gleich großes Bild
- |M| > 1 → vergrößertes Bild

Für Projektionsanwendungen:

imageSize = objectSize * |M|

oder bei Winkelprojektion:

imageSize ≈ projectionDistance * tan(angle)

---

## 4. Numerische Apertur

Die numerische Apertur beschreibt, wie stark Licht gesammelt oder fokussiert wird.

Für Luft:

NA ≈ sin(α)

Mit:

α = atan((D / 2) / f)

Also:

NA ≈ sin(atan(D / (2f)))

Für kleine Winkel näherungsweise:

NA ≈ D / (2f)

Dabei ist:

- D = Durchmesser der optischen Struktur
- f = Brennweite

---

## 5. Beugungsbegrenzte Auflösung

Die kleinste theoretisch auflösbare Struktur wird durch Beugung begrenzt.

Rayleigh-Kriterium:

δ = 1.22 * λ / (2 * NA)

Alternativ für eine kreisförmige Apertur:

δ ≈ 1.22 * λ * f / D

Dabei ist:

- δ = minimale auflösbare Struktur im Fokus
- λ = Wellenlänge
- f = Brennweite
- D = Aperturdurchmesser

Wichtig:

Je größer die Apertur D, desto besser die Auflösung.
Je größer die Brennweite f, desto schlechter die Auflösung.
Je größer die Wellenlänge λ, desto schlechter die Auflösung.

---

## 6. Airy-Disk / Fokuspunktgröße

Der ideale Fokuspunkt ist kein mathematischer Punkt, sondern ein Beugungsscheibchen.

Radius des Airy-Scheibchens:

r_airy = 1.22 * λ * f / D

Durchmesser:

d_airy = 2.44 * λ * f / D

Dieser Wert ist die theoretische Untergrenze der Fokusgröße.

In der Praxis wird der Fokus zusätzlich vergrößert durch:

- Druckauflösung
- Materialstreuung
- chromatische Aberration
- ungenaue Ausrichtung
- Sonnenausdehnung
- Oberflächenfehler

---

## 7. Fresnel-Zonenplatte: Zonenradien

Für eine Fresnel-Zonenplatte gilt näherungsweise:

r_m = sqrt(m * λ * f)

Genauer:

r_m = sqrt(m * λ * f + (m² * λ²) / 4)

Dabei ist:

- r_m = Radius der m-ten Zone
- m = Zonennummer
- λ = Wellenlänge
- f = Brennweite

---

## 8. Zonenbreite

Die Breite der Fresnel-Zonen nimmt nach außen ab.

Näherung:

Δr ≈ λ * f / (2r)

Die äußeren Zonen bestimmen die maximale Auflösung, sind aber auch am schwersten druckbar.

Eine Zone sollte mindestens mehrere Druckpixel breit sein:

minFeatureSize >= 2 bis 4 Druckpixel

---

## 9. Druckauflösung

Pixelgröße:

pixelSize_mm = 25.4 / dpi

Beispiele:

- 300 dpi → 84.7 µm
- 600 dpi → 42.3 µm
- 1200 dpi → 21.2 µm
- 2400 dpi → 10.6 µm

Eine Struktur ist praktisch nur sinnvoll druckbar, wenn gilt:

featureSize >= 2 * pixelSize

Besser:

featureSize >= 3 bis 4 * pixelSize

---

## 10. Chromatische Aberration

Die Brennweite einer diffraktiven Fresnel-Zonenplatte hängt stark von der Wellenlänge ab.

Für eine Zonenplatte gilt näherungsweise:

f(λ) ∝ 1 / λ

Wenn die Struktur für λ0 berechnet wurde:

f(λ) = f0 * λ0 / λ

Beispiel:

- λ0 = 550 nm
- f0 = 2.0 m
- rotes Licht λ = 650 nm

Dann:

f_red = 2.0 m * 550 / 650 ≈ 1.69 m

Für blaues Licht λ = 450 nm:

f_blue = 2.0 m * 550 / 450 ≈ 2.44 m

Das bedeutet:

- Rot fokussiert näher
- Blau fokussiert weiter entfernt
- Weißes Sonnenlicht erzeugt keinen perfekten gemeinsamen Fokus

---

## 11. Chromatische Unschärfe

Die Fokusverschiebung zwischen zwei Wellenlängen ist:

Δf = f(λ1) - f(λ2)

Für Weißlicht sollte die Software optional mehrere Wellenlängen simulieren:

- 450 nm blau
- 550 nm grün
- 650 nm rot

Die finale Intensität kann als Summe berechnet werden:

I_total = I_blue + I_green + I_red

Optional gewichtet nach Sonnen- oder Augenempfindlichkeit.

---

## 12. Refraktive chromatische Aberration

Bei refraktiven Fresnel-Linsen hängt die Brennweite vom Brechungsindex ab.

Der Brechungsindex n ist wellenlängenabhängig:

n = n(λ)

Da die Linsenwirkung etwa proportional zu n - 1 ist:

f(λ) hängt von n(λ) ab

Typischer Effekt:

- Blaues Licht wird stärker gebrochen
- Rotes Licht wird schwächer gebrochen

Bei diffraktiven und refraktiven Elementen ist die chromatische Aberration entgegengesetzt gerichtet.

---

## 13. Optische Weglängendifferenz

Für einen Zielpunkt P und einen Folienpunkt A:

distance(A, P) = sqrt((x - px)² + (y - py)² + pz²)

Bei senkrechtem Einfall:

OPD(x, y) = distance(A, P) - pz

Bei schrägem Einfall mit Lichtvektor s:

OPD(x, y) = distance(A, P) - dot(A, s)

Die Phase ergibt sich aus:

φ(x, y) = 2π * OPD(x, y) / λ

---

## 14. Phasenprofil

Ein ideales Phasenprofil ist:

phase(x, y) = mod(2π * OPD(x, y) / λ, 2π)

Für binäre Strukturen:

binary(x, y) = phase(x, y) < π

Für Graustufen- oder Höhenprofile:

height(x, y) = phase(x, y) * λ / (2π * (n - 1))

---

## 15. Höhenprofil einer refraktiven Fresnel-Linse

Optische Wegdifferenz:

OPD(x, y) = sqrt(x² + y² + f²) - f

Höhe:

h(x, y) = OPD(x, y) / (n - 1)

Fresnel-Reduktion:

h_fresnel(x, y) = h(x, y) mod h_step

Für eine 2π-Phasenhöhe:

h_step = λ / (n - 1)

Für eine π-Phasenhöhe:

h_pi = λ / (2 * (n - 1))

---

## 16. Lichtstärke und Intensität

Die Intensität im Fokus hängt ab von:

- Aperturfläche
- Transmission des Materials
- Effizienz der Struktur
- Streuung
- spektraler Verteilung
- Ausrichtung zur Sonne

Aperturfläche:

A = π * (D / 2)²

Für eine hexagonale Zelle mit Radius R:

A_hex = (3 * sqrt(3) / 2) * R²

---

## 17. Effizienz verschiedener Strukturen

Grobe qualitative Einordnung:

- binäre Amplituden-Zonenplatte: niedrigere Effizienz
- binäre Phasen-Zonenplatte: besser
- mehrstufige Phasenplatte: noch besser
- kontinuierliches Phasenprofil: theoretisch am besten

Für die erste Software-Version reicht oft:

- binär
- Graustufen
- optional Dithering

---

## 18. Sonnenausdehnung

Die Sonne ist keine Punktlichtquelle.

Der scheinbare Winkeldurchmesser der Sonne beträgt ungefähr:

θ_sun ≈ 0.53°

Das führt zu einer zusätzlichen Fokusverbreiterung:

blur_sun ≈ f * tan(θ_sun)

Für kleine Winkel:

blur_sun ≈ f * θ_sun_rad

Mit:

θ_sun_rad ≈ 0.00925 rad

Beispiel:

f = 2 m

blur_sun ≈ 2 m * 0.00925 ≈ 18.5 mm

Das bedeutet:

Bei direktem Sonnenlicht ist ein extrem kleiner Fokuspunkt praktisch nicht erreichbar, selbst wenn die Optik perfekt wäre.

---

## 19. Projektion auf eine Fläche

Für eine Projektionsfläche in Abstand z:

Ein Zielpunkt auf der Projektionsfläche:

P = (px, py, z)

Das optische Muster wird so berechnet, dass Licht an P konstruktiv interferiert.

Für mehrere Bildpunkte:

complexField(x, y) = Σ brightness_k * exp(i * phase_k(x, y))

Intensität:

I(x, y) = |complexField(x, y)|²

Für binären Druck:

pixel = I(x, y) > threshold

oder:

pixel = dither(I(x, y))

---

## 20. Auflösung des projizierten Bildes

Die projizierte Bildauflösung wird begrenzt durch:

- Beugung
- Aperturgröße
- Druckauflösung
- Sonnenausdehnung
- chromatische Aberration
- Streuung des Materials
- Abstand zur Projektionsfläche

Eine grobe effektive Auflösung kann abgeschätzt werden als:

resolutionLimit = max(
    diffractionBlur,
    printBlur,
    chromaticBlur,
    sunBlur,
    materialBlur
)

---

## 21. Druckbedingte Unschärfe

Druckpixelgröße:

p = 25.4 mm / dpi

Wenn die kleinste Struktur nur wenige Pixel breit ist, entstehen Fehler durch:

- Treppeneffekte
- Tintenverlauf
- unklare Kanten
- Rasterung
- Druckerinterpolation

Praktische Druckunschärfe:

printBlur ≈ 2p bis 4p

---

## 22. Chromatische Fokusunschärfe auf Projektionsebene

Wenn die Projektionsfläche bei f0 liegt, aber andere Wellenlängen bei f(λ) fokussieren, entsteht Defokus.

Grobe Näherung:

chromaticBlur ≈ D * |Δz| / f

Dabei ist:

- D = Aperturdurchmesser
- Δz = Fokusabweichung
- f = nominale Brennweite

---

## 23. Akzeptanzwinkel

Eine berechnete Struktur funktioniert nur für einen begrenzten Einfallswinkelbereich.

Ändert sich der Sonnenwinkel um Δθ, verschiebt sich der Fokus ungefähr um:

shift ≈ f * tan(Δθ)

Für kleine Winkel:

shift ≈ f * Δθ_rad

Beispiel:

f = 2 m
Δθ = 1° = 0.01745 rad

shift ≈ 35 mm

Das ist für Sonnenanwendungen sehr wichtig.

---

## 24. Wabenzellen und lokale Fokusberechnung

Jede Wabenzelle kann separat berechnet werden.

Für eine Zelle mit Mittelpunkt C:

localX = x - cx
localY = y - cy

Dann kann jede Zelle eigene Parameter haben:

- focalLength
- targetPoint
- sunVector
- wavelength
- patternType
- phaseOffset

Das ermöglicht mehrere Projektionen auf einem Fenster.

---

## 25. Praktische Default-Werte

Empfohlene Startwerte:

- λ0 = 550 nm
- RGB-Simulation: 450 nm, 550 nm, 650 nm
- dpi = 600 oder 1200
- minFeatureSize = 3 Pixel
- cellDiameter = 300 bis 500 mm
- focalLength = 1 bis 5 m
- patternType = binary amplitude für MVP
- später: binary phase / grayscale phase

---

## 26. Validierungsregeln

Die Software sollte Eingaben prüfen:

- focalLength > 0
- wavelength > 0
- dpi > 0
- apertureDiameter > 0
- minFeatureSize >= 2 pixel
- targetDistance > 0
- sunVector muss normiert sein
- material.n > 1 für refraktive Höhenprofile

Warnungen:

- äußere Zonen kleiner als Druckauflösung
- chromatische Aberration hoch
- Sonnenunschärfe größer als gewünschter Fokus
- Fokus außerhalb des Zielbereichs
- Projektionsbild feiner als physikalisch möglich

---

## 27. Wichtige Softwarefunktionen

Diese mathematischen Grundlagen sollten mindestens in folgende Funktionen übersetzt werden:

- calculateLensEquation(f, g)
- calculateMagnification(g, b)
- calculateNumericalAperture(D, f)
- calculateDiffractionLimit(λ, D, f)
- calculateAiryDiskDiameter(λ, D, f)
- calculateZoneRadius(m, λ, f)
- calculateZoneWidth(r, λ, f)
- calculatePixelSize(dpi)
- calculateSunBlur(f)
- calculateChromaticFocalShift(f0, λ0, λ)
- calculateOPD(point, target, lightDirection)
- calculatePhase(OPD, λ)
- calculateHeightFromPhase(phase, λ, n)
- calculateAcceptanceShift(f, deltaAngle)
- estimateEffectiveResolution(...)
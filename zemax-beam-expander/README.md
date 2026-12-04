# 5x Galilean laser beam expander (Zemax)

A 5x Galilean beam expander for a 633 nm HeNe laser, built and optimised in Zemax OpticStudio as a
learning project: a 4 mm input beam expanded to 20 mm, with the lens separation optimised to
collimate the output.

**Textbook Galilean design, used to practise optimisation. Not an original design.**

## Design

- Galilean arrangement: negative lens first, positive lens second. No internal focus, so it suits
  a real laser.
- Two N-BK7 plano lenses, f1 = -20 mm and f2 = +100 mm. Magnification = |f2 / f1| = 5x.
  These are stock-like focal lengths, not a specific vendor part number. The traced beam footprint at
  the last surface comes out at 20.36 mm diameter, slightly above the nominal 20 mm because of the
  aberration in the singlets.
- Both plane faces point toward the incoming light; the curved faces face the output. The
  orientation comparison below shows why.
- Sequential mode, single wavelength 0.633 um, one on-axis field, aperture by Entrance Pupil
  Diameter = 4 mm, stop on surface 1.

## Lens data

| Surface | Comment | Radius (mm) | Thickness (mm) | Glass |
| --- | --- | --- | --- | --- |
| OBJ | object at infinity | Infinity | Infinity | - |
| 1 (STOP) | negative lens, front | Infinity | 2.0 | N-BK7 |
| 2 | negative lens, back | 10.3 | 77.2188 (optimised gap) | - |
| 3 | positive lens, front | Infinity | 4.0 | N-BK7 |
| 4 | positive lens, back | -51.5 | - | - |

Starting gap was 77.350 mm (solved paraxially so the output is collimated at 633 nm).

## Optimisation

- Variable: the air gap between the two lenses.
- Merit function: wavefront (Wavefront / RMS / Centroid), plus the collimation condition.
- Gap moved from **77.350 mm to 77.2188 mm** (the value stored in the design file).
- Wavefront error at the exit pupil:

| | Before | After |
| --- | --- | --- |
| RMS | 0.329 waves | **0.083 waves** |
| Peak to valley | 1.331 waves | 0.289 waves |

- The λ/14 Maréchal criterion for a diffraction-limited system is about 0.07 waves RMS, so the
  optimised design is close to it. The residual is spherical aberration from using singlets.

## Orientation comparison

The large lens was flipped (curved face toward the incoming light) and the system re-optimised:
wavefront RMS **1.27 waves**, about 15x worse. Plane face first is the better orientation, because it
puts the curved surface where it bends the beam less.

## Files

- `design/beam-expander.zmx` - the OpticStudio file (saved by OpticStudio 2025 R1; text is UTF-16)
- `report/beam-expander-report.pdf` - short project report: purpose, method, results and limitations (English, then Arabic)
- `lens-data/beam_expander_lens_data.txt` - the lens data above in text form
- `results/wavefront-map.png` - Wavefront Map after optimisation: RMS 0.0827 waves, PV 0.2889 waves
- `results/wavefront-before.jpg`, `results/wavefront-after.jpg` - phone photos of the same map before
  (RMS 0.3294, PV 1.331) and after optimisation
- `results/footprint-diagram.png` - output beam footprint at the last surface, 20.36 mm diameter

## Limitations

- Textbook design; the value is in building, optimising and comparing it, not in novelty.
- Two singlets only: no tolerancing, no coating or thermal analysis.

# 3 GHz inset-fed patch on FR-4

Single rectangular patch for 3.0 GHz on 1.6 mm FR-4, fed by a 50 Ω microstrip line through an inset. Designed and simulated in CST; boards ordered, not measured yet.

![model](img/geometry.png)

## How it works (short)
A patch is a piece of microstrip line open at both ends. The wave reflects from the edges and forms a standing wave, so the patch is a resonator with L ≈ λg/2: voltage maxima in antiphase at the edges, a null in the middle. The fringing fields at the two edges radiate; their vertical parts cancel and the horizontal parts add, so the patch behaves like two in-phase slots W × h spaced by L. Fringing also makes the patch electrically longer, which is why the physical L is a bit shorter than λg/2.

![E-field](img/e-field.png)

## Starting dimensions
Standard formulas with ε_r = 4.4 (a placeholder until I get the board house value):

| | Formula | Value |
|---|---|---|
| W | c/(2f)·√(2/(ε_r+1)) | 30.4 mm |
| ε_eff | (ε_r+1)/2 + (ε_r−1)/2·(1+12h/W)^(−1/2) | 4.03 |
| ΔL | Hammerstad | 0.74 mm |
| L | c/(2f√ε_eff) − 2ΔL | 23.4 mm |

Feed: 50 Ω line, 3 mm wide. The input resistance is hundreds of ohms at the edge and close to zero in the centre, so somewhere in between it is 50 Ω — the inset depth x₀ picks that point. Ground plane 60 × 60 mm.

![top view](img/top-view.png)

## Simulation
- First run resonated at 2.975 GHz. Since f·L ≈ const, I shortened L to 23.3 mm → resonance exactly at 3.0 GHz.
- Port line impedance 50.5 Ω, so the 3 mm line width is right.
- x₀ sets the matching and barely moves the frequency. For x₀ = 6…10 mm S11 goes from −17.6 to −4.8 dB; the best is x₀ = 7 mm (S11 ≈ −37…−41 dB).

| S11, final | S11 vs x₀ = 6…10 mm |
|---|---|
| ![](img/s11.png) | ![](img/s11-x0-sweep.png) |

## Radiation pattern
Maximum is broadside: both slots are the same distance away, so the waves add in phase. Little goes down because the ground acts as a mirror. Along the feed line (φ = 0) the beam is wider, 90.4°; across it (φ = 90) 83.5°, because near the horizon the field there is parallel to the ground and gets suppressed. The φ = 0 cut is asymmetric because the feed line sits on one side. The pattern doesn't change with x₀ — the feed changes matching, not the beam.

| φ = 0 | φ = 90 | 3D |
|---|---|---|
| ![](img/pattern-phi0.png) | ![](img/pattern-phi90.png) | ![](img/pattern-3d.png) |

| Parameter | Value |
|---|---|
| Resonance | 3.0 GHz |
| Bandwidth, S11 < −10 dB | ≈ 50 MHz (≈ 1.7 %) |
| Directivity | 6.85 dBi |
| Radiation efficiency | −3.5 dB (≈ 44 %) |
| Gain | ≈ 3.3 dBi |
| Back lobe | ≈ −17 dB |

Only ~44 % efficiency: more than half the power heats the FR-4 (tanδ = 0.02). That's why real microwave antennas use Rogers-type laminates.

## Sensitivity to ε_r
Sweeping ε_r from 4.2 to 4.7 moves the resonance from ≈ 3.065 to ≈ 2.905 GHz, about −32 MHz per +0.1, while matching stays almost the same. A ±0.2 FR-4 spread means ±65 MHz — more than the antenna bandwidth. So before ordering I need the manufacturer's ε_r and a re-tuned L.

![er sweep](img/s11-er-sweep.png)

## Status / next
Works in simulation: resonance at 3.0 GHz, good match, wide broadside beam, as the two-slot model predicts. Limits are the narrow band and low efficiency of FR-4.
Before ordering I took ε_r = 4.6 for the JLCPCB laminate and re-tuned L to 22.75 mm. I also ordered a second version with L = 23 mm in case the real ε_r is lower.
Next: solder the SMA edge connectors → measure S11 on a VNA (expect a weak dip near 2.4 GHz from the parasitic mode along W).

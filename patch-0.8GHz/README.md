# 0.8 GHz patch and two-patch arrays on RT/duroid 5880

University lab project: an inset-fed patch for 0.8 GHz, then two-element arrays in the E-plane and in the H-plane. CST, frequency-domain solver. Simulation only — the board would be ~300 × 225 mm and Rogers 5880 isn't available at my PCB house.

## Input data

| | |
|---|---|
| f₀ / λ₀ | 0.8 GHz / 374.7 mm |
| Substrate | RT/duroid 5880, ε_r = 2.2, tanδ = 0.0009, h = 1.524 mm |
| Copper | 35 µm |

## Calculation
Line widths/lengths from the CST "Calculate analytical line impedance" macro (thick microstrip), patch and inset from an online calculator (Next Antennas), bend chamfer from rftools.io.

| Z₀, Ω | W, mm | ε_eff | L (90°), mm |
|---|---|---|---|
| 100 | 1.298 | 1.75 | 70.72 |
| 50 | 4.662 | 1.87 | 68.50 |

Patch: W = 148.13 mm, L = 126.16 mm, inset y₀ = 28.85 mm with 1.3 mm gaps, 100 Ω feed. Edge impedance 244.6 Ω, input 100 Ω at 0.8 GHz. Ground 0.8λ × 0.6λ = 299.8 × 224.8 mm.

## Single patch
Parametric model, YZ magnetic symmetry plane, waveguide port sized with k = 6.6.

![patch](img/patch-model.png)

- The calculated model resonated at **0.758 GHz** — 5 % low, because of the inset slots. Swept L → **L = 123 mm**.
- With default mesh adaptation (at 0.9 GHz) the resonance jumped by up to ±15 MHz between runs. Adapting the mesh at 0.8 GHz fixed it.
- Matching is stable for y₀ = 27…31 mm (−18…−23 dB), so y₀ stayed 28.85 mm.
- Surface current runs along Y: maximum in the middle of L, nulls at the radiating edges — a half-wave resonator, as expected.

| S11 | Pattern (gain, co-pol) | Surface current |
|---|---|---|
| ![](img/patch-s11.png) | ![](img/patch-pattern.png) | ![](img/patch-current.png) |

## Array in the E-plane
Patch mirrored about Y = 0, 50 Ω discrete port at (0; L0). The path to the second patch is longer by 2·L0 = λg/2, which compensates the antiphase of the mirrored copy; two 100 Ω inputs in parallel give 50 Ω. L re-tuned to 123.3 mm. Some L-sweep runs showed a double resonance (0.755 and 0.80 GHz) — cause not found.

| Model | Pattern, E-plane |
|---|---|
| ![](img/e-array-model.png) | ![](img/e-array-pattern.png) |

## Array in the H-plane
T-divider: 50 Ω line (4.662 mm) splitting into two 100 Ω lines, bend chamfered (a = 1.884 mm). Patch mirrored about X = 0.4λ (0.8λ = 300 mm between centres). L = 123.56 mm (at 123 mm it resonated at 0.8065 GHz).

| Model | S11 | Pattern |
|---|---|---|
| ![](img/h-array-model.png) | ![](img/h-array-s11.png) | ![](img/h-array-pattern.png) |

## Comparison

| | Patch | E-plane array | H-plane array |
|---|---|---|---|
| L, mm | 123.0 | 123.3 | 123.56 |
| VSWR at 0.8 GHz | 1.85 | 2.37 | 1.75 |
| Bandwidth (VSWR < 2), % | 0.65 | 0.60 | 0.68 |
| Gain, dBi | 6.89 | 8.97 | 9.93 |
| Front-to-back, dB | 19.5 | 12.8 | 17.9 |
| Cross-pol, dB | −18.0 | −12.7 | −17.5 |
| Radiation efficiency, % | 73.6 | 69 | 74 |

## Takeaways
1. Analytical L came out too long (resonance 5 % low because of the inset slots); optimised 126.16 → 123 mm.
2. Very narrow band (~0.65 %) because the substrate is electrically thin (h/λ₀ ≈ 0.004). The band is comparable to mesh error (±3–5 MHz) and ε_r tolerance (±0.02 → ±3.6 MHz).
3. Adapt the mesh at the working frequency, otherwise results drift by up to ±15 MHz.
4. E-plane array halves the E-plane beamwidth (77.4° → 38.3°) but gives only +2.1 dB gain and worse front-to-back and cross-pol — probably stronger mutual coupling and the asymmetric λg/2 feed.
5. H-plane array with a symmetric T-divider gives the full +3.0 dB (9.93 dBi) while keeping the single patch's front-to-back, cross-pol and efficiency — the best of the three.

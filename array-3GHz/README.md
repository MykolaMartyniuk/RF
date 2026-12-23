# 3 GHz two-patch array on FR-4

Two copies of the [3 GHz patch](../patch-3GHz) fed in phase from one 50 Ω port. Designed and simulated in CST; boards ordered, not measured yet.

![model](img/geometry.png)

## Array factor
The phase shift between the two patches comes from the different path lengths to the observer. Two equal waves with phase difference ψ add up to

ψ = (2π/λ₀)·d·sinθ, AF(θ) = |cos(ψ/2)|

Calculating AF by hand for a few spacings d already shows the rough pattern shape: where the patches cancel, where the peak is, and when a second lobe appears. Array pattern = single patch pattern × AF; with the patches placed side by side, AF only acts in the H-plane.

![AF sketch](img/array-factor-sketch.png)

I started with d = 0.6 λ₀ = 60 mm as a middle ground (beam already narrower, side lobes still small) and left the final choice to a sweep.

## Feed: λ/4 transformer
Two 50 Ω patches in parallel give 25 Ω against a 50 Ω source: Γ = −1/3, S11 ≈ −9.5 dB, more than 10 % reflected. Instead of re-matching the patches I used a quarter-wave transformer: two smaller steps instead of one big one. Each step reflects; the two reflections are equal in magnitude, and the second one travels an extra λg/2 and comes back in antiphase, so they cancel.

- equal magnitudes: Z_T = √(50·25) ≈ 35.4 Ω → W = 5.2 mm
- antiphase: 2·λg/4 = λg/2 → 180°; with ε_eff ≈ 3.49, λg = 53.6 mm → L_T ≈ 13.4 mm

## First run
- S11 dip slightly off, at ~2.985 GHz.
- H-plane beam narrowed, as expected.
- E-plane beam tilted to one side, maximum at 18°. My guess: the feed bus, transformer and lines are all on one side of the patches. The surface currents show current crowding at the bus corners and at the T-junction — a likely source of parasitic radiation.

![currents](img/surface-current.png)

Compared with the single patch: directivity 6.85 → 9.38 dBi, gain 3.3 → 5.6 dBi, total efficiency 44.5 % → 40.5 %.

## Sweeps
- **Ls** (patch feed length from the bus, 5…20 mm). Ls = 5 mm gives the dip exactly at 3 GHz, low reflection and the smallest board. Ls works as a matching knob: in the array the patches are no longer exactly 50 Ω, so these line sections transform the impedance. Ls barely affects the E-plane tilt → the tilt is not from the bus being close to the patch edge, more likely radiation from the feed network itself.
- **d** (0.5 / 0.6 / 0.7 λ₀). Mutual coupling between patches is very small even at 0.5 λ₀, much weaker than the effect of Ls. 0.5 λ₀: slightly wider beam, no side lobes, a bit lower directivity. 0.7 λ₀: narrowest beam, side lobes visible. No hard requirement and board cost matters to me → **d = 0.5 λ₀ = 50 mm**.

![Ls sweep](img/s11-ls-sweep.png)

For d = 0.5 λ₀ the E-plane tilt is not critical: 9.0 dBi at 11° vs 8.77 dBi at 0°, a 0.23 dB difference (~5 % power).

## Final design (d = 50 mm, Ls = 5 mm)

| S11 | H-plane | E-plane | 3D |
|---|---|---|---|
| ![](img/s11.png) | ![](img/pattern-h-plane.png) | ![](img/pattern-e-plane.png) | ![](img/pattern-3d.png) |

| Parameter | Value |
|---|---|
| Resonance | 3.0 GHz |
| S11 at 3 GHz | ≈ −39 dB |
| Bandwidth, S11 < −10 dB | ≈ 105 MHz (≈ 3.5 %, read from the plot) |
| Directivity | 9.0 dBi (8.77 dBi at 0°) |
| Radiation efficiency | −3.06 dB (≈ 49 %) |
| Gain | ≈ 5.9 dBi |
| Beamwidth E / H | 81.9° / 51.5° |
| Back lobe (H-plane) | −20.3 dB |
| Board | ≈ 70 × 110 mm |

Directivity is 2.15 dB above the single patch and 0.38 dB below the d = 60 mm version (wider H-plane beam). Radiation and total efficiency almost coincide, so the match at 3 GHz is very good.

**Open question:** why is the array's efficiency higher than the single patch's? Untested guess: the neighbouring patch increases each element's radiation resistance, so energy leaves into space faster and has less time to burn in the FR-4.

## Next
Before ordering I re-tuned the patches to L = 22.75 mm for ε_r = 4.6, same as the single patch. Next: solder the SMA connector and measure.

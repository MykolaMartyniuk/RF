# 3 GHz Wilkinson divider on FR-4

Equal split, in-phase 1 → 2 divider for 3 GHz; intended as a feed network for antenna arrays. Designed and simulated in CST; boards ordered, not measured yet.

![geometry](img/geometry.png)

## How I understand it
A T-junction with three additions:

1. **Matching.** The input is 50 Ω, so each of the two parallel branches must look like 100 Ω, while the outputs themselves are 50 Ω. Two quarter-wave transformers of √(100·50) = 70.7 Ω do that.
2. **Output isolation.** If both outputs carry the same voltage and phase, a 100 Ω resistor between them has no voltage across it — no current, as if it weren't there. But if something reflects back into port 2, it reaches port 3 two ways: through the resistor (in phase) and through the two λ/4 arms (180° shifted). They cancel. The input is not protected from that reflection — it gets its half.
3. **Why exactly 100 Ω** — via even/odd modes.
   - Even mode: both sides at the same potential, no current across the symmetry axis → cut the circuit there. The resistor does nothing; we have half the circuit.
   - Odd mode: +V on one side, −V on the other, 0 in the middle. The middle of the resistor and the T-junction are both on the axis → virtual ground. The input sees an arm shorted to ground; through λ/4 that short looks like an open from the output side. So port 2 sees only its half of the resistor, and for no reflection that half must be 50 Ω → R = 2·50 = 100 Ω.

| Parameter | Meaning | Ideal at 3 GHz |
|---|---|---|
| S11 | reflected at the input | below −20 dB |
| S21, S31 | delivered to each output | −3 dB (half the power) |
| S23 | leakage output → output | below −20 dB |

Plus S21 and S31 phases must match so both loads get the signal in phase.

## Calculation
Line widths from a microstrip calculator (Next Antennas) with standard FR-4 settings and ε_r = 4.6 as an estimate for JLC laminate:

| Z, Ω | W, mm | ε_eff | λg/4, mm |
|---|---|---|---|
| 50 | 2.912 | 3.50 | 13.36 |
| 70.7 | 1.503 | 3.30 | 13.76 |

Checked in a schematic simulator with a real microstrip substrate (not an ideal TL in mm — that ignores the substrate and shifts the frequency): S11 = −45 dB, S21 = S31 = −3.15 dB at 3 GHz, so the transformer length is right even with material loss.

The ring shape keeps the two 70.7 Ω arms from running parallel next to each other — otherwise they couple and spoil the isolation.

## CST model
Parametric: gap g = 1 mm for the 0603 resistor, clearance between the output lines and the ring, enough input line length to avoid extra coupling and leave room for the port. The output stubs are parametrised in Y from the ring's inner radius to the top edge of the output line. Resistor as a lumped element, three waveguide ports.

## Tuning
The first run worked at **~3.6 GHz**: the input line and the output stubs "ate" part of the arc, so the arms were electrically too short.

![first run](img/s11-first-run.png)

Swept the arm length Lq. S11 and S23 depend strongly on it; S21/S31 almost don't (that's set by the FR-4 loss). Best: **Lq = 17 mm** instead of the calculated 13.76 mm.

| S11 vs Lq | S23 vs Lq |
|---|---|
| ![](img/s11-lq-sweep.png) | ![](img/s23-lq-sweep.png) |

## Result at 3 GHz

| S-parameters | S21 / S31 phase |
|---|---|
| ![](img/s-params-final.png) | ![](img/phase-s21-s31.png) |

| Parameter | Value |
|---|---|
| S11 | ≈ −22 dB |
| S21 = S31 | ≈ −3.5 dB, identical phase |
| S23 | ≈ −35 dB |

~0.5 dB excess loss from FR-4 and the bends/T-junction. An ε_r spread of 4.4–4.6 shifts the centre by ~2 % (~60 MHz) — not critical for a divider.

The field plots show it clearly: driven from port 1 the power splits evenly; driven from an output, almost nothing appears at the other output.

| Port 1 driven | Port 2 driven |
|---|---|
| ![](img/field-port1.png) | ![](img/field-port2.png) |

## Next
The board is ordered together with the antennas. Next: solder the SMA connectors and the 0603 100 Ω resistor → measure.

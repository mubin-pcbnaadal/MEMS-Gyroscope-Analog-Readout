# HiPSTr — Low-Noise Readout of a Matched-Mode MEMS Gyroscope

M2 Integrated Circuits and Systems (ICS), Université Paris-Saclay
**HiPSTr — Final Laboratory**

**Authors:** Hafiz Muhammad Hammad, Mubinur Rashid Tahjib
**Date:** 9 December 2026

## Overview

This repository contains the LTspice design files, simulation outputs, and final
report for a discrete analog readout circuit for a vibratory **MEMS gyroscope**
with matched drive and sense modes near **8.035 kHz**.

The readout is built around **three transimpedance amplifiers (TIAs)** — one per
sense electrode (North, South) and one for the drive pick-off (East) — followed
by a **DC-coupled differential stage**, all using four **ADA4622-1** precision
JFET-input op-amps. The drive and sense mechanical modes are represented with
**Butterworth–Van Dyke (BVD)** equivalent circuits and verified against hand
(analytical) calculations.

### Headline results (±5 V supply, LTspice simulation)

| Quantity | Value |
|---|---|
| Differential sensitivity | 249.8 mV/(rad/s) |
| Angular-rate noise density | 1.9338 × 10⁻⁵ rad/s/√Hz |
| Noise above thermomechanical (Brownian) limit | +2.38 % (analytical: +2.36 %) |
| Output noise at resonance | 4.83 µV/√Hz |
| Quiescent power | 28.6 mW |
| Measurement range (±4.75 V rails) | ≈ 15.4 rad/s (3.85 V guaranteed swing) |
| Estimated BOM cost | EUR 14.69 (24 components) |

A lower-cost, AC-coupled **ADA4001-2** alternative is also evaluated, trading
reduced supply margin for ~43 % lower amplifier cost (see *Design alternatives*
below).

---

## 1. Sensor model

![BVD equivalent models](figures/fig1_bvd_models.png)
*Figure 1 — Equivalent sense-mode (shared mechanical branch, copied to North/South
electrodes) and drive-mode (West excitation, East pick-off) BVD circuits.*

The drive and sense modes are each modeled as a motional **R‑L‑C** branch in
series with the electrode and interconnect capacitances:

| Parameter | Sense | Drive |
|---|---|---|
| Resonance | 8034.876 Hz | 8034.863 Hz |
| Quality factor | 2436.4 | 23 952 |
| Motional resistance | 12.8614 MΩ | 20.8148 MΩ |
| Motional inductance | 620.695 kH | 9.87543 MH |
| Motional capacitance | 0.632126 fF | 0.0397308 fF |
| Electrode capacitance | 345 fF | 225 fF |
| Interconnect capacitance | 10 pF | 10 pF |
| Mechanical bandwidth (calc.) | 3.298 Hz | 0.3355 Hz |

A proof-mass bias of **20.915 V** sets the matched-mode condition. North and
South sense currents are equal in magnitude and **antiphase** (shared mechanical
branch, opposite transducer gain) — this is the basis for the common-mode
rejection performed later by the difference amplifier. Electrode and cable
capacitances are kept in the electrical model specifically because they shape
the TIA's noise gain, not just its signal gain.

Design constraints imposed by the lab: Analog Devices op-amps, ±5 V supply,
R_f ≤ 1 GΩ, C_f ≥ 1 pF, and 10 pF interconnect capacitance at each electrode.

## 2. Analytical design

At T = 300.15 K and f₀ = 8034.87 Hz (ω₀ = 50 485 rad/s):

- **BVD relations:** f₀ = 1/(2π√(L_mC_m)), Q = ω₀L_m/R_m, Δf = R_m/(2πL_m)
  → sense Δf = 3.298 Hz, drive Δf = 0.3355 Hz.
- **Transduced current:** I_s = V_b·ω₀·ΔC_s/Ω = 1.9006 nA/(rad/s) (sense);
  I_d ≈ 4.8043 nA at 100 mV drive excitation.
- **Brownian current limit:** √(4kT/R_m) = 35.90 fA/√Hz (sense), giving a sense
  rate-noise floor n_B = 0.034 aF/√Hz ÷ 1.8 fF/(rad/s) = **1.8889 × 10⁻⁵ rad/s/√Hz**.
- **TIA transimpedance:** with R_f = 500 MΩ, C_f = 1.1 pF → feedback pole
  f_p = 289.4 Hz, |Z_f(f₀)| = 17.996 MΩ.
- **Stage gains:** S_TIA = I_s·|Z_f| = 34.20 mV/(rad/s); differential gain
  G = 36.5 kΩ/10 kΩ = 3.65 → S_OUT = 2·G·S_TIA = **249.7 mV/(rad/s)** (analytical),
  matching the 249.8 mV/(rad/s) LTspice result.
- **Electronic noise:** with e_n ≈ 12.05 nV/√Hz, i_n = 0.8 fA/√Hz and total input
  capacitance C_T = 15.445 pF, the equivalent input current noise is
  i_e = √(4kT/R_f + i_n² + (ω₀C_Ten)²) = **11.05 fA/√Hz**, combining in
  quadrature with the Brownian limit and a small differential-stage
  contribution to give n_tot = **1.9334 × 10⁻⁵ rad/s/√Hz** (analytical excess
  +2.36 %, vs. +2.38 % simulated).
- **DC/power:** input-bias-current offset ≈ 1 mV (typical I_B·R_f); quiescent
  power P_q = 4 · 0.66 mA · 10 V ≈ **26.4 mW** (typical), 28.6 mW simulated.

Full derivations are in Section 2 of `HiPSTr_Report.pdf`.

## 3. Final readout circuit

![Final readout circuit](figures/fig2_final_circuit.png)
*Figure 2 — Final ADA4622 readout: three TIAs (North, South, Drive/East) followed
by a DC-coupled difference amplifier producing `OUT`.*

- **TIA stage (U1/U2/U3):** R_f = 500 MΩ, C_f = 1.1 pF per channel. The resistor
  gives a DC return path and sets resistor-current noise; the C0G capacitor sets
  signal transimpedance and stabilizes the loop. At tolerance limits
  (R_f,max = 525 MΩ, C_f,min = 1.05 pF) the design stays within the 1 GΩ / 1 pF
  lab constraints.
- **Difference amplifier (U4):** 10 kΩ / 36.5 kΩ resistor pairs subtract the
  North/South TIA outputs, doubling the antiphase Coriolis signal while
  rejecting common-mode terms; gain 3.65 leaves output headroom. The stage is
  DC-coupled to minimize parts count for room-temperature operation.
- **Supplies/decoupling:** ±5 V rails (VPOS/VNEG), each op-amp supply pin gets a
  local 100 nF bypass capacitor plus 10 µF bulk decoupling per rail (CD1–CD8,
  CB1/CB2 in the schematic).
- **Layout sensitivity called out in the report:** 50 GΩ parasitic leakage in
  parallel with the 500 MΩ feedback resistor shifts DC gain by ~1 %; 0.2 pF of
  stray feedback capacitance reduces signal gain by ~15 %. A clean, guarded
  high-impedance input layout and post-build calibration are recommended.

| Quantity | Analytical | LTspice |
|---|---|---|
| Sense current per rad/s (nA) | 1.9006 | 1.9006 |
| Drive current at 100 mV (nA) | 4.8043 | 4.8043 |
| Sense bandwidth (Hz) | 3.298 | 3.297 |
| Drive bandwidth (Hz) | 0.3355 | 0.335 |
| Transimpedance at resonance (MΩ) | 17.996 | 18.007 |
| Feedback pole (Hz) | 289.4 | 289.9 |
| Sense TIA sensitivity (mV/(rad/s)) | 34.20 | 34.22 |
| Drive output (mV) | 86.46 | 86.42 |
| Differential sensitivity (mV/(rad/s)) | 249.7 | 249.8 |
| Output mechanical bandwidth (Hz) | 3.30 | 3.295 |

## 4. Frequency response and sensitivity

![BVD frequency response](figures/fig3_bvd_response.png)
*Figure 3 — Simulated BVD current responses. (a) Sense-mode current peaks at
1.9006 nA/(rad/s), −3 dB width 3.30 Hz. (b) Drive-mode current peaks at 4.8043 nA
for 0.1 V drive, −3 dB width 0.335 Hz. (c) North/South sense currents are
confirmed **antiphase (180°)**. (d) Drive-mode phase response.*

![Narrowband TIA and difference-amplifier output](figures/fig4_narrowband_output.png)
*Figure 4 — LTspice narrow-band output. (a) Individual North/South TIA outputs,
peaking at 34.22 mV/(rad/s). (b) Final differential output `OUT`, peaking at
249.8 mV/(rad/s), −3 dB bandwidth 3.30 Hz (≈ −12.05 dB conversion gain for a
1 rad/s input).*

![Wideband output and transimpedance](figures/fig5_wideband_transimpedance.png)
*Figure 5 — (a) Wideband (10 Hz–100 MHz) output magnitude: a coarse 100-point/decade
sweep under-resolves the mechanical resonance, so a 4001-point narrow sweep
(8030–8040 Hz) is overlaid to capture the true 249.8 mV peak. (b) Simulated TIA
transimpedance vs. the ideal R_f‖C_f response — they diverge above ≈0.60 MHz,
distinct from both the 289 Hz feedback pole and the 3.3 Hz mechanical bandwidth.*

## 5. Noise, stability and power

![Noise budget](figures/fig6_noise_contributions.png)
*Figure 6 — (a) Input-referred rate-noise density vs. frequency: simulated total
(19.338 µrad/s/√Hz at resonance) against the 18.889 µrad/s/√Hz Brownian
(thermomechanical) limit and the 19.33 µrad/s/√Hz analytical estimate. (b) Noise
budget by source at 8034.87 Hz, combined by root-sum-square:*

| Noise source | Contribution (µrad/s/√Hz) | Share |
|---|---|---|
| MEMS Brownian motion (R_mS) | 18.89 | 95.4 % |
| TIA op-amps (U1, U2) | 3.53 | 3.3 % |
| Feedback resistors R_f (N + S) | 2.14 | 1.2 % |
| Difference amplifier (U4, R1, R2) | 0.38 | 0.0 % |
| **Total (RSS)** | **19.34** | **100 %** |

The mechanical (Brownian) noise dominates, as intended for a well-designed
readout — the electronics add only ~2.4 % in quadrature.

![Loop gain and transient response](figures/fig7_loopgain_transient.png)
*Figure 7 — (a)/(b) Loop-gain magnitude and phase for all four feedback loops.
(c) Transient steady-state output at 14 rad/s input vs. the ±4.75 V supply rail
and the 3.85 V guaranteed-swing limit. (d) Simulated vs. analytical output
amplitude across input rate, confirming linearity up to 14 rad/s (3.497 V peak,
no clipping).*

| Loop | Crossover | Phase margin |
|---|---|---|
| North TIA (U1) | 593 kHz | 86.8° |
| South TIA (U2) | 584 kHz | 87.6° |
| Drive TIA (U3) | 584 kHz | 86.2° |
| Difference amplifier, light load | 1.66 MHz | 61.9° |
| Difference amplifier, 2 kΩ ‖ 100 pF | 1.45 MHz | 57.4° |

All four loops are stable with healthy margins; the difference amplifier is the
least-margined loop once loaded (57.4° at 2 kΩ‖100 pF). Adding 1.5 pF across
each 36.5 kΩ resistor recovers ≈78° phase margin under the same loaded test, if
more headroom is wanted.

**Measurement range.** Using the datasheet's 4.1 V peak nominal-supply swing
estimate, |Ω_max| = 4.1 / 0.2498 ≈ 16.4 rad/s. At the simulated ±4.75 V rails
(3.85 V guaranteed swing), this becomes ≈ 15.4 rad/s; the transient simulation
at 14 rad/s confirms 3.497 V peak output with no clipping. Note: a higher
differential gain increases sensitivity but *reduces* this electronic
measurement range — it's a direct trade-off. At elevated temperature, a 1.5 nA
bias current would add ≈0.75 V offset per TIA; AC-coupling the difference stage
would block this from propagating further (not implemented here, to keep the
DC-coupled design simple for room-temperature operation).

## 6. Component cost and design alternatives

| Value | Part number | Qty | EUR/ea | EUR |
|---|---|---|---|---|
| Op-amp | ADA4622-1ARZ | 4 | 2.670 | 10.680 |
| 500 MΩ | HMC1206JT500M | 3 | 0.559 | 1.677 |
| 1.1 pF | GJM1555C1H1R1WB01D | 3 | 0.178 | 0.534 |
| 10 kΩ | CRCW060310K0FKEA | 2 | 0.089 | 0.178 |
| 36.5 kΩ | CRCW060336K5FKEA | 2 | 0.089 | 0.178 |
| 100 nF | C0603C104K5RACTU | 8 | 0.142 | 1.136 |
| 10 µF | GRM21BR61E106KA73L | 2 | 0.151 | 0.302 |
| **Total** | | **24** | | **14.685** |

(Unit prices from Mouser France, December 2026.)

**ADA4622 vs. ADA4001-2 alternative** (separately simulated, AC-coupled circuit
using the same 500 MΩ / 1.1 pF TIA values but gain 4.02):

| | Primary: ADA4622 | Alternative: ADA4001-2 |
|---|---|---|
| Rated symmetric supply | ±2.5–15 V | ±5–18 V |
| Amplifiers / packages | 4 / 4 | 4 / 2 |
| Differential gain | 3.65 | 4.02 |
| Sensitivity | 249.8 mV/(rad/s) | 275.2 mV/(rad/s) |
| Rate noise | 1.9338 × 10⁻⁵ rad/s/√Hz | 1.9227 × 10⁻⁵ rad/s/√Hz |
| Brownian excess | 2.38 % | 1.79 % |
| Worst simulated phase margin | 57.4° | 79° |
| Amplifier cost | EUR 10.68 | EUR 4.58 |
| Complete BOM | EUR 14.69 | EUR 13.48 |

The ADA4001-2 is cheaper (two dual packages save 57 % on amplifier cost), has
slightly lower noise excess and better phase margin — but it's rated from
±5 V only, leaving **no downward supply-voltage margin** at the nominal ±5 V
operating point. The ADA4622 was therefore selected for its supply margin and
full characterization at ±5 V, not for lower noise.

## Repository contents

| File | Description |
|---|---|
| `HiPSTr_Report.pdf` | Final report (this README summarizes it): BVD sensor modeling, analytical hand calculations, final circuit design, frequency response, noise/stability analysis, component cost, and the ADA4001-2 alternative comparison. |
| `simulation_loopanalysis.asc` | LTspice schematic used for the loop-gain / stability analysis (`.step param SEL list 1 2 3 4`), stepping an AC injection source through each of the four feedback loops (North TIA, South TIA, Drive TIA, difference amplifier) to extract crossover frequency and phase margin per loop (Figure 7a/b, Table 3). |
| `simulation_loopanalysis.log` | LTspice run log for the loop-analysis simulation (solver settings, per-step operating-point convergence, elapsed time: 1.395 s for all 4 steps). |
| `simulation_loopanalysis.raw` | Raw AC simulation data (binary) corresponding to `simulation_loopanalysis.asc`. Open with LTspice, or parse with a tool such as `PyLTSpice` / `ltspice-raw-reader`. |
| `simulation_loopanalysis.op.raw` | Raw DC operating-point data (binary) for the same circuit. |
| `Simulationnoise_wideband_narrow.asc` | LTspice schematic for the frequency-response and noise analysis: wideband AC sweep (10 Hz–100 MHz, `.ac dec 100`), a narrowband sweep around resonance (`.ac lin 4001 8030 8040`), and the `.noise V(OUT) VRATE` analysis used to compute the input-referred angular-rate noise density (Figures 3–6). |
| `README.txt` | Note on the ADA4622 SPICE model dependency (see below). |
| `figures/` | PNG renders of the report's schematics and plots (Figures 1–7), used in this README. |

## Dependencies

The schematics use the LTspice symbol `OpAmps\ADA4622`, with the SPICE model
**`ADA4622.lib`** (Analog Devices, © 2021). This model ships with LTspice itself
(loaded automatically from `...\LTspice\lib\sub\ADA4622.lib`) and is **not
included** in this repository. The simulations were run and verified with
**LTspice 26.1.1** (run log records LTspice 26.0.2 for the loop-analysis run).

If your LTspice installation is missing the model:
- Update LTspice via **Tools → Sync Release**, or
- Download the model from the ADA4622 product page at [analog.com](https://www.analog.com).

## Reproducing the simulations

1. Install LTspice (26.1.1 or later recommended) and ensure the `ADA4622.lib`
   model is present (see Dependencies above).
2. Open `simulation_loopanalysis.asc` or `Simulationnoise_wideband_narrow.asc`
   directly in LTspice.
3. Run the simulation — the `.step` / `.ac` / `.noise` directives are already
   embedded in each schematic, so no manual setup is needed.
4. Inspect the resulting `.raw` files in LTspice's waveform viewer, or parse
   them programmatically (e.g. with `PyLTSpice` in Python) to reproduce the
   plots in the report.

## Reference

Full derivations, equations, component-level tables and all simulation plots
are in `HiPSTr_Report.pdf`. The report was produced for the M2 ICS "HiPSTr"
course (Mechanics / Transduction / Inertial Sensors lectures, J. Juillard,
Université Paris-Saclay, 2026–2027).

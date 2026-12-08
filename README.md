# MEMS Gyroscope — Low-Noise Analog Readout Design

**Status:** Work in progress | **Tools:** LTspice | **Domain:** MEMS, analog electronics and sensor instrumentation

## Project overview

This project investigates the design and simulation of an analog front-end (AFE) for a capacitive MEMS vibratory gyroscope. The objective is to convert small capacitance variations caused by angular motion into measurable electrical signals while studying noise, sensitivity, bandwidth and stability.

The mechanical resonances are represented using Butterworth–Van Dyke (BVD) equivalent circuits. Transimpedance amplifiers (TIAs) convert electrode currents into voltages, and a differential amplifier combines the two sense-electrode outputs.

## Operating principle

The gyroscope contains a suspended proof mass with two mechanical modes:

- **Drive mode (X-axis):** electrostatic excitation at the West electrode produces oscillation. The East electrode monitors the drive motion.
- **Sense mode (Y-axis):** angular rotation produces a Coriolis force perpendicular to the drive motion. North and South electrodes detect the resulting capacitance changes with opposite polarity.

The Coriolis force is described by:

$$\mathbf{F}_C = 2m(\mathbf{v}\times\boldsymbol{\Omega})$$

For a constant proof-mass bias and sinusoidal capacitance variation, the motional current amplitude is approximately:

$$I_m = 2\pi f V_b\Delta C$$

## System architecture

```mermaid
flowchart TD
    A[West electrode excitation] --> B[Drive BVD model]
    B --> C[East electrode TIA]
    B --> D[Coriolis coupling]
    E[Angular velocity] --> D
    D --> F[Sense BVD model]
    F --> G[North electrode pickup]
    F --> H[South electrode pickup]
    G --> I[North TIA]
    H --> J[South TIA]
    I --> K[Differential amplifier]
    J --> K
    K --> L[Sense output voltage]
```

The planned readout uses two mechanical resonator models and four operational amplifiers: one drive TIA, two sense TIAs and one differential amplifier. A complete closed-loop implementation would additionally require drive control (PLL/AGC) and angular-rate demodulation.

## Design parameters

| Parameter | Drive mode | Sense mode |
|---|---:|---:|
| Resonant frequency | 8034.86 Hz | 8034.87 Hz |
| Quality factor | 23952.3 | 2436.45 |
| Nominal electrode capacitance | 225 fF | 345 fF (North) |
| Capacitance variation | 4.6 fF | 0.18 fF |
| Estimated motional current | 4.86 nA | 190 pA |
| Target thermal current noise density | 27 fA/√Hz | 35 fA/√Hz |
| Mechanical bandwidth, f₀/Q | 0.3355 Hz | 3.298 Hz |

The nominal proof-mass bias is 20.915 V. The drive excitation is 100 mV, and the sense signal corresponds to an angular velocity of 0.1 rad/s. Equal North and South electrode capacitances are a preliminary symmetry assumption.

## BVD equivalent circuit modeling

Each simplified BVD model contains a series motional resistance, inductance and capacitance, together with a static capacitance representing the electrical port.

$$f_0=\frac{1}{2\pi\sqrt{L_m C_m}}$$

$$Q=\frac{2\pi f_0 L_m}{R_m}$$

| Equivalent component | Drive | Sense (preliminary) |
|---|---:|---:|
| Rm | 20.58 MΩ | 13.5247 MΩ |
| Lm | ≈9.76 MH | ≈652.7 kH |
| Cm | ≈0.0402 fF | ≈0.601 fF |
| C0 | 225 fF | 345 fF |
| Standalone AC excitation | 100 mV | 2.57 mV |

The drive model uses an effective resistance calibrated to the target motional current. The preliminary sense model uses a noise-calibrated resistance, assuming 300 K and an equivalent motional resistor as the source of the specified thermal current noise. The 2.57 mV source represents equivalent Coriolis excitation, not a physical voltage applied to a sense electrode.

These are simplified simulation equivalents, not physical PCB components. A full multiport model must distinguish static electrode capacitances from inter-electrode feedthrough and account for electromechanical coupling.

## Analog front-end design

The TIA converts small sensor currents into measurable output voltages. Its ideal feedback impedance is:

$$Z_f(s)=\frac{R_f}{1+sR_fC_f}$$

$$V_{out}(s)=-I_{in}(s)Z_f(s)$$

| Parameter | Drive TIA | Planned sense TIAs |
|---|---:|---:|
| Feedback resistance | 100 MΩ | 1 GΩ |
| Feedback capacitance | 0.1 pF | 0.1 pF |
| Initial supply | ±5 V | ±5 V |
| Initial op-amp model | UniversalOpamp2 | UniversalOpamp2 |

The sense channels will be combined using a unity-gain differential amplifier, with the aim of reinforcing opposite-polarity signals and rejecting common-mode interference.

Feedback values and supply rails are provisional. Final values depend on actual op-amp characteristics, parasitic capacitances, noise, stability and component availability.

## Simulation results

### Drive BVD — completed

- Resonance reproduced near 8034.86 Hz.
- Motional current approximately 4.86 nA.

### Drive TIA — initial AC verification completed

- AC sweep: 8030–8040 Hz, 10001 points.
- Observed peak output: approximately 456 mV near 8034.8 Hz.
- Ideal motional-only output at resonance: approximately 434 mV.
- The simulated peak and antiresonance dip arise from the combination of motional current and static-capacitance feedthrough in the simplified model.

These are simulation results, not measured hardware performance.

### Sense BVD and readout — in development

The standalone sense model is expected to produce a 190 pA resonant current near 8034.87 Hz. With the proposed sense feedback network, the ideal motional output is approximately 36.9 mV per channel and 73.8 mV after unity-gain differential subtraction, assuming symmetric electrodes. These predictions have not yet been verified in simulation.

## Development roadmap

- [x] Drive-mode BVD modeling
- [x] Drive TIA schematic and initial AC simulation
- [x] Preliminary sense-mode BVD parameter calculations
- [ ] Sense-mode BVD simulation and verification
- [ ] Coriolis coupling implementation
- [ ] North and South sense TIAs
- [ ] Differential amplifier
- [ ] Integrated gyroscope simulation
- [ ] Analog Devices op-amp selection and realistic SPICE models
- [ ] Input-referred and output noise analysis
- [ ] Narrow- and wide-bandwidth configurations
- [ ] Stability, sensitivity and SNR evaluation
- [ ] Component selection and bill of materials

## Proposed repository structure

```text
MEMS-Gyroscope-Analog-Readout/
├── README.md
├── simulations/
│   ├── Gyro_Drive_BVD.asc
│   ├── Gyro_Drive_TIA.asc
│   ├── Gyro_Sense_BVD.asc
│   ├── Gyro_Sense_TIA.asc
│   └── Gyro_Complete_System.asc
├── results/
├── calculations/
└── documentation/
```

The structure includes planned files that will be added as development progresses.

## Running the simulations

1. Install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html).
2. Open the available `.asc` schematic in the simulations directory.
3. Run the AC analysis and probe the motional branch current or TIA output voltage.
4. Compare the resonant frequency, peak amplitude and bandwidth against the design targets.

## Engineering skills demonstrated

MEMS equivalent circuit modeling, analog front-end design, capacitive sensor interfaces, transimpedance amplification, differential sensing, frequency-domain simulation and noise-aware circuit design.

## Academic context

Developed as an academic MEMS instrumentation project within the Integration Circuits and Systems (ICS) master's program at Université Paris-Saclay / CentraleSupélec. University-provided materials and third-party models should only be redistributed with appropriate permission.

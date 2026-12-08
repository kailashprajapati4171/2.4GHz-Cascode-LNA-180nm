# 180-nm CMOS Cascode Low-Noise Amplifier for 2.4-GHz Wireless Receivers

**Design Environment:** Cadence Virtuoso  
**Technology:** 180-nm CMOS  
**Supply Voltage:** 1.8 V

## Project Overview

Transistor-level design, simulation and cell-level physical verification of a cascode common-source low-noise amplifier (LNA) targeting the 2.4-GHz wireless communication band. The design explores trade-offs between RF gain, noise figure, impedance matching, reverse isolation and linearity.

## Design Methodology and Theoretical Concepts

- **Cascode common-source architecture:** Enhances gain and reverse isolation while suppressing the Miller effect.
- **Inductive source degeneration:** Supports input impedance matching and low-noise operation.
- **RF impedance matching:** Design of input and output networks for a 50-ohm interface.
- **Transistor sizing and biasing:** Selection of device dimensions and operating conditions for gain and noise performance.
- **Inductive load tuning:** Frequency-selective amplification through a resonant load network.
- **RF noise analysis:** Characterization of noise figure and gain-noise trade-offs.
- **Linearity analysis:** Evaluation of gain compression and third-order intermodulation distortion.

## Simulation and Characterization

- S-parameter analysis over 1–10 GHz, including forward gain, reverse isolation and input/output reflection coefficients.
- AC gain and phase characterization.
- Noise figure analysis across frequency.
- Single-tone compression analysis and two-tone third-order intercept characterization.
- Performance comparison with published 180-nm CMOS LNA designs.

## Performance Summary

| Parameter | Simulated Result |
|---|---:|
| Forward gain at 2.4 GHz | 14.46 dB |
| Peak forward gain | 19.58 dB at 2.884 GHz |
| Noise figure at 2.4 GHz | 0.376 dB |
| Minimum noise figure | 0.341 dB at 2.512 GHz |
| Reverse isolation (S12) at 2.4 GHz | -48.06 dB |
| Input reflection (S11) at 2.4 GHz | -8.41 dB |
| 3-dB bandwidth | 670 MHz |
| Input-referred P1dB | -7.02 dBm |
| IIP3 | +2.55 dBm |
| OIP3 | +17.96 dBm |

## Physical Design and Verification

- CMOS cell-level layout implementation.
- Design Rule Check (DRC): zero violations across 463 reported checks.
- Layout Versus Schematic (LVS): complete match of 15 instances, 14 nets and 4 ports.

## Project Documentation

The accompanying technical report contains the circuit architecture, design equations, device sizing, simulation methodology, performance plots, physical verification results and literature comparison.

## Scope and Future Improvements

The reported RF results are nominal-corner simulations. Further optimization is required to center peak gain at 2.4 GHz and improve input/output matching. Full stability characterization, PVT and Monte Carlo analysis, and post-layout RF performance verification remain future work. No fabricated-silicon measurements are claimed.

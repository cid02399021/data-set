# Keithley 2450 Diode I–V Analysis (Temperature Dependence)

This repository contains code for working with data collected from a **Keithley 2450 SourceMeter**.  
The main purpose of these scripts is **data analysis of diode reverse-bias I–V characteristics at different temperatures**.

## Experiment Overview

This experiment aims to quantify the temperature dependence of breakdown in **2.7 V** and **9.1 V** diodes, and to further investigate the behaviour of the **Zener parameter** \( \beta \) and the **effective band gap** across temperature.

- **Measurement:** Reverse-bias I–V curves for two diodes
- **Temperature range:** Liquid-nitrogen temperature → room temperature
- **Method:** Four-wire sensing

## Breakdown Definition and Extraction

Breakdown was defined operationally by the **threshold voltage** \( V_{\text{th}} \), where the reverse-current magnitude satisfies:

\[
|I| = 2.0 \ \text{mA}
\]

\( V_{\text{th}} \) was extracted using two methods to assess method dependence:

1. **Fixed-current interpolation**
2. **Piecewise-linear (ReLU) knee fit**

## Key Findings

### 2.7 V Diode (Tunnelling-Dominated)

The 2.7 V diode showed tunnelling-dominated behaviour. The fitted tunnelling scale decreased approximately linearly with temperature:

\[
\frac{d\beta_Z}{dT} = (-8.528 \pm 0.300)\times 10^{-3} \ \text{V K}^{-1}
\]

This implies a decreasing effective band-gap proxy:

\[
\frac{dE_g}{dT} = (-6.016 \pm 0.021)\times 10^{-4} \ \text{eV K}^{-1}
\]

### 9.1 V Diode (Avalanche-Dominated)

The 9.1 V diode exhibited the opposite \( V_{\text{th}}(T) \) signature, consistent with **avalanche breakdown**.  
However, the extracted avalanche scale was less well constrained due to increased scatter and fit sensitivity.

---

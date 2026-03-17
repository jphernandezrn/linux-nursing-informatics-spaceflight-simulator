# Linux-Based Nursing Informatics for Spaceflight Simulator

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-web-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)
![Built With](https://img.shields.io/badge/built%20with-HTML%2C%20CSS%2C%20JavaScript-orange)

An interactive browser-based simulator for exploring **Linux-based nursing informatics in spaceflight**. This tool models **system reliability**, **nursing informatics readiness**, **care support**, and **mission resilience** using transparent weighted equations for real-time, theory-informed scenario analysis and education.

---

## Table of Contents

- [Overview](#overview)
- [How the Simulator Works](#how-the-simulator-works)
- [Scoring Model](#scoring-model)
- [How to Use](#how-to-use)
- [Interpretation of Scores](#interpretation-of-scores)
- [Software Environment](#software-environment)
- [Repository Contents](#repository-contents)
- [Citation](#citation)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Overview

This repository contains an interactive browser-based simulator designed to explore how a **Linux-based nursing informatics environment** may perform under **spaceflight conditions**. The simulator models theory-informed relationships among **system preparation**, **environmental stress**, **clinical workload**, **care support capacity**, and **mission resilience**.

The tool is intended for **conceptual**, **educational**, and **scenario-based analysis** rather than validated clinical prediction. Users can adjust six input variables and immediately observe how those changes affect multiple system-level outputs.

The simulator is implemented as a self-contained web application using `HTML`, `CSS`, `JavaScript`, and `SVG`. It runs locally in a modern web browser without requiring a backend server or external dependencies.

---

## How the Simulator Works

The simulator uses six user-controlled inputs, each ranging from `0` to `100`.

### System Preparation Inputs

- **Reducing Complexity**
- **Fast and Timely Response**
- **Backup Safety Features**
- **Privacy and Security Protection**

### Mission Condition Inputs

- **Radiation Exposure**
- **Health Care and Data Workload**

These inputs are processed through a weighted scoring framework that generates several intermediate and composite outputs representing broader dimensions of system performance.

### Core Outputs

The simulator calculates:

- **System Reliability**
- **Nursing Informatics Readiness**
- **Care Support Score**
- **Mission Resilience**
- **Overall Score**

To maintain a standardized and interpretable scale, each computed score is constrained to a range of `0` to `100` using a clamping function:

`clamp(z) = min(100, max(0, z))`

This means values below `0` are set to `0`, values above `100` are set to `100`, and values already within that range remain unchanged.

---

## Scoring Model

Let:

- `C` = Reducing complexity
- `R` = Fast and timely response
- `B` = Backup safety features
- `P` = Privacy and security protection
- `X` = Radiation exposure
- `W` = Health care and data workload

### Equations

`System Reliability = clamp(0.28C + 0.22R + 0.30B + 0.20P - 0.35X + 8)`

`Nursing Informatics Readiness = clamp(0.35 × System Reliability + 0.35W + 0.15P + 0.10C - 0.20X + 10)`

`Care Support Score = clamp(0.45 × Nursing Informatics Readiness + 0.20R + 0.20B + 0.10P - 0.15X + 5)`

`Mission Resilience = clamp(0.40 × System Reliability + 0.30 × Care Support Score + 0.15P + 0.10B - 0.15X + 6)`

`Overall Score = clamp(0.30 × System Reliability + 0.25 × Nursing Informatics Readiness + 0.25 × Care Support Score + 0.20 × Mission Resilience)`

An auxiliary stress index may also be used in the interface:

`Stress Index = 0.45X + 0.30W + 0.25(100 - R)`

These equations are included to support transparency, reproducibility, and theory-informed exploration.

---

## How to Use

Open the main HTML simulator file in a modern web browser such as **Google Chrome**, **Mozilla Firefox**, **Microsoft Edge**, or **Safari**.

Adjust the sliders in the control panel to change the six input variables. As values are modified, the simulator recalculates scores in real time and updates:

- numeric outputs
- interpretation text
- telemetry-style status indicators
- the SVG-based systems diagram

A practical workflow is to begin with the default scenario, adjust one variable at a time, compare changes across outputs, and use the reset control to restore default values when needed.

In general, higher values for **preparation-related inputs** improve system performance, while higher **radiation exposure** reduces it. **Workload** contributes to downstream readiness and support scores when the surrounding infrastructure remains sufficiently robust.

---

## Interpretation of Scores

The **Overall Score** is interpreted using heuristic bands:

- `80 to 100` = **Very strong support**
- `65 to 79` = **Strong but not fully optimized support**
- `50 to 64` = **Moderate support**
- `35 to 49` = **Limited support**
- `0 to 34` = **Weak support**

These categories are intended for conceptual interpretation only and should not be treated as clinically validated thresholds.

---

## Software Environment

The simulator is built using:

- `HTML5`
- `CSS3`
- `JavaScript`
- `SVG`

No backend framework, package manager, or external runtime is required for standard use. The simulator functions as a self-contained local web application.

---

## Repository Contents

Typical repository files may include:

- `spaceflight_nursing_informatics_simulator.html`
- `README.md`
- manuscript-related documentation
- exported figures
- supporting Word documents

---

## Citation

If you use, adapt, or reference this simulator in academic work, please cite it as software.

### APA 7th Edition Reference

Hernandez, J. P. T. (2026, March 16). *Linux-Based Nursing Informatics for Spaceflight Simulator* (Version 1.0.0) [Computer software]. GitHub. https://github.com/jphernandezrn/linux-nursing-informatics-spaceflight-simulator

### In-Text Citation

*Narrative citation:* Hernandez (2026)
*Parenthetical citation:* (Hernandez, 2026)

---

## Disclaimer

This simulator is a **conceptual, theory-informed educational tool**. It is **not** a validated clinical device, operational medical system, or certified mission decision-support platform. Outputs should be interpreted as exploratory simulation results rather than real-world predictions.

---

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

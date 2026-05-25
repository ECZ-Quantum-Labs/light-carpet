# Light Carpet – Public Overview

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20378834.svg)](https://doi.org/10.5281/zenodo.20378834)

**Light Carpet** is a hybrid photonic–mechanical computing fabric designed for the post‑Moore era.

This repository contains a **public, non‑sensitive overview** of the project.  
All simulation codes, detailed formulas, and proprietary methods are kept in a **private repository** under ECZ Quantum Labs.

---

## Concept

Light Carpet aims to:

- replace electrical interconnects with **on‑chip optical interconnects**,
- combine **MZI‑based optical logic** (AND/XOR) with
- **carbon nanotube (CNT) optical pulling effects** for future self‑assembly and mechanical switching.

For a timestamped public overview, see the Zenodo record:

**DOI:** https://doi.org/10.5281/zenodo.20378834

---

## Roadmap

The Light Carpet project is structured into multiple research phases.  
This repository contains only the **public, non‑sensitive** overview of the roadmap.

### Phase 1 — Completed
- AND gate simulation (Meep FDTD)
- XOR gate simulation with corrected logic
- Thermal noise margin and extinction ratio evaluation
- Full analysis pipeline (simulation → data → plots)

### Phase 2 — In Progress
- Analytical modeling of CNT optical pulling force  
- Initial CNT motion simulation using nonlocal conductivity  
- Parameter sweep: frequency, CNT length, electrochemical potential

### Phase 3 — Design Stage
- CNT‑based logic gate concept  
- Mechanical switching model  
- Hybrid MZI + CNT logic integration

### Phase 4 — Array Architecture
- 2×2 optical logic array  
- Interference analysis  
- Noise propagation and stability evaluation

### Phase 5 — 3D Integration
- Vertical stacking blueprint  
- Photonic layer + CNT layer + control layer integration  
- Thermal and mechanical isolation concepts

### Phase 6 — Documentation & Release
- Whitepaper v2.0  
- Technical report  
- Investor‑ready documentation  

---

## Project Structure

The repository follows a clean and modular structure designed for scalable research and future expansion.

```
light-carpet/
│
├── simulations/              # FDTD and logic gate simulations
│   ├── and_gate/             # AND gate simulation files
│   ├── xor_gate/             # XOR gate simulation files
│   ├── 2x2_array/            # Placeholder for array-level simulations
│   └── 3d_stack/             # Placeholder for 3D stacking simulations
│
├── docs/                     # Public documentation (non-sensitive)
│   ├── whitepaper/           # Whitepaper drafts and public notes
│   ├── references/           # Bibliography and citations
│   └── investor/             # Investor-facing documents
│
├── analysis/                 # Analytical studies and evaluation
│   ├── scaling/              # Scaling behavior analysis
│   ├── thermal_drift/        # Thermal drift evaluation
│   └── phase_noise/          # Phase noise and stability analysis
│
├── scripts/                  # Utility scripts (Python, plotting, etc.)
│
├── archive/                  # Archived or deprecated files
│
└── Zenodo files Light Carpet/ # Timestamped public overview files
```

This structure ensures clean separation between simulations, documentation, analysis, and public-facing materials.

---

## Intellectual Property

- This repository is a **high‑level overview only**.
- No sensitive parameters, source code, or fabrication details are included.
- All rights reserved © 2026, Araz Mehdi (ECZ Quantum Labs).
## Architecture Overview

Light Carpet is built as a hybrid **photonic–mechanical computing architecture**.  
The system integrates optical logic, nanoscale mechanical motion, and multi‑layer stacking to form a scalable post‑Moore computing fabric.

### 1. Photonic Logic Layer
This layer performs high‑speed logic operations using integrated photonic components.

- **MZI‑based AND/XOR gates**  
- **Interference‑driven switching**  
- **Low‑loss waveguides**  
- **Thermal noise margin optimization**

This layer provides the fast, low‑latency logic foundation of the system.

### 2. CNT Mechanical Layer
A nanoscale mechanical layer based on **carbon nanotube (CNT) optical pulling**.

- CNT displacement under optical force  
- Mechanical switching behavior  
- Nonlocal conductivity modeling  
- Frequency‑dependent motion response

This layer enables future hybrid logic and self‑assembly concepts.

### 3. Hybrid Integration Layer
This layer connects the photonic logic with CNT‑based mechanical effects.

- Optical field → CNT force coupling  
- Mechanical state → photonic modulation  
- Hybrid logic gate concepts  
- Stability and noise propagation analysis

### 4. Array & Scaling Layer
Defines how individual gates scale into larger computing fabrics.

- 2×2 optical logic array  
- Interference and crosstalk evaluation  
- Phase noise and thermal drift analysis  
- Blueprint for 3D stacking

### 5. 3D Stacked Architecture
A multi‑layer architecture for high‑density integration.

- Photonic layer (logic)  
- CNT layer (mechanical switching)  
- Control layer (electrical/thermal management)  
- Vertical interconnects and isolation strategies

This enables future large‑scale Light Carpet processors.

---

This architecture provides a modular, scalable foundation for hybrid photonic–mechanical computing systems.

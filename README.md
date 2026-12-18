# Open-Architecture Soft Robotic Glove for Post-Stroke Rehabilitation

[![Research](https://img.shields.io/badge/RIC%20UTEC-B2R%20Research%20Group-0F766E?style=flat-square)](#research-context)
[![Event](https://img.shields.io/badge/JOPICF%202026-Poster%20%231788455-6D28D9?style=flat-square)](#research-deliverables--recognition)
[![Platform](https://img.shields.io/badge/Hardware-Arduino%20%7C%2010--Ch%20Solenoid%20Valves-00979D?style=flat-square&logo=arduino&logoColor=white)](#open-electronic-pneumatic--soft-actuator-design)

> Electronic and pneumatic open-hardware architecture of a **pneumatic soft robotic glove** for post-stroke hand rehabilitation, engineered from reverse-engineering commercial closed systems to enable independent finger actuation, silicone soft-actuator fabrication, and future **EEG-based Brain–Computer Interface (BCI)** integration.

<p align="center">
  <img src="assets/glove_open_architecture_bench.jpg" alt="Open-Architecture Soft Robotic Glove Bench Prototype" width="54%" />
  <img src="assets/glove_prototype.jpg" alt="Pneumatic Soft Actuator Bench Setup" width="32%" />
</p>

---

## Clinical Motivation

The project investigates a soft robotic glove architecture for post-stroke hand rehabilitation. Its engineering motivation is independent finger actuation, access to sensor and actuator interfaces, and the ability to explore closed-loop control and future EEG-based BCI integration on an open platform. The documented work focuses on electronic and pneumatic design, actuator fabrication and initial bench testing.

---

## Research Pipeline & Milestones

1. **Systematic Literature Review:** Screened **150 records** across Scopus, IEEE Xplore, Web of Science, and ScienceDirect (2020–2026 Q1/Q2 journals & conferences), retaining **90 studies** to select a pneumatic soft-exoskeleton topology.
2. **Commercial System Reverse Engineering:** Disassembled a commercial rehabilitation glove across mechanical, pneumatic, and PCB layers to characterize limitations and define an open replacement architecture.
3. **Open Electronic & Pneumatic Architecture:** Built an open microcontroller power-switching stage with **10 independent pneumatic channels** (3/2 monostable NC solenoid valves driven via `IRLZ44N` MOSFETs + flyback diodes and a `12 V` `BODENFLO BD-02A 3L` micro air pump, plus reed-switch mirror-therapy support).
4. **Soft Actuator Design & Silicone Molding:** Designed corrugated asymmetric soft finger actuators in CAD and 3D-printed PLA/PolyFlex counter-molds for **silicone elastomer casting** (`XIAMETER RTV-4234-T4`).
5. **Bench Validation:** Validated independent pneumatic actuation of the first soft finger actuator and defined the **V2 5-finger clinical roadmap**.

<p align="center">
  <img src="assets/prisma_screening_flow.png" alt="Systematic Review Flowchart" width="44%" />
  <img src="assets/reverse_engineering_pipeline.png" alt="Reverse Engineering Pipeline" width="52%" />
</p>

---

## Open Electronic, Pneumatic & Soft Actuator Design

| Technical Aspect | Commercial Glove | Proposed RIC Open Architecture |
| :--- | :--- | :--- |
| **Electronic Architecture** | Closed / proprietary | **Open & modular** (Arduino / ESP32 + `IRLZ44N` MOSFET drivers) |
| **Finger Actuation** | Coupled / limited | **10 independent pneumatic channels** (per-finger inflation/exhaust) |
| **Control Capability** | Open-loop only | Ready for **closed-loop position, pressure, and force control** |
| **BCI Integration** | Unsupported | Designed for **EEG Motor Imagery (MI) intent decoding** |

<p align="center">
  <img src="assets/open_electronics_schematic.png" alt="10-Channel Arduino Solenoid Architecture" width="66%" />
  <img src="assets/bci_control_architecture.png" alt="Proposed BCI Closed-Loop Control Pipeline" width="24%" />
</p>

<p align="center">
  <img src="assets/soft_actuator_cad.png" alt="Corrugated Soft Actuator CAD" width="46%" />
  <img src="assets/silicone_mold_fabrication.jpg" alt="3D-Printed Counter-Mold and Silicone Actuator" width="30%" />
</p>

---

## My Contributions

- Designed the **electronic and pneumatic architecture** for independent per-finger actuation.
- Selected the **solenoid valves** and power switching stage, programmed the **Arduino** control logic, and conducted physical bench validation tests.
- Co-authored the **JOPICF 2026 research poster (#1788455)** and pitch presentation at UTEC.

---

## Prototype Status

The documented milestone is the initial bench validation of a soft finger actuator and the open electronic/pneumatic architecture. The 10-channel design and future EEG-BCI integration describe the architecture and research roadmap. Five-finger integrated performance and clinical effectiveness require further validation.

The repository includes circuit and actuator-design figures, presentation material and recognition. Full experimental reproduction requires the original controller firmware, editable schematics and actuator CAD, plus the bench test protocol and data.

## Research Deliverables & Recognition

<p align="center">
  <img src="assets/jopicf_2026_poster_presentation.jpg" alt="Presenting the Soft Robotic Glove Scientific Poster at JOPICF 2026" width="46%" />
</p>

- **Scientific Poster Presentation — 2.5 JOPICF 2026** *(RIdeC & AEPIF, Lima, Sept 28–29, 2026 · Poster #1788455)*: [`docs/jopicf_2026_poster_certificate.pdf`](docs/jopicf_2026_poster_certificate.pdf) *(Verifiable on [Even3](https://www.even3.com.br/documentos) — Code `20085679.04511573.8311277.8.00856790451157383112778`)*
- **Outstanding Participation — UTEC ELMT 2026-1 Projects Fair** *(July 2026)*: [`docs/utec_elmt_2026_1_certificate.pdf`](docs/utec_elmt_2026_1_certificate.pdf)
- [`docs/jopicf_2026_research_poster.pptx`](docs/jopicf_2026_research_poster.pptx) — Scientific poster presented at UTEC / JOPICF 2026 (*Poster #1788455*).
- [`docs/jopicf_2026_pitch_deck.pptx`](docs/jopicf_2026_pitch_deck.pptx) — Pitch deck summarizing clinical motivation, experimental milestones, and the EEG–BCI neuroplasticity loop.

---

## Research Context

- **Group:** RIC — Research Group in Robotics, AI and Advanced Control (*B2R Team*), University of Engineering and Technology (UTEC), Lima, Peru
- **Team:** Sergio Beltran Abalos, Cristopher Rojas Sanchez, Dominic Sisaya Sisaya, Cristel Suma Rios, Flavia Palacios, Jorge Ninantay
- **Advisor:** Prof. Deyby Huamanchahua Canchanya

# Awesome Power Electronics

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[中文](README.md) | [English](README_EN.md)

A curated list of open-source repositories, simulation engines, magnetics platforms, digital power & motor control ecosystems, energy storage/BMS projects, and **AI-integrated tools** for power electronics.

> **Curation Principles**: Quality over quantity, practical reproducibility, clear tool/maturity tags, and active link maintenance. Contributions via Issues or Pull Requests are warmly welcome!

---

## Contents

- [AI × Power Electronics & AI4EDA](#ai--power-electronics--ai4eda)
  - [AI-Native Workbenches, Agents & MCP](#ai-native-workbenches-agents--mcp)
  - [Code-as-Hardware](#code-as-hardware)
  - [PINN / PANN, LLM Benchmarks & Magnetics Datasets](#pinn--pann-llm-benchmarks--magnetics-datasets)
- [Simulation, Modeling & Computation Tools](#simulation-modeling--computation-tools)
- [Magnetics Design & Standards](#magnetics-design--standards)
- [Open-Source Power Supply Hardware](#open-source-power-supply-hardware)
- [Digital Power & Grid-Forming Control](#digital-power--grid-forming-control)
- [Motor Drives & E-Mobility](#motor-drives--e-mobility)
- [Renewables, Energy Storage & BMS](#renewables-energy-storage--bms)
- [Learning Resources & Meta-Lists](#learning-resources--meta-lists)
- [Contributing](#contributing)

---

## AI × Power Electronics & AI4EDA

### AI-Native Workbenches, Agents & MCP

- **[Open-Power-Electronics/OpenPE](https://github.com/Open-Power-Electronics/OpenPE)** ![Stars](https://img.shields.io/github/stars/Open-Power-Electronics/OpenPE?style=flat-square&label=Stars)
  - `AI Workbench` `KiCad` `ngspice` `Pulsim` | AI-native desktop workbench for power electronics engineers built around KiCad files, bundling `ngspice` transient simulation, `Pulsim` sampled control-loop simulation, and AI agent integration.
- **[circuit-synth/mcp-kicad-sch-api](https://github.com/circuit-synth/mcp-kicad-sch-api)** ![Stars](https://img.shields.io/github/stars/circuit-synth/mcp-kicad-sch-api?style=flat-square&label=Stars)
  - `MCP` `KiCad` `AI Agent` | Model Context Protocol server exposing KiCad schematic manipulation tools so AI agents can search symbols, place components, and wire schematics programmatically.
- **[PINN-agent/PINN-trainer](https://github.com/PINN-agent/PINN-trainer)** ![Stars](https://img.shields.io/github/stars/PINN-agent/PINN-trainer?style=flat-square&label=Stars)
  - `PINN` `Agent` `RAG` | Agentic LLM + RAG workflow for configuring, tuning, and solving physics-informed neural network problems.

### Code-as-Hardware

> Text-based hardware descriptions fit naturally with LLM generation, code review, version control, and CI checks.

- **[atopile/atopile](https://github.com/atopile/atopile)** ![Stars](https://img.shields.io/github/stars/atopile/atopile?style=flat-square&label=Stars)
  - `DSL` `KiCad` `AI-Friendly` | Declarative `.ato` language for designing circuit boards with code, parameter constraints, automated part selection, and KiCad layout integration.
- **[tscircuit/tscircuit](https://github.com/tscircuit/tscircuit)** ![Stars](https://img.shields.io/github/stars/tscircuit/tscircuit?style=flat-square&label=Stars)
  - `TypeScript/React` `Circuit JSON` `AI-Friendly` | Code electronics in React/TypeScript compiling to Circuit JSON with schematic, PCB, and 3D rendering—built for agentic workflows.

### PINN / PANN, LLM Benchmarks & Magnetics Datasets

- **[IEEE-PELS/awesome-PELS-open-source-ai-tools](https://github.com/IEEE-PELS/awesome-PELS-open-source-ai-tools)** ![Stars](https://img.shields.io/github/stars/IEEE-PELS/awesome-PELS-open-source-ai-tools?style=flat-square&label=Stars)
  - `Curated List` `IEEE PELS` `ML/RL` | Official IEEE PELS hub indexing open-source AI/ML tools, datasets (e.g., MagNet), PE-GPT, and RL-based MPC for power electronics.
- **[tusharpathaknyu/PowerElecLLM](https://github.com/tusharpathaknyu/PowerElecLLM)** ![Stars](https://img.shields.io/github/stars/tusharpathaknyu/PowerElecLLM?style=flat-square&label=Stars)
  - `LLM Benchmark` `SPICE` `LangGraph` | Benchmark and evaluation framework for LLM-driven power electronics design verified end-to-end against SPICE simulations, with fine-tuning and design-repair agent pipelines.
- **[XinzeLee/PANN](https://github.com/XinzeLee/PANN)** ![Stars](https://img.shields.io/github/stars/XinzeLee/PANN?style=flat-square&label=Stars)
  - `PANN` `PE-GPT` `Tutorials` | Physics-Informed Artificial Neural Networks and PE-GPT tutorials for lightweight, explainable power electronics modeling and transfer learning.
- **[ms140429/PIML_Converter](https://github.com/ms140429/PIML_Converter)** ![Stars](https://img.shields.io/github/stars/ms140429/PIML_Converter?style=flat-square&label=Stars)
  - `PIML` `Estimation` `DC-DC` | Official code and data for the IEEE TPEL paper *"Parameter Estimation of Power Electronic Converters with Physics-informed Machine Learning"*.
- **[PrincetonUniversity/magnet](https://github.com/PrincetonUniversity/magnet)** ![Stars](https://img.shields.io/github/stars/PrincetonUniversity/magnet?style=flat-square&label=Stars)
  - `Dataset` `Core Loss` `ML` | Large-scale open dataset and research platform from Princeton University for machine-learning-based magnetic core loss modeling.
- **[upb-lea/mag-net-hub](https://github.com/upb-lea/mag-net-hub)** ![Stars](https://img.shields.io/github/stars/upb-lea/mag-net-hub?style=flat-square&label=Stars)
  - `MagNet Toolkit` `Models` | Unified API and collection of certified neural network models for magnetic component analysis, maintained by Paderborn University (LEA).
- **[moetomg/magnet-engine](https://github.com/moetomg/magnet-engine)** ![Stars](https://img.shields.io/github/stars/moetomg/magnet-engine?style=flat-square&label=Stars)
  - `Magnetics` `ML` | Machine learning engine for modeling power magnetic core losses and material characteristics.

---

## Simulation, Modeling & Computation Tools

- **[lgili/Pulsim](https://github.com/lgili/Pulsim)** ![Stars](https://img.shields.io/github/stars/lgili/Pulsim?style=flat-square&label=Stars)
  - `C++23` `Python` `Switched-Mode` | High-performance piecewise-linear state-space simulator for power electronics that caches switch-state representations instead of redoing full SPICE LU factorizations.
- **[GeckoCIRCUITS](https://github.com/GeckoCIRCUITS)**
  - `GPLv3` `Electro-Thermal` `Interactive` | Fast open-source circuit simulator optimized specifically for power electronics, combining electrical, thermal, and control modeling.
- **[PySpice-org/PySpice](https://github.com/PySpice-org/PySpice)** ![Stars](https://img.shields.io/github/stars/PySpice-org/PySpice?style=flat-square&label=Stars)
  - `Python` `Ngspice` `Xyce` | Object-oriented Python interface to Ngspice and Xyce for scripted sweeps, batch simulation, and NumPy/Matplotlib post-processing.
- **[Leandro-Bertoluzzi/pyspice-power-electronics](https://github.com/Leandro-Bertoluzzi/pyspice-power-electronics)** ![Stars](https://img.shields.io/github/stars/Leandro-Bertoluzzi/pyspice-power-electronics?style=flat-square&label=Stars)
  - `Examples` `PySpice` `Docker` | Power electronics converter definition and simulation scripts using PySpice, Ngspice, and Matplotlib.

---

## Magnetics Design & Standards

- **[OpenMagnetics/MKF](https://github.com/OpenMagnetics/MKF)** ![Stars](https://img.shields.io/github/stars/OpenMagnetics/MKF?style=flat-square&label=Stars)
  - `C++ Engine` `Loss/Thermal` `Magnetics` | Core C++ simulation engine of OpenMagnetics for designing and analyzing transformers, inductors, and chokes.
- **[OpenMagnetics/PyOpenMagnetics](https://github.com/OpenMagnetics/PyOpenMagnetics)** ![Stars](https://img.shields.io/github/stars/OpenMagnetics/PyOpenMagnetics?style=flat-square&label=Stars)
  - `Python` `Wizards` `SPICE Export` | Python bindings for OpenMagnetics covering Flyback, LLC, Buck, Boost, and DAB design wizards plus loss/thermal calculators.
- **[Power-Supply-Manufacturers-Association/MAS](https://github.com/Power-Supply-Manufacturers-Association/MAS)** ![Stars](https://img.shields.io/github/stars/Power-Supply-Manufacturers-Association/MAS?style=flat-square&label=Stars)
  - `Schema` `PSMA` `Vendor-Neutral` | Open vendor-neutral data model standard for magnetic component analysis and simulation.

---

## Open-Source Power Supply Hardware

- **[eez-open/modular-psu](https://github.com/eez-open/modular-psu)** ![Stars](https://img.shields.io/github/stars/eez-open/modular-psu?style=flat-square&label=Stars)
  - `Bench PSU` `Modular` `T&M` | Well-known open-source modular programmable bench power supply and test & measurement platform.
- **[Staok/PowerBar](https://github.com/Staok/PowerBar)** ![Stars](https://img.shields.io/github/stars/Staok/PowerBar?style=flat-square&label=Stars)
  - `SMPS` `Chinese Community` `Simulations` | Popular open-source multi-output adjustable high-power SMPS with Multisim models, dual-loop control simulation, and schematics.

---

## Digital Power & Grid-Forming Control

- **[ATayebi/GridFormingConverters](https://github.com/ATayebi/GridFormingConverters)** ![Stars](https://img.shields.io/github/stars/ATayebi/GridFormingConverters?style=flat-square&label=Stars)
  - `Grid-Forming` `Simulink` `IEEE 9-Bus` | MATLAB/Simulink benchmarks for Droop, Virtual Synchronous Machine (VSM), and dVOC grid-forming converter controls.
- **[microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc](https://github.com/microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc)** ![Stars](https://img.shields.io/github/stars/microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc?style=flat-square&label=Stars)
  - `Vendor Ref` `1.5kW` `PFC+FOC` `dsPIC` | Official Microchip 230VAC/1.5kW reference design combining digital PFC and sensorless PMSM FOC.
- **[mathworks/FOC-of-PMSM](https://github.com/mathworks/FOC-of-PMSM)** ![Stars](https://img.shields.io/github/stars/mathworks/FOC-of-PMSM?style=flat-square&label=Stars)
  - `MBD` `Simulink` `C2000/STM32` | Production-intent Simulink models and embedded code generation templates for PMSM FOC.

---

## Motor Drives & E-Mobility

- **[simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC)** ![Stars](https://img.shields.io/github/stars/simplefoc/Arduino-FOC?style=flat-square&label=Stars)
  - `Beginner-Friendly` `BLDC/Stepper` `Cross-Platform` | Cross-platform Field Oriented Control library supporting Arduino, STM32, ESP32, and Teensy ecosystems.
- **[vedderb/bldc](https://github.com/vedderb/bldc)** ![Stars](https://img.shields.io/github/stars/vedderb/bldc?style=flat-square&label=Stars)
  - `VESC` `High-Performance` `BLDC/PMSM` | Open-source VESC motor controller firmware widely used in e-mobility and robotics, paired with VESC Tool.
- **[odriverobotics/ODrive](https://github.com/odriverobotics/ODrive)** ![Stars](https://img.shields.io/github/stars/odriverobotics/ODrive?style=flat-square&label=Stars)
  - `Servo` `STM32` `Precision` | High-precision open-source brushless servo drive firmware for robotics and CNC applications.
- **[jsphuebner/stm32-sine](https://github.com/jsphuebner/stm32-sine)** ![Stars](https://img.shields.io/github/stars/jsphuebner/stm32-sine?style=flat-square&label=Stars)
  - `EV Inverters` `OpenInverter` `STM32` | Core firmware of the OpenInverter project for controlling 3-phase electric motors and repurposed automotive EV inverters.

---

## Renewables, Energy Storage & BMS

- **[foxBMS/foxbms-2](https://github.com/foxBMS/foxbms-2)** ![Stars](https://img.shields.io/github/stars/foxBMS/foxbms-2?style=flat-square&label=Stars)
  - `BMS` `HV Battery` `FreeRTOS` | Modular open-source BMS hardware and software development platform created by Fraunhofer IISB.
- **[LibreSolar/charge-controller-firmware](https://github.com/LibreSolar/charge-controller-firmware)** ![Stars](https://img.shields.io/github/stars/LibreSolar/charge-controller-firmware?style=flat-square&label=Stars)
  - `MPPT` `PWM` `DC Microgrid` | Open-source solar charge controller firmware with ThingSet protocol support.
- **[LibreSolar/bms-firmware](https://github.com/LibreSolar/bms-firmware)** ![Stars](https://img.shields.io/github/stars/LibreSolar/bms-firmware?style=flat-square&label=Stars)
  - `BMS` `bq769x0/bq769x2` | Open-source BMS firmware tailored for modular lithium battery packs.
- **[owntech](https://github.com/owntech)**
  - `Modular Converters` `Microgrid` `Research` | Stackable modular open-source power converter hardware and software ecosystem for smart microgrids.

---

## Learning Resources & Meta-Lists

- **[Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware](https://github.com/Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware)** ![Stars](https://img.shields.io/github/stars/Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware?style=flat-square&label=Stars)
  - `Chinese Notes` `Erickson` | Study notes on power conversion following *Fundamentals of Power Electronics* (Erickson).
- **[upb-lea/awesome-open-source-power-electronics](https://github.com/upb-lea/awesome-open-source-power-electronics)** ![Stars](https://img.shields.io/github/stars/upb-lea/awesome-open-source-power-electronics?style=flat-square&label=Stars)
  - `Meta-List` `Academia/Tools` | Widely recognized open-source power electronics tool list maintained by Paderborn University (LEA).
- **[GaetanoLongo/PowerElectronics](https://github.com/GaetanoLongo/PowerElectronics)** ![Stars](https://img.shields.io/github/stars/GaetanoLongo/PowerElectronics?style=flat-square&label=Stars)
  - `Meta-List` `SMPS/SPICE/Magnetics` | Curated free power electronics resources covering SMPS, magnetics, EMC/EMI, Python scripts, and SPICE.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request, or submit suggestions using the [Resource Submission Issue Template](.github/ISSUE_TEMPLATE/submit-resource.yml).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, this repository is waived under [CC0 1.0 Universal](LICENSE).

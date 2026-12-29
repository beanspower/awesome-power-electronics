<p align="center">
  <img src="assets/banner.jpg" alt="Awesome Power Electronics Banner" width="100%">
</p>

<h1 align="center">Awesome Power Electronics</h1>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg" alt="License: CC0-1.0"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
  <img src="https://img.shields.io/badge/Repos-194%20Verified-00bcd4.svg" alt="Verified Repos">
</p>

<p align="center">
  <a href="README.md">中文</a> | <a href="README_EN.md">English</a>
</p>

A curated list of high-signal open-source repositories for **power electronics**, structured into **7 clear layers**: **AI × Power Electronics → Modeling, Simulation & Control → EDA/PCB → Chip-Level IC → System Hardware & Vendor SDKs → Lab Automation & Debug → Learning & Meta-Lists**.

> **Curation Principles**: Quality over quantity, verified live links, transparent license/tool/maturity tags, and continuous maintenance. Contributions via Issues or Pull Requests are warmly welcome!

## Ecosystem Overview

```mermaid
flowchart TB
    subgraph AI["1. AI Empowerment · AI × Power Electronics & AI4EDA (35)"]
        direction LR
        A1["AI Workbenches<br/>OpenPE / PWR_SIM_YS"]
        A2["MCP & Part Sourcing<br/>KiCad / LTspice / SIMPLIS / OpenROAD / Lab / Parts"]
        A3["AI Skills & Review<br/>Simulink / KiCad / JLCEDA / Schematic"]
        A4["Code-as-Hardware & Research<br/>atopile / tscircuit / PE-GPT / MagNet"]
    end

    subgraph ENG["Core Engineering Layer · Modeling → PCB → IC"]
        direction LR
        B1["2. Modeling, Sim, Physics & Control (53)<br/>Pulsim / Ohmseek / LTspice / QSPICE / PLECS<br/>Simscape / Loop / Magnetics / Losses / MPC"]
        B2["3. EDA, PCB & Manufacturing (18)<br/>KiCad / LibrePCB / Freerouting<br/>KiBot / KiKit / PI-SI / Checklists"]
        B3["4. PMIC, Analog & Digital IC (28)<br/>SKY130 / IHP / xschem / OpenLane / Yosys<br/>AnalogCoder / ALIGN / AutoTuner / RTL-LLM"]
    end

    subgraph SYS["System Implementation & Lab Verification Layer"]
        direction LR
        C1["5. Systems, Drives, BMS & Vendor SDKs (32)<br/>EEZ / USB PD / STM32G4 / FOC / foxBMS<br/>TI C2000 / ST / Infineon / ADI / Microchip"]
        C2["6. Lab Testing, ATE & Debug (23)<br/>PyVISA / SCPI / OpenHTF / tm_devices<br/>Sigrok / ngscopeclient / ThunderScope / Glasgow"]
    end

    subgraph BASE["7. Learning Resources & Meta-Lists (5)"]
        direction LR
        D1["Erickson Notes · upb-lea · PowerElectronics · awesome-pcb · awesome-pcb-workflow"]
    end

    AI ~~~ ENG ~~~ SYS ~~~ BASE
```

## Contents

- [1. AI × Power Electronics & AI4EDA](#1-ai--power-electronics--ai4eda) (35)
  - [AI-Native Workbenches & Platforms](#ai-native-workbenches--platforms)
  - [MCP Servers & Part Sourcing Tools (EDA / Sim / Parts / Lab)](#mcp-servers--part-sourcing-tools-eda--sim--parts--lab)
  - [AI Skills, Design Review & Workflows](#ai-skills-design-review--workflows)
  - [Code-as-Hardware](#code-as-hardware)
  - [PINN / PANN, LLM Benchmarks & Magnetics Datasets](#pinn--pann-llm-benchmarks--magnetics-datasets)
- [2. Modeling, Simulation, Physics & Control Theory](#2-modeling-simulation-physics--control-theory) (53)
  - [General Open-Source Simulators & Python APIs](#general-open-source-simulators--python-apis)
  - [LTspice Power Models](#ltspice-power-models)
  - [QSPICE Power Models](#qspice-power-models)
  - [PLECS Power Models](#plecs-power-models)
  - [Simulink / Simscape Power Models](#simulink--simscape-power-models)
  - [Loop Compensation & Power Calculators](#loop-compensation--power-calculators)
  - [Magnetics Optimization, Loss Calculation & Standards](#magnetics-optimization-loss-calculation--standards)
  - [Power Semiconductor Losses & Thermal Design](#power-semiconductor-losses--thermal-design)
  - [Electromagnetics, Parasitics & Multiphysics (EM / EMI / Thermal)](#electromagnetics-parasitics--multiphysics-em--emi--thermal)
  - [Battery Physics & Grid / Energy Storage Simulation](#battery-physics--grid--energy-storage-simulation)
  - [Control Theory & Modern Control Algorithms](#control-theory--modern-control-algorithms)
- [3. EDA, PCB Design & Manufacturing](#3-eda-pcb-design--manufacturing) (18)
  - [Core Open-Source EDA Suites](#core-open-source-eda-suites)
  - [KiCad / EasyEDA Automation, Routing, Manufacturing & Viewers](#kicad--easyeda-automation-routing-manufacturing--viewers)
  - [Clearance, Ampacity, Power Integrity (PI/SI) & Checklists](#clearance-ampacity-power-integrity-pisi--checklists)
- [4. Chip-Level Design: PMIC, Analog & Digital IC](#4-chip-level-design-pmic-analog--digital-ic) (28)
  - [Open-Source IC Toolchains & PDKs](#open-source-ic-toolchains--pdks)
  - [PMIC & Analog IC Blocks (LDO, Bandgap & IPs)](#pmic--analog-ic-blocks-ldo-bandgap--ips)
  - [Digital IC, RTL & FPGA Toolchains](#digital-ic-rtl--fpga-toolchains)
  - [AI & Automated Chip Design (Analog Sizing/Layout & Digital RTL/PPA)](#ai--automated-chip-design-analog-sizinglayout--digital-rtlppa)
- [5. System Hardware, Drives, Energy Storage & Vendor SDKs](#5-system-hardware-drives-energy-storage--vendor-sdks) (32)
  - [Open-Source SMPS, Bench PSUs & USB PD](#open-source-smps-bench-psus--usb-pd)
  - [Motor Drives & E-Mobility](#motor-drives--e-mobility)
  - [Renewables, Energy Storage & BMS](#renewables-energy-storage--bms)
  - [Vendor SDKs & Reference Designs: Texas Instruments (TI)](#vendor-sdks--reference-designs-texas-instruments-ti)
  - [Vendor SDKs & Reference Designs: STMicroelectronics (ST)](#vendor-sdks--reference-designs-stmicroelectronics-st)
  - [Vendor SDKs & Reference Designs: Infineon](#vendor-sdks--reference-designs-infineon)
  - [Vendor SDKs & Reference Designs: Analog Devices (ADI)](#vendor-sdks--reference-designs-analog-devices-adi)
  - [Vendor SDKs & Reference Designs: Microchip](#vendor-sdks--reference-designs-microchip)
- [6. Lab Testing, Instrument Automation & Debug](#6-lab-testing-instrument-automation--debug) (23)
  - [VISA / SCPI Control & ATE Frameworks](#visa--scpi-control--ate-frameworks)
  - [Instrument-Side SCPI Parsers & Bench PSU Tools](#instrument-side-scpi-parsers--bench-psu-tools)
  - [Oscilloscopes, Logic Analyzers & Open Test Hardware](#oscilloscopes-logic-analyzers--open-test-hardware)
- [7. Learning Resources, Meta-Lists & Contributing](#7-learning-resources-meta-lists--contributing) (5)
  - [Study Notes & Meta-Lists](#study-notes--meta-lists)

---

## 1. AI × Power Electronics & AI4EDA

### AI-Native Workbenches & Platforms

- **[Open-Power-Electronics/OpenPE](https://github.com/Open-Power-Electronics/OpenPE)** ![Stars](https://img.shields.io/github/stars/Open-Power-Electronics/OpenPE?style=flat-square&label=Stars)
  - `AI Workbench` `KiCad` `ngspice` `Pulsim` | AI-native desktop workbench for power electronics engineers built around KiCad files, bundling `ngspice` transient simulation, `Pulsim` sampled control-loop simulation, and AI agent integration.
- **[yangshuai2022-star/PWR_SIM_YS](https://github.com/yangshuai2022-star/PWR_SIM_YS)** ![Stars](https://img.shields.io/github/stars/yangshuai2022-star/PWR_SIM_YS?style=flat-square&label=Stars)
  - `AI Platform` `Variable-Step` `Virtual FRA` `MCP` `Non-Commercial` | Open-core variable-step power electronics simulator with DSP peripheral layer, Scope/Bode UI, C-code validation, AI Agent `mcp/`, and 15 TI reference demos (free for non-commercial use).

### MCP Servers & Part Sourcing Tools (EDA / Sim / Parts / Lab)

> Unified index of Model Context Protocol (MCP) servers and agent tools bridging LLMs with KiCad, LTspice/Ngspice, SIMPLIS/SIMetrix, component sourcing/datasheets, and real bench instruments.

- **[mixelpixx/KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server)** ![Stars](https://img.shields.io/github/stars/mixelpixx/KiCAD-MCP-Server?style=flat-square&label=Stars)
  - `MCP` `KiCad` `End-to-End` | Popular MCP server enabling AI assistants to interact with KiCad for schematic design, symbol/footprint generation, routing, ERC/DRC checks, and manufacturing outputs.
- **[Seeed-Studio/kicad-mcp-server](https://github.com/Seeed-Studio/kicad-mcp-server)** ![Stars](https://img.shields.io/github/stars/Seeed-Studio/kicad-mcp-server?style=flat-square&label=Stars)
  - `MCP` `Seeed Official` `KiCad` | Official Seeed Studio MCP server for analyzing KiCad schematics/PCBs, tracing pin-level netlists, and running headless validations.
- **[oaslananka/kicad-mcp-pro](https://github.com/oaslananka/kicad-mcp-pro)** ![Stars](https://img.shields.io/github/stars/oaslananka/kicad-mcp-pro?style=flat-square&label=Stars)
  - `MCP` `DFM/ERC/DRC` `BOM` | Enhanced KiCad MCP server and skill set with DFM/ERC/DRC checks, BOM analysis, and human-gated workflows.
- **[paul356/KiCad-AI-Assistant](https://github.com/paul356/KiCad-AI-Assistant)** ![Stars](https://img.shields.io/github/stars/paul356/KiCad-AI-Assistant?style=flat-square&label=Stars)
  - `KiCad Plugin` `Built-in MCP` | Native KiCad action plugin embedding an LLM chat panel and integrated MCP server directly inside KiCad.
- **[circuit-synth/mcp-kicad-sch-api](https://github.com/circuit-synth/mcp-kicad-sch-api)** ![Stars](https://img.shields.io/github/stars/circuit-synth/mcp-kicad-sch-api?style=flat-square&label=Stars)
  - `MCP` `KiCad` `Schematic API` | Model Context Protocol server exposing KiCad schematic manipulation tools so AI agents can search symbols, place parts, and route wires.
- **[Cognitohazard/ltspice-mcp](https://github.com/Cognitohazard/ltspice-mcp)** ![Stars](https://img.shields.io/github/stars/Cognitohazard/ltspice-mcp?style=flat-square&label=Stars)
  - `MCP` `LTspice` `Ngspice` | MCP server allowing LLMs to design, simulate, and analyze SPICE circuits using LTspice and Ngspice.
- **[dickzsh26/simplis-agent-bridge](https://github.com/dickzsh26/simplis-agent-bridge)** ![Stars](https://img.shields.io/github/stars/dickzsh26/simplis-agent-bridge?style=flat-square&label=Stars)
  - `MIT` `MCP` `SIMPLIS/SIMetrix` `Auto-Tuning` | 30-tool FastMCP server and AI-agent automation toolchain for local licensed SIMetrix/SIMPLIS (<= 9.1) featuring POP/AC/TRAN, Lock-In FRA stability analysis, Monte Carlo sweeps, deterministic schematic generation, and `.sxcmp` builders.
- **[The-OpenROAD-Project/OpenROAD-MCP](https://github.com/The-OpenROAD-Project/OpenROAD-MCP)** ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenROAD-MCP?style=flat-square&label=Stars)
  - `MCP` `OpenROAD` `Digital IC` | Official OpenROAD MCP server enabling AI assistants to execute OpenROAD/ORFS flows, inspect metrics, and parse layout reports.
- **[mp911de/siglent-scpi-mcp](https://github.com/mp911de/siglent-scpi-mcp)** ![Stars](https://img.shields.io/github/stars/mp911de/siglent-scpi-mcp?style=flat-square&label=Stars)
  - `MCP` `Siglent` `SCPI/TCP` | MCP server for Siglent oscilloscopes and power supplies over TCP with streamable HTTP and OpenTelemetry support.
- **[K-Dense-AI/lab-instrument-mcps](https://github.com/K-Dense-AI/lab-instrument-mcps)** ![Stars](https://img.shields.io/github/stars/K-Dense-AI/lab-instrument-mcps?style=flat-square&label=Stars)
  - `MCP` `Safety Limits` `Audit Log` | Open-source MCP servers for real lab instruments with safety limits, read-only modes, audit logging, and simulation mode.
- **[armchairdeity/mcp-server-scpi](https://github.com/armchairdeity/mcp-server-scpi)** ![Stars](https://img.shields.io/github/stars/armchairdeity/mcp-server-scpi?style=flat-square&label=Stars)
  - `MCP` `SCPI/VISA` | Python SCPI/VISA MCP server exposing goal-level commands for safe agentic control of oscilloscopes and lab gear.
- **[Averyy/pcbparts-mcp](https://github.com/Averyy/pcbparts-mcp)** ![Stars](https://img.shields.io/github/stars/Averyy/pcbparts-mcp?style=flat-square&label=Stars)
  - `MCP` `Part Search` `JLCPCB/Mouser/DigiKey` | MCP server giving AI assistants real-time stock, pricing, pinouts, and parametric search across 650K+ parts.
- **[JPMarhefka/Partuno](https://github.com/JPMarhefka/Partuno)** ![Stars](https://img.shields.io/github/stars/JPMarhefka/Partuno?style=flat-square&label=Stars)
  - `MCP` `BOM Analysis` `DigiKey/Mouser` | Local-first MCP server for component research and BOM sourcing using your own distributor credentials.
- **[octoco-ltd/sheetsdata-mcp](https://github.com/octoco-ltd/sheetsdata-mcp)** ![Stars](https://img.shields.io/github/stars/octoco-ltd/sheetsdata-mcp?style=flat-square&label=Stars)
  - `MCP` `Datasheets` `Ratings DRC` | MCP server providing agents access to datasheets, rating DRC checks, and multi-distributor retrieval.
- **[akiselev/datasheet-cli](https://github.com/akiselev/datasheet-cli)** ![Stars](https://img.shields.io/github/stars/akiselev/datasheet-cli?style=flat-square&label=Stars)
  - `Rust` `CLI` `Datasheet Parser` | Downloads datasheets from Mouser/DigiKey and extracts pinouts, footprints, and electrical maximums into JSON for agents.

### AI Skills, Design Review & Workflows

> Domain-specific skills and gated engineering workflows for AI coding agents (Claude Code / Codex) covering topology recognition, debugging, schematic review, and EDA manufacturing handoff.

- **[aklofas/kicad-happy](https://github.com/aklofas/kicad-happy)** ![Stars](https://img.shields.io/github/stars/aklofas/kicad-happy?style=flat-square&label=Stars)
  - `Agent Skills` `Design Review` `EMC/SPICE/Thermal` | AI coding agent skills and automated design-review pipelines for KiCad that parse schematics/PCBs into structured data and cross-check EMC/SPICE/thermal behavior.
- **[npuzsy/simulink-power-electronics](https://github.com/npuzsy/simulink-power-electronics)** ![Stars](https://img.shields.io/github/stars/npuzsy/simulink-power-electronics?style=flat-square&label=Stars)
  - `Apache-2.0` `Codex Skill` `Simulink/Simscape` | Power-electronics skill for Simulink/Simscape Electrical covering topology recognition, signal/control debugging, layout cleanup, and simulation evidence.
- **[huanhyougo/matlab-power-electronics-skill](https://github.com/huanhyougo/matlab-power-electronics-skill)** ![Stars](https://img.shields.io/github/stars/huanhyougo/matlab-power-electronics-skill?style=flat-square&label=Stars)
  - `Simulink Skill` `49 Models` `MATLAB MCP` | Claude Code/Codex skill bundling 49 Simulink models across DC-DC, inverters, PFC, LLC, DAB, PMSM, MMC, and SOC estimation. *Note: no explicit license; includes a prebuilt `.exe` binary—verify before running.*
- **[jackwang988/kicad-pcb-ai-workflow](https://github.com/jackwang988/kicad-pcb-ai-workflow)** ![Stars](https://img.shields.io/github/stars/jackwang988/kicad-pcb-ai-workflow?style=flat-square&label=Stars)
  - `MIT` `KiCad` `DFX/NPI Gates` `Freerouting` | Rule-constrained KiCad AI design workflow featuring GND-first copper pour, Freerouting protection, native ERC/DRC, and fabrication handoff.
- **[jackwang988/jlceda-pcb-ai-workflow](https://github.com/jackwang988/jlceda-pcb-ai-workflow)** ![Stars](https://img.shields.io/github/stars/jackwang988/jlceda-pcb-ai-workflow?style=flat-square&label=Stars)
  - `MIT` `JLCEDA/EasyEDA Pro` `G1–G5 Gates` | AI-agent workflow wrapping schematic checks, JLCPCB process gates, and Gerber/BOM/CPL export for EasyEDA Pro (stdlib-only offline checks).
- **[jackwang988/schematic-review-expert](https://github.com/jackwang988/schematic-review-expert)** ![Stars](https://img.shields.io/github/stars/jackwang988/schematic-review-expert?style=flat-square&label=Stars)
  - `MIT` `Schematic Review` `Python stdlib` | Six-stage schematic review skill producing structured, evidence-backed reports with designators, sheet numbers, and datasheet citations.
- **[PINN-agent/PINN-trainer](https://github.com/PINN-agent/PINN-trainer)** ![Stars](https://img.shields.io/github/stars/PINN-agent/PINN-trainer?style=flat-square&label=Stars)
  - `PINN` `Agent` `RAG` | Agentic LLM + RAG workflow for configuring, tuning, and solving physics-informed neural network problems.

### Code-as-Hardware

> Text-based hardware descriptions fit naturally with LLM generation, code review, version control, and CI checks.

- **[atopile/atopile](https://github.com/atopile/atopile)** ![Stars](https://img.shields.io/github/stars/atopile/atopile?style=flat-square&label=Stars)
  - `DSL` `KiCad` `AI-Friendly` | Declarative `.ato` language for designing circuit boards with code, parameter constraints, automated part selection, and KiCad layout integration.
- **[tscircuit/tscircuit](https://github.com/tscircuit/tscircuit)** ![Stars](https://img.shields.io/github/stars/tscircuit/tscircuit?style=flat-square&label=Stars)
  - `TypeScript/React` `Circuit JSON` `AI-Friendly` | Code electronics in React/TypeScript compiling to Circuit JSON with schematic, PCB, and 3D rendering—built for agentic workflows.
- **[devbisme/skidl](https://github.com/devbisme/skidl)** ![Stars](https://img.shields.io/github/stars/devbisme/skidl?style=flat-square&label=Stars)
  - `Python` `KiCad` | Procedural Python library for describing electronic circuits as code and exporting netlists to KiCad.

### PINN / PANN, LLM Benchmarks & Magnetics Datasets

- **[IEEE-PELS/awesome-PELS-open-source-ai-tools](https://github.com/IEEE-PELS/awesome-PELS-open-source-ai-tools)** ![Stars](https://img.shields.io/github/stars/IEEE-PELS/awesome-PELS-open-source-ai-tools?style=flat-square&label=Stars)
  - `Curated List` `IEEE PELS` `ML/RL` | Official IEEE PELS hub indexing open-source AI/ML tools, datasets (e.g., MagNet), PE-GPT, and RL-based MPC for power electronics.
- **[XinzeLee/PE-GPT](https://github.com/XinzeLee/PE-GPT)** ![Stars](https://img.shields.io/github/stars/XinzeLee/PE-GPT?style=flat-square&label=Stars)
  - `IEEE TIE` `LLM` `Power Electronics` | Official repository for the IEEE TIE paper *"PE-GPT: a New Paradigm for Power Electronics Design"* exploring LLM-driven converter design.
- **[tusharpathaknyu/PowerElecLLM](https://github.com/tusharpathaknyu/PowerElecLLM)** ![Stars](https://img.shields.io/github/stars/tusharpathaknyu/PowerElecLLM?style=flat-square&label=Stars)
  - `LLM Benchmark` `SPICE` `LangGraph` | Benchmark and evaluation framework for LLM-driven power electronics design verified end-to-end against SPICE simulations, with fine-tuning and design-repair agent pipelines.
- **[XinzeLee/PANN](https://github.com/XinzeLee/PANN)** ![Stars](https://img.shields.io/github/stars/XinzeLee/PANN?style=flat-square&label=Stars)
  - `PANN` `Tutorials` `Transfer Learning` | Physics-Informed Artificial Neural Networks tutorials and code for lightweight, explainable power electronics modeling and transfer learning.
- **[ms140429/PIML_Converter](https://github.com/ms140429/PIML_Converter)** ![Stars](https://img.shields.io/github/stars/ms140429/PIML_Converter?style=flat-square&label=Stars)
  - `PIML` `Estimation` `DC-DC` | Official code and data for the IEEE TPEL paper *"Parameter Estimation of Power Electronic Converters with Physics-informed Machine Learning"*.
- **[PrincetonUniversity/magnet](https://github.com/PrincetonUniversity/magnet)** ![Stars](https://img.shields.io/github/stars/PrincetonUniversity/magnet?style=flat-square&label=Stars)
  - `Dataset` `Core Loss` `ML` | Large-scale open dataset and research platform from Princeton University for machine-learning-based magnetic core loss modeling.
- **[upb-lea/mag-net-hub](https://github.com/upb-lea/mag-net-hub)** ![Stars](https://img.shields.io/github/stars/upb-lea/mag-net-hub?style=flat-square&label=Stars)
  - `MagNet Toolkit` `Models` | Unified API and collection of certified neural network models for magnetic component analysis, maintained by Paderborn University (LEA).
- **[moetomg/magnet-engine](https://github.com/moetomg/magnet-engine)** ![Stars](https://img.shields.io/github/stars/moetomg/magnet-engine?style=flat-square&label=Stars)
  - `Magnetics` `ML` | Machine learning engine for modeling power magnetic core losses and material characteristics.

---

## 2. Modeling, Simulation, Physics & Control Theory

### General Open-Source Simulators & Python APIs

- **[lgili/Pulsim](https://github.com/lgili/Pulsim)** ![Stars](https://img.shields.io/github/stars/lgili/Pulsim?style=flat-square&label=Stars)
  - `C++23` `Python` `Switched-Mode` | High-performance piecewise-linear state-space simulator for power electronics that caches switch-state representations instead of redoing full SPICE LU factorizations.
- **[ohmseek/ohmseek](https://github.com/ohmseek/ohmseek)** ![Stars](https://img.shields.io/github/stars/ohmseek/ohmseek?style=flat-square&label=Stars)
  - `AGPL-3.0` `Rust` `C Control` `AI-Friendly` | Fast open-source power electronics simulator: text netlist in, waveforms out, control code in C—built for AI-driven batch tuning ([Gitee mirror](https://gitee.com/ohmseek/ohmseek)).
- **[GeckoCIRCUITS](https://github.com/GeckoCIRCUITS)**
  - `GPLv3` `Electro-Thermal` `Interactive` | Fast open-source circuit simulator optimized specifically for power electronics, combining electrical, thermal, and control modeling.
- **[ra3xdh/qucs_s](https://github.com/ra3xdh/qucs_s)** ![Stars](https://img.shields.io/github/stars/ra3xdh/qucs_s?style=flat-square&label=Stars)
  - `GUI` `Ngspice` `Xyce` | Qucs spin-off providing a modern Qt graphical front-end for SPICE backends including Ngspice and Xyce.
- **[Xyce/Xyce](https://github.com/Xyce/Xyce)** ![Stars](https://img.shields.io/github/stars/Xyce/Xyce?style=flat-square&label=Stars)
  - `Parallel SPICE` `Sandia Labs` | High-performance parallel open-source SPICE circuit simulator designed for large-scale systems.
- **[nunobrum/spicelib](https://github.com/nunobrum/spicelib)** ![Stars](https://img.shields.io/github/stars/nunobrum/spicelib?style=flat-square&label=Stars)
  - `Python` `LTspice/QSPICE/Ngspice/Xyce` | Robust Python toolchain to automate SPICE simulations, multi-core sweeps, and `.raw` waveform parsing across multiple simulators.
- **[PySpice-org/PySpice](https://github.com/PySpice-org/PySpice)** ![Stars](https://img.shields.io/github/stars/PySpice-org/PySpice?style=flat-square&label=Stars)
  - `Python` `Ngspice` `Xyce` | Object-oriented Python interface to Ngspice and Xyce for scripted sweeps, batch simulation, and NumPy/Matplotlib post-processing.
- **[Leandro-Bertoluzzi/pyspice-power-electronics](https://github.com/Leandro-Bertoluzzi/pyspice-power-electronics)** ![Stars](https://img.shields.io/github/stars/Leandro-Bertoluzzi/pyspice-power-electronics?style=flat-square&label=Stars)
  - `Examples` `PySpice` `Docker` | Power electronics converter definition and simulation scripts using PySpice, Ngspice, and Matplotlib.
- **[Aalto-Electric-Drives/motulator](https://github.com/Aalto-Electric-Drives/motulator)** ![Stars](https://img.shields.io/github/stars/Aalto-Electric-Drives/motulator?style=flat-square&label=Stars)
  - `Python` `Motor Drives` `Grid Converters` | Python simulator with continuous-time plant models and discrete-time control algorithms for electric drives and grid converters.

### LTspice Power Models

- **[analogdevicesinc/ltspice-reference](https://github.com/analogdevicesinc/ltspice-reference)** ![Stars](https://img.shields.io/github/stars/analogdevicesinc/ltspice-reference?style=flat-square&label=Stars)
  - `ADI Official` `LTspice` `AI Reference` | Official Analog Devices repository with structured LTspice markdown guides, AI reference docs, and resources.
- **[kosokno/LTspicePowerSim](https://github.com/kosokno/LTspicePowerSim)** ![Stars](https://img.shields.io/github/stars/kosokno/LTspicePowerSim?style=flat-square&label=Stars)
  - `LTspice` `Library` `SMPS Topologies` | Simulink-like reusable model library built on LTspice with convergence-optimized `.asc` circuits for Buck/Boost (PCM), Flyback (CrCM), LLC, PSFB, Totem-Pole PFC, and chargers.

### QSPICE Power Models

- **[QSpice-Circuits/Qspice-examples](https://github.com/QSpice-Circuits/Qspice-examples)** ![Stars](https://img.shields.io/github/stars/QSpice-Circuits/Qspice-examples?style=flat-square&label=Stars)
  - `QSPICE` `Examples` | Curated collection of QSPICE example circuits, custom models, and ported power electronics demos from PLECS/LTspice.
- **[KSKelvin-Github/Qspice](https://github.com/KSKelvin-Github/Qspice)** ![Stars](https://img.shields.io/github/stars/KSKelvin-Github/Qspice?style=flat-square&label=Stars)
  - `QSPICE` `Symbols` `C++ Control` | Unofficial QSPICE guide, `.qsym` symbol libraries, and C++-based digital power control examples.
- **[HereIsAnatolii/QSpice-Power-Electronics](https://github.com/HereIsAnatolii/QSpice-Power-Electronics)** ![Stars](https://img.shields.io/github/stars/HereIsAnatolii/QSpice-Power-Electronics?style=flat-square&label=Stars)
  - `QSPICE` `Topologies` | Collection of power electronics converter topologies modeled natively in QSPICE.
- **[marcosalonsoelectronics/Qspice-3](https://github.com/marcosalonsoelectronics/Qspice-3)** ![Stars](https://img.shields.io/github/stars/marcosalonsoelectronics/Qspice-3?style=flat-square&label=Stars)
  - `QSPICE` `Tutorial` `Digital Loop` | Educational QSPICE repository by Prof. Marcos Alonso featuring closed-loop digital DC-DC converter simulations.

### PLECS Power Models

- **[owntech-foundation/OwnModels](https://github.com/owntech-foundation/OwnModels)** ![Stars](https://img.shields.io/github/stars/owntech-foundation/OwnModels?style=flat-square&label=Stars)
  - `PLECS` `Digital Twin` `OwnTech` | Digital twin PLECS models for OwnTech modular power hardware including closed-loop and averaged buck converters.
- **[Gueni/OBC](https://github.com/Gueni/OBC)** ![Stars](https://img.shields.io/github/stars/Gueni/OBC?style=flat-square&label=Stars)
  - `PLECS` `OBC` `PFC+LLC` | PLECS simulation models for EV Onboard Chargers combining PFC and LLC resonant stages.
- **[Gueni/0049_SP_BTP_PFC_1KW](https://github.com/Gueni/0049_SP_BTP_PFC_1KW)** ![Stars](https://img.shields.io/github/stars/Gueni/0049_SP_BTP_PFC_1KW?style=flat-square&label=Stars)
  - `PLECS` `Totem-Pole PFC` `Python` | 1kW single-phase bridgeless totem-pole PFC PLECS model automated via Python scripts.
- **[rahulbhadani/PLECS_model](https://github.com/rahulbhadani/PLECS_model)** ![Stars](https://img.shields.io/github/stars/rahulbhadani/PLECS_model?style=flat-square&label=Stars)
  - `PLECS` `Buck` | Fundamental open-loop and closed-loop buck converter PLECS models.
- **[leocallegaro/Start_up_PV_system_microconverters_PLECS](https://github.com/leocallegaro/Start_up_PV_system_microconverters_PLECS)** ![Stars](https://img.shields.io/github/stars/leocallegaro/Start_up_PV_system_microconverters_PLECS?style=flat-square&label=Stars)
  - `PLECS` `PV` `Grid-Connected` | Grid-connected photovoltaic microconverter startup simulation models in PLECS.

### Simulink / Simscape Power Models

- **[simscape/Power-Converter-Circuit-Control-Simscape](https://github.com/simscape/Power-Converter-Circuit-Control-Simscape)** ![Stars](https://img.shields.io/github/stars/simscape/Power-Converter-Circuit-Control-Simscape?style=flat-square&label=Stars)
  - `MathWorks Official` `Simscape` `LLC/Inverter` | Official architectural examples for power converter circuits and closed-loop controls including LLC resonant converters and inverters.
- **[simscape/Modeling-Power-Electronics-Systems-in-Simscape](https://github.com/simscape/Modeling-Power-Electronics-Systems-in-Simscape)** ![Stars](https://img.shields.io/github/stars/simscape/Modeling-Power-Electronics-Systems-in-Simscape?style=flat-square&label=Stars)
  - `MathWorks Official` `Simscape` `Solver/PWM` | Official guide to balancing simulation fidelity and speed, solver setup, PWM, and ADC modeling in Simscape.
- **[mathworks/Simscape_Electrical_Support_Library](https://github.com/mathworks/Simscape_Electrical_Support_Library)** ![Stars](https://img.shields.io/github/stars/mathworks/Simscape_Electrical_Support_Library?style=flat-square&label=Stars)
  - `MathWorks Official` `Support Library` | Focused entry points, native Simscape Electrical assemblies, and curated shipping examples for power engineers.
- **[mathworks/Design-motor-controllers-with-Simscape-Electrical](https://github.com/mathworks/Design-motor-controllers-with-Simscape-Electrical)** ![Stars](https://img.shields.io/github/stars/mathworks/Design-motor-controllers-with-Simscape-Electrical?style=flat-square&label=Stars)
  - `MathWorks Official` `BLDC` `Motor Control` | Official Simscape Electrical guide implementing BLDC six-step commutation and PWM control.
- **[mathworks/Battery-Pack-Model-Simscape](https://github.com/mathworks/Battery-Pack-Model-Simscape)** ![Stars](https://img.shields.io/github/stars/mathworks/Battery-Pack-Model-Simscape?style=flat-square&label=Stars)
  - `MathWorks Official` `Battery Pack` `EKF/NN` | Automotive battery pack thermal model with EKF SoC estimation and neural-network temperature prediction.
- **[MathWorks-Teaching-Resources/Battery-Systems](https://github.com/MathWorks-Teaching-Resources/Battery-Systems)** ![Stars](https://img.shields.io/github/stars/MathWorks-Teaching-Resources/Battery-Systems?style=flat-square&label=Stars)
  - `MathWorks Official` `Teaching` `BMS` | Interactive live-script curriculum covering cell modeling, battery pack design, and BMS control.
- **[ATayebi/GridFormingConverters](https://github.com/ATayebi/GridFormingConverters)** ![Stars](https://img.shields.io/github/stars/ATayebi/GridFormingConverters?style=flat-square&label=Stars)
  - `Simulink` `Grid-Forming` `IEEE 9-Bus` | MATLAB/Simulink benchmarks for Droop, Virtual Synchronous Machine (VSM), and dVOC grid-forming converter controls.

### Loop Compensation & Power Calculators

- **[yangshuai2022-star/power-design-toolkit](https://github.com/yangshuai2022-star/power-design-toolkit)** ![Stars](https://img.shields.io/github/stars/yangshuai2022-star/power-design-toolkit?style=flat-square&label=Stars)
  - `GPL-3.0` `Python` `LLC/DAB/PFC` `C99 Codegen` `Web/MCP` | Comprehensive power-electronics CAE toolkit connecting Power Stage, LLC, DAB, Totem-Pole/Vienna PFC, magnetics, FRA, 1P1Z/2P2Z/3P3Z control, C99 codegen, ngspice verification, and Web/MCP interfaces.
- **[whileman133/fastZ](https://github.com/whileman133/fastZ)** ![Stars](https://img.shields.io/github/stars/whileman133/fastZ?style=flat-square&label=Stars)
  - `Python` `Impedance` `Compensator` | Lumped-element impedance calculator and frequency-domain plotter for SMPS output impedance and op-amp compensator networks.
- **[dickzsh26/compensation-network-calculator](https://github.com/dickzsh26/compensation-network-calculator)** ![Stars](https://img.shields.io/github/stars/dickzsh26/compensation-network-calculator?style=flat-square&label=Stars)
  - `Apache-2.0` `Zero-Dep JS` `OPA/OTA/TL431` `Web Demo` | Interactive Bode plot calculator, K-Factor synthesizer, and IEC E-series standard R/C optimizer for 20 SMPS compensation topologies ([Live Demo](https://dickzsh26.github.io/compensation-network-calculator/)).

### Magnetics Optimization, Loss Calculation & Standards

- **[OpenMagnetics/MKF](https://github.com/OpenMagnetics/MKF)** ![Stars](https://img.shields.io/github/stars/OpenMagnetics/MKF?style=flat-square&label=Stars)
  - `C++ Engine` `Loss/Thermal` `Magnetics` | Core C++ simulation engine of OpenMagnetics for designing and analyzing transformers, inductors, and chokes.
- **[OpenMagnetics/PyOpenMagnetics](https://github.com/OpenMagnetics/PyOpenMagnetics)** ![Stars](https://img.shields.io/github/stars/OpenMagnetics/PyOpenMagnetics?style=flat-square&label=Stars)
  - `Python` `Wizards` `SPICE Export` | Python bindings for OpenMagnetics covering Flyback, LLC, Buck, Boost, and DAB design wizards plus loss/thermal calculators.
- **[upb-lea/FEM_Magnetics_Toolbox](https://github.com/upb-lea/FEM_Magnetics_Toolbox)** ![Stars](https://img.shields.io/github/stars/upb-lea/FEM_Magnetics_Toolbox?style=flat-square&label=Stars)
  - `FEMMT` `Python` `FEM` | Open-source Python toolbox from Paderborn University (LEA) automating finite-element simulations for power electronic magnetics.
- **[woutershans/FBW-open](https://github.com/woutershans/FBW-open)** ![Stars](https://img.shields.io/github/stars/woutershans/FBW-open?style=flat-square&label=Stars)
  - `Python` `Steinmetz/iGSE` `Dowell` `Pareto` | Matrix-transformer toolbox implementing core loss (Steinmetz/iGSE), winding loss (Dowell), thermal networks, and Pareto optimization.
- **[Power-Supply-Manufacturers-Association/MAS](https://github.com/Power-Supply-Manufacturers-Association/MAS)** ![Stars](https://img.shields.io/github/stars/Power-Supply-Manufacturers-Association/MAS?style=flat-square&label=Stars)
  - `Schema` `PSMA` `Vendor-Neutral` | Open vendor-neutral data model standard for magnetic component analysis and simulation.

### Power Semiconductor Losses & Thermal Design

- **[upb-lea/transistordatabase](https://github.com/upb-lea/transistordatabase)** ![Stars](https://img.shields.io/github/stars/upb-lea/transistordatabase?style=flat-square&label=Stars)
  - `Python` `Transistor DB` `Loss Eval` | Unified power transistor database and evaluation toolkit from Paderborn University with curve digitization and simulation export.
- **[fl4p/fetlib](https://github.com/fl4p/fetlib)** ![Stars](https://img.shields.io/github/stars/fl4p/fetlib?style=flat-square&label=Stars)
  - `Python` `MOSFET` `Loss Calculator` | Automated power MOSFET datasheet parser, ranking engine, and switching/conduction/reverse-recovery loss calculator.
- **[yangshuai2022-star/pfc_design](https://github.com/yangshuai2022-star/pfc_design)** ![Stars](https://img.shields.io/github/stars/yangshuai2022-star/pfc_design?style=flat-square&label=Stars)
  - `Python` `Si/SiC/GaN` `PFC/OBC` `Electro-Thermal` | PFC & OBC optimizer comparing Si, SiC, and GaN losses with efficiency maps and a self-consistent $T_j$ thermal solver.
- **[MotionSim/MotionSim](https://github.com/MotionSim/MotionSim)** ![Stars](https://img.shields.io/github/stars/MotionSim/MotionSim?style=flat-square&label=Stars)
  - `Python` `Motor Drive` `IGBT/SiC/GaN` | Semiconductor loss and thermal equilibrium calculator for MOSFET, SiC, GaN, and IGBT motor drives.
- **[jonelay/heat-sweep](https://github.com/jonelay/heat-sweep)** ![Stars](https://img.shields.io/github/stars/jonelay/heat-sweep?style=flat-square&label=Stars)
  - `Python` `Foster/Cauer` `Thermal` | Computes conduction/switching losses across operating points and solves steady-state $T_j$ via Foster-Cauer networks.

### Electromagnetics, Parasitics & Multiphysics (EM / EMI / Thermal)

- **[thliebig/openEMS-Project](https://github.com/thliebig/openEMS-Project)** ![Stars](https://img.shields.io/github/stars/thliebig/openEMS-Project?style=flat-square&label=Stars)
  - `FDTD` `EMI/RF` `Python/Octave` | Free and open-source FDTD electromagnetic field solver with Python and Octave/MATLAB scripting interfaces.
- **[tombueng/emcvisual](https://github.com/tombueng/emcvisual)** ![Stars](https://img.shields.io/github/stars/tombueng/emcvisual?style=flat-square&label=Stars)
  - `EMC/EMI` `KiCad` `CISPR 32` `Browser` | Browser-based EMC/EMI near-field simulator for KiCad PCBs featuring 3D field maps, virtual probes, spectrum plots, and CISPR 32 estimation.
- **[ediloren/FastHenry2](https://github.com/ediloren/FastHenry2)** ![Stars](https://img.shields.io/github/stars/ediloren/FastHenry2?style=flat-square&label=Stars)
  - `3D Inductance` `Resistance` `MIT` | Classic MIT quasi-static 3D inductance and resistance extractor ideal for busbars, loops, and magnetics parasitics.
- **[ElmerCSC/elmerfem](https://github.com/ElmerCSC/elmerfem)** ![Stars](https://img.shields.io/github/stars/ElmerCSC/elmerfem?style=flat-square&label=Stars)
  - `Multiphysics FEM` `Electro-Thermal-Mag` | Open-source multiphysics FEM suite widely used for coupled electro-thermal and magnetodynamic simulations.

### Battery Physics & Grid / Energy Storage Simulation

- **[pybamm-team/PyBaMM](https://github.com/pybamm-team/PyBaMM)** ![Stars](https://img.shields.io/github/stars/pybamm-team/PyBaMM?style=flat-square&label=Stars)
  - `Python` `Electrochemistry` `SoC/SOH` | De facto standard Python battery mathematical modeling framework (SPM/DFN, degradation, and thermal dynamics).
- **[tum-ees/simses](https://github.com/tum-ees/simses)** ![Stars](https://img.shields.io/github/stars/tum-ees/simses?style=flat-square&label=Stars)
  - `Python` `BESS` `TUM` | Open-source stationary battery energy storage simulator covering aging (SOH), thermal response, and techno-economic analysis.
- **[e2nIEE/pandapower](https://github.com/e2nIEE/pandapower)** ![Stars](https://img.shields.io/github/stars/e2nIEE/pandapower?style=flat-square&label=Stars)
  - `Python` `Power Systems` `Power Flow` | Popular open-source Python tool for power system modeling, power flow, and grid optimization.
- **[PyPSA/PyPSA](https://github.com/PyPSA/PyPSA)** ![Stars](https://img.shields.io/github/stars/PyPSA/PyPSA?style=flat-square&label=Stars)
  - `Python` `Grid & Storage` `Optimization` | Open-source toolbox for simulating and optimizing modern power systems with multi-period storage units.

### Control Theory & Modern Control Algorithms

- **[python-control/python-control](https://github.com/python-control/python-control)** ![Stars](https://img.shields.io/github/stars/python-control/python-control?style=flat-square&label=Stars)
  - `Python` `Classical/Modern` `Bode/Nyquist/LQR` | Standard Python control systems library for frequency/state-space analysis, root locus, LQR, and observers.
- **[casadi/casadi](https://github.com/casadi/casadi)** ![Stars](https://img.shields.io/github/stars/casadi/casadi?style=flat-square&label=Stars)
  - `Autodiff` `Optimal Control` `Python/C++/MATLAB` | Symbolic framework for algorithmic differentiation and nonlinear optimal control interfacing with IPOPT/SUNDIALS.
- **[osqp/osqp](https://github.com/osqp/osqp)** ![Stars](https://img.shields.io/github/stars/osqp/osqp?style=flat-square&label=Stars)
  - `QP Solver` `Embedded C` `MPC` | Fast, embeddable convex quadratic program solver ideal for linear MPC in power converters and drives.
- **[acados/acados](https://github.com/acados/acados)** ![Stars](https://img.shields.io/github/stars/acados/acados?style=flat-square&label=Stars)
  - `NMPC` `Real-Time` `C/Python/MATLAB` | High-speed embedded solvers for nonlinear optimal control and NMPC powered by BLASFEO.
- **[do-mpc/do-mpc](https://github.com/do-mpc/do-mpc)** ![Stars](https://img.shields.io/github/stars/do-mpc/do-mpc?style=flat-square&label=Stars)
  - `Python` `Robust MPC` `MHE` | Open-source toolbox built on CasADi for robust MPC and Moving Horizon Estimation prototyping.

---

## 3. EDA, PCB Design & Manufacturing

### Core Open-Source EDA Suites

- **[KiCad/kicad-source-mirror](https://github.com/KiCad/kicad-source-mirror)** ![Stars](https://img.shields.io/github/stars/KiCad/kicad-source-mirror?style=flat-square&label=Stars)
  - `KiCad` `EDA` `Schematic+PCB+SPICE` | Official mirror of the leading open-source PCB EDA suite featuring schematic capture, layout, 3D viewer, Python API, and Ngspice integration.
- **[LibrePCB/LibrePCB](https://github.com/LibrePCB/LibrePCB)** ![Stars](https://img.shields.io/github/stars/LibrePCB/LibrePCB?style=flat-square&label=Stars)
  - `Cross-Platform` `Library Mgmt` | Intuitive, cross-platform open-source EDA suite with a clean modern library architecture.
- **[horizon-eda/horizon](https://github.com/horizon-eda/horizon)** ![Stars](https://img.shields.io/github/stars/horizon-eda/horizon?style=flat-square&label=Stars)
  - `Constraint-Driven` `EDA` | Feature-rich open-source EDA tool emphasizing modern UI, constraint-driven workflows, and tag-based part management.

### KiCad / EasyEDA Automation, Routing, Manufacturing & Viewers

- **[freerouting/freerouting](https://github.com/freerouting/freerouting)** ![Stars](https://img.shields.io/github/stars/freerouting/freerouting?style=flat-square&label=Stars)
  - `Autorouter` `KiCad` `DSN/SES` | Widely used open-source PCB autorouter integrated frequently with KiCad.
- **[drandyhaas/KiCadRoutingTools](https://github.com/drandyhaas/KiCadRoutingTools)** ![Stars](https://img.shields.io/github/stars/drandyhaas/KiCadRoutingTools?style=flat-square&label=Stars)
  - `Rust+Python` `Routing` `KiCad` | Rust/Python-accelerated routing utilities for KiCad.
- **[INTI-CMNB/KiBot](https://github.com/INTI-CMNB/KiBot)** ![Stars](https://img.shields.io/github/stars/INTI-CMNB/KiBot?style=flat-square&label=Stars)
  - `CI/CD` `Gerber/BOM` `KiCad` | Powerful CLI/CI automation suite for generating Gerbers, drills, BOMs, schematic PDFs, and 3D STEP files from KiCad projects.
- **[yaqwsx/KiKit](https://github.com/yaqwsx/KiKit)** ![Stars](https://img.shields.io/github/stars/yaqwsx/KiKit?style=flat-square&label=Stars)
  - `Panelization` `KiCad` `Automation` | Comprehensive KiCad automation and panelization toolkit supporting mouse-bites, rails, and manufacturing exports.
- **[Bouni/kicad-jlcpcb-tools](https://github.com/Bouni/kicad-jlcpcb-tools)** ![Stars](https://img.shields.io/github/stars/Bouni/kicad-jlcpcb-tools?style=flat-square&label=Stars)
  - `JLCPCB SMT` `BOM/CPL` `LCSC` | KiCad plugin to search JLCPCB/LCSC parts, assign part numbers, and export SMT-ready BOM and CPL files.
- **[openscopeproject/InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom)** ![Stars](https://img.shields.io/github/stars/openscopeproject/InteractiveHtmlBom?style=flat-square&label=Stars)
  - `Hand-Soldering` `HTML BOM` | Generates self-contained interactive HTML BOMs visually mapping parts on PCB layouts for prototyping and assembly.
- **[theacodes/kicanvas](https://github.com/theacodes/kicanvas)** ![Stars](https://img.shields.io/github/stars/theacodes/kicanvas?style=flat-square&label=Stars)
  - `WebGL` `Browser Viewer` | Interactive browser-based viewer for KiCad schematics and PCBs built with TypeScript and WebGL.
- **[EasyKiConverter/EasyKiConverter](https://github.com/EasyKiConverter/EasyKiConverter)** ![Stars](https://img.shields.io/github/stars/EasyKiConverter/EasyKiConverter?style=flat-square&label=Stars)
  - `EasyEDA/LCSC` `KiCad/Altium` `Qt6/C++17` | Converts LCSC and EasyEDA component libraries/footprints into KiCad, Altium, and Xpedition formats.
- **[RigoLigoRLC/LC2KiCad](https://github.com/RigoLigoRLC/LC2KiCad)** ![Stars](https://img.shields.io/github/stars/RigoLigoRLC/LC2KiCad?style=flat-square&label=Stars)
  - `LCEDA/EasyEDA` `KiCad` | C++ utility to migrate EasyEDA/LCEDA project and schematic files into KiCad format.

### Clearance, Ampacity, Power Integrity (PI/SI) & Checklists

- **[upb-lea/KiClearance](https://github.com/upb-lea/KiClearance)** ![Stars](https://img.shields.io/github/stars/upb-lea/KiClearance?style=flat-square&label=Stars)
  - `HV Safety` `Clearance` `KiCad` | Paderborn University (LEA) tool generating KiCad clearance/spacing rules from human-readable tables.
- **[ymic9963/twc](https://github.com/ymic9963/twc)** ![Stars](https://img.shields.io/github/stars/ymic9963/twc?style=flat-square&label=Stars)
  - `IPC-2152` `IPC-2221` `Trace Width` | Offline CLI PCB trace-width and ampacity calculator supporting both IPC-2221 and IPC-2152.
- **[drewsum/KiPI](https://github.com/drewsum/KiPI)** ![Stars](https://img.shields.io/github/stars/drewsum/KiPI?style=flat-square&label=Stars)
  - `KiCad Plugin` `Power Integrity` `PDN/IR-Drop` | Power integrity analyzer plugin for KiCad computing DC voltage drop, AC PDN impedance, and switcher noise coupling.
- **[riehlies/kisi](https://github.com/riehlies/kisi)** ![Stars](https://img.shields.io/github/stars/riehlies/kisi?style=flat-square&label=Stars)
  - `2D Field Solver` `SI/PI` `KiCad` | Local browser/CLI signal and power integrity analyzer performing 2D field-solver checks, IR-drop, and PDN impedance.
- **[azonenberg/pcb-checklist](https://github.com/azonenberg/pcb-checklist)** ![Stars](https://img.shields.io/github/stars/azonenberg/pcb-checklist?style=flat-square&label=Stars)
  - `Sign-Off Checklist` `Schematic/PCB` | Practical PCB review checklist distilled from real-world hardware design lessons.
- **[grosdode/PCB-design](https://github.com/grosdode/PCB-design)** ![Stars](https://img.shields.io/github/stars/grosdode/PCB-design?style=flat-square&label=Stars)
  - `DFM` `Pre-Fab` `Assembly` | Thorough schematic, PCB layout, and SMT assembly pre-manufacturing checklist.

---

## 4. Chip-Level Design: PMIC, Analog & Digital IC

### Open-Source IC Toolchains & PDKs

- **[iic-jku/IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS)** ![Stars](https://img.shields.io/github/stars/iic-jku/IIC-OSIC-TOOLS?style=flat-square&label=Stars)
  - `All-in-One Docker` `Analog/Digital IC` `PDKs` | Comprehensive container image bundling Xschem, Ngspice, Magic, KLayout, OpenLane, OpenROAD, and open PDKs (SKY130/GF180/IHP).
- **[google/skywater-pdk](https://github.com/google/skywater-pdk)** ![Stars](https://img.shields.io/github/stars/google/skywater-pdk?style=flat-square&label=Stars)
  - `Open PDK` `130nm CMOS` `Google/SkyWater` | Landmark manufacturable open-source 130nm CMOS PDK powering open PMIC, LDO, and bandgap designs.
- **[IHP-GmbH/IHP-Open-PDK](https://github.com/IHP-GmbH/IHP-Open-PDK)** ![Stars](https://img.shields.io/github/stars/IHP-GmbH/IHP-Open-PDK?style=flat-square&label=Stars)
  - `Open PDK` `130nm SiGe BiCMOS` `Analog/RF` | Open-source 130nm SiGe BiCMOS PDK tailored for analog, mixed-signal, and RF IC design.
- **[StefanSchippers/xschem](https://github.com/StefanSchippers/xschem)** ![Stars](https://img.shields.io/github/stars/StefanSchippers/xschem?style=flat-square&label=Stars)
  - `Schematic Capture` `Ngspice/Xyce` `Analog IC` | Widely used open-source hierarchical schematic editor exporting netlists for Ngspice and Xyce.
- **[The-OpenROAD-Project/OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD)** ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenROAD?style=flat-square&label=Stars)
  - `Digital ASIC` `RTL-to-GDSII` | Autonomous full-flow open-source digital IC implementation engine from synthesis to signoff.
- **[The-OpenROAD-Project/OpenLane](https://github.com/The-OpenROAD-Project/OpenLane)** ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenLane?style=flat-square&label=Stars)
  - `Automated Flow` `RTL-to-GDSII` | Turnkey digital ASIC tapeout flow orchestrating OpenROAD, Yosys, Magic, KLayout, and Netgen.

### PMIC & Analog IC Blocks (LDO, Bandgap & IPs)

- **[shalan/Awesome-Sky130-IPs](https://github.com/shalan/Awesome-Sky130-IPs)** ![Stars](https://img.shields.io/github/stars/shalan/Awesome-Sky130-IPs?style=flat-square&label=Stars)
  - `IP List` `LDO/Buck/BGR` `SKY130` | Curated directory of open-source SKY130 analog and digital IPs including LDOs, buck converters, bandgaps, and converters.
- **[ChrisZonghaoLi/sky130_ldo_rl](https://github.com/ChrisZonghaoLi/sky130_ldo_rl)** ![Stars](https://img.shields.io/github/stars/ChrisZonghaoLi/sky130_ldo_rl?style=flat-square&label=Stars)
  - `AI×PMIC` `LDO` `RL+GNN` `SKY130` | Reinforcement learning and GNN optimization framework for LDO design in SKY130.
- **[johnkustin/bandgapReferenceCircuit](https://github.com/johnkustin/bandgapReferenceCircuit)** ![Stars](https://img.shields.io/github/stars/johnkustin/bandgapReferenceCircuit?style=flat-square&label=Stars)
  - `Bandgap` `CTAT/PTAT` `SKY130` | Open-source bandgap voltage reference core with CTAT/PTAT analysis on SKY130.
- **[vsdip/avsdbgp_3v3_sky130_v1](https://github.com/vsdip/avsdbgp_3v3_sky130_v1)** ![Stars](https://img.shields.io/github/stars/vsdip/avsdbgp_3v3_sky130_v1?style=flat-square&label=Stars)
  - `3.3V BGR` `Pre/Post-Layout` `SKY130` | Pre-layout and post-layout verification workspace for a 3.3V bandgap voltage reference.
- **[piyushgos21/sky130-analog-design](https://github.com/piyushgos21/sky130-analog-design)** ![Stars](https://img.shields.io/github/stars/piyushgos21/sky130-analog-design?style=flat-square&label=Stars)
  - `Full-Custom` `Op-Amp/Current Mirror` | Practical full-custom analog IC tutorials using Xschem, Ngspice, Magic, and Netgen on SKY130.

### Digital IC, RTL & FPGA Toolchains

- **[YosysHQ/yosys](https://github.com/YosysHQ/yosys)** ![Stars](https://img.shields.io/github/stars/YosysHQ/yosys?style=flat-square&label=Stars)
  - `RTL Synthesis` `Verilog` `FPGA/ASIC` | Core open-source Verilog RTL synthesis suite for digital power controllers, PWM, and ASICs.
- **[YosysHQ/nextpnr](https://github.com/YosysHQ/nextpnr)** ![Stars](https://img.shields.io/github/stars/YosysHQ/nextpnr?style=flat-square&label=Stars)
  - `FPGA P&R` `Portable` | Portable, vendor-neutral open-source FPGA place-and-route tool.
- **[verilator/verilator](https://github.com/verilator/verilator)** ![Stars](https://img.shields.io/github/stars/verilator/verilator?style=flat-square&label=Stars)
  - `SystemVerilog` `Fast Sim` `Lint` | High-speed open-source simulator and linter compiling Verilog/SystemVerilog into C++/SystemC.
- **[steveicarus/iverilog](https://github.com/steveicarus/iverilog)** ![Stars](https://img.shields.io/github/stars/steveicarus/iverilog?style=flat-square&label=Stars)
  - `Verilog` `Simulation` `IEEE 1364` | Lightweight open-source Verilog simulator ideal for fast RTL unit checks.
- **[cocotb/cocotb](https://github.com/cocotb/cocotb)** ![Stars](https://img.shields.io/github/stars/cocotb/cocotb?style=flat-square&label=Stars)
  - `Python TB` `RTL Verification` | Coroutine-based Python verification framework for RTL simulations and CI integration.
- **[amaranth-lang/amaranth](https://github.com/amaranth-lang/amaranth)** ![Stars](https://img.shields.io/github/stars/amaranth-lang/amaranth?style=flat-square&label=Stars)
  - `Python HDL` `Modern RTL` | Modern Python-based hardware definition language and toolchain (formerly nMigen).

### AI & Automated Chip Design (Analog Sizing/Layout & Digital RTL/PPA)

- **[laiyao1/AnalogCoder](https://github.com/laiyao1/AnalogCoder)** ![Stars](https://img.shields.io/github/stars/laiyao1/AnalogCoder?style=flat-square&label=Stars)
  - `AAAI 2025` `LLM` `Analog Design` | Training-free LLM agent framework automating analog circuit design via Python code generation and simulation feedback loops.
- **[ksettaluri6/AutoCkt](https://github.com/ksettaluri6/AutoCkt)** ![Stars](https://img.shields.io/github/stars/ksettaluri6/AutoCkt?style=flat-square&label=Stars)
  - `RL` `Analog Sizing` `Ngspice` | Deep reinforcement learning framework optimizing analog transistor sizing against target specifications.
- **[ALIGN-analoglayout/ALIGN-public](https://github.com/ALIGN-analoglayout/ALIGN-public)** ![Stars](https://img.shields.io/github/stars/ALIGN-analoglayout/ALIGN-public?style=flat-square&label=Stars)
  - `DARPA IDEA` `Analog Layout` `GDSII` | Translates analog SPICE netlists into physical GDSII layouts with hierarchical block assembly and routing.
- **[magical-eda/MAGICAL](https://github.com/magical-eda/MAGICAL)** ![Stars](https://img.shields.io/github/stars/magical-eda/MAGICAL?style=flat-square&label=Stars)
  - `Analog Layout` `Automation` | Fully automated analog IC layout framework integrating constraint generation, placement, and routing.
- **[efabless/cace](https://github.com/efabless/cace)** ![Stars](https://img.shields.io/github/stars/efabless/cace?style=flat-square&label=Stars)
  - `Characterization` `PVT/MC` `AMS` | Open-source Circuit Automatic Characterization Engine for analog/mixed-signal PVT, Monte Carlo, and mismatch checks.
- **[The-OpenROAD-Project/OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts)** ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenROAD-flow-scripts?style=flat-square&label=Stars)
  - `RTL-to-GDSII` `AutoTuner` `PPA` | Official OpenROAD RTL-to-GDSII scripts bundling AutoTuner (Ray/Optuna/Bayesian optimization) for automated PPA tuning.
- **[The-OpenROAD-Project/ORAssistant](https://github.com/The-OpenROAD-Project/ORAssistant)** ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/ORAssistant?style=flat-square&label=Stars)
  - `LLM Assistant` `OpenROAD` | Open-source LLM chatbot assistant tailored for OpenROAD physical design workflows.
- **[wuhy68/ChatEDA](https://github.com/wuhy68/ChatEDA)** ![Stars](https://img.shields.io/github/stars/wuhy68/ChatEDA?style=flat-square&label=Stars)
  - `Multi-Agent` `LLM` `RTL-to-GDSII` | Autonomous LLM multi-agent framework orchestrating RTL-to-GDSII EDA toolchains via task decomposition.
- **[NVlabs/verilog-eval](https://github.com/NVlabs/verilog-eval)** ![Stars](https://img.shields.io/github/stars/NVlabs/verilog-eval?style=flat-square&label=Stars)
  - `NVIDIA` `Benchmark` `Verilog` | Official NVIDIA evaluation harness and benchmark dataset for LLM-based Verilog code generation.
- **[hkust-zhiyao/RTLLM](https://github.com/hkust-zhiyao/RTLLM)** ![Stars](https://img.shields.io/github/stars/hkust-zhiyao/RTLLM?style=flat-square&label=Stars)
  - `HKUST` `Benchmark` `RTL` | Open-source benchmark for evaluating natural-language-to-RTL design generation.
- **[panhaiqi/awesome-llm-for-rtl-generation](https://github.com/panhaiqi/awesome-llm-for-rtl-generation)** ![Stars](https://img.shields.io/github/stars/panhaiqi/awesome-llm-for-rtl-generation?style=flat-square&label=Stars)
  - `Meta-List` `LLM4RTL` | Curated directory tracking papers, fine-tuned models, and open-source projects on LLM-based RTL generation.

---

## 5. System Hardware, Drives, Energy Storage & Vendor SDKs

### Open-Source SMPS, Bench PSUs & USB PD

- **[eez-open/modular-psu](https://github.com/eez-open/modular-psu)** ![Stars](https://img.shields.io/github/stars/eez-open/modular-psu?style=flat-square&label=Stars)
  - `Bench PSU` `Modular` `T&M` | Well-known open-source modular programmable bench power supply and test & measurement platform.
- **[Staok/PowerBar](https://github.com/Staok/PowerBar)** ![Stars](https://img.shields.io/github/stars/Staok/PowerBar?style=flat-square&label=Stars)
  - `SMPS` `Chinese Community` `Simulations` | Popular open-source multi-output adjustable high-power SMPS with Multisim models, dual-loop control simulation, and schematics.
- **[zeruns/Synchronous-Rectification-Buck-Boost-Digital-Power-Supply-Based-on-STM32](https://github.com/zeruns/Synchronous-Rectification-Buck-Boost-Digital-Power-Supply-Based-on-STM32)** ![Stars](https://img.shields.io/github/stars/zeruns/Synchronous-Rectification-Buck-Boost-Digital-Power-Supply-Based-on-STM32?style=flat-square&label=Stars)
  - `450W` `STM32G4` `Sync Buck-Boost` | 450W synchronous rectification buck-boost digital power supply with PID control, OLED UI, and VOFA+ tuning.
- **[Aleksei327/STM32G474-Power-Charger](https://github.com/Aleksei327/STM32G474-Power-Charger)** ![Stars](https://img.shields.io/github/stars/Aleksei327/STM32G474-Power-Charger?style=flat-square&label=Stars)
  - `KiCad` `STM32G474` `Sync Buck` | Programmable high-current synchronous buck power supply and charger with KiCad hardware and STM32CubeIDE firmware.
- **[LeoDJ/USB-C_PD_PSU](https://github.com/LeoDJ/USB-C_PD_PSU)** ![Stars](https://img.shields.io/github/stars/LeoDJ/USB-C_PD_PSU?style=flat-square&label=Stars)
  - `240W` `USB PD EPR` `Bidirectional` | Bidirectional buck-boost DC-DC converter targeting 240W USB PD EPR (48V/5A) across 5–60V.
- **[Tim4769/usb-c-pd31-epr-charger](https://github.com/Tim4769/usb-c-pd31-epr-charger)** ![Stars](https://img.shields.io/github/stars/Tim4769/usb-c-pd31-epr-charger?style=flat-square&label=Stars)
  - `KiCad` `240W` `PD 3.1 EPR` `FW+Validation` | Open-source KiCad hardware, firmware, and validation docs for a bidirectional 240W USB-C PD 3.1 EPR charger.
- **[STM32-Hotspot/CKB-STM32-USBPD-Source-Baremetal](https://github.com/STM32-Hotspot/CKB-STM32-USBPD-Source-Baremetal)** ![Stars](https://img.shields.io/github/stars/STM32-Hotspot/CKB-STM32-USBPD-Source-Baremetal?style=flat-square&label=Stars)
  - `STM32` `USB PD Source` `Bare-Metal` | Bare-metal USB Power Delivery Source implementation and application guide for STM32.

### Motor Drives & E-Mobility

- **[simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC)** ![Stars](https://img.shields.io/github/stars/simplefoc/Arduino-FOC?style=flat-square&label=Stars)
  - `Beginner-Friendly` `BLDC/Stepper` `Cross-Platform` | Cross-platform Field Oriented Control library supporting Arduino, STM32, ESP32, and Teensy ecosystems.
- **[vedderb/bldc](https://github.com/vedderb/bldc)** ![Stars](https://img.shields.io/github/stars/vedderb/bldc?style=flat-square&label=Stars)
  - `VESC` `High-Performance` `BLDC/PMSM` | Open-source VESC motor controller firmware widely used in e-mobility and robotics, paired with VESC Tool.
- **[odriverobotics/ODrive](https://github.com/odriverobotics/ODrive)** ![Stars](https://img.shields.io/github/stars/odriverobotics/ODrive?style=flat-square&label=Stars)
  - `Servo` `STM32` `Precision` | High-precision open-source brushless servo drive firmware for robotics and CNC applications.
- **[jsphuebner/stm32-sine](https://github.com/jsphuebner/stm32-sine)** ![Stars](https://img.shields.io/github/stars/jsphuebner/stm32-sine?style=flat-square&label=Stars)
  - `EV Inverters` `OpenInverter` `STM32` | Core firmware of the OpenInverter project for controlling 3-phase electric motors and repurposed automotive EV inverters.
- **[Eomys/pyleecan](https://github.com/Eomys/pyleecan)** ![Stars](https://img.shields.io/github/stars/Eomys/pyleecan?style=flat-square&label=Stars)
  - `Python` `Multiphysics` `Machine Design` | Open-source electrical machine design framework coupling Python with FEMM/Elmer/Gmsh for loss and multiphysics analysis.
- **[mathworks/FOC-of-PMSM](https://github.com/mathworks/FOC-of-PMSM)** ![Stars](https://img.shields.io/github/stars/mathworks/FOC-of-PMSM?style=flat-square&label=Stars)
  - `MBD` `Simulink` `C2000/STM32` | Production-intent Simulink models and embedded code generation templates for PMSM FOC.

### Renewables, Energy Storage & BMS

- **[foxBMS/foxbms-2](https://github.com/foxBMS/foxbms-2)** ![Stars](https://img.shields.io/github/stars/foxBMS/foxbms-2?style=flat-square&label=Stars)
  - `BMS` `HV Battery` `FreeRTOS` | Modular open-source BMS hardware and software development platform created by Fraunhofer IISB.
- **[LibreSolar/charge-controller-firmware](https://github.com/LibreSolar/charge-controller-firmware)** ![Stars](https://img.shields.io/github/stars/LibreSolar/charge-controller-firmware?style=flat-square&label=Stars)
  - `MPPT` `PWM` `DC Microgrid` | Open-source solar charge controller firmware with ThingSet protocol support.
- **[LibreSolar/bms-firmware](https://github.com/LibreSolar/bms-firmware)** ![Stars](https://img.shields.io/github/stars/LibreSolar/bms-firmware?style=flat-square&label=Stars)
  - `BMS` `bq769x0/bq769x2` | Open-source BMS firmware tailored for modular lithium battery packs.
- **[owntech](https://github.com/owntech)**
  - `Modular Converters` `Microgrid` `Research` | Stackable modular open-source power converter hardware and software ecosystem for smart microgrids.

### Vendor SDKs & Reference Designs: Texas Instruments (TI)

- **[TexasInstruments/c2000ware-core-sdk](https://github.com/TexasInstruments/c2000ware-core-sdk)** ![Stars](https://img.shields.io/github/stars/TexasInstruments/c2000ware-core-sdk?style=flat-square&label=Stars)
  - `TI Official` `C2000` `Core SDK` | Core software development components for TI C2000 real-time digital power and motor control MCUs.
- **[TexasInstruments/c2000ware-c2000-academy](https://github.com/TexasInstruments/c2000ware-c2000-academy)** ![Stars](https://img.shields.io/github/stars/TexasInstruments/c2000ware-c2000-academy?style=flat-square&label=Stars)
  - `TI Official` `C2000` `Academy` | Official interactive lab exercises and training modules for C2000 real-time controllers.
- **[TexasInstruments/c2000ware-FreeRTOS](https://github.com/TexasInstruments/c2000ware-FreeRTOS)** ![Stars](https://img.shields.io/github/stars/TexasInstruments/c2000ware-FreeRTOS?style=flat-square&label=Stars)
  - `TI Official` `C2000` `FreeRTOS` | FreeRTOS kernel source, C2000 ports, and reference demo projects.
- **[TexasInstruments/C2000-IDEA](https://github.com/TexasInstruments/C2000-IDEA)** ![Stars](https://img.shields.io/github/stars/TexasInstruments/C2000-IDEA?style=flat-square&label=Stars)
  - `TI Official` `AI-Assisted` `VS Code/CCS` | Official C2000 IDE Assist extension offering AI-assisted device migration helpers and manual snippets.
- **[TexasInstruments/motor-control-sdk](https://github.com/TexasInstruments/motor-control-sdk)** ![Stars](https://img.shields.io/github/stars/TexasInstruments/motor-control-sdk?style=flat-square&label=Stars)
  - `TI Official` `Motor Control` `PRU-ICSS` | Real-time motor control libraries and sensing firmware for TI AM243x / AM263Px / AM261x devices.

### Vendor SDKs & Reference Designs: STMicroelectronics (ST)

- **[STMicroelectronics/STM32CubeG4](https://github.com/STMicroelectronics/STM32CubeG4)** ![Stars](https://img.shields.io/github/stars/STMicroelectronics/STM32CubeG4?style=flat-square&label=Stars)
  - `ST Official` `STM32G4` `HRTIM` `B-G474E-DPOW1` | Complete STM32G4 firmware package featuring HRTIM synchronous buck/buck-boost and cycle-by-cycle current control examples for `B-G474E-DPOW1`.
- **[STMicroelectronics/STM32CubeF3](https://github.com/STMicroelectronics/STM32CubeF3)** ![Stars](https://img.shields.io/github/stars/STMicroelectronics/STM32CubeF3?style=flat-square&label=Stars)
  - `ST Official` `STM32F334` `HRTIM` | Complete STM32F3 firmware package covering the classic F334 HRTIM digital power series.
- **[STMicroelectronics/stm32-mw-usbpd-core](https://github.com/STMicroelectronics/stm32-mw-usbpd-core)** ![Stars](https://img.shields.io/github/stars/STMicroelectronics/stm32-mw-usbpd-core?style=flat-square&label=Stars)
  - `ST Official` `USB PD` `Stack` | Modular official STM32 USB Power Delivery core protocol stack.
- **[STMicroelectronics/stm32-mw-usbpd-device-g4](https://github.com/STMicroelectronics/stm32-mw-usbpd-device-g4)** ![Stars](https://img.shields.io/github/stars/STMicroelectronics/stm32-mw-usbpd-device-g4?style=flat-square&label=Stars)
  - `ST Official` `USB PD` `STM32G4` | Device-specific USB-PD middleware and PHY wrapper for STM32G4.

### Vendor SDKs & Reference Designs: Infineon

- **[Infineon/mtb-example-ce243361-ref_mtr_48v30a_psc3_gan](https://github.com/Infineon/mtb-example-ce243361-ref_mtr_48v30a_psc3_gan)** ![Stars](https://img.shields.io/github/stars/Infineon/mtb-example-ce243361-ref_mtr_48v30a_psc3_gan?style=flat-square&label=Stars)
  - `Infineon Official` `GaN` `48V/30A` `PSoC Control` | 48V/30A motor control reference design pairing GaN power stages with PSoC Control MCUs.
- **[Infineon/mtb-example-ce240243-foc-3-shunt](https://github.com/Infineon/mtb-example-ce240243-foc-3-shunt)** ![Stars](https://img.shields.io/github/stars/Infineon/mtb-example-ce240243-foc-3-shunt?style=flat-square&label=Stars)
  - `Infineon Official` `3-Shunt FOC` `PSoC Control` | Official 3-shunt PMSM Field-Oriented Control example on PSoC Control MCUs.
- **[Infineon/mtb-example-ce241001-pmsm-foc-sl](https://github.com/Infineon/mtb-example-ce241001-pmsm-foc-sl)** ![Stars](https://img.shields.io/github/stars/Infineon/mtb-example-ce241001-pmsm-foc-sl?style=flat-square&label=Stars)
  - `Infineon Official` `XMC4400` `Sensorless FOC` | Sensorless PMSM FOC example for XMC MCUs using ModusToolbox.
- **[Infineon/mtb-example-xmc48-pmsm-foc-sl](https://github.com/Infineon/mtb-example-xmc48-pmsm-foc-sl)** ![Stars](https://img.shields.io/github/stars/Infineon/mtb-example-xmc48-pmsm-foc-sl?style=flat-square&label=Stars)
  - `Infineon Official` `XMC4800` `Sensorless FOC` | Sensorless PMSM FOC application guide and code for XMC4000/XMC4800.

### Vendor SDKs & Reference Designs: Analog Devices (ADI)

- **[analogdevicesinc/Linduino](https://github.com/analogdevicesinc/Linduino)** ![Stars](https://img.shields.io/github/stars/analogdevicesinc/Linduino?style=flat-square&label=Stars)
  - `ADI Official` `LTSketchbook` `Eval Firmware` | Arduino-compatible firmware and driver library for Analog Devices power management, BMS, and converter evaluation boards.

### Vendor SDKs & Reference Designs: Microchip

- **[microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc](https://github.com/microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc)** ![Stars](https://img.shields.io/github/stars/microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc?style=flat-square&label=Stars)
  - `Microchip Official` `1.5kW` `PFC+FOC` `dsPIC` | Official 230VAC/1.5kW reference design combining digital PFC and sensorless PMSM FOC.

---

## 6. Lab Testing, Instrument Automation & Debug

### VISA / SCPI Control & ATE Frameworks

> Looking for **AI / MCP** servers controlling scopes or bench PSUs? See [MCP Servers & Part Sourcing Tools (EDA / Sim / Parts / Lab)](#mcp-servers--part-sourcing-tools-eda--sim--parts--lab).

- **[pyvisa/pyvisa](https://github.com/pyvisa/pyvisa)** ![Stars](https://img.shields.io/github/stars/pyvisa/pyvisa?style=flat-square&label=Stars)
  - `Python` `VISA` `GPIB/USB/LAN/Serial` | De facto standard Python binding to VISA for controlling power supplies, electronic loads, scopes, and DMMs.
- **[pyvisa/pyvisa-py](https://github.com/pyvisa/pyvisa-py)** ![Stars](https://img.shields.io/github/stars/pyvisa/pyvisa-py?style=flat-square&label=Stars)
  - `Pure Python` `No NI-VISA` | Pure-Python backend for PyVISA eliminating the need to install proprietary NI-VISA runtimes.
- **[pymeasure/pymeasure](https://github.com/pymeasure/pymeasure)** ![Stars](https://img.shields.io/github/stars/pymeasure/pymeasure?style=flat-square&label=Stars)
  - `Automation` `DAQ` `Live Plot` | Scientific measurement library with extensive instrument drivers, experiment automation, and live plotting.
- **[google/openhtf](https://github.com/google/openhtf)** ![Stars](https://img.shields.io/github/stars/google/openhtf?style=flat-square&label=Stars)
  - `Google` `Production ATE` | Open-source hardware testing framework built by Google for structured board and power-supply test automation.
- **[tektronix/tm_devices](https://github.com/tektronix/tm_devices)** ![Stars](https://img.shields.io/github/stars/tektronix/tm_devices?style=flat-square&label=Stars)
  - `Tektronix Official` `PyVISA` | Official Tektronix Python package providing typed control over oscilloscopes, SMUs, and power instruments.
- **[microsoft/Qcodes](https://github.com/microsoft/Qcodes)** ![Stars](https://img.shields.io/github/stars/microsoft/Qcodes?style=flat-square&label=Stars)
  - `DAQ` `Driver Ecosystem` | Modular Python data acquisition and instrument control framework with a rich driver catalog.
- **[python-ivi/python-vxi11](https://github.com/python-ivi/python-vxi11)** ![Stars](https://img.shields.io/github/stars/python-ivi/python-vxi11?style=flat-square&label=Stars)
  - `VXI-11` `Ethernet` `Pure Python` | Pure-Python VXI-11 driver for LAN-connected bench instruments without installing VISA.
- **[python-ivi/python-ivi](https://github.com/python-ivi/python-ivi)** ![Stars](https://img.shields.io/github/stars/python-ivi/python-ivi?style=flat-square&label=Stars)
  - `IVI Standard` | Python implementation of the Interchangeable Virtual Instruments specification for vendor-agnostic control.
- **[little-did-I-know/SCPI-Instrument-Control](https://github.com/little-did-I-know/SCPI-Instrument-Control)** ![Stars](https://img.shields.io/github/stars/little-did-I-know/SCPI-Instrument-Control?style=flat-square&label=Stars)
  - `SCPI` `Reports` `Mocking` | Universal Python SCPI framework featuring LAN/USB/GPIB/serial control, automated reports, web/GUI gateway, and simulation mocks.
- **[eelab-dev/pyscpi](https://github.com/eelab-dev/pyscpi)** ![Stars](https://img.shields.io/github/stars/eelab-dev/pyscpi?style=flat-square&label=Stars)
  - `Lightweight` `Keysight` `USBTMC/TCP` | Lightweight Python library for SCPI communication over PyVISA, USBTMC, or raw TCP/IP sockets.

### Instrument-Side SCPI Parsers & Bench PSU Tools

- **[j123b567/scpi-parser](https://github.com/j123b567/scpi-parser)** ![Stars](https://img.shields.io/github/stars/j123b567/scpi-parser?style=flat-square&label=Stars)
  - `C Library` `IEEE 488.2` `SCPI-99` | Canonical open-source C parser (`libscpi`) for embedded instrument firmware in DIY power supplies and loads.
- **[Vrekrer/Vrekrer_scpi_parser](https://github.com/Vrekrer/Vrekrer_scpi_parser)** ![Stars](https://img.shields.io/github/stars/Vrekrer/Vrekrer_scpi_parser?style=flat-square&label=Stars)
  - `Arduino/MCU` `Lightweight` | Simple SCPI command parser tailored for Arduino and lightweight MCU-based lab instruments.
- **[Baldanos/rd6006](https://github.com/Baldanos/rd6006)** ![Stars](https://img.shields.io/github/stars/Baldanos/rd6006?style=flat-square&label=Stars)
  - `Riden RD6006` `Modbus` `Python` | Python module controlling Riden RD6006 programmable power supplies over USB/serial Modbus.
- **[attie/koradctl](https://github.com/attie/koradctl)** ![Stars](https://img.shields.io/github/stars/attie/koradctl?style=flat-square&label=Stars)
  - `Korad` `CLI/Python` | Python library and CLI tool for automating Korad KA-series (and rebadged Tenma) programmable DC power supplies.

### Oscilloscopes, Logic Analyzers & Open Test Hardware

- **[sigrokproject/pulseview](https://github.com/sigrokproject/pulseview)** ![Stars](https://img.shields.io/github/stars/sigrokproject/pulseview?style=flat-square&label=Stars)
  - `GUI` `Logic Analyzer` `Decoders` | Cross-platform Qt GUI for sigrok supporting logic analyzers, oscilloscopes, and SPI/I2C/UART/PMBus protocol decoding.
- **[sigrokproject/libsigrok](https://github.com/sigrokproject/libsigrok)** ![Stars](https://img.shields.io/github/stars/sigrokproject/libsigrok?style=flat-square&label=Stars)
  - `C Library` `Drivers` `sigrok` | Core hardware communication and acquisition driver library of the sigrok suite.
- **[sigrokproject/libsigrokdecode](https://github.com/sigrokproject/libsigrokdecode)** ![Stars](https://img.shields.io/github/stars/sigrokproject/libsigrokdecode?style=flat-square&label=Stars)
  - `Protocol Decoders` `Python` `sigrok` | Shared library housing protocol decoders for buses and power-management interfaces.
- **[sigrokproject/sigrok-cli](https://github.com/sigrokproject/sigrok-cli)** ![Stars](https://img.shields.io/github/stars/sigrokproject/sigrok-cli?style=flat-square&label=Stars)
  - `CLI` `Scripting` `sigrok` | Command-line acquisition frontend for scripting and automated test pipelines.
- **[ngscopeclient/scopehal-apps](https://github.com/ngscopeclient/scopehal-apps)** ![Stars](https://img.shields.io/github/stars/ngscopeclient/scopehal-apps?style=flat-square&label=Stars)
  - `Vulkan GPU` `Remote Scope` `Analysis` | High-performance GPU-accelerated remote oscilloscope and protocol analysis client (`ngscopeclient`).
- **[ngscopeclient/scopehal](https://github.com/ngscopeclient/scopehal)** ![Stars](https://img.shields.io/github/stars/ngscopeclient/scopehal?style=flat-square&label=Stars)
  - `C++` `HAL` `libscopehal` | Instrument abstraction and driver library powering `ngscopeclient` across oscilloscopes and logic analyzers.
- **[analogdevicesinc/scopy](https://github.com/analogdevicesinc/scopy)** ![Stars](https://img.shields.io/github/stars/analogdevicesinc/scopy?style=flat-square&label=Stars)
  - `ADI Official` `Scope/Network Analyzer` `ADALM2000` | Cross-platform software oscilloscope, spectrum analyzer, network analyzer (great for Bode plots), and logic/pattern generator.
- **[EEVengers/ThunderScope](https://github.com/EEVengers/ThunderScope)** ![Stars](https://img.shields.io/github/stars/EEVengers/ThunderScope?style=flat-square&label=Stars)
  - `Open Scope Hardware` `1 GS/s` `PCIe/USB4` | Open-source 1 GS/s PC-connected oscilloscope hardware schematics, PCB, gateware, and software ecosystem.
- **[GlasgowEmbedded/glasgow](https://github.com/GlasgowEmbedded/glasgow)** ![Stars](https://img.shields.io/github/stars/GlasgowEmbedded/glasgow?style=flat-square&label=Stars)
  - `FPGA Multitool` `Logic Analyzer` | FPGA-powered open-source digital interface multitool and logic analyzer for hardware debugging.

---

## 7. Learning Resources, Meta-Lists & Contributing

### Study Notes & Meta-Lists

- **[Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware](https://github.com/Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware)** ![Stars](https://img.shields.io/github/stars/Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware?style=flat-square&label=Stars)
  - `Chinese Notes` `Erickson` | Study notes on power conversion following *Fundamentals of Power Electronics* (Erickson).
- **[upb-lea/awesome-open-source-power-electronics](https://github.com/upb-lea/awesome-open-source-power-electronics)** ![Stars](https://img.shields.io/github/stars/upb-lea/awesome-open-source-power-electronics?style=flat-square&label=Stars)
  - `Meta-List` `Academia/Tools` | Widely recognized open-source power electronics tool list maintained by Paderborn University (LEA).
- **[GaetanoLongo/PowerElectronics](https://github.com/GaetanoLongo/PowerElectronics)** ![Stars](https://img.shields.io/github/stars/GaetanoLongo/PowerElectronics?style=flat-square&label=Stars)
  - `Meta-List` `SMPS/SPICE/Magnetics` | Curated free power electronics resources covering SMPS, magnetics, EMC/EMI, Python scripts, and SPICE.
- **[mindar/awesome-pcb](https://github.com/mindar/awesome-pcb)** ![Stars](https://img.shields.io/github/stars/mindar/awesome-pcb?style=flat-square&label=Stars)
  - `Meta-List` `PCB/Components` | Curated PCB design resources including jellybean component references and power layout topologies.
- **[piyushbag/awesome-pcb-workflow](https://github.com/piyushbag/awesome-pcb-workflow)** ![Stars](https://img.shields.io/github/stars/piyushbag/awesome-pcb-workflow?style=flat-square&label=Stars)
  - `Meta-List` `EDA/DFM/CI` | Curated open-source tools spanning the end-to-end PCB workflow from AI-EDA and SPICE to DFM/CI.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request, or submit suggestions using the [Resource Submission Issue Template](.github/ISSUE_TEMPLATE/submit-resource.yml).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, this repository is waived under [CC0 1.0 Universal](LICENSE).

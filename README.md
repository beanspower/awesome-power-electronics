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

精选**泛电力电子**领域高质量开源项目，按 **「AI 赋能 → 建模仿真与控制 → EDA/PCB → 芯片 IC → 系统硬件与原厂 SDK → 实验测试与调试 → 学习与元合集」** 七大板块清晰分层组织，覆盖全链路工程落地与科研复现。

> **收录原则**：重质不重量、真实校验可访问、明确标注协议/工具链/完整度与核心标签，避免沦为“死链书签夹”。欢迎通过 Issue 或 PR 补充你验证过的优秀项目！

## 生态总览

```mermaid
flowchart TB
    subgraph AI["1. AI 赋能层 · AI × 电力电子与 AI4EDA (35)"]
        direction LR
        A1["AI 工作台<br/>OpenPE / PWR_SIM_YS"]
        A2["MCP 与器件选型<br/>KiCad / LTspice / SIMPLIS / OpenROAD / Lab / Parts"]
        A3["AI Skills 与评审<br/>Simulink / KiCad / JLCEDA / 原理图"]
        A4["Code-as-Hardware & AI科研<br/>atopile / tscircuit / PE-GPT / MagNet"]
    end

    subgraph ENG["核心工程设计层 · 建模 → 制板 → 芯片"]
        direction LR
        B1["2. 建模、仿真、物理与控制 (53)<br/>Pulsim / Ohmseek / LTspice / QSPICE / PLECS<br/>Simscape / 环路 / 磁件 / 损耗 / EM / MPC"]
        B2["3. EDA、PCB 与制造 (18)<br/>KiCad / LibrePCB / Freerouting<br/>KiBot / KiKit / PI-SI / 安规与清单"]
        B3["4. PMIC、模拟与数字 IC (28)<br/>SKY130 / IHP / xschem / OpenLane / Yosys<br/>AnalogCoder / ALIGN / AutoTuner / RTL-LLM"]
    end

    subgraph SYS["系统实现与实验验证层"]
        direction LR
        C1["5. 系统硬件、电驱、BMS 与原厂 SDK (32)<br/>EEZ / USB PD / STM32G4 / FOC / foxBMS<br/>TI C2000 / ST / Infineon / ADI / Microchip"]
        C2["6. 实验室测试、ATE 与调试 (23)<br/>PyVISA / SCPI / OpenHTF / tm_devices<br/>Sigrok / ngscopeclient / ThunderScope / Glasgow"]
    end

    subgraph BASE["7. 学习资源与元合集 (5)"]
        direction LR
        D1["Erickson 笔记 · upb-lea · PowerElectronics · awesome-pcb · awesome-pcb-workflow"]
    end

    AI ~~~ ENG ~~~ SYS ~~~ BASE
```

## 目录

- [一、AI 赋能：AI × 电力电子与 AI4EDA](#一ai-赋能ai--电力电子与-ai4eda) (35)
  - [AI 原生工作台与仿真平台](#ai-原生工作台与仿真平台)
  - [MCP 服务与器件选型工具（EDA / 仿真 / 器件库 / 仪器）](#mcp-服务与器件选型工具eda--仿真--器件库--仪器)
  - [AI Skills、设计评审与工作流](#ai-skills设计评审与工作流)
  - [代码即硬件（Code-as-Hardware）](#代码即硬件code-as-hardware)
  - [PINN / PANN、LLM 基准与磁学数据集](#pinn--pannllm-基准与磁学数据集)
- [二、建模、仿真、物理场与控制理论](#二建模仿真物理场与控制理论) (53)
  - [通用开源仿真器与自动化脚本](#通用开源仿真器与自动化脚本)
  - [LTspice 电源模型库](#ltspice-电源模型库)
  - [QSPICE 电源模型库](#qspice-电源模型库)
  - [PLECS 电源模型库](#plecs-电源模型库)
  - [Simulink / Simscape 电源模型库](#simulink--simscape-电源模型库)
  - [环路补偿与电源计算器](#环路补偿与电源计算器)
  - [磁性元件优化、损耗计算与标准](#磁性元件优化损耗计算与标准)
  - [功率半导体损耗与热设计](#功率半导体损耗与热设计)
  - [电磁场、寄生参数与多物理场（EM / EMI / 热）](#电磁场寄生参数与多物理场em--emi--热)
  - [电池物理建模与电网/储能仿真](#电池物理建模与电网储能仿真)
  - [自动控制理论与现代控制算法](#自动控制理论与现代控制算法)
- [三、EDA、PCB 设计与制造](#三edapcb-设计与制造) (18)
  - [核心开源 EDA 套件](#核心开源-eda-套件)
  - [KiCad / 立创EDA 自动化、布线、打板与可视化](#kicad--立创eda-自动化布线打板与可视化)
  - [安规间距、载流、电源完整性（PI/SI）与评审清单](#安规间距载流电源完整性pisi与评审清单)
- [四、芯片级设计：PMIC、模拟与数字 IC](#四芯片级设计pmic模拟与数字-ic) (28)
  - [开源 IC 工具链与 PDK](#开源-ic-工具链与-pdk)
  - [PMIC 与模拟电路 IP（LDO / 带隙基准）](#pmic-与模拟电路-ipldo--带隙基准)
  - [数字电路、RTL 与 FPGA 工具链](#数字电路rtl-与-fpga-工具链)
  - [AI 与自动化芯片设计（模拟 Sizing/版图 & 数字 RTL/PPA）](#ai-与自动化芯片设计模拟-sizing版图--数字-rtlppa)
- [五、系统级开源硬件、电驱、储能与原厂 SDK](#五系统级开源硬件电驱储能与原厂-sdk) (32)
  - [开源开关电源、实验室电源与 USB PD](#开源开关电源实验室电源与-usb-pd)
  - [电机驱动与电驱生态](#电机驱动与电驱生态)
  - [新能源、储能与 BMS](#新能源储能与-bms)
  - [原厂官方 SDK 与参考设计：Texas Instruments (TI)](#原厂官方-sdk-与参考设计texas-instruments-ti)
  - [原厂官方 SDK 与参考设计：STMicroelectronics (ST)](#原厂官方-sdk-与参考设计stmicroelectronics-st)
  - [原厂官方 SDK 与参考设计：Infineon](#原厂官方-sdk-与参考设计infineon)
  - [原厂官方 SDK 与参考设计：Analog Devices (ADI)](#原厂官方-sdk-与参考设计analog-devices-adi)
  - [原厂官方 SDK 与参考设计：Microchip](#原厂官方-sdk-与参考设计microchip)
- [六、实验室测试、仪器自动化与调试](#六实验室测试仪器自动化与调试) (23)
  - [VISA / SCPI 控制与 ATE 测试框架](#visa--scpi-控制与-ate-测试框架)
  - [仪器端 SCPI 解析与常用电源上位机](#仪器端-scpi-解析与常用电源上位机)
  - [示波器、逻辑分析仪与开源测试硬件](#示波器逻辑分析仪与开源测试硬件)
- [七、学习资源、元合集与贡献指南](#七学习资源元合集与贡献指南) (5)
  - [学习笔记与元合集](#学习笔记与元合集)

---

## 一、AI 赋能：AI × 电力电子与 AI4EDA

### AI 原生工作台与仿真平台

- **[Open-Power-Electronics/OpenPE](https://github.com/Open-Power-Electronics/OpenPE)** ![Stars](https://img.shields.io/github/stars/Open-Power-Electronics/OpenPE?style=flat-square&label=Stars)
  - `AI原生工作台` `KiCad` `ngspice` `Pulsim` | 面向电力电子工程师的 AI 原生桌面工作台，围绕 KiCad 工程构建，内置 `ngspice` 瞬态仿真与 `Pulsim` 采样控制环路仿真，支持主流 AI Agent 协同设计。
- **[yangshuai2022-star/PWR_SIM_YS](https://github.com/yangshuai2022-star/PWR_SIM_YS)** ![Stars](https://img.shields.io/github/stars/yangshuai2022-star/PWR_SIM_YS?style=flat-square&label=Stars)
  - `AI原生平台` `变步长仿真` `Virtual FRA` `MCP` `Open-Core非商用免费` | AI 原生电力电子开发验证平台，含 DSP 外设层、Scope/Bode UI、C 控制代码仿真、AI Agent `mcp/` 与 15 个 TI 参考案例（非商用免费，商用需授权）。

### MCP 服务与器件选型工具（EDA / 仿真 / 器件库 / 仪器）

> 统一索引面向 KiCad、LTspice/Ngspice、SIMPLIS/SIMetrix、器件选型/Datasheet 解析与真实实验室仪器的 MCP 服务及 Agent 工具。

- **[mixelpixx/KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server)** ![Stars](https://img.shields.io/github/stars/mixelpixx/KiCAD-MCP-Server?style=flat-square&label=Stars)
  - `MCP` `KiCad` `端到端自动化` | 高星 KiCad MCP Server，让 AI 助手直接参与原理图设计、符号/封装生成、布线、ERC/DRC 校验与生产文件输出。
- **[Seeed-Studio/kicad-mcp-server](https://github.com/Seeed-Studio/kicad-mcp-server)** ![Stars](https://img.shields.io/github/stars/Seeed-Studio/kicad-mcp-server?style=flat-square&label=Stars)
  - `MCP` `Seeed官方` `KiCad` | 矽递科技官方推出的 KiCad MCP Server，支持原理图/PCB 分析、引脚级网表追踪与无头设计检查。
- **[oaslananka/kicad-mcp-pro](https://github.com/oaslananka/kicad-mcp-pro)** ![Stars](https://img.shields.io/github/stars/oaslananka/kicad-mcp-pro?style=flat-square&label=Stars)
  - `MCP` `DFM/ERC/DRC` `BOM分析` | 面向 Claude Code / Codex 等助手的增强型 KiCad MCP 与技能集，支持 DFM/ERC/DRC 校验与人工确认门控流程。
- **[paul356/KiCad-AI-Assistant](https://github.com/paul356/KiCad-AI-Assistant)** ![Stars](https://img.shields.io/github/stars/paul356/KiCad-AI-Assistant?style=flat-square&label=Stars)
  - `KiCad插件` `内置MCP` `对话式EDA` | 原生 KiCad Action Plugin，在界面内嵌入 LLM 对话面板并内置 MCP 服务，直接通过自然语言读取和编辑原理图与布局。
- **[circuit-synth/mcp-kicad-sch-api](https://github.com/circuit-synth/mcp-kicad-sch-api)** ![Stars](https://img.shields.io/github/stars/circuit-synth/mcp-kicad-sch-api?style=flat-square&label=Stars)
  - `MCP` `KiCad` `原理图API` | 基于 Model Context Protocol 的 KiCad 原理图操作服务，支持符号库检索、放置器件与自动连线。
- **[Cognitohazard/ltspice-mcp](https://github.com/Cognitohazard/ltspice-mcp)** ![Stars](https://img.shields.io/github/stars/Cognitohazard/ltspice-mcp?style=flat-square&label=Stars)
  - `MCP` `LTspice` `Ngspice` | 让 LLM 能够调用 LTspice 与 Ngspice 设计、仿真和分析 SPICE 电路的 MCP 服务器。
- **[dickzsh26/simplis-agent-bridge](https://github.com/dickzsh26/simplis-agent-bridge)** ![Stars](https://img.shields.io/github/stars/dickzsh26/simplis-agent-bridge?style=flat-square&label=Stars)
  - `MIT` `MCP` `SIMPLIS/SIMetrix` `闭环自整定` | 面向本地授权 SIMetrix/SIMPLIS（<= 9.1）的 30 工具 FastMCP Server 与 AI Agent 工具链，支持 POP/AC/TRAN、FRA 稳定性分析、蒙特卡洛扫参、确定性原理图生成与 `.sxcmp` 层次化组件构建。
- **[The-OpenROAD-Project/OpenROAD-MCP](https://github.com/The-OpenROAD-Project/OpenROAD-MCP)** ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenROAD-MCP?style=flat-square&label=Stars)
  - `MCP` `OpenROAD` `数字IC后端` | OpenROAD 官方生态 MCP Server，让 Claude / Cursor 等 AI 助手直接执行 OpenROAD 与 ORFS 命令并解析报告与版图图像。
- **[mp911de/siglent-scpi-mcp](https://github.com/mp911de/siglent-scpi-mcp)** ![Stars](https://img.shields.io/github/stars/mp911de/siglent-scpi-mcp?style=flat-square&label=Stars)
  - `MCP` `鼎阳Siglent` `SCPI/TCP` | 面向鼎阳（Siglent）示波器与可编程电源的 MCP Server，支持流式 HTTP 传输与可观测性。
- **[K-Dense-AI/lab-instrument-mcps](https://github.com/K-Dense-AI/lab-instrument-mcps)** ![Stars](https://img.shields.io/github/stars/K-Dense-AI/lab-instrument-mcps?style=flat-square&label=Stars)
  - `MCP` `安全门控` `审计日志` | 面向真实实验室仪器的 MCP 服务集合，内置安全参数边界、只读模式、审计日志与仿真模拟。
- **[armchairdeity/mcp-server-scpi](https://github.com/armchairdeity/mcp-server-scpi)** ![Stars](https://img.shields.io/github/stars/armchairdeity/mcp-server-scpi?style=flat-square&label=Stars)
  - `MCP` `SCPI/VISA` `目标级指令` | 让 AI Agent 以目标级指令安全操控示波器与实验室仪器的 SCPI/VISA MCP Server。
- **[Averyy/pcbparts-mcp](https://github.com/Averyy/pcbparts-mcp)** ![Stars](https://img.shields.io/github/stars/Averyy/pcbparts-mcp?style=flat-square&label=Stars)
  - `MCP` `器件选型` `JLCPCB/Mouser/DigiKey` | 让 AI 实时查询 JLCPCB、Mouser、DigiKey 65 万+在库器件的库存、价格、参数与引脚定义。
- **[JPMarhefka/Partuno](https://github.com/JPMarhefka/Partuno)** ![Stars](https://img.shields.io/github/stars/JPMarhefka/Partuno?style=flat-square&label=Stars)
  - `MCP` `BOM分析` `DigiKey/Mouser` | 本地优先的电子元器件调研与 BOM 选型比价 MCP Server，安全连接个人分销商 API 凭证。
- **[octoco-ltd/sheetsdata-mcp](https://github.com/octoco-ltd/sheetsdata-mcp)** ![Stars](https://img.shields.io/github/stars/octoco-ltd/sheetsdata-mcp?style=flat-square&label=Stars)
  - `MCP` `Datasheet` `额定值校验` | 为 AI Agent 提供器件 Datasheet 访问、原厂额定值 DRC 校验与多分销商物料检索能力。
- **[akiselev/datasheet-cli](https://github.com/akiselev/datasheet-cli)** ![Stars](https://img.shields.io/github/stars/akiselev/datasheet-cli?style=flat-square&label=Stars)
  - `Rust` `CLI` `Datasheet解析` | 自动从 Mouser/DigiKey 下载器件手册并用视觉/文本模型抽取引脚、封装与极限参数 JSON 供 Agent 使用。

### AI Skills、设计评审与工作流

> 面向 Claude Code / Codex 等 AI 编程助手的领域技能包（Skills）与工程门禁工作流，聚焦拓扑识别、仿真排错、原理图评审与 EDA 制造交付。

- **[aklofas/kicad-happy](https://github.com/aklofas/kicad-happy)** ![Stars](https://img.shields.io/github/stars/aklofas/kicad-happy?style=flat-square&label=Stars)
  - `Agent Skills` `Design Review` `EMC/SPICE/热` | 面向 KiCad 的 AI 编程助手技能集与自动设计审查流水线，将原理图/PCB 解析为结构化数据，并核对器件参数与 EMC/SPICE/热分析。
- **[npuzsy/simulink-power-electronics](https://github.com/npuzsy/simulink-power-electronics)** ![Stars](https://img.shields.io/github/stars/npuzsy/simulink-power-electronics?style=flat-square&label=Stars)
  - `Apache-2.0` `Codex Skill` `Simulink/Simscape` | 面向 Simulink / Simscape Electrical 的电力电子 Skill，涵盖拓扑识别、控制链路与波形调试、布局走线优化与可复查仿真验证。
- **[huanhyougo/matlab-power-electronics-skill](https://github.com/huanhyougo/matlab-power-electronics-skill)** ![Stars](https://img.shields.io/github/stars/huanhyougo/matlab-power-electronics-skill?style=flat-square&label=Stars)
  - `Simulink Skill` `49个模型` `MATLAB MCP` | Claude Code / Codex 电力电子仿真 Skill，附带 49 个模型（DC-DC/逆变/PFC/LLC/DAB/PMSM/MMC/SOC 等）。*注：仓库未声明显式 License，且包含 `.exe` 二进制文件，运行前请自行核验。*
- **[jackwang988/kicad-pcb-ai-workflow](https://github.com/jackwang988/kicad-pcb-ai-workflow)** ![Stars](https://img.shields.io/github/stars/jackwang988/kicad-pcb-ai-workflow?style=flat-square&label=Stars)
  - `MIT` `KiCad` `DFX/NPI门禁` `Freerouting` | 规则约束下的 KiCad AI 电子设计工作流，涵盖 GND 优先铺铜、Freerouting 保护、原生 ERC/DRC、制造交付与单板验收记录。
- **[jackwang988/jlceda-pcb-ai-workflow](https://github.com/jackwang988/jlceda-pcb-ai-workflow)** ![Stars](https://img.shields.io/github/stars/jackwang988/jlceda-pcb-ai-workflow?style=flat-square&label=Stars)
  - `MIT` `嘉立创EDA专业版` `G1–G5门禁` | 面向 LCEDA / EasyEDA Pro 的 AI 设计流程与制板规范门禁 Skill，覆盖原理图规格检查、制板规则核对与 Gerber/BOM/坐标导出（离线仅依赖 Python 标准库）。
- **[jackwang988/schematic-review-expert](https://github.com/jackwang988/schematic-review-expert)** ![Stars](https://img.shields.io/github/stars/jackwang988/schematic-review-expert?style=flat-square&label=Stars)
  - `MIT` `原理图评审` `Python标准库` | 六阶段原理图辅助评审 Skill，按“图纸 → 连线 → 手册 → 证据”输出含位号、页码、规则依据与待确认项的结构化报告。
- **[PINN-agent/PINN-trainer](https://github.com/PINN-agent/PINN-trainer)** ![Stars](https://img.shields.io/github/stars/PINN-agent/PINN-trainer?style=flat-square&label=Stars)
  - `PINN` `Agent` `RAG` | 探索使用 LLM + RAG 决策闭环自动配置与调优物理信息神经网络（PINN），应对损失不平衡与多尺度 PDE 求解问题。

### 代码即硬件（Code-as-Hardware）

> 纯文本代码描述电路天然适配 LLM 生成、审查、版本控制与自动化 CI 验证。

- **[atopile/atopile](https://github.com/atopile/atopile)** ![Stars](https://img.shields.io/github/stars/atopile/atopile?style=flat-square&label=Stars)
  - `DSL` `KiCad` `AI友好` | 使用声明式 `.ato` 代码定义模块、器件参数、容差与断言，支持参数化选型与约束求解，并对接 KiCad 进行 PCB 布局。
- **[tscircuit/tscircuit](https://github.com/tscircuit/tscircuit)** ![Stars](https://img.shields.io/github/stars/tscircuit/tscircuit?style=flat-square&label=Stars)
  - `TypeScript/React` `Circuit JSON` `AI友好` | 用 React/TypeScript 编写电路并编译为 Circuit JSON，可动态渲染原理图、PCB 与 3D 视图，非常适合编程 Agent 直接生成与验证。
- **[devbisme/skidl](https://github.com/devbisme/skidl)** ![Stars](https://img.shields.io/github/stars/devbisme/skidl?style=flat-square&label=Stars)
  - `Python` `KiCad` `代码画原理图` | 经典的 Python 硬件描述模块，通过代码组织器件与网络连接并导出网表至 KiCad。

### PINN / PANN、LLM 基准与磁学数据集

- **[IEEE-PELS/awesome-PELS-open-source-ai-tools](https://github.com/IEEE-PELS/awesome-PELS-open-source-ai-tools)** ![Stars](https://img.shields.io/github/stars/IEEE-PELS/awesome-PELS-open-source-ai-tools?style=flat-square&label=Stars)
  - `权威合集` `IEEE PELS` `ML/RL` | IEEE 电力电子学会维护的开源 AI 工具导航，汇集数据集（MagNet 等）、PE-GPT、深度强化学习 MPC 与参数辨识工具。
- **[XinzeLee/PE-GPT](https://github.com/XinzeLee/PE-GPT)** ![Stars](https://img.shields.io/github/stars/XinzeLee/PE-GPT?style=flat-square&label=Stars)
  - `IEEE TIE` `LLM` `电力电子设计` | IEEE TIE 论文《PE-GPT: a New Paradigm for Power Electronics Design》官方开源仓库，探索大模型驱动的电力电子设计新范式。
- **[tusharpathaknyu/PowerElecLLM](https://github.com/tusharpathaknyu/PowerElecLLM)** ![Stars](https://img.shields.io/github/stars/tusharpathaknyu/PowerElecLLM?style=flat-square&label=Stars)
  - `LLM基准` `SPICE验证` `LangGraph` | 面向电力电子电路设计的 LLM 评测框架，以 SPICE 仿真作为端到端真值，包含微调流水线与设计修复 Agent 工作流。
- **[XinzeLee/PANN](https://github.com/XinzeLee/PANN)** ![Stars](https://img.shields.io/github/stars/XinzeLee/PANN?style=flat-square&label=Stars)
  - `PANN` `建模教程` `迁移学习` | 物理信息人工神经网络（PANN）相关代码和教程，面向可解释、轻量化及跨域迁移的电力电子建模与设计。
- **[ms140429/PIML_Converter](https://github.com/ms140429/PIML_Converter)** ![Stars](https://img.shields.io/github/stars/ms140429/PIML_Converter?style=flat-square&label=Stars)
  - `PIML` `参数辨识` `DC-DC` | IEEE TPEL 论文《Parameter Estimation of Power Electronic Converters with Physics-informed Machine Learning》官方代码与数据。
- **[PrincetonUniversity/magnet](https://github.com/PrincetonUniversity/magnet)** ![Stars](https://img.shields.io/github/stars/PrincetonUniversity/magnet?style=flat-square&label=Stars)
  - `磁学数据集` `Core Loss` `ML` | 普林斯顿大学发起的大规模功率磁芯损耗实测数据集与机器学习建模研究平台。
- **[upb-lea/mag-net-hub](https://github.com/upb-lea/mag-net-hub)** ![Stars](https://img.shields.io/github/stars/upb-lea/mag-net-hub?style=flat-square&label=Stars)
  - `MagNet工具箱` `基准模型` | 帕德博恩大学（LEA）维护的 MagNet Toolkit，提供统一 API 与 IEEE PELS MagNet 挑战赛认证神经网络模型集合。
- **[moetomg/magnet-engine](https://github.com/moetomg/magnet-engine)** ![Stars](https://img.shields.io/github/stars/moetomg/magnet-engine?style=flat-square&label=Stars)
  - `磁学建模` `ML` | 面向功率磁芯损耗与材料特性预测的开源机器学习建模引擎。

---

## 二、建模、仿真、物理场与控制理论

### 通用开源仿真器与自动化脚本

- **[lgili/Pulsim](https://github.com/lgili/Pulsim)** ![Stars](https://img.shields.io/github/stars/lgili/Pulsim?style=flat-square&label=Stars)
  - `C++23` `Python` `高速开关仿真` | 专为开关电源与电力电子设计的分段线性状态空间仿真器，通过缓存开关组合状态矩阵避免传统 SPICE 反复全量 LU 分解。
- **[ohmseek/ohmseek](https://github.com/ohmseek/ohmseek)** ![Stars](https://img.shields.io/github/stars/ohmseek/ohmseek?style=flat-square&label=Stars)
  - `AGPL-3.0` `Rust` `C控制代码` `AI友好` | 快速开源电力电子仿真器：文本网表进、波形出，控制算法直接用 C 编写，天然适配 AI 批量调优与多工况仿真（另提供 [Gitee 镜像](https://gitee.com/ohmseek/ohmseek)）。
- **[GeckoCIRCUITS](https://github.com/GeckoCIRCUITS)**
  - `GPLv3` `电热控耦合` `交互式` | 专为电力电子优化的开源快速电路仿真器，集成了电路、热模型与控制系统仿真能力。
- **[ra3xdh/qucs_s](https://github.com/ra3xdh/qucs_s)** ![Stars](https://img.shields.io/github/stars/ra3xdh/qucs_s?style=flat-square&label=Stars)
  - `GUI前端` `Ngspice` `Xyce` | Qucs 分支项目，为 Ngspice / Xyce 等 SPICE 后端提供直观的跨平台 Qt 图形界面。
- **[Xyce/Xyce](https://github.com/Xyce/Xyce)** ![Stars](https://img.shields.io/github/stars/Xyce/Xyce?style=flat-square&label=Stars)
  - `并行SPICE` `Sandia国家实验室` | 面向超大规模电路的高性能并行开源 SPICE 仿真器。
- **[nunobrum/spicelib](https://github.com/nunobrum/spicelib)** ![Stars](https://img.shields.io/github/stars/nunobrum/spicelib?style=flat-square&label=Stars)
  - `Python` `LTspice/QSPICE/Ngspice/Xyce` | 强大的 Python SPICE 自动化工具链，支持批处理仿真、多核执行、`.raw` 波形解析与参数扫描。
- **[PySpice-org/PySpice](https://github.com/PySpice-org/PySpice)** ![Stars](https://img.shields.io/github/stars/PySpice-org/PySpice?style=flat-square&label=Stars)
  - `Python` `Ngspice` `Xyce` | 将 Python 与 Ngspice/Xyce 打通的面向对象接口，便于脚本化参数扫描、批处理仿真与 Matplotlib/NumPy 后处理。
- **[Leandro-Bertoluzzi/pyspice-power-electronics](https://github.com/Leandro-Bertoluzzi/pyspice-power-electronics)** ![Stars](https://img.shields.io/github/stars/Leandro-Bertoluzzi/pyspice-power-electronics?style=flat-square&label=Stars)
  - `示例脚本` `PySpice` `Docker` | 基于 PySpice、Ngspice 与 Matplotlib 的电力电子变换器仿真示例集。
- **[Aalto-Electric-Drives/motulator](https://github.com/Aalto-Electric-Drives/motulator)** ![Stars](https://img.shields.io/github/stars/Aalto-Electric-Drives/motulator?style=flat-square&label=Stars)
  - `Python` `电机驱动` `并网变流器` | 阿尔托大学开源的电机驱动与并网变流器 Python 仿真器，涵盖连续时间对象模型与离散控制算法。

### LTspice 电源模型库

- **[analogdevicesinc/ltspice-reference](https://github.com/analogdevicesinc/ltspice-reference)** ![Stars](https://img.shields.io/github/stars/analogdevicesinc/ltspice-reference?style=flat-square&label=Stars)
  - `ADI官方` `LTspice` `AI参考文档` | Analog Devices 官方维护的 LTspice 结构化 Markdown 文档、AI 参考指南与资源索引。
- **[kosokno/LTspicePowerSim](https://github.com/kosokno/LTspicePowerSim)** ![Stars](https://img.shields.io/github/stars/kosokno/LTspicePowerSim?style=flat-square&label=Stars)
  - `LTspice` `收敛优化` `多拓扑` | 类似 Simulink 的 LTspice 电力电子仿真环境与可复用模型库，含 Buck/Boost（峰值电流模式）、Flyback（CrCM）、LLC、PSFB、图腾柱 PFC 与充电器 `.asc` 工程。

### QSPICE 电源模型库

- **[QSpice-Circuits/Qspice-examples](https://github.com/QSpice-Circuits/Qspice-examples)** ![Stars](https://img.shields.io/github/stars/QSpice-Circuits/Qspice-examples?style=flat-square&label=Stars)
  - `QSPICE` `示例汇总` `跨平台移植` | QSPICE 综合示例与自定义模型库，包含从 PLECS/LTspice 移植的系统级电力电子仿真模型。
- **[KSKelvin-Github/Qspice](https://github.com/KSKelvin-Github/Qspice)** ![Stars](https://img.shields.io/github/stars/KSKelvin-Github/Qspice?style=flat-square&label=Stars)
  - `QSPICE` `符号库` `C++数字控制` | 非官方 QSPICE 指南与 `.qsym` 符号库，包含大量使用 C++ 模块实现数字控制的电力电子示例。
- **[HereIsAnatolii/QSpice-Power-Electronics](https://github.com/HereIsAnatolii/QSpice-Power-Electronics)** ![Stars](https://img.shields.io/github/stars/HereIsAnatolii/QSpice-Power-Electronics?style=flat-square&label=Stars)
  - `QSPICE` `变换器拓扑` | 专注于在 QSPICE 中搭建常见电力电子变换器拓扑的示例仓库。
- **[marcosalonsoelectronics/Qspice-3](https://github.com/marcosalonsoelectronics/Qspice-3)** ![Stars](https://img.shields.io/github/stars/marcosalonsoelectronics/Qspice-3?style=flat-square&label=Stars)
  - `QSPICE` `教学系列` `数字闭环` | Marcos Alonso 教授电力电子教程配套仓库，展示基于 QSPICE 的闭环数字控制 Buck 等电路仿真。

### PLECS 电源模型库

- **[owntech-foundation/OwnModels](https://github.com/owntech-foundation/OwnModels)** ![Stars](https://img.shields.io/github/stars/owntech-foundation/OwnModels?style=flat-square&label=Stars)
  - `PLECS` `数字孪生` `OwnTech` | OwnTech 基金会维护的模块化变换器 PLECS 模型（含 TWIST 板数字孪生、平均模型与闭环 Buck 控制）。
- **[Gueni/OBC](https://github.com/Gueni/OBC)** ![Stars](https://img.shields.io/github/stars/Gueni/OBC?style=flat-square&label=Stars)
  - `PLECS` `OBC` `PFC+LLC` | 车载充电机（OBC）PFC 与 LLC 谐振变换器 PLECS 仿真模型。
- **[Gueni/0049_SP_BTP_PFC_1KW](https://github.com/Gueni/0049_SP_BTP_PFC_1KW)** ![Stars](https://img.shields.io/github/stars/Gueni/0049_SP_BTP_PFC_1KW?style=flat-square&label=Stars)
  - `PLECS` `图腾柱PFC` `Python自动化` | 1kW 单相无桥图腾柱 PFC（BTP-PFC）PLECS 模型与 Python 自动化仿真脚本。
- **[rahulbhadani/PLECS_model](https://github.com/rahulbhadani/PLECS_model)** ![Stars](https://img.shields.io/github/stars/rahulbhadani/PLECS_model?style=flat-square&label=Stars)
  - `PLECS` `基础示例` `Buck` | 包含开环/闭环 Buck 变换器等基础电力电子 PLECS 模型。
- **[leocallegaro/Start_up_PV_system_microconverters_PLECS](https://github.com/leocallegaro/Start_up_PV_system_microconverters_PLECS)** ![Stars](https://img.shields.io/github/stars/leocallegaro/Start_up_PV_system_microconverters_PLECS?style=flat-square&label=Stars)
  - `PLECS` `光伏微逆/微变换器` `并网` | 并网光伏系统模块级微变换器启动仿真模型。

### Simulink / Simscape 电源模型库

- **[simscape/Power-Converter-Circuit-Control-Simscape](https://github.com/simscape/Power-Converter-Circuit-Control-Simscape)** ![Stars](https://img.shields.io/github/stars/simscape/Power-Converter-Circuit-Control-Simscape?style=flat-square&label=Stars)
  - `MathWorks官方` `Simscape` `LLC/逆变器` | MathWorks 官方维护的功率变换电路与闭环控制架构示例，涵盖 LLC 谐振变换器、构网/逆变系统等。
- **[simscape/Modeling-Power-Electronics-Systems-in-Simscape](https://github.com/simscape/Modeling-Power-Electronics-Systems-in-Simscape)** ![Stars](https://img.shields.io/github/stars/simscape/Modeling-Power-Electronics-Systems-in-Simscape?style=flat-square&label=Stars)
  - `MathWorks官方` `Simscape` `求解器与保真度` | 展示如何在 Simscape 中平衡仿真速度与精度、配置求解器、PWM 与 ADC 建模的官方示例。
- **[mathworks/Simscape_Electrical_Support_Library](https://github.com/mathworks/Simscape_Electrical_Support_Library)** ![Stars](https://img.shields.io/github/stars/mathworks/Simscape_Electrical_Support_Library?style=flat-square&label=Stars)
  - `MathWorks官方` `支持库` `电力系统` | 为电力系统与电力电子工程师整理的 Simscape Electrical 原生组件集合与示例入口。
- **[mathworks/Design-motor-controllers-with-Simscape-Electrical](https://github.com/mathworks/Design-motor-controllers-with-Simscape-Electrical)** ![Stars](https://img.shields.io/github/stars/mathworks/Design-motor-controllers-with-Simscape-Electrical?style=flat-square&label=Stars)
  - `MathWorks官方` `BLDC` `电机控制` | 使用 Simscape Electrical 实现无刷直流电机六步换相与 PWM 控制的官方参考仓库。
- **[mathworks/Battery-Pack-Model-Simscape](https://github.com/mathworks/Battery-Pack-Model-Simscape)** ![Stars](https://img.shields.io/github/stars/mathworks/Battery-Pack-Model-Simscape?style=flat-square&label=Stars)
  - `MathWorks官方` `电池包` `EKF/NN` | 车规电池包热管理、基于 EKF 的 SoC 估算与神经网络温度预测模型。
- **[MathWorks-Teaching-Resources/Battery-Systems](https://github.com/MathWorks-Teaching-Resources/Battery-Systems)** ![Stars](https://img.shields.io/github/stars/MathWorks-Teaching-Resources/Battery-Systems?style=flat-square&label=Stars)
  - `MathWorks官方` `教学模块` `BMS` | 交互式 Live Script 教学模块，覆盖电芯建模、电池包设计与 BMS 控制。
- **[ATayebi/GridFormingConverters](https://github.com/ATayebi/GridFormingConverters)** ![Stars](https://img.shields.io/github/stars/ATayebi/GridFormingConverters?style=flat-square&label=Stars)
  - `Simulink` `构网型` `IEEE 9节点` | 构网型变流器（Droop、VSM、dVOC）控制策略实现与仿真基准模型。

### 环路补偿与电源计算器

- **[yangshuai2022-star/power-design-toolkit](https://github.com/yangshuai2022-star/power-design-toolkit)** ![Stars](https://img.shields.io/github/stars/yangshuai2022-star/power-design-toolkit?style=flat-square&label=Stars)
  - `GPL-3.0` `Python` `LLC/DAB/PFC` `C99代码生成` `Web/MCP` | 综合电力电子 CAE 与数字控制平台，串联 Power Stage、LLC、DAB、图腾柱/Vienna PFC、磁设计、FRA、1P1Z/2P2Z/3P3Z 补偿器、C99 代码生成、ngspice 验证与 Web/MCP 接口。
- **[whileman133/fastZ](https://github.com/whileman133/fastZ)** ![Stars](https://img.shields.io/github/stars/whileman133/fastZ?style=flat-square&label=Stars)
  - `Python` `阻抗分析` `补偿器绘图` | 集总参数阻抗计算与频域绘图工具，适合分析开关电源输出阻抗及运放型 PID/超前滞后补偿网络。
- **[dickzsh26/compensation-network-calculator](https://github.com/dickzsh26/compensation-network-calculator)** ![Stars](https://img.shields.io/github/stars/dickzsh26/compensation-network-calculator?style=flat-square&label=Stars)
  - `Apache-2.0` `零依赖JS` `OPA/OTA/TL431` `在线工具` | 面向开关电源补偿网络（OPA、OTA、TL431+光耦，共 20 种拓扑）的交互式波特图计算器、K-Factor 综合器与 IEC E 系列标准阻容寻优器（[在线演示](https://dickzsh26.github.io/compensation-network-calculator/)）。

### 磁性元件优化、损耗计算与标准

- **[OpenMagnetics/MKF](https://github.com/OpenMagnetics/MKF)** ![Stars](https://img.shields.io/github/stars/OpenMagnetics/MKF?style=flat-square&label=Stars)
  - `C++核心` `损耗/热分析` `开源磁学` | OpenMagnetics（Magnetics Knowledge Foundation）核心仿真引擎，涵盖变压器、电感、扼流圈的物理模型、损耗计算与热分析。
- **[OpenMagnetics/PyOpenMagnetics](https://github.com/OpenMagnetics/PyOpenMagnetics)** ![Stars](https://img.shields.io/github/stars/OpenMagnetics/PyOpenMagnetics?style=flat-square&label=Stars)
  - `Python` `拓扑向导` `SPICE导出` | OpenMagnetics Python 绑定，支持 Flyback、LLC、Buck、Boost、DAB 等常见拓扑磁元件辅助设计与 SPICE 导出。
- **[upb-lea/FEM_Magnetics_Toolbox](https://github.com/upb-lea/FEM_Magnetics_Toolbox)** ![Stars](https://img.shields.io/github/stars/upb-lea/FEM_Magnetics_Toolbox?style=flat-square&label=Stars)
  - `FEMMT` `Python` `有限元磁学` | 帕德博恩大学（LEA）开源的磁元件有限元自动化仿真工具箱，面向电力电子电感与变压器优化设计。
- **[woutershans/FBW-open](https://github.com/woutershans/FBW-open)** ![Stars](https://img.shields.io/github/stars/woutershans/FBW-open?style=flat-square&label=Stars)
  - `Python` `Steinmetz/iGSE` `Dowell` `Pareto优化` | 矩阵变压器开源工具箱，集成铁损（Steinmetz/iGSE）、绕组损耗（Dowell 方程与趋肤深度）、热网络及多目标帕累托优化。
- **[Power-Supply-Manufacturers-Association/MAS](https://github.com/Power-Supply-Manufacturers-Association/MAS)** ![Stars](https://img.shields.io/github/stars/Power-Supply-Manufacturers-Association/MAS?style=flat-square&label=Stars)
  - `数据标准` `PSMA` `厂商中立` | 面向磁元件设计与仿真的数据模型标准（Magnetics Analysis Schema），与 OpenMagnetics 生态深度协同。

### 功率半导体损耗与热设计

- **[upb-lea/transistordatabase](https://github.com/upb-lea/transistordatabase)** ![Stars](https://img.shields.io/github/stars/upb-lea/transistordatabase?style=flat-square&label=Stars)
  - `Python` `晶体管数据库` `损耗评估` | 帕德博恩大学开源功率晶体管统一数据库与评估工具，支持曲线数字化、变换器损耗计算与仿真导出。
- **[fl4p/fetlib](https://github.com/fl4p/fetlib)** ![Stars](https://img.shields.io/github/stars/fl4p/fetlib?style=flat-square&label=Stars)
  - `Python` `MOSFET选型` `损耗计算` | 自动解析 MOSFET 手册参数（Rds(on)、Qg、Coss）并计算同步 Buck 等拓扑的开关、导通与反向恢复损耗。
- **[yangshuai2022-star/pfc_design](https://github.com/yangshuai2022-star/pfc_design)** ![Stars](https://img.shields.io/github/stars/yangshuai2022-star/pfc_design?style=flat-square&label=Stars)
  - `Python` `Si/SiC/GaN` `PFC/OBC` `电热自洽` | PFC 与车载充电机设计优化工具，对比 Si/SiC/GaN 损耗与效率图，并内置功耗-结温（Tj）电热自洽求解器。
- **[MotionSim/MotionSim](https://github.com/MotionSim/MotionSim)** ![Stars](https://img.shields.io/github/stars/MotionSim/MotionSim?style=flat-square&label=Stars)
  - `Python` `电机驱动损耗` `IGBT/SiC/GaN` | 基于手册或双脉冲测试数据动态迭代计算功率器件导通/开关损耗与结温热平衡。
- **[jonelay/heat-sweep](https://github.com/jonelay/heat-sweep)** ![Stars](https://img.shields.io/github/stars/jonelay/heat-sweep?style=flat-square&label=Stars)
  - `Python` `Foster/Cauer热网络` `热设计` | 计算不同开关频率、母线电压与电流下的器件损耗，并通过 Foster-Cauer 热阻网络求解稳态结温。

### 电磁场、寄生参数与多物理场（EM / EMI / 热）

- **[thliebig/openEMS-Project](https://github.com/thliebig/openEMS-Project)** ![Stars](https://img.shields.io/github/stars/thliebig/openEMS-Project?style=flat-square&label=Stars)
  - `FDTD` `EMI/RF` `Python/Octave` | 开源时域有限差分（FDTD）电磁场求解器，支持 Python/Octave/MATLAB 脚本化建模，可用于 PCB 寄生参数与 EMI/RF 分析。
- **[tombueng/emcvisual](https://github.com/tombueng/emcvisual)** ![Stars](https://img.shields.io/github/stars/tombueng/emcvisual?style=flat-square&label=Stars)
  - `EMC/EMI` `KiCad` `CISPR 32` `浏览器端` | 面向 KiCad PCB 的浏览器端 EMC/EMI 近场仿真可视化工具，支持 3D 场图、虚拟近场探头、频谱输出与 CISPR 32 估算。
- **[ediloren/FastHenry2](https://github.com/ediloren/FastHenry2)** ![Stars](https://img.shields.io/github/stars/ediloren/FastHenry2?style=flat-square&label=Stars)
  - `3D寄生电感` `电阻提取` `MIT经典` | 源自 MIT 的准静态 3D 导体电感与电阻提取金标准，适合分析母排、功率回路与高频变压器寄生参数。
- **[ElmerCSC/elmerfem](https://github.com/ElmerCSC/elmerfem)** ![Stars](https://img.shields.io/github/stars/ElmerCSC/elmerfem?style=flat-square&label=Stars)
  - `多物理场FEM` `电热磁耦合` `开源求解器` | 开源多物理场有限元套件，常用于大功率器件、磁件与散热结构的电-热-磁耦合分析。

### 电池物理建模与电网/储能仿真

- **[pybamm-team/PyBaMM](https://github.com/pybamm-team/PyBaMM)** ![Stars](https://img.shields.io/github/stars/pybamm-team/PyBaMM?style=flat-square&label=Stars)
  - `Python` `电化学建模` `SoC/SOH/热` | Python 电池数学建模事实标准，覆盖 SPM/DFN 电化学模型、等效电路、衰减老化与热行为仿真。
- **[tum-ees/simses](https://github.com/tum-ees/simses)** ![Stars](https://img.shields.io/github/stars/tum-ees/simses?style=flat-square&label=Stars)
  - `Python` `储能BESS` `TUM开源` | 慕尼黑工业大学开源可扩展电池储能系统（BESS）仿真平台，含电芯等效电路、老化（SOH）、热响应与技术经济分析。
- **[e2nIEE/pandapower](https://github.com/e2nIEE/pandapower)** ![Stars](https://img.shields.io/github/stars/e2nIEE/pandapower?style=flat-square&label=Stars)
  - `Python` `电力系统` `潮流/优化` | 易用且主流的 Python 电力系统建模、潮流计算与电网优化工具包。
- **[PyPSA/PyPSA](https://github.com/PyPSA/PyPSA)** ![Stars](https://img.shields.io/github/stars/PyPSA/PyPSA?style=flat-square&label=Stars)
  - `Python` `微网/储能规划` `多周期优化` | 开源现代电力与能源系统仿真优化框架，支持跨时段储能与多能互补调度。

### 自动控制理论与现代控制算法

- **[python-control/python-control](https://github.com/python-control/python-control)** ![Stars](https://img.shields.io/github/stars/python-control/python-control?style=flat-square&label=Stars)
  - `Python` `经典/现代控制` `Bode/Nyquist/LQR` | 最主流的 Python 控制系统分析与设计库，涵盖频域/状态空间建模、根轨迹、Bode/Nyquist、LQR 与状态观测器。
- **[casadi/casadi](https://github.com/casadi/casadi)** ![Stars](https://img.shields.io/github/stars/casadi/casadi?style=flat-square&label=Stars)
  - `符号自动微分` `最优控制` `Python/C++/MATLAB` | 数值优化与最优控制核心框架，支持前后向自动微分、代码生成及对接 IPOPT/SUNDIALS 等求解器。
- **[osqp/osqp](https://github.com/osqp/osqp)** ![Stars](https://img.shields.io/github/stars/osqp/osqp?style=flat-square&label=Stars)
  - `QP求解器` `嵌入式C` `MPC核心` | 高效、鲁棒、可嵌入单片机的凸二次规划（QP）求解器，常用于电力电子与电机控制中的线性 MPC。
- **[acados/acados](https://github.com/acados/acados)** ![Stars](https://img.shields.io/github/stars/acados/acados?style=flat-square&label=Stars)
  - `NMPC` `实时嵌入式` `C/Python/MATLAB` | 面向实时嵌入式场景的快速非线性最优控制与 NMPC 求解器，底层集成高性能线性代数库 BLASFEO。
- **[do-mpc/do-mpc](https://github.com/do-mpc/do-mpc)** ![Stars](https://img.shields.io/github/stars/do-mpc/do-mpc?style=flat-square&label=Stars)
  - `Python` `鲁棒MPC` `MHE` | 基于 CasADi 的模型预测控制（MPC）与滚动时域估计（MHE）工具箱，适合快速搭建闭环预测控制原型。

---

## 三、EDA、PCB 设计与制造

### 核心开源 EDA 套件

- **[KiCad/kicad-source-mirror](https://github.com/KiCad/kicad-source-mirror)** ![Stars](https://img.shields.io/github/stars/KiCad/kicad-source-mirror?style=flat-square&label=Stars)
  - `KiCad` `开源EDA标杆` `原理图+PCB+SPICE` | 全球最成熟的开源 PCB EDA 套件官方源码镜像，支持原理图、PCB、3D 视图、Python API 与 Ngspice 联合仿真。
- **[LibrePCB/LibrePCB](https://github.com/LibrePCB/LibrePCB)** ![Stars](https://img.shields.io/github/stars/LibrePCB/LibrePCB?style=flat-square&label=Stars)
  - `跨平台EDA` `现代库管理` | 设计简洁、跨平台的开源原理图与 PCB EDA 软件，拥有独特的库管理体系。
- **[horizon-eda/horizon](https://github.com/horizon-eda/horizon)** ![Stars](https://img.shields.io/github/stars/horizon-eda/horizon?style=flat-square&label=Stars)
  - `约束驱动` `数据管理` `开源EDA` | 功能丰富的开源 EDA 套件，主打现代 UI、约束驱动设计与标签化元器件库管理。

### KiCad / 立创EDA 自动化、布线、打板与可视化

- **[freerouting/freerouting](https://github.com/freerouting/freerouting)** ![Stars](https://img.shields.io/github/stars/freerouting/freerouting?style=flat-square&label=Stars)
  - `自动布线` `KiCad` `DSN/SES` | 最知名的开源 PCB 自动布线引擎，广泛配合 KiCad 使用。
- **[drandyhaas/KiCadRoutingTools](https://github.com/drandyhaas/KiCadRoutingTools)** ![Stars](https://img.shields.io/github/stars/drandyhaas/KiCadRoutingTools?style=flat-square&label=Stars)
  - `Rust+Python` `布线辅助` `KiCad` | 使用 Rust/Python 加速的 KiCad 路由辅助工具集。
- **[INTI-CMNB/KiBot](https://github.com/INTI-CMNB/KiBot)** ![Stars](https://img.shields.io/github/stars/INTI-CMNB/KiBot?style=flat-square&label=Stars)
  - `CI/CD` `Gerber/BOM` `KiCad` | 强大的 KiCad 自动化工具，可在命令行或 GitHub Actions 中自动导出 Gerber、钻孔、BOM、原理图 PDF 与 3D STEP。
- **[yaqwsx/KiKit](https://github.com/yaqwsx/KiKit)** ![Stars](https://img.shields.io/github/stars/yaqwsx/KiKit?style=flat-square&label=Stars)
  - `拼板` `邮票孔` `自动化制造` | KiCad 制造与拼板神器，支持一键生成带工艺边/邮票孔的生产拼板与制造输出。
- **[Bouni/kicad-jlcpcb-tools](https://github.com/Bouni/kicad-jlcpcb-tools)** ![Stars](https://img.shields.io/github/stars/Bouni/kicad-jlcpcb-tools?style=flat-square&label=Stars)
  - `嘉立创SMT` `BOM/CPL` `LCSC` | 专为嘉立创贴片打造的 KiCad 插件，支持在 KiCad 内直接查料库、绑定 LCSC 编号并生成 BOM/坐标文件。
- **[openscopeproject/InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom)** ![Stars](https://img.shields.io/github/stars/openscopeproject/InteractiveHtmlBom?style=flat-square&label=Stars)
  - `手焊神器` `交互式BOM` | 生成可离线交互的单文件 HTML BOM，高亮器件在 PCB 上的精确位置，极大提升样板手工焊接与调试效率。
- **[theacodes/kicanvas](https://github.com/theacodes/kicanvas)** ![Stars](https://img.shields.io/github/stars/theacodes/kicanvas?style=flat-square&label=Stars)
  - `WebGL` `浏览器查看器` `文档嵌入` | 基于 WebGL 的 KiCad 原理图与 PCB 网页端交互式查看器，方便在项目文档或博客中直接嵌入展示。
- **[EasyKiConverter/EasyKiConverter](https://github.com/EasyKiConverter/EasyKiConverter)** ![Stars](https://img.shields.io/github/stars/EasyKiConverter/EasyKiConverter?style=flat-square&label=Stars)
  - `立创EDA/EasyEDA` `LCSC` `KiCad/Altium` | 基于 Qt 6/C++17 的工具，可将立创商城/EasyEDA 元件库与封装转换为 KiCad、Altium、Xpedition 格式。
- **[RigoLigoRLC/LC2KiCad](https://github.com/RigoLigoRLC/LC2KiCad)** ![Stars](https://img.shields.io/github/stars/RigoLigoRLC/LC2KiCad?style=flat-square&label=Stars)
  - `立创EDA/LCEDA` `KiCad` `格式迁移` | 用于将立创 EDA / EasyEDA 工程与原理图文件迁移转换为 KiCad 格式的 C++ 工具。

### 安规间距、载流、电源完整性（PI/SI）与评审清单

- **[upb-lea/KiClearance](https://github.com/upb-lea/KiClearance)** ![Stars](https://img.shields.io/github/stars/upb-lea/KiClearance?style=flat-square&label=Stars)
  - `高压安规` `电气间隙` `KiCad` | 帕德博恩大学（LEA）开源工具，通过可读表格一键为 KiCad 生成网络间高压电气间隙/爬电规则。
- **[ymic9963/twc](https://github.com/ymic9963/twc)** ![Stars](https://img.shields.io/github/stars/ymic9963/twc?style=flat-square&label=Stars)
  - `IPC-2152` `IPC-2221` `载流线宽` | 离线命令行 PCB 走线载流宽度计算器，同时支持经典 IPC-2221 与更贴合热特性的 IPC-2152 标准。
- **[drewsum/KiPI](https://github.com/drewsum/KiPI)** ![Stars](https://img.shields.io/github/stars/drewsum/KiPI?style=flat-square&label=Stars)
  - `KiCad插件` `电源完整性` `PDN/IR-Drop` | KiCad 电源完整性分析插件，支持 DC 压降（IR-Drop）、AC PDN 阻抗与开关噪声耦合分析。
- **[riehlies/kisi](https://github.com/riehlies/kisi)** ![Stars](https://img.shields.io/github/stars/riehlies/kisi?style=flat-square&label=Stars)
  - `2D场求解器` `SI/PI` `KiCad` | 本地浏览器/CLI 信号与电源完整性工具，提供 2D 场求解、IR-Drop 与 PDN 阻抗分析。
- **[azonenberg/pcb-checklist](https://github.com/azonenberg/pcb-checklist)** ![Stars](https://img.shields.io/github/stars/azonenberg/pcb-checklist?style=flat-square&label=Stars)
  - `签核清单` `实战避坑` `原理图/PCB` | 由实战硬件踩坑经验沉淀而成的经典 PCB 投板前评审清单，适合高密度与复杂板卡自查。
- **[grosdode/PCB-design](https://github.com/grosdode/PCB-design)** ![Stars](https://img.shields.io/github/stars/grosdode/PCB-design?style=flat-square&label=Stars)
  - `DFM` `投板前检查` `SMT装配` | 覆盖原理图（测试点、去耦、悬空引脚）、PCB 布局与 SMT 装配的完整检查清单。

---

## 四、芯片级设计：PMIC、模拟与数字 IC

### 开源 IC 工具链与 PDK

- **[iic-jku/IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS)** ![Stars](https://img.shields.io/github/stars/iic-jku/IIC-OSIC-TOOLS?style=flat-square&label=Stars)
  - `一站式Docker` `模拟/数字IC` `SKY130/IHP/GF180` | 约翰内斯开普勒大学维护的全能开源 IC 设计容器，预装 Xschem、Ngspice、Magic、KLayout、OpenLane、OpenROAD 及主流开源 PDK。
- **[google/skywater-pdk](https://github.com/google/skywater-pdk)** ![Stars](https://img.shields.io/github/stars/google/skywater-pdk?style=flat-square&label=Stars)
  - `开源PDK` `130nm CMOS` `Google/SkyWater` | 里程碑式的可流片开源 130nm CMOS 工艺设计套件（SKY130），支撑大量开源 PMIC / LDO / 带隙基准实验。
- **[IHP-GmbH/IHP-Open-PDK](https://github.com/IHP-GmbH/IHP-Open-PDK)** ![Stars](https://img.shields.io/github/stars/IHP-GmbH/IHP-Open-PDK?style=flat-square&label=Stars)
  - `开源PDK` `130nm SiGe BiCMOS` `模拟/RF` | IHP 开源 130nm SiGe BiCMOS PDK，非常适合高性能模拟、混合信号与射频电路设计。
- **[StefanSchippers/xschem](https://github.com/StefanSchippers/xschem)** ![Stars](https://img.shields.io/github/stars/StefanSchippers/xschem?style=flat-square&label=Stars)
  - `原理图捕获` `Ngspice/Xyce` `模拟IC` | 开源模拟/混合信号 IC 设计最主流的层次化原理图编辑器，无缝导出 Ngspice / Xyce 网表。
- **[The-OpenROAD-Project/OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD)** ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenROAD?style=flat-square&label=Stars)
  - `数字ASIC` `RTL-to-GDSII` `开源EDA` | 开源全流程数字 IC 实现工具，涵盖综合、布局规划、时钟树综合、布线与签核。
- **[The-OpenROAD-Project/OpenLane](https://github.com/The-OpenROAD-Project/OpenLane)** ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenLane?style=flat-square&label=Stars)
  - `自动化流片` `RTL-to-GDSII` | 基于 OpenROAD、Yosys、Magic、KLayout、Netgen 构建的自动化数字 ASIC 实现流程。

### PMIC 与模拟电路 IP（LDO / 带隙基准）

- **[shalan/Awesome-Sky130-IPs](https://github.com/shalan/Awesome-Sky130-IPs)** ![Stars](https://img.shields.io/github/stars/shalan/Awesome-Sky130-IPs?style=flat-square&label=Stars)
  - `IP合集` `LDO/Buck/BGR` `SKY130` | 精选 SKY130 开源模拟与数字 IP 清单，涵盖 1.8V/3.3V LDO、Buck 变换器、带隙基准与数据转换器。
- **[ChrisZonghaoLi/sky130_ldo_rl](https://github.com/ChrisZonghaoLi/sky130_ldo_rl)** ![Stars](https://img.shields.io/github/stars/ChrisZonghaoLi/sky130_ldo_rl?style=flat-square&label=Stars)
  - `AI×PMIC` `LDO` `RL+GNN` `SKY130` | 结合强化学习（RL）与图神经网络（GNN）在 SKY130 工艺下自动优化 LDO 架构的开源代码。
- **[johnkustin/bandgapReferenceCircuit](https://github.com/johnkustin/bandgapReferenceCircuit)** ![Stars](https://img.shields.io/github/stars/johnkustin/bandgapReferenceCircuit?style=flat-square&label=Stars)
  - `带隙基准` `CTAT/PTAT` `SKY130` | 基于 SKY130 的带隙电压基准核心电路实现与 CTAT/PTAT 分析。
- **[vsdip/avsdbgp_3v3_sky130_v1](https://github.com/vsdip/avsdbgp_3v3_sky130_v1)** ![Stars](https://img.shields.io/github/stars/vsdip/avsdbgp_3v3_sky130_v1?style=flat-square&label=Stars)
  - `3.3V BGR` `前仿/后仿` `SKY130` | 通用 3.3V 带隙基准开源前/后仿真验证工作区。
- **[piyushgos21/sky130-analog-design](https://github.com/piyushgos21/sky130-analog-design)** ![Stars](https://img.shields.io/github/stars/piyushgos21/sky130-analog-design?style=flat-square&label=Stars)
  - `全定制模拟` `电流镜/运放` `Xschem+Magic` | 演示从 MOS 特性分析、电流镜到运放的全定制模拟 IC 开源流程（Xschem / Ngspice / Magic / Netgen）。

### 数字电路、RTL 与 FPGA 工具链

- **[YosysHQ/yosys](https://github.com/YosysHQ/yosys)** ![Stars](https://img.shields.io/github/stars/YosysHQ/yosys?style=flat-square&label=Stars)
  - `RTL综合` `Verilog` `FPGA/ASIC` | 开源硬件综合工具链基石，广泛用于数字电源控制逻辑/PWM/状态机的 FPGA 与 ASIC 综合。
- **[YosysHQ/nextpnr](https://github.com/YosysHQ/nextpnr)** ![Stars](https://img.shields.io/github/stars/YosysHQ/nextpnr?style=flat-square&label=Stars)
  - `FPGA布局布线` `开源工具链` | 跨平台、厂商中立的开源 FPGA 布局布线工具。
- **[verilator/verilator](https://github.com/verilator/verilator)** ![Stars](https://img.shields.io/github/stars/verilator/verilator?style=flat-square&label=Stars)
  - `SystemVerilog` `高速仿真` `Lint` | 将 Verilog/SystemVerilog 编译为 C++/SystemC 的超高速开源仿真器与静态检查工具。
- **[steveicarus/iverilog](https://github.com/steveicarus/iverilog)** ![Stars](https://img.shields.io/github/stars/steveicarus/iverilog?style=flat-square&label=Stars)
  - `Verilog` `轻量仿真` `IEEE 1364` | 经典轻量级开源 Verilog 仿真器，适合教学与日常 RTL 模块快速验证。
- **[cocotb/cocotb](https://github.com/cocotb/cocotb)** ![Stars](https://img.shields.io/github/stars/cocotb/cocotb?style=flat-square&label=Stars)
  - `Python验证` `Testbench` `RTL` | 基于 Python 协程的 RTL 协同仿真验证框架，非常适合将数字控制算法验证接入 pytest / CI。
- **[amaranth-lang/amaranth](https://github.com/amaranth-lang/amaranth)** ![Stars](https://img.shields.io/github/stars/amaranth-lang/amaranth?style=flat-square&label=Stars)
  - `Python HDL` `现代数字设计` | 基于 Python 的现代硬件描述语言与工具链（原 nMigen），易于生成参数化数字电源外设与控制器。

### AI 与自动化芯片设计（模拟 Sizing/版图 & 数字 RTL/PPA）

- **[laiyao1/AnalogCoder](https://github.com/laiyao1/AnalogCoder)** ![Stars](https://img.shields.io/github/stars/laiyao1/AnalogCoder?style=flat-square&label=Stars)
  - `AAAI 2025` `LLM` `模拟电路设计` | 免训练 LLM 模拟电路设计框架，通过 Python 代码生成、模块化子电路库与仿真反馈闭环自动设计模拟电路。
- **[ksettaluri6/AutoCkt](https://github.com/ksettaluri6/AutoCkt)** ![Stars](https://img.shields.io/github/stars/ksettaluri6/AutoCkt?style=flat-square&label=Stars)
  - `强化学习` `模拟Sizing` `Ngspice` | 基于深度强化学习（RL）自动优化模拟电路晶体管参数与尺寸以满足目标规格的经典框架。
- **[ALIGN-analoglayout/ALIGN-public](https://github.com/ALIGN-analoglayout/ALIGN-public)** ![Stars](https://img.shields.io/github/stars/ALIGN-analoglayout/ALIGN-public?style=flat-square&label=Stars)
  - `DARPA IDEA` `模拟自动版图` `GDSII` | 根据模拟 SPICE 网表自动完成模块约束识别、单元生成与布局布线并输出 GDSII 版图。
- **[magical-eda/MAGICAL](https://github.com/magical-eda/MAGICAL)** ![Stars](https://img.shields.io/github/stars/magical-eda/MAGICAL?style=flat-square&label=Stars)
  - `模拟自动版图` `PythonFlow` | 全自动模拟 IC 版图生成开源框架，涵盖约束生成、布局与布线。
- **[efabless/cace](https://github.com/efabless/cace)** ![Stars](https://img.shields.io/github/stars/efabless/cace?style=flat-square&label=Stars)
  - `自动表征` `PVT/MC` `模拟/混信` | 开源模拟与混合信号电路自动表征引擎，支持多工艺角、蒙特卡洛与失配自动化验证。
- **[The-OpenROAD-Project/OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts)** ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenROAD-flow-scripts?style=flat-square&label=Stars)
  - `RTL-to-GDSII` `AutoTuner` `PPA优化` | OpenROAD 官方完整流片脚本流，内置 AutoTuner（贝叶斯优化/Optuna/Ray）自动调优 PPA。
- **[The-OpenROAD-Project/ORAssistant](https://github.com/The-OpenROAD-Project/ORAssistant)** ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/ORAssistant?style=flat-square&label=Stars)
  - `LLM助手` `OpenROAD` `物理设计` | 面向 OpenROAD 物理设计流程的开源自然语言对话助手。
- **[wuhy68/ChatEDA](https://github.com/wuhy68/ChatEDA)** ![Stars](https://img.shields.io/github/stars/wuhy68/ChatEDA?style=flat-square&label=Stars)
  - `Multi-Agent` `LLM` `RTL-to-GDSII` | 自主编排 EDA 工具链的 LLM 多智能体框架，覆盖任务拆解与脚本生成。
- **[NVlabs/verilog-eval](https://github.com/NVlabs/verilog-eval)** ![Stars](https://img.shields.io/github/stars/NVlabs/verilog-eval?style=flat-square&label=Stars)
  - `NVIDIA官方` `LLM基准` `Verilog` | 英伟达开源的大模型 Verilog 代码生成与规格到 RTL 评测基准集。
- **[hkust-zhiyao/RTLLM](https://github.com/hkust-zhiyao/RTLLM)** ![Stars](https://img.shields.io/github/stars/hkust-zhiyao/RTLLM?style=flat-square&label=Stars)
  - `HKUST` `LLM基准` `RTL生成` | 香港科技大学开源的自然语言生成 RTL 评测基准。
- **[panhaiqi/awesome-llm-for-rtl-generation](https://github.com/panhaiqi/awesome-llm-for-rtl-generation)** ![Stars](https://img.shields.io/github/stars/panhaiqi/awesome-llm-for-rtl-generation?style=flat-square&label=Stars)
  - `元合集` `LLM4RTL` `论文/模型` | 追踪大模型生成 RTL 论文、微调模型与开源工具的专题合集。

---

## 五、系统级开源硬件、电驱、储能与原厂 SDK

### 开源开关电源、实验室电源与 USB PD

- **[eez-open/modular-psu](https://github.com/eez-open/modular-psu)** ![Stars](https://img.shields.io/github/stars/eez-open/modular-psu?style=flat-square&label=Stars)
  - `可调程控电源` `模块化` `测试测量` | 知名的开源模块化实验室电源与测控平台（EEZ BB3 / H24005 生态）。
- **[Staok/PowerBar](https://github.com/Staok/PowerBar)** ![Stars](https://img.shields.io/github/stars/Staok/PowerBar?style=flat-square&label=Stars)
  - `中文开源` `开关电源` `含仿真与原理图` | 大功率多路输出可调开关电源项目，包含 Multisim 模拟、双环控制仿真与硬件原理图资料。
- **[zeruns/Synchronous-Rectification-Buck-Boost-Digital-Power-Supply-Based-on-STM32](https://github.com/zeruns/Synchronous-Rectification-Buck-Boost-Digital-Power-Supply-Based-on-STM32)** ![Stars](https://img.shields.io/github/stars/zeruns/Synchronous-Rectification-Buck-Boost-Digital-Power-Supply-Based-on-STM32?style=flat-square&label=Stars)
  - `中文开源` `450W` `STM32G4` `同步整流Buck-Boost` | 基于 STM32G4 的 450W 同步整流升降压数字电源，支持 PID 控制、OLED 显示与 VOFA+ 上位机调参。
- **[Aleksei327/STM32G474-Power-Charger](https://github.com/Aleksei327/STM32G474-Power-Charger)** ![Stars](https://img.shields.io/github/stars/Aleksei327/STM32G474-Power-Charger?style=flat-square&label=Stars)
  - `KiCad` `STM32G474` `同步Buck充电器` | 基于 STM32G474 的可编程大电流同步 Buck 电源/充电器，含 KiCad 硬件与 STM32CubeIDE 固件。
- **[LeoDJ/USB-C_PD_PSU](https://github.com/LeoDJ/USB-C_PD_PSU)** ![Stars](https://img.shields.io/github/stars/LeoDJ/USB-C_PD_PSU?style=flat-square&label=Stars)
  - `240W` `USB PD EPR` `双向Buck-Boost` | 支持 240W USB PD EPR（48V/5A）与 5–60V 宽范围的双向 Buck-Boost 电源开源项目。
- **[Tim4769/usb-c-pd31-epr-charger](https://github.com/Tim4769/usb-c-pd31-epr-charger)** ![Stars](https://img.shields.io/github/stars/Tim4769/usb-c-pd31-epr-charger?style=flat-square&label=Stars)
  - `KiCad` `240W` `PD 3.1 EPR` `含固件与验证` | 双向 USB-C PD 3.1 EPR 240W Buck-Boost 充电器，提供 KiCad 硬件、固件与验证文档。
- **[STM32-Hotspot/CKB-STM32-USBPD-Source-Baremetal](https://github.com/STM32-Hotspot/CKB-STM32-USBPD-Source-Baremetal)** ![Stars](https://img.shields.io/github/stars/STM32-Hotspot/CKB-STM32-USBPD-Source-Baremetal?style=flat-square&label=Stars)
  - `STM32` `USB PD Source` `裸机` | 基于 STM32 的 USB Power Delivery Source 裸机实现与应用笔记。

### 电机驱动与电驱生态

- **[simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC)** ![Stars](https://img.shields.io/github/stars/simplefoc/Arduino-FOC?style=flat-square&label=Stars)
  - `入门友好` `BLDC/步进` `跨平台` | SimpleFOC 核心库，支持 Arduino / STM32 / ESP32 / Teensy 等多平台快速跑通磁场定向控制（FOC）。
- **[vedderb/bldc](https://github.com/vedderb/bldc)** ![Stars](https://img.shields.io/github/stars/vedderb/bldc?style=flat-square&label=Stars)
  - `VESC` `高动态` `BLDC/PMSM` | 知名的开源高性能电调（VESC）固件，配合 VESC Tool 广泛用于滑板、电摩、机器人等电驱场景。
- **[odriverobotics/ODrive](https://github.com/odriverobotics/ODrive)** ![Stars](https://img.shields.io/github/stars/odriverobotics/ODrive?style=flat-square&label=Stars)
  - `伺服驱动` `STM32` `高精度` | 开源高性能无刷伺服电机控制器，覆盖位置/速度/力矩闭环控制，常用于机器人与 CNC。
- **[jsphuebner/stm32-sine](https://github.com/jsphuebner/stm32-sine)** ![Stars](https://img.shields.io/github/stars/jsphuebner/stm32-sine?style=flat-square&label=Stars)
  - `车规逆变器` `OpenInverter` `STM32` `EV改装` | OpenInverter 项目核心主控固件，面向三相电机驱动及新能源车逆变器（如 Prius / Leaf / BMW）改装控制。
- **[Eomys/pyleecan](https://github.com/Eomys/pyleecan)** ![Stars](https://img.shields.io/github/stars/Eomys/pyleecan?style=flat-square&label=Stars)
  - `Python` `电机多物理场` `损耗优化` | 开源电机设计与分析框架，可联动 FEMM / Elmer / Gmsh 实现电磁-热-振多物理场建模与优化。
- **[mathworks/FOC-of-PMSM](https://github.com/mathworks/FOC-of-PMSM)** ![Stars](https://img.shields.io/github/stars/mathworks/FOC-of-PMSM?style=flat-square&label=Stars)
  - `MBD` `Simulink` `C2000/STM32` | 面向嵌入式代码生成的永磁同步电机 FOC 参考模型与工程模板。

### 新能源、储能与 BMS

- **[foxBMS/foxbms-2](https://github.com/foxBMS/foxbms-2)** ![Stars](https://img.shields.io/github/stars/foxBMS/foxbms-2?style=flat-square&label=Stars)
  - `BMS` `高压锂电` `FreeRTOS` `工业/车规` | 弗劳恩霍夫 IISB 开发的模块化开源电池管理系统研发平台，含软硬件架构设计。
- **[LibreSolar/charge-controller-firmware](https://github.com/LibreSolar/charge-controller-firmware)** ![Stars](https://img.shields.io/github/stars/LibreSolar/charge-controller-firmware?style=flat-square&label=Stars)
  - `MPPT` `PWM` `光储微网` | LibreSolar 开源太阳能充放电控制器固件，支持 ThingSet 协议与直流微网互联。
- **[LibreSolar/bms-firmware](https://github.com/LibreSolar/bms-firmware)** ![Stars](https://img.shields.io/github/stars/LibreSolar/bms-firmware?style=flat-square&label=Stars)
  - `BMS` `bq769x0/bq769x2` `开源固件` | 面向中小功率储能电池组的开源 BMS 固件项目。
- **[owntech](https://github.com/owntech)**
  - `模块化变换器` `智能微网` `教学/科研` | 面向可再生能源与微电网研究的可堆叠模块化开源电力电子硬件与软件生态。

### 原厂官方 SDK 与参考设计：Texas Instruments (TI)

- **[TexasInstruments/c2000ware-core-sdk](https://github.com/TexasInstruments/c2000ware-core-sdk)** ![Stars](https://img.shields.io/github/stars/TexasInstruments/c2000ware-core-sdk?style=flat-square&label=Stars)
  - `TI官方` `C2000` `核心SDK` | TI C2000 实时控制 MCU（数字电源/电驱主力平台）官方核心软件开发包。
- **[TexasInstruments/c2000ware-c2000-academy](https://github.com/TexasInstruments/c2000ware-c2000-academy)** ![Stars](https://img.shields.io/github/stars/TexasInstruments/c2000ware-c2000-academy?style=flat-square&label=Stars)
  - `TI官方` `C2000` `互动教程` | 官方交互式实验课程与培训文档，覆盖 C2000 外设配置与数字控制入门。
- **[TexasInstruments/c2000ware-FreeRTOS](https://github.com/TexasInstruments/c2000ware-FreeRTOS)** ![Stars](https://img.shields.io/github/stars/TexasInstruments/c2000ware-FreeRTOS?style=flat-square&label=Stars)
  - `TI官方` `C2000` `FreeRTOS` | 针对 C2000 实时控制芯片移植的 FreeRTOS 内核源码与示例工程。
- **[TexasInstruments/C2000-IDEA](https://github.com/TexasInstruments/C2000-IDEA)** ![Stars](https://img.shields.io/github/stars/TexasInstruments/C2000-IDEA?style=flat-square&label=Stars)
  - `TI官方` `AI辅助` `VS Code/CCS` | C2000 IDE Assist 官方扩展，提供 AI 辅助器件迁移、指令手册片段与开发效率工具。
- **[TexasInstruments/motor-control-sdk](https://github.com/TexasInstruments/motor-control-sdk)** ![Stars](https://img.shields.io/github/stars/TexasInstruments/motor-control-sdk?style=flat-square&label=Stars)
  - `TI官方` `电机控制` `PRU-ICSS` | 面向 AM243x / AM263Px / AM261x 等实时处理器的官方电机控制与位置/电流采样固件 SDK。

### 原厂官方 SDK 与参考设计：STMicroelectronics (ST)

- **[STMicroelectronics/STM32CubeG4](https://github.com/STMicroelectronics/STM32CubeG4)** ![Stars](https://img.shields.io/github/stars/STMicroelectronics/STM32CubeG4?style=flat-square&label=Stars)
  - `ST官方` `STM32G4` `HRTIM` `B-G474E-DPOW1` | STM32G4 全套固件包，内含面向数字电源开发板 `B-G474E-DPOW1` 的 HRTIM 同步 Buck/Buck-Boost、逐周期限流等官方示例。
- **[STMicroelectronics/STM32CubeF3](https://github.com/STMicroelectronics/STM32CubeF3)** ![Stars](https://img.shields.io/github/stars/STMicroelectronics/STM32CubeF3?style=flat-square&label=Stars)
  - `ST官方` `STM32F334` `HRTIM` | STM32F3 全套固件包，涵盖经典数字电源型号 F334 系列驱动与示例。
- **[STMicroelectronics/stm32-mw-usbpd-core](https://github.com/STMicroelectronics/stm32-mw-usbpd-core)** ![Stars](https://img.shields.io/github/stars/STMicroelectronics/stm32-mw-usbpd-core?style=flat-square&label=Stars)
  - `ST官方` `USB PD` `协议栈` | ST 官方模块化 USB Power Delivery 核心协议栈组件。
- **[STMicroelectronics/stm32-mw-usbpd-device-g4](https://github.com/STMicroelectronics/stm32-mw-usbpd-device-g4)** ![Stars](https://img.shields.io/github/stars/STMicroelectronics/stm32-mw-usbpd-device-g4?style=flat-square&label=Stars)
  - `ST官方` `USB PD` `STM32G4` | 针对 STM32G4 物理层与 Type-C 配置的官方 USB-PD 中间件库。

### 原厂官方 SDK 与参考设计：Infineon

- **[Infineon/mtb-example-ce243361-ref_mtr_48v30a_psc3_gan](https://github.com/Infineon/mtb-example-ce243361-ref_mtr_48v30a_psc3_gan)** ![Stars](https://img.shields.io/github/stars/Infineon/mtb-example-ce243361-ref_mtr_48v30a_psc3_gan?style=flat-square&label=Stars)
  - `Infineon官方` `GaN` `48V/30A` `PSoC Control` | 氮化镓（GaN）功率级配合 PSoC Control MCU 的 48V/30A 电机控制参考设计代码。
- **[Infineon/mtb-example-ce240243-foc-3-shunt](https://github.com/Infineon/mtb-example-ce240243-foc-3-shunt)** ![Stars](https://img.shields.io/github/stars/Infineon/mtb-example-ce240243-foc-3-shunt?style=flat-square&label=Stars)
  - `Infineon官方` `三电阻FOC` `PSoC Control` | 基于 PSoC Control MCU 的 PMSM 三电阻采样磁场定向控制（FOC）官方示例。
- **[Infineon/mtb-example-ce241001-pmsm-foc-sl](https://github.com/Infineon/mtb-example-ce241001-pmsm-foc-sl)** ![Stars](https://img.shields.io/github/stars/Infineon/mtb-example-ce241001-pmsm-foc-sl?style=flat-square&label=Stars)
  - `Infineon官方` `XMC4400` `无感FOC` | 面向 XMC MCU（ModusToolbox）的无感 PMSM FOC 参考工程。
- **[Infineon/mtb-example-xmc48-pmsm-foc-sl](https://github.com/Infineon/mtb-example-xmc48-pmsm-foc-sl)** ![Stars](https://img.shields.io/github/stars/Infineon/mtb-example-xmc48-pmsm-foc-sl?style=flat-square&label=Stars)
  - `Infineon官方` `XMC4800` `无感FOC` | 面向 XMC4000/XMC4800 架构的无感 PMSM FOC 示例与应用指南。

### 原厂官方 SDK 与参考设计：Analog Devices (ADI)

- **[analogdevicesinc/Linduino](https://github.com/analogdevicesinc/Linduino)** ![Stars](https://img.shields.io/github/stars/analogdevicesinc/Linduino?style=flat-square&label=Stars)
  - `ADI官方` `评估板固件` `LTSketchbook` | Analog Devices 兼容 Arduino 的官方评估板控制固件与驱动示例库（覆盖大量电源管理、BMS 与 ADC 芯片）。

### 原厂官方 SDK 与参考设计：Microchip

- **[microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc](https://github.com/microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc)** ![Stars](https://img.shields.io/github/stars/microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc?style=flat-square&label=Stars)
  - `Microchip官方` `1.5kW` `PFC+FOC` `dsPIC` | 官方 230VAC/1.5kW 数字 PFC 与无感 PMSM FOC 联合控制参考设计。

---

## 六、实验室测试、仪器自动化与调试

### VISA / SCPI 控制与 ATE 测试框架

> 如需通过 **AI / MCP** 操控示波器或程控电源，请见 [MCP 服务与器件选型工具（EDA / 仿真 / 器件库 / 仪器）](#mcp-服务与器件选型工具eda--仿真--器件库--仪器)。

- **[pyvisa/pyvisa](https://github.com/pyvisa/pyvisa)** ![Stars](https://img.shields.io/github/stars/pyvisa/pyvisa?style=flat-square&label=Stars)
  - `Python` `VISA` `GPIB/USB/LAN/串口` | Python 仪器控制事实标准，封装 VISA 库以统一控制电源、电子负载、示波器与万用表。
- **[pyvisa/pyvisa-py](https://github.com/pyvisa/pyvisa-py)** ![Stars](https://img.shields.io/github/stars/pyvisa/pyvisa-py?style=flat-square&label=Stars)
  - `纯Python后端` `免NI-VISA` | PyVISA 的纯 Python 后端实现，无需安装庞大的 NI-VISA 驱动即可通过 USB/TCPIP/串口通信。
- **[pymeasure/pymeasure](https://github.com/pymeasure/pymeasure)** ![Stars](https://img.shields.io/github/stars/pymeasure/pymeasure?style=flat-square&label=Stars)
  - `自动测试` `数据采集` `实时绘图` | 科研与工程测控库，内置大量电源/表头/分析仪驱动，简化自动化实验、扫参测量与实时曲线展示。
- **[google/openhtf](https://github.com/google/openhtf)** ![Stars](https://img.shields.io/github/stars/google/openhtf?style=flat-square&label=Stars)
  - `Google开源` `产线ATE` `测试框架` | Google 开源的硬件自动化测试框架（Hardware Testing Framework），适合构建结构化的板卡/电源产线自动测试流。
- **[tektronix/tm_devices](https://github.com/tektronix/tm_devices)** ![Stars](https://img.shields.io/github/stars/tektronix/tm_devices?style=flat-square&label=Stars)
  - `Tektronix官方` `PyVISA` `示波器/源表` | 泰克官方设备管理库，基于 PyVISA 为示波器、源表、电源等测试仪器提供强类型 Python 控制接口。
- **[microsoft/Qcodes](https://github.com/microsoft/Qcodes)** ![Stars](https://img.shields.io/github/stars/microsoft/Qcodes?style=flat-square&label=Stars)
  - `数据采集` `驱动生态` | 微软与高校联合维护的模块化 Python 实验数据采集与仪器控制框架，驱动生态极其丰富。
- **[python-ivi/python-vxi11](https://github.com/python-ivi/python-vxi11)** ![Stars](https://img.shields.io/github/stars/python-ivi/python-vxi11?style=flat-square&label=Stars)
  - `VXI-11` `网口控制` `纯Python` | 纯 Python VXI-11 驱动，无需 VISA 环境即可通过以太网直接控制台式仪器。
- **[python-ivi/python-ivi](https://github.com/python-ivi/python-ivi)** ![Stars](https://img.shields.io/github/stars/python-ivi/python-ivi?style=flat-square&label=Stars)
  - `IVI标准` `跨品牌抽象` | 可互换虚拟仪器（IVI）规范的 Python 实现，便于在不同品牌电源/示波器间统一控制接口。
- **[little-did-I-know/SCPI-Instrument-Control](https://github.com/little-did-I-know/SCPI-Instrument-Control)** ![Stars](https://img.shields.io/github/stars/little-did-I-know/SCPI-Instrument-Control?style=flat-square&label=Stars)
  - `SCPI` `自动报告` `仿真Mock` | 通用测试仪器 Python 控制框架，支持网口/USB/GPIB/串口、自动测试报告生成、Web/GUI 网关及无硬件 Mock 模式。
- **[eelab-dev/pyscpi](https://github.com/eelab-dev/pyscpi)** ![Stars](https://img.shields.io/github/stars/eelab-dev/pyscpi?style=flat-square&label=Stars)
  - `轻量SCPI` `Keysight` `USBTMC/TCP` | 轻量级 Python SCPI 通信库，支持 PyVISA、USBTMC 与原生 TCP/IP Socket。

### 仪器端 SCPI 解析与常用电源上位机

- **[j123b567/scpi-parser](https://github.com/j123b567/scpi-parser)** ![Stars](https://img.shields.io/github/stars/j123b567/scpi-parser?style=flat-square&label=Stars)
  - `C库` `IEEE 488.2` `SCPI-99` | 最经典的嵌入式仪器端 SCPI 命令解析 C 库（libscpi），广泛应用于自制程控电源与电子负载固件。
- **[Vrekrer/Vrekrer_scpi_parser](https://github.com/Vrekrer/Vrekrer_scpi_parser)** ![Stars](https://img.shields.io/github/stars/Vrekrer/Vrekrer_scpi_parser?style=flat-square&label=Stars)
  - `Arduino/MCU` `轻量解析` | 面向 Arduino 及轻量 MCU 的简易 SCPI 解析库，适合快速给 DIY 电源/仪表加上上位机指令。
- **[Baldanos/rd6006](https://github.com/Baldanos/rd6006)** ![Stars](https://img.shields.io/github/stars/Baldanos/rd6006?style=flat-square&label=Stars)
  - `睿登RD6006` `Modbus` `Python` | 通过 USB/串口 Modbus 控制睿登 RD6006 系列数控电源的 Python 模块（电压/电流/保护设置）。
- **[attie/koradctl](https://github.com/attie/koradctl)** ![Stars](https://img.shields.io/github/stars/attie/koradctl?style=flat-square&label=Stars)
  - `Korad` `程控电源` `CLI/Python` | 控制与自动化 Korad KA 系列（及 Tenma 等贴牌）程控直流电源的 Python 库与命令行工具。

### 示波器、逻辑分析仪与开源测试硬件

- **[sigrokproject/pulseview](https://github.com/sigrokproject/pulseview)** ![Stars](https://img.shields.io/github/stars/sigrokproject/pulseview?style=flat-square&label=Stars)
  - `GUI` `逻辑分析仪` `协议解码` | sigrok 生态的跨平台 Qt 图形界面，支持海量廉价逻辑分析仪、示波器与 SPI/I2C/UART/PMBus 等协议解码。
- **[sigrokproject/libsigrok](https://github.com/sigrokproject/libsigrok)** ![Stars](https://img.shields.io/github/stars/sigrokproject/libsigrok?style=flat-square&label=Stars)
  - `C库` `硬件驱动` `sigrok` | sigrok 核心硬件通信与采集驱动库。
- **[sigrokproject/libsigrokdecode](https://github.com/sigrokproject/libsigrokdecode)** ![Stars](https://img.shields.io/github/stars/sigrokproject/libsigrokdecode?style=flat-square&label=Stars)
  - `协议解码库` `Python` `sigrok` | 提供大量总线/数字电源通信协议解码器的核心共享库。
- **[sigrokproject/sigrok-cli](https://github.com/sigrokproject/sigrok-cli)** ![Stars](https://img.shields.io/github/stars/sigrokproject/sigrok-cli?style=flat-square&label=Stars)
  - `CLI` `脚本采集` `sigrok` | sigrok 命令行采集工具，方便融入自动化测试与 CI 脚本。
- **[ngscopeclient/scopehal-apps](https://github.com/ngscopeclient/scopehal-apps)** ![Stars](https://img.shields.io/github/stars/ngscopeclient/scopehal-apps?style=flat-square&label=Stars)
  - `Vulkan GPU加速` `示波器客户端` `协议分析` | 现代高性能、GPU 加速的远程示波器与信号分析客户端（`ngscopeclient`）。
- **[ngscopeclient/scopehal](https://github.com/ngscopeclient/scopehal)** ![Stars](https://img.shields.io/github/stars/ngscopeclient/scopehal?style=flat-square&label=Stars)
  - `硬件抽象库` `C++` `示波器` | `ngscopeclient` 底层仪器抽象与驱动库（`libscopehal`），支持多品牌示波器与逻辑分析仪。
- **[analogdevicesinc/scopy](https://github.com/analogdevicesinc/scopy)** ![Stars](https://img.shields.io/github/stars/analogdevicesinc/scopy?style=flat-square&label=Stars)
  - `ADI官方` `示波器/频谱/网络分析` `ADALM2000` | ADI 跨平台软件示波器与信号分析套件，含频谱仪、网络分析仪（测环路波特图利器）与逻辑分析仪功能。
- **[EEVengers/ThunderScope](https://github.com/EEVengers/ThunderScope)** ![Stars](https://img.shields.io/github/stars/EEVengers/ThunderScope?style=flat-square&label=Stars)
  - `开源示波器硬件` `1 GS/s` `PCIe/USB4` | 知名 1 GS/s 开源 PC 示波器全套硬件（原理图/PCB）、FPGA 固件与软件生态。
- **[GlasgowEmbedded/glasgow](https://github.com/GlasgowEmbedded/glasgow)** ![Stars](https://img.shields.io/github/stars/GlasgowEmbedded/glasgow?style=flat-square&label=Stars)
  - `FPGA调试仪` `逻辑分析` `协议万能表` | 基于 FPGA 的开源“硬件瑞士军刀”，兼具逻辑分析与可重构高速数字接口调试能力。

---

## 七、学习资源、元合集与贡献指南

### 学习笔记与元合集

- **[Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware](https://github.com/Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware)** ![Stars](https://img.shields.io/github/stars/Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware?style=flat-square&label=Stars)
  - `中文笔记` `Erickson教材` `入门/进阶` | 含电源与功率变换专题笔记，以经典教材《Fundamentals of Power Electronics》为脉络推导核心拓扑原理。
- **[upb-lea/awesome-open-source-power-electronics](https://github.com/upb-lea/awesome-open-source-power-electronics)** ![Stars](https://img.shields.io/github/stars/upb-lea/awesome-open-source-power-electronics?style=flat-square&label=Stars)
  - `英文元合集` `学术/仿真` | 帕德博恩大学 LEA 组维护的电力电子开源工具总汇。
- **[GaetanoLongo/PowerElectronics](https://github.com/GaetanoLongo/PowerElectronics)** ![Stars](https://img.shields.io/github/stars/GaetanoLongo/PowerElectronics?style=flat-square&label=Stars)
  - `英文元合集` `SMPS/SPICE/磁学` | 偏综合学习资料、Python 辅助脚本、EMC/EMI 与 SPICE 模型索引的电力电子合集。
- **[mindar/awesome-pcb](https://github.com/mindar/awesome-pcb)** ![Stars](https://img.shields.io/github/stars/mindar/awesome-pcb?style=flat-square&label=Stars)
  - `元合集` `PCB/常用器件` | PCB 设计精选资源合集，含常见基础元器件与电源设计参考。
- **[piyushbag/awesome-pcb-workflow](https://github.com/piyushbag/awesome-pcb-workflow)** ![Stars](https://img.shields.io/github/stars/piyushbag/awesome-pcb-workflow?style=flat-square&label=Stars)
  - `元合集` `EDA/DFM/CI` | 覆盖 AI 辅助 EDA、SPICE 仿真到 DFM/制造 CI/CD 的 PCB 全链路工具合集。

---

## 国内生态与待补充方向

后续计划重点补全以下高价值方向（欢迎 PR 推荐）：

- **国产主控数字电源示例**：如基于 `STM32G4 / F334`、TI `C2000` 以及国产数字电源 MCU（极海、国民技术、兆易、沁恒等）的 PFC / LLC / 双向 DC-DC 工程。
- **立创开源广场（OSHWHub）精选电源工程**：高赞 USB PD 快充、可调数控电源、同步整流 Buck-Boost、微型逆变器（优先收录附带实测波形与 BOM 的项目）。
- **原厂经典 Application Notes 与手册精选**：TI、Infineon、MPS、ST、onsemi、ADI 等高价值中文/英文应用笔记索引。
- **AI × 仿真/EDA 新工具追踪**：QSPICE / PLECS / Simulink MCP Server 与端到端自动布线验证 Agent。

## 参与贡献

欢迎提交 Issue 或 Pull Request 补充新的开源仓库、AI 工具、数据集或修正失效链接！

- 请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解收录标准与格式要求。
- 也可以直接通过 [资源推荐 Issue 模板](.github/ISSUE_TEMPLATE/submit-resource.yml) 提交候选项目。

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

本仓库内容采用 [CC0 1.0 Universal](LICENSE) 协议发布，你可以自由复制、修改与分发。

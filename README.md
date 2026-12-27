# Awesome Power Electronics

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[中文](README.md) | [English](README_EN.md)

精选**泛电力电子**领域高质量开源项目、仿真与计算工具、磁性元件平台、数字电源与电机控制、储能/BMS 以及 **AI × 电力电子 / AI4EDA** 前沿工具合集。

> **收录原则**：重质不重量、面向工程落地与科研复现、尽量标注工具链/完整度与核心标签，避免沦为“死链书签夹”。欢迎通过 Issue 或 PR 补充你验证过的优秀项目！

---

## 目录

- [AI × 电力电子与 AI4EDA](#ai--电力电子与-ai4eda)
  - [AI 原生工作台与 Agent / MCP](#ai-原生工作台与-agent--mcp)
  - [代码即硬件（Code-as-Hardware）](#代码即硬件code-as-hardware)
  - [PINN / PANN、LLM 基准与磁学数据集](#pinn--pannllm-基准与磁学数据集)
- [仿真、建模与自动计算工具](#仿真建模与自动计算工具)
- [磁性元件设计与标准](#磁性元件设计与标准)
- [开源电源硬件](#开源电源硬件)
- [数字电源与构网/并网控制](#数字电源与构网并网控制)
- [电机驱动与电驱生态](#电机驱动与电驱生态)
- [新能源、储能与 BMS](#新能源储能与-bms)
- [学习资料、课程笔记与元合集](#学习资料课程笔记与元合集)
- [国内生态与待补充方向](#国内生态与待补充方向)
- [参与贡献](#参与贡献)

---

## AI × 电力电子与 AI4EDA

### AI 原生工作台与 Agent / MCP

- **[Open-Power-Electronics/OpenPE](https://github.com/Open-Power-Electronics/OpenPE)** ![Stars](https://img.shields.io/github/stars/Open-Power-Electronics/OpenPE?style=flat-square&label=Stars)
  - `AI原生工作台` `KiCad` `ngspice` `Pulsim` | 面向电力电子工程师的 AI 原生桌面工作台，直接围绕 KiCad 工程文件构建，内置 `ngspice` 瞬态仿真与 `Pulsim` 采样控制环路仿真，支持主流 AI Agent 协同设计。
- **[circuit-synth/mcp-kicad-sch-api](https://github.com/circuit-synth/mcp-kicad-sch-api)** ![Stars](https://img.shields.io/github/stars/circuit-synth/mcp-kicad-sch-api?style=flat-square&label=Stars)
  - `MCP` `KiCad` `AI Agent` | 基于 Model Context Protocol（MCP）的 KiCad 原理图操作服务，让 AI Agent 可通过自然语言检索符号库、放置器件与自动连线。
- **[PINN-agent/PINN-trainer](https://github.com/PINN-agent/PINN-trainer)** ![Stars](https://img.shields.io/github/stars/PINN-agent/PINN-trainer?style=flat-square&label=Stars)
  - `PINN` `Agent` `RAG` | 探索使用 LLM + RAG 决策闭环自动配置与调优物理信息神经网络（PINN），应对损失不平衡与多尺度 PDE 求解问题。

### 代码即硬件（Code-as-Hardware）

> 纯代码描述电路天然适配 LLM 生成、审查、版本控制与自动化 CI 验证。

- **[atopile/atopile](https://github.com/atopile/atopile)** ![Stars](https://img.shields.io/github/stars/atopile/atopile?style=flat-square&label=Stars)
  - `DSL` `KiCad` `AI友好` | 使用声明式 `.ato` 代码定义模块、器件参数、容差与断言，支持参数化选型与约束求解，并对接 KiCad 进行 PCB 布局。
- **[tscircuit/tscircuit](https://github.com/tscircuit/tscircuit)** ![Stars](https://img.shields.io/github/stars/tscircuit/tscircuit?style=flat-square&label=Stars)
  - `TypeScript/React` `Circuit JSON` `AI友好` | 用 React/TypeScript 编写电路并编译为 Circuit JSON，可动态渲染原理图、PCB 与 3D 视图，非常适合编程 Agent 直接生成与验证。

### PINN / PANN、LLM 基准与磁学数据集

- **[IEEE-PELS/awesome-PELS-open-source-ai-tools](https://github.com/IEEE-PELS/awesome-PELS-open-source-ai-tools)** ![Stars](https://img.shields.io/github/stars/IEEE-PELS/awesome-PELS-open-source-ai-tools?style=flat-square&label=Stars)
  - `权威合集` `IEEE PELS` `ML/RL` | IEEE 电力电子学会维护的开源 AI 工具导航，汇集数据集（MagNet 等）、PE-GPT、深度强化学习 MPC 与参数辨识工具。
- **[tusharpathaknyu/PowerElecLLM](https://github.com/tusharpathaknyu/PowerElecLLM)** ![Stars](https://img.shields.io/github/stars/tusharpathaknyu/PowerElecLLM?style=flat-square&label=Stars)
  - `LLM基准` `SPICE验证` `LangGraph` | 面向电力电子电路设计的 LLM 评测框架，以 SPICE 仿真作为端到端真值，包含微调流水线与设计修复 Agent 工作流。
- **[XinzeLee/PANN](https://github.com/XinzeLee/PANN)** ![Stars](https://img.shields.io/github/stars/XinzeLee/PANN?style=flat-square&label=Stars)
  - `PANN` `PE-GPT` `建模教程` | 物理信息人工神经网络（PANN）与 PE-GPT 相关代码和教程，面向可解释、轻量化及跨域迁移的电力电子建模与设计。
- **[ms140429/PIML_Converter](https://github.com/ms140429/PIML_Converter)** ![Stars](https://img.shields.io/github/stars/ms140429/PIML_Converter?style=flat-square&label=Stars)
  - `PIML` `参数辨识` `DC-DC` | IEEE TPEL 论文《Parameter Estimation of Power Electronic Converters with Physics-informed Machine Learning》官方代码与数据。
- **[PrincetonUniversity/magnet](https://github.com/PrincetonUniversity/magnet)** ![Stars](https://img.shields.io/github/stars/PrincetonUniversity/magnet?style=flat-square&label=Stars)
  - `磁学数据集` `Core Loss` `ML` | 普林斯顿大学发起的大规模功率磁芯损耗实测数据集与机器学习建模研究平台。
- **[upb-lea/mag-net-hub](https://github.com/upb-lea/mag-net-hub)** ![Stars](https://img.shields.io/github/stars/upb-lea/mag-net-hub?style=flat-square&label=Stars)
  - `MagNet工具箱` `基准模型` | 帕德博恩大学（LEA）维护的 MagNet Toolkit，提供统一 API 与 IEEE PELS MagNet 挑战赛认证神经网络模型集合。
- **[moetomg/magnet-engine](https://github.com/moetomg/magnet-engine)** ![Stars](https://img.shields.io/github/stars/moetomg/magnet-engine?style=flat-square&label=Stars)
  - `磁学建模` `ML` | 面向功率磁芯损耗与材料特性预测的开源机器学习建模引擎。

---

## 仿真、建模与自动计算工具

- **[lgili/Pulsim](https://github.com/lgili/Pulsim)** ![Stars](https://img.shields.io/github/stars/lgili/Pulsim?style=flat-square&label=Stars)
  - `C++23` `Python` `高速开关仿真` | 专为开关电源与电力电子设计的分段线性状态空间仿真器，通过缓存开关组合状态矩阵避免传统 SPICE 反复全量 LU 分解。
- **[GeckoCIRCUITS](https://github.com/GeckoCIRCUITS)**
  - `GPLv3` `电热控耦合` `交互式` | 专为电力电子优化的开源快速电路仿真器，集成了电路、热模型与控制系统仿真能力。
- **[PySpice-org/PySpice](https://github.com/PySpice-org/PySpice)** ![Stars](https://img.shields.io/github/stars/PySpice-org/PySpice?style=flat-square&label=Stars)
  - `Python` `Ngspice` `Xyce` | 将 Python 与 Ngspice/Xyce 打通的面向对象接口，便于脚本化参数扫描、批处理仿真与 Matplotlib/NumPy 后处理。
- **[Leandro-Bertoluzzi/pyspice-power-electronics](https://github.com/Leandro-Bertoluzzi/pyspice-power-electronics)** ![Stars](https://img.shields.io/github/stars/Leandro-Bertoluzzi/pyspice-power-electronics?style=flat-square&label=Stars)
  - `示例脚本` `PySpice` `Docker` | 基于 PySpice、Ngspice 与 Matplotlib 的电力电子变换器仿真示例集。

---

## 磁性元件设计与标准

- **[OpenMagnetics/MKF](https://github.com/OpenMagnetics/MKF)** ![Stars](https://img.shields.io/github/stars/OpenMagnetics/MKF?style=flat-square&label=Stars)
  - `C++核心` `损耗/热分析` `开源磁学` | OpenMagnetics（Magnetics Knowledge Foundation）核心仿真引擎，涵盖变压器、电感、扼流圈的物理模型、损耗计算与热分析。
- **[OpenMagnetics/PyOpenMagnetics](https://github.com/OpenMagnetics/PyOpenMagnetics)** ![Stars](https://img.shields.io/github/stars/OpenMagnetics/PyOpenMagnetics?style=flat-square&label=Stars)
  - `Python` `拓扑向导` `SPICE导出` | OpenMagnetics Python 绑定，支持 Flyback、LLC、Buck、Boost、DAB 等常见拓扑磁元件辅助设计与 SPICE 导出。
- **[Power-Supply-Manufacturers-Association/MAS](https://github.com/Power-Supply-Manufacturers-Association/MAS)** ![Stars](https://img.shields.io/github/stars/Power-Supply-Manufacturers-Association/MAS?style=flat-square&label=Stars)
  - `数据标准` `PSMA` `厂商中立` | 面向磁元件设计与仿真的数据模型标准（Magnetics Analysis Schema），与 OpenMagnetics 生态深度协同。

---

## 开源电源硬件

- **[eez-open/modular-psu](https://github.com/eez-open/modular-psu)** ![Stars](https://img.shields.io/github/stars/eez-open/modular-psu?style=flat-square&label=Stars)
  - `可调程控电源` `模块化` `测试测量` | 知名的开源模块化实验室电源与测控平台（EEZ BB3 / H24005 生态）。
- **[Staok/PowerBar](https://github.com/Staok/PowerBar)** ![Stars](https://img.shields.io/github/stars/Staok/PowerBar?style=flat-square&label=Stars)
  - `中文开源` `开关电源` `含仿真与原理图` | 大功率多路输出可调开关电源项目，包含 Multisim 模拟、双环控制仿真与硬件原理图资料。

---

## 数字电源与构网/并网控制

- **[ATayebi/GridFormingConverters](https://github.com/ATayebi/GridFormingConverters)** ![Stars](https://img.shields.io/github/stars/ATayebi/GridFormingConverters?style=flat-square&label=Stars)
  - `构网型` `MATLAB/Simulink` `IEEE 9节点` | 构网型变流器（Droop、VSM、dVOC）控制策略实现与仿真基准模型。
- **[microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc](https://github.com/microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc)** ![Stars](https://img.shields.io/github/stars/microchip-pic-avr-solutions/mchv230vac1.5kw-33ck64mc105-pmsm-foc-pll-pfc?style=flat-square&label=Stars)
  - `原厂参考设计` `1.5kW` `PFC+FOC` `dsPIC` | Microchip 官方 230VAC/1.5kW 数字 PFC 与无感 PMSM FOC 联合控制方案。
- **[mathworks/FOC-of-PMSM](https://github.com/mathworks/FOC-of-PMSM)** ![Stars](https://img.shields.io/github/stars/mathworks/FOC-of-PMSM?style=flat-square&label=Stars)
  - `MBD` `Simulink` `C2000/STM32` | 面向嵌入式代码生成的永磁同步电机 FOC 参考模型与工程模板。

---

## 电机驱动与电驱生态

- **[simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC)** ![Stars](https://img.shields.io/github/stars/simplefoc/Arduino-FOC?style=flat-square&label=Stars)
  - `入门友好` `BLDC/步进` `跨平台` | SimpleFOC 核心库，支持 Arduino / STM32 / ESP32 / Teensy 等多平台快速跑通磁场定向控制（FOC）。
- **[vedderb/bldc](https://github.com/vedderb/bldc)** ![Stars](https://img.shields.io/github/stars/vedderb/bldc?style=flat-square&label=Stars)
  - `VESC` `高动态` `BLDC/PMSM` | 知名的开源高性能电调（VESC）固件，配合 VESC Tool 广泛用于滑板、电摩、机器人等电驱场景。
- **[odriverobotics/ODrive](https://github.com/odriverobotics/ODrive)** ![Stars](https://img.shields.io/github/stars/odriverobotics/ODrive?style=flat-square&label=Stars)
  - `伺服驱动` `STM32` `高精度` | 开源高性能无刷伺服电机控制器，覆盖位置/速度/力矩闭环控制，常用于机器人与 CNC。
- **[jsphuebner/stm32-sine](https://github.com/jsphuebner/stm32-sine)** ![Stars](https://img.shields.io/github/stars/jsphuebner/stm32-sine?style=flat-square&label=Stars)
  - `车规逆变器` `OpenInverter` `STM32` `EV改装` | OpenInverter 项目核心主控固件，面向三相电机驱动及新能源车逆变器（如 Prius / Leaf / BMW）改装控制。

---

## 新能源、储能与 BMS

- **[foxBMS/foxbms-2](https://github.com/foxBMS/foxbms-2)** ![Stars](https://img.shields.io/github/stars/foxBMS/foxbms-2?style=flat-square&label=Stars)
  - `BMS` `高压锂电` `FreeRTOS` `工业/车规` | 弗劳恩霍夫 IISB 开发的模块化开源电池管理系统研发平台，含软硬件架构设计。
- **[LibreSolar/charge-controller-firmware](https://github.com/LibreSolar/charge-controller-firmware)** ![Stars](https://img.shields.io/github/stars/LibreSolar/charge-controller-firmware?style=flat-square&label=Stars)
  - `MPPT` `PWM` `光储微网` | LibreSolar 开源太阳能充放电控制器固件，支持 ThingSet 协议与直流微网互联。
- **[LibreSolar/bms-firmware](https://github.com/LibreSolar/bms-firmware)** ![Stars](https://img.shields.io/github/stars/LibreSolar/bms-firmware?style=flat-square&label=Stars)
  - `BMS` `bq769x0/bq769x2` `开源固件` | 面向中小功率储能电池组的开源 BMS 固件项目。
- **[owntech](https://github.com/owntech)**
  - `模块化变换器` `智能微网` `教学/科研` | 面向可再生能源与微电网研究的可堆叠模块化开源电力电子硬件与软件生态。

---

## 学习资料、课程笔记与元合集

- **[Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware](https://github.com/Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware)** ![Stars](https://img.shields.io/github/stars/Awesome-Embedded-Learning-Studio/Tutorial_AwesomeHardware?style=flat-square&label=Stars)
  - `中文笔记` `Erickson教材` `入门/进阶` | 含电源与功率变换专题笔记，以经典教材《Fundamentals of Power Electronics》为脉络推导核心拓扑原理。
- **[upb-lea/awesome-open-source-power-electronics](https://github.com/upb-lea/awesome-open-source-power-electronics)** ![Stars](https://img.shields.io/github/stars/upb-lea/awesome-open-source-power-electronics?style=flat-square&label=Stars)
  - `英文元合集` `学术/仿真` | 帕德博恩大学 LEA 组维护的电力电子开源工具总汇。
- **[GaetanoLongo/PowerElectronics](https://github.com/GaetanoLongo/PowerElectronics)** ![Stars](https://img.shields.io/github/stars/GaetanoLongo/PowerElectronics?style=flat-square&label=Stars)
  - `英文元合集` `SMPS/SPICE/磁学` | 偏综合学习资料、Python 辅助脚本、EMC/EMI 与 SPICE 模型索引的电力电子合集。

---

## 国内生态与待补充方向

后续计划重点补全以下高价值方向（欢迎 PR 推荐）：

- **国产主控数字电源示例**：如基于 `STM32G4 / F334`、TI `C2000` 以及国产数字电源 MCU（极海、国民技术、兆易、沁恒等）的 PFC / LLC / 双向 DC-DC 工程。
- **立创开源广场（OSHWHub）精选电源工程**：高赞 USB PD 快充、可调数控电源、同步整流 Buck-Boost、微型逆变器（优先收录附带实测波形与 BOM 的项目）。
- **环路补偿与自动计算工具**：2P2Z/3P3Z 补偿器计算器、LLC 谐振腔增益曲线脚本、反激/正激变压器绕制计算工具。
- **EMC / EMI、热设计与安规**：滤波设计脚本、PCB 功率回路 Layout 规范、原厂经典 Application Notes 精选（TI、Infineon、MPS、ST、onsemi 等）。
- **AI × EDA 新工具追踪**：KiCad / LTspice / PLECS / Simulink 的 MCP Server、原理图审查 Agent、器件选型与 Datasheet 解析工具。

---

## 参与贡献

欢迎提交 Issue 或 Pull Request 补充新的开源仓库、AI 工具、数据集或修正失效链接！

- 请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解收录标准与格式要求。
- 也可以直接通过 [资源推荐 Issue 模板](.github/ISSUE_TEMPLATE/submit-resource.yml) 提交候选项目。

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

本仓库内容采用 [CC0 1.0 Universal](LICENSE) 协议发布，你可以自由复制、修改与分发。

<p align="center">
  <img src="icon/OpenColink-horizontal.gif" alt="OpenColink" width="960">
</p>


<p align="center">
  面向 <strong>Physical-AI 数据采集</strong> 与 <strong>设备协同</strong> 的开放通信系统。
</p>

<p align="center">
  <a href="LICENSES/LICENSING.md">授权政策</a> &middot;
  <a href="LICENSES/OPEN_SOURCE_MANIFEST.yml">开源发布清单</a> &middot;
  <a href="LICENSES/OPEN_DEVELOPMENT_NOTE.md">开放开发说明</a> &middot;
  <a href="README.md">English</a>
</p>

> **发布状态：** 预告 / 内测。当前公开清单尚未指定任何适用 Apache-2.0 的组件。

## 我们期望做什么

1. **OpenColink** 旨在为 [**物理AI（Physical-AI）**](doc/Physical-AI-in-Communications.md) 和[**多智能体（Multi Agents）协同**](doc/Multi-Agent-Collaboration-in-Communications.md)在**智能自组网领域**构建 **公共通信基础设施**；
2. **OpenColink** 旨在开源一套 **可部署、可验证、可持续演进的通信系统**，提供 **数据采集、设备接入、现场组网和可靠传输** 能力。系统覆盖 **Layer1-4 四层** 的采集、接入、调度、组网和转发，提供 **端到端和各层纵向传输接口**；
3. 各层均由 **大量模块** 组成。项目将按 **模块和发布版本** 逐步整理、验证和开放，预计周期 **约四年**；
4. 除 **商业秘密、第三方权利** 或其他不宜公开的内容外，**接口** 与部分面向开源发布的 **源码** 将陆续提供。实际发布范围和适用许可以 **开源发布清单** 为准。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="arch/OpenColink-Architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="arch/OpenColink-Architecture.svg">
    <img src="arch/OpenColink-Architecture.svg" alt="OpenColink 系统架构图（箭头与模块连接已更新）" width="100%">
  </picture>
</p>
<p align="center"><sub>OpenColink 当前系统架构图 · 箭头与模块连接已按最新 Draw.io 源文件更新</sub></p>

## 我们已经做了什么（预览）

以下不是概念设计或单点演示：通信栈、终端硬件、组网链路和现场测试均已完成实际
实现与验证，并已组成可运行的系统。

### 系统与软件

| 完成项 | 已实现内容 | 验证与当前状态 |
| --- | --- | --- |
| **四层通信系统集成** | **Layer1-4 四层**及层间接口均已完成集成；设备接入、数据采集、链路调度、网络转发和上层应用已构成完整工作链路。 | 已完成 **公里级单跳及多跳视频传输验证**；该距离不与高功率商用设备作直接比较。 |
| **物理层波形与基带实现** | **IEEE 802.11b、IEEE 802.11g、IEEE 802.11n（商业兼容）**及多类特种物理层基带均已实现；波形、调制和基带处理采用**插槽式结构**。 | 已完成实际链路建立与数据传输验证。 |
| **MAC 层三种工作模式** | **TDMA、CSMA-CA（商业 WiFi 4 兼容）和 Hybrid** 均已实现，并配套**自有站点管理协议**；覆盖时隙与信道访问、站点状态、上下行调度和多节点协同。 | 三种模式及配套站点管理协议均已完成验证，并已在系统中运行。 |
| **自组织网络与多跳转发** | 参考 **OLSRv2** 和 **BATMAN-Adv** 实现兼容的自有网络层协议；已实现邻居发现、拓扑维护、路由选择和多跳转发。 | 已完成**无固定基础设施条件下的实际组网验证**。 |
| **传输层与配套工具** | 已完成视频、波形及其他采集数据的应用传输；现有 **GUI** 已用于硬件配置、波形加载、链路状态查看、网络监控和测试辅助。 | 配套工具已投入使用，多套 GUI 的**统一整合仍在进行**。 |

<p align="center">
  <img src="pic/banner/system-software-banner.png" alt="系统架构与波形 GUI 上位机" width="100%">
</p>
<p align="center"><sub>系统架构 · 波形 GUI 上位机</sub></p>

### 组网与外场验证

**已完成多场景外场验证。** **室内、楼间、空旷路段和楼道**的多点组网、多跳传输与远距离链路测试均已完成，覆盖**遮挡、距离变化和多节点协同**条件；路线、节点位置和逐步拉距过程均已记录。

<p align="center">
  <img src="pic/banner/network-field-banner.png" alt="室内、外场、空旷路段与楼道多点多跳测试" width="100%">
</p>
<p align="center"><sub>室内多点组网 · 外场楼间多点组网 · 空旷路段多点多跳 · 楼道内远距离多跳</sub></p>

<p align="center">
  <img src="pic/banner/network-distance-banner.png" alt="楼道内远距离多跳测试路线与距离示意" width="100%">
</p>
<p align="center"><sub>楼道内远距离多跳测试路线 · 单跳链路逐步拉距测试示意</sub></p>

### 硬件与射频验证

**已完成三代（截至 2023）终端硬件迭代。** 第一代单模终端完成射频测试与信道采集能力建设；第二代完成主控升级并加入功率放大能力；第三代完成收发器性能与可用带宽升级。三代实物终端已经覆盖从**射频采集、终端控制到宽带收发**的核心环节。

<p align="center">
  <img src="pic/硬件终端迭代时间线.png" alt="OpenColink 硬件终端迭代时间线" width="100%">
</p>
<p align="center"><sub>硬件终端迭代：2019.12 至 2022.1</sub></p>

**已完成收发链路、物理层波形与整机联调。** 自有 **BICT-v3 射频传输终端**、**HW-AirEngine 系列设备**和配套仪器均已投入测试。**Layer1-4 接口**已在这些平台完成验证，并已支撑现场组网、视频传输与 **Physical-AI 数据采集测试**。

<p align="center">
  <img src="pic/banner/hardware-verification-banner.png" alt="BICT-v3、HW-AirEngine 设备与物理层测试" width="100%">
</p>
<p align="center"><sub>BICT-v3 射频传输终端 · HW-AirEngine-6761-21E-01/02 · 物理层测试</sub></p>

## 我们的技术背景

| 层级 / 方向 | 能力概述 | 覆盖内容 |
| --- | --- | --- |
| **硬件设计** | 射频、终端与测试系统设计 | **多 Bits-RIS 阵面**；**Sub6G 射频与功放系统**；**毫米波与 Sub6G SDR 终端**；无人测试系统与多场景测试系统 |
| **物理层（L1）** | 标准兼容与非标基带定制 | 扩频、调频、线性调频、非 IEEE 标准化 OFDM；**IEEE 802.11b/g/n/ax**；各类卫通基带 |
| **MAC 层（L2）** | 多模式介质访问与站点管理 | **Aloha、标准 WiFi 4 MAC、TDMA、Hybrid-MAC**，以及配套站点管理机制 |
| **IP（L3）** | 分布式路由、拓扑与功率管理 | 参考 **OLSRv2 与 BATMAN-Adv** 的增强型自有路由协议、拓扑管理和功率自动管理 |
| **传输层（L4）** | 标准与私有传输协议 | **标准 UDP** 及其他私有传输层协议 |
| **应用层（L5）** | 多类型数据采集与传输 | **图像压缩编码**、各类传感器数据、定位信息和语音传输 |

## 项目治理与授权

本仓库采用**组件和发布版本级授权**。公开访问或可见源代码本身不产生 **Apache-2.0 授权**；未在开源发布清单中明确指定的材料默认保持**专有**。

### 授权规则

| 材料 | 授权状态 | 依据 |
| --- | --- | --- |
| 未在清单中明确指定的材料 | **默认专有** | [Licensing Policy](LICENSES/LICENSING.md) |
| 清单明确记录的组件、路径、制品和发布版本 | **Apache-2.0** | [Open-Source Manifest](LICENSES/OPEN_SOURCE_MANIFEST.yml) |
| 专有材料的商业权利 | 以已签署协议和适用 **Order Form** 为准 | [Commercial License Agreement Template](LICENSES/OpenColink-Commercial-License-Agreement-TEMPLATE.md) |

**Apache-2.0 发布**须在**不可变 tag**下完成，并附带规定的源文件或制品通知、许可证文本和第三方声明。具体流程以英文 [Licensing Policy](LICENSES/LICENSING.md#release-procedure) 为准。

### 仓库文件

| 文件 | 作用 |
| --- | --- |
| [Repository License Notice](LICENSE) | 说明仓库整体的混合授权声明。 |
| [Licensing Policy](LICENSES/LICENSING.md) | 定义如何识别专有材料和 Apache-2.0 材料。 |
| [Open-Source Manifest](LICENSES/OPEN_SOURCE_MANIFEST.yml) | 有意作出的 Apache-2.0 发布的权威记录。 |
| [Apache License 2.0](LICENSES/Apache-2.0.txt) | 明确指定为 Apache-2.0 的材料所使用的标准许可证文本。 |
| [Open Development Note](LICENSES/OPEN_DEVELOPMENT_NOTE.md) | 对项目可持续开放开发方式的非约束性说明。 |
| [Commercial License Agreement Template](LICENSES/OpenColink-Commercial-License-Agreement-TEMPLATE.md) | 可针对特定授权需求调整的公开、非约束性参考模版。 |

<p align="center">
  <a href="https://repobeats.com/Chsier/OpenColink?theme=dark&amp;size=large&amp;period=14">
    <img src="https://repobeats.com/Chsier/OpenColink?theme=dark&amp;size=large&amp;period=14" alt="OpenColink 过去 14 天的仓库活动">
  </a>
</p>

<p align="center">
  <img src="icon/OpenColink-horizontal.gif" alt="OpenColink" width="960">
</p>

<p align="center">
  An open communications system for <strong>Physical-AI data acquisition</strong> and <strong>device coordination</strong>.
</p>

<p align="center">
  <a href="LICENSES/LICENSING.md">Licensing Policy</a> &middot;
  <a href="LICENSES/OPEN_SOURCE_MANIFEST.yml">Open-Source Manifest</a> &middot;
  <a href="LICENSES/OPEN_DEVELOPMENT_NOTE.md">Open Development Note</a> &middot;
  <a href="README.zh-CN.md">简体中文</a>
</p>

> **Release status:** Preview / internal testing. The public manifest currently designates no component under Apache-2.0.

## What We Want to Do

1. **OpenColink** aims to build **public communications infrastructure** for [**Physical AI**](doc/Physical-AI-in-Communications.md) and [**Multi-Agent Collaboration**](doc/Multi-Agent-Collaboration-in-Communications.md) in intelligent self-organizing networks.
2. **OpenColink** aims to release a **deployable, verifiable, and continuously evolvable communications system** that provides **data acquisition, device access, field networking, and reliable transport**. The system covers acquisition, access, scheduling, networking, and forwarding across **Layers 1-4**, with **end-to-end and vertical interfaces across layers**.
3. Every layer contains **many modules**. The project will be organized, verified, and opened in batches by **module and release version**, with an initial overall period of approximately **four years**.
4. Except for **trade secrets, third-party rights**, and other material unsuitable for publication, **interfaces** and selected **open-source release code** will be provided progressively. The exact scope and applicable license for each release are defined by the **Open-Source Manifest**.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="arch/OpenColink-Architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="arch/OpenColink-Architecture.svg">
    <img src="arch/OpenColink-Architecture.svg" alt="OpenColink system architecture" width="100%">
  </picture>
</p>
<p align="center"><sub>Current OpenColink architecture, updated from the latest Draw.io source</sub></p>

## What We Have Already Built

This is not a conceptual design or a single-point demonstration. The communications stack, terminal hardware, networking links, and field tests have been implemented, verified, and assembled into a runnable system.

### System and Software

| Completed area | Implemented capability | Verification and current state |
| --- | --- | --- |
| **Four-layer communications integration** | **Layers 1-4** and their interfaces are integrated. Device access, data acquisition, link scheduling, network forwarding, and higher-layer applications form a complete working path. | **Kilometer-scale** single-hop and multi-hop video transmission has been verified; this range is not intended as a direct comparison with high-power commercial equipment. |
| **Physical-layer waveforms and baseband** | **IEEE 802.11b, IEEE 802.11g, IEEE 802.11n (commercial compatibility)** and multiple specialized PHY basebands are implemented. Waveform, modulation, and baseband processing use a **slot-based structure**. | Physical link establishment and data transmission have been verified. |
| **Three MAC operating modes** | **TDMA, CSMA-CA (commercial Wi-Fi 4 compatibility), and Hybrid** are implemented with a **proprietary station-management protocol**, covering channel access, station state, and uplink/downlink scheduling. | All three modes and the station-management protocol have been verified and are running in the system. |
| **Self-organizing networking and multi-hop forwarding** | A compatible proprietary network-layer protocol was implemented with reference to **OLSRv2** and **BATMAN-Adv**, including neighbor discovery, topology maintenance, route selection, and multi-hop forwarding. | Real network formation without fixed infrastructure has been verified. |
| **Transport layer and supporting tools** | Video, waveform, and other acquisition data can be transported. Existing **GUIs** support hardware configuration, waveform loading, link-state viewing, network monitoring, and test assistance. | Supporting tools are in use; unified integration of multiple GUIs is still in progress. |

<p align="center">
  <img src="pic/banner/system-software-banner.png" alt="System architecture and waveform GUI" width="100%">
</p>
<p align="center"><sub>System architecture and waveform GUI</sub></p>

### Networking and Field Validation

**Multi-scenario field validation is complete.** Indoor, inter-building, open-area, and corridor tests covered multi-point networking, multi-hop transmission, and long-distance links under **obstruction, changing distance, and multi-node coordination**. Routes, node positions, and step-by-step distance measurements were recorded.

<p align="center">
  <img src="pic/banner/network-field-banner.png" alt="Indoor, field, open-area, and corridor multi-hop tests" width="100%">
</p>
<p align="center"><sub>Indoor networking, inter-building networking, open-area multi-hop, and corridor long-distance multi-hop</sub></p>

<p align="center">
  <img src="pic/banner/network-distance-banner.png" alt="Corridor long-distance multi-hop route and distance test" width="100%">
</p>
<p align="center"><sub>Corridor long-distance multi-hop route and progressive single-hop distance test</sub></p>

### Hardware and RF Validation

**Three generations of terminal hardware have been completed (through 2023).** The first single-mode terminal established RF testing and channel-acquisition capabilities; the second upgraded the controller and added power amplification; the third upgraded transceiver performance and usable bandwidth. The three generations cover the core chain from **RF acquisition and terminal control to wideband transmission**.

<p align="center">
  <img src="pic/硬件终端迭代时间线.png" alt="OpenColink terminal hardware evolution" width="100%">
</p>
<p align="center"><sub>Terminal hardware evolution: December 2019 to January 2022</sub></p>

**Transceiver links, PHY waveforms, and system integration have been completed.** Proprietary **BICT-v3 RF transmission terminals**, **HW-AirEngine devices**, and supporting instruments have been put into testing. **Layer1-4 interfaces** have been verified on these platforms and have supported field networking, video transmission, and **Physical-AI data-acquisition tests**.

<p align="center">
  <img src="pic/banner/hardware-verification-banner.png" alt="BICT-v3, HW-AirEngine devices, and PHY tests" width="100%">
</p>
<p align="center"><sub>BICT-v3 RF transmission terminal, HW-AirEngine-6761-21E-01/02, and PHY testing</sub></p>

## Our Technical Background

| Layer / direction | Capability | Coverage |
| --- | --- | --- |
| **Hardware design** | RF, terminal, and test-system design | **Multi-Bits-RIS arrays**, **Sub-6 GHz RF and power-amplifier systems**, **millimeter-wave and Sub-6 GHz SDR terminals**, unattended test systems, and multi-scenario test systems |
| **Physical layer (L1)** | Standard-compatible and custom baseband design | Spread spectrum, FM, chirp, non-IEEE OFDM, **IEEE 802.11b/g/n/ax**, and satellite-communications basebands |
| **MAC layer (L2)** | Multi-mode medium access and station management | **Aloha, standard Wi-Fi 4 MAC, TDMA, Hybrid-MAC**, and supporting station-management mechanisms |
| **IP (L3)** | Distributed routing, topology, and power management | Enhanced proprietary routing, topology management, and automatic power management based on **OLSRv2 and BATMAN-Adv** |
| **Transport layer (L4)** | Standard and proprietary transport protocols | **Standard UDP** and other proprietary transport protocols |
| **Application layer (L5)** | Multi-type data acquisition and transport | **Image compression and coding**, sensor data, positioning information, and voice transport |

## Project Governance and Licensing

This repository uses **component- and release-level licensing**. Public access or visible source code does not itself grant an **Apache-2.0 license**; material not expressly listed in the Open-Source Manifest remains **proprietary by default**.

### Licensing Rules

| Material | License status | Basis |
| --- | --- | --- |
| Material not expressly listed in the manifest | **Proprietary by default** | [Licensing Policy](LICENSES/LICENSING.md) |
| Components, paths, artifacts, and release versions expressly recorded in the manifest | **Apache-2.0** | [Open-Source Manifest](LICENSES/OPEN_SOURCE_MANIFEST.yml) |
| Commercial rights for proprietary material | Governed by a completed agreement and applicable **Order Form** | [Commercial License Agreement Template](LICENSES/OpenColink-Commercial-License-Agreement-TEMPLATE.md) |

An **Apache-2.0 release** must be made under an **immutable tag** and include the required source or artifact notices, license text, and third-party notices. The detailed process is defined in the English [Licensing Policy](LICENSES/LICENSING.md#release-procedure).

### Repository Documents

| Document | Purpose |
| --- | --- |
| [Repository License Notice](LICENSE) | Explains the repository-wide mixed-license notice. |
| [Licensing Policy](LICENSES/LICENSING.md) | Defines how proprietary and Apache-2.0 material is identified. |
| [Open-Source Manifest](LICENSES/OPEN_SOURCE_MANIFEST.yml) | Authoritative record of deliberate Apache-2.0 releases. |
| [Apache License 2.0](LICENSES/Apache-2.0.txt) | Standard license text for expressly designated Apache-2.0 material. |
| [Open Development Note](LICENSES/OPEN_DEVELOPMENT_NOTE.md) | Non-binding description of the project's sustainable open-development approach. |
| [Commercial License Agreement Template](LICENSES/OpenColink-Commercial-License-Agreement-TEMPLATE.md) | Public, non-binding reference template for specific authorization needs. |

<p align="center">
  <a href="https://repobeats.com/Chsier/OpenColink?theme=dark&amp;size=large&amp;period=14">
    <img src="https://repobeats.com/Chsier/OpenColink?theme=dark&amp;size=large&amp;period=14" alt="OpenColink repository activity over the last 14 days">
  </a>
</p>

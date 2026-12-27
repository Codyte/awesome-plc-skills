# Awesome PLC Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of **AI agent skills, deterministic CLIs, MCP bridges, verification frameworks, and protocol gateways** for **PLC, HMI, and industrial automation engineering** — Siemens TIA Portal, CODESYS, Rockwell Studio 5000, Beckhoff TwinCAT, Mitsubishi, Elipse E3, Modbus, and OPC UA/DA.

Designed for engineers using coding agents (**Claude Code, Codex, Cursor, Windsurf, GitHub Copilot, Antigravity**) on real industrial control projects.

**Scope:**
- **Agent skills & deterministic CLIs** connecting coding agents to vendor engineering APIs (TIA Portal Openness, CODESYS scripting, SCADA/HMI tools).
- **MCP servers & protocol bridges** for live commissioning, simulation, and diagnostics (Modbus TCP/RTU, OPC DA/UA, EtherNet/IP CIP, ADS, S7, MC Protocol).
- **Unit testing, compilers, and static-analysis tools** for deterministic AI verification loops.
- **Agent-readable industrial formats & standards** (SimaticML, PLCopen XML, L5X, OPC UA, ISA-101).

**Out of scope:** marketing pages without runnable software, generic IIoT/BI dashboards, and unverified prompt collections.

> **Safety first.** PLC code controls physical machinery. AI agents are draft generators, not engineering authorities. Always enforce dry-run previews, compile gates, simulation (PLCSIM / SoftPLC), and human review before downloading to any controller. Safety functions belong in certified safety hardware (safety relays / F-PLC) and hardwired interlocks.

## Contents

- [Quick Comparison](#quick-comparison)
- [Siemens TIA Portal](#siemens-tia-portal)
- [CODESYS & Multi-OEM IEC 61131-3](#codesys--multi-oem-iec-61131-3)
- [Rockwell Automation / Studio 5000](#rockwell-automation--studio-5000)
- [Beckhoff TwinCAT](#beckhoff-twincat)
- [Mitsubishi & Multi-Vendor Drivers](#mitsubishi--multi-vendor-drivers)
- [SCADA & HMI](#scada--hmi)
- [Industrial Protocols & Commissioning (Modbus / OPC)](#industrial-protocols--commissioning-modbus--opc)
- [Unit Testing, Static Analysis & Open IEC 61131-3](#unit-testing-static-analysis--open-iec-61131-3)
- [Official Vendor AI Copilots & CLI Tools](#official-vendor-ai-copilots--cli-tools)
- [Agent-Readable Formats & Standards](#agent-readable-formats--standards)
- [Before Connecting an Agent to a Real Project](#before-connecting-an-agent-to-a-real-project)
- [Contributing](#contributing)
- [Disclosure](#disclosure)

---

## Quick Comparison

| Tool | Platforms | Interface | Dry-Run / Transactions | Execution | License / Model |
|---|---|---|---|---|---|
| [Tia-Portal-CLI](https://github.com/Codyte/Tia-Portal-CLI) | Siemens TIA Portal V19–V21, WinCC Classic/Unified, PLCSIM Adv | CLI (388 JSON verbs) + Skill | Dry-run default, `--rehearse`, `--atomic` | 100% Local (Windows) | Commercial (14-day trial) |
| [TIA_Portal_Openness_MCP](https://github.com/bulaofen0036-coder/TIA_Portal_Openness_MCP) | Siemens TIA Portal V20–V21 | MCP + CLI + Skills | Git version control | Local (Windows) | MIT |
| [tiaportal-mcp](https://github.com/heilingbrunner/tiaportal-mcp) | Siemens TIA Portal | MCP Server | Compile checks | Local (Windows) | MIT |
| [Codesys-CLI](https://github.com/Codyte/Codesys-CLI) | CODESYS V3.5 & 10+ OEM IDEs | CLI (53 JSON verbs) + Skill | Dry-run default, Ring 0/1/2 | 100% Local (Windows) | Commercial (14-day trial) |
| [codesys-mcp-toolkit](https://github.com/johannesPettersson80/codesys-mcp-toolkit) | CODESYS V3.5 | MCP Server | Scripting API | Local (Windows) | MIT |
| [Elipse-CLI](https://github.com/Codyte/Elipse-CLI) | Elipse E3 SCADA | CLI (47 JSON verbs) + Skill | Dry-run default | 100% Local (Windows) | Commercial |
| [Modbus-Studio](https://github.com/Codyte/Modbus-Studio) | Modbus TCP/RTU, OPC DA/UA | Local API + MCP (`stdio`/HTTP) + GUI | Read-only default + UI Safe Write | 100% Local (`127.0.0.1`) | MIT (Free) |

---

## Siemens TIA Portal

- [Tia-Portal-CLI](https://github.com/Codyte/Tia-Portal-CLI) *(Commercial, 14-day trial, on-prem)* — Deterministic CLI & agent skill over TIA Portal Openness (V19–V21): 388 JSON verbs across Ring 0 (offline XML/index/rules/HMI preview), Ring 1 (live Openness with `--rehearse` and `--atomic` transactions), and Ring 2 (PLCSIM Advanced). Covers LAD/SCL blocks, DBs, UDTs, PROFINET hardware, SINAMICS drives, Motion, WinCC Classic & Unified, Safety, and Multiuser. Dry-run by default. ([AGENTS.md](https://github.com/Codyte/Tia-Portal-CLI/blob/main/docs/AGENTS.md) · [VERBS.md](https://github.com/Codyte/Tia-Portal-CLI/blob/main/docs/VERBS.md))
- [TIA_Portal_Openness_MCP](https://github.com/bulaofen0036-coder/TIA_Portal_Openness_MCP) *(Open source, MIT)* — MCP server driving TIA Portal V20/V21 through Openness for MCP clients (Cursor, VS Code, Claude Desktop), with declarative CLI, skills, and Git version control.
- [tiaportal-mcp](https://github.com/heilingbrunner/tiaportal-mcp) *(Open source, MIT)* — MCP server for TIA Portal project browsing, block import/export, and compilation.
- [tia-portal-mcp](https://github.com/Czarnak/tia-portal-mcp) *(Open source, MIT)* — MCP server focused on LLM and agent workflows around Siemens TIA Portal.
- [vscode-tiaportal-mcp](https://github.com/heilingbrunner/vscode-tiaportal-mcp) *(Open source, MIT)* — VS Code extension exposing TIA Portal operations to AI agents over MCP.
- [tiacommander-mcp](https://github.com/a4webdev/tiacommander-mcp) *(Source-available)* — Connects MCP-capable assistants to TIA Portal Openness.
- [tia-copilot-genai-bridge](https://github.com/feelautom/tia-copilot-genai-bridge) *(Open source, MIT)* — Bridges generative AI to TIA Portal for SCL generation and project-structure inspection.
- [Smart200-MicroWIN-MCP](https://github.com/bulaofen0036-coder/Smart200-MicroWIN-MCP) *(Source-available)* — MCP engine for Siemens S7-200 SMART / STEP 7-MicroWIN projects.
- [TiaMcpXE](https://github.com/DataLogXE/TiaMcpXE) *(Open source, MPL-2.0)* — MCP server for TIA Portal V19–V21 (Openness), PLCSIM and S7 CPUs; reads project files and STEP 7 V5 projects without TIA Portal. Runs locally on Windows; online access only to PLC addresses released by the user, read and write separately.

## CODESYS & Multi-OEM IEC 61131-3

- [Codesys-CLI](https://github.com/Codyte/Codesys-CLI) *(Commercial, 14-day trial, on-prem)* — Deterministic CLI & agent skill for CODESYS V3.5 and multi-OEM IDEs (Altus MasterTool, Schneider Machine Expert, WAGO, WEG, ABB, Eaton, Festo, Turck, Lenze, Bosch Rexroth): 53 JSON verbs across Ring 0 offline PLCopen XML/ST analysis, Ring 1 headless IDE scripting, and Ring 2 SoftPLC/OPC UA simulation. Dry-run by default. ([AGENTS.md](https://github.com/Codyte/Codesys-CLI/blob/main/docs/AGENTS.md) · [VERBS.md](https://github.com/Codyte/Codesys-CLI/blob/main/docs/VERBS.md))
- [codesys-mcp-toolkit](https://github.com/johannesPettersson80/codesys-mcp-toolkit) *(Open source, MIT)* — MCP server toolkit for automating CODESYS projects from AI coding agents.
- [Codesys-MCP](https://github.com/luke-harriman/Codesys-MCP) *(Open source, MIT)* — Exposes CODESYS V3.5 scripting API tools over MCP with ready-to-use `.mcp.json` configuration.

## Rockwell Automation / Studio 5000

- [l5x](https://github.com/jvalenzuela/l5x) *(Open source, GPL-3.0)* — Python library for inspecting and modifying Rockwell Studio 5000 `.L5X` XML exports offline in agent and CI pipelines.
- [pycomm3](https://github.com/ottowayi/pycomm3) *(Open source, MIT)* — Pure-Python EtherNet/IP CIP driver for reading/writing tags on ControlLogix, CompactLogix, and Micro800 PLCs.
- [pylogix](https://github.com/dmroeder/pylogix) *(Open source, Apache-2.0)* — Lightweight Python library for reading and writing tags on Allen-Bradley ControlLogix/CompactLogix controllers over EtherNet/IP.

## Beckhoff TwinCAT

- [pyads](https://github.com/stlehmann/pyads) *(Open source, MIT)* — Python wrapper for Beckhoff TwinCAT ADS, enabling agents and automated test scripts to inspect symbols, read/write variables, and control PLC states.
- [TcUnit](https://github.com/tcunit/TcUnit) *(Open source)* — xUnit-style unit testing framework for Beckhoff TwinCAT 3 IEC 61131-3 code, ideal for automated test-driven verification in AI coding loops.

## Mitsubishi & Multi-Vendor Drivers

- [pymcprotocol](https://github.com/senrust/pymcprotocol) *(Open source, MIT)* — Python implementation of Mitsubishi Electric MC Protocol (3E/4E frames) for Q, L, iQ-R, and iQ-F (FX5U) series PLCs.
- [python-snap7](https://github.com/gijzelaerr/python-snap7) *(Open source, MIT)* — Python wrapper for Snap7 enabling direct DB/merker/I/O reads and integration testing against Siemens S7-300/400/1200/1500 controllers.

## SCADA & HMI

- [Elipse-CLI](https://github.com/Codyte/Elipse-CLI) *(Commercial, on-prem)* — Command-line automation and agent skill for Elipse E3 with 47 JSON verbs, dry-run safety, and bounded token-safe output.

## Industrial Protocols & Commissioning (Modbus / OPC)

- [Modbus-Studio](https://github.com/Codyte/Modbus-Studio) *(Open source, MIT)* — Cross-platform Modbus TCP/RTU client, multi-unit simulator, and OPC DA (COM x86) / OPC UA gateway featuring an opt-in loopback Local API (`127.0.0.1`, 256-bit Bearer auth) and zero-dependency MCP server (`stdio` and Streamable HTTP `/mcp`) for AI agents. Read-only by default with UI Safe Write gating, register discovery, live trends, and HTML commissioning reports.
- [pymodbus](https://github.com/pymodbus-dev/pymodbus) *(Open source, BSD-3-Clause)* — Full-featured Python Modbus protocol implementation (sync/async client & server, TCP/RTU/ASCII) widely used in automated PLC test harnesses.
- [opcua-asyncio](https://github.com/FreeOpcUa/opcua-asyncio) *(Open source, LGPL-3.0)* — Pure-Python async OPC UA client and server library for browsing PLC nodes, reading/writing tags, and automated verification scripts.

## Unit Testing, Static Analysis & Open IEC 61131-3

- [RuSTy](https://github.com/PLC-lang/rusty) *(Open source, LGPL-3.0)* — Structured Text (IEC 61131-3) compiler written in Rust; useful as a fast offline syntax and type checker in AI agent pipelines.
- [OpenPLC_v3](https://github.com/thiagoralves/OpenPLC_v3) *(Open source, GPL-3.0)* — Open-source IEC 61131-3 SoftPLC runtime supporting Modbus/TCP and DNP3 for headless simulation and testing.
- [Beremiz](https://github.com/beremiz/beremiz) *(Open source, GPL-2.0)* — Open-source IEC 61131-3 IDE and runtime built around PLCopen XML and MATIEC.
- [SIMATIC AX](https://console.simatic-ax.siemens.io/) *(Official Siemens)* — VS Code-based engineering environment for Siemens S7-1500 with Structured Text (ST), CLI toolchain (`apax`), Git workflows, and unit testing (`AxUnit`).

## Official Vendor AI Copilots & CLI Tools

- [Siemens Industrial Copilot](https://www.siemens.com/global/en/products/automation/topic-areas/industrial-ai/industrial-copilot.html) *(Official Siemens)* — Siemens generative AI assistant for TIA Portal engineering (SCL code generation, HMI visualization assistance, and documentation search).
- [Siemens TIA Portal Mass Operation Tool](https://support.industry.siemens.com/cs/document/109986645/tia-portal-mass-operation-tool) *(Official Siemens)* — GUI and CLI utility for batch operations (copying drives, technology objects, parameters, and downloads).
- [Siemens TIA Project-Server CLI (`prjsrv` / `pspt`)](https://docs.tia.siemens.cloud/r/en-us/v20/working-with-the-tia-project-server/configuring-and-managing-the-project-server/using-the-command-line-tools/introduction-to-the-command-line-tools) *(Official Siemens)* — Official command-line tools for managing Multiuser Server repositories, revisions, certificates, and local sessions.
- [Rockwell FactoryTalk Design Studio](https://www.rockwellautomation.com/en-us/products/software/factorytalk/designsuite/design-studio.html) *(Official Rockwell Automation)* — Cloud-native Studio 5000 engineering environment with built-in AI copilot assistance for Logix controllers.

## Agent-Readable Formats & Standards

- **SimaticML** — XML export/import schema used by Siemens TIA Portal Openness for LAD/FBD/SCL blocks, DBs, UDTs, tag tables, and WinCC screens.
- [PLCopen XML (IEC 61131-10)](https://plcopen.org/technical-activities/xml-exchange) — Vendor-neutral XML exchange standard for IEC 61131-3 projects (CODESYS, Beremiz, OpenPLC, multi-OEM IDEs).
- **Rockwell L5X** — Structured XML export format for Studio 5000 routines, AOIs, UDTs, tags, and hardware configurations.
- [OPC UA Information Models](https://opcfoundation.org/about/opc-technologies/opc-ua/) — Standardized typed address space for runtime tag discovery, diagnostics, and cross-vendor PLC/SCADA integration.
- [ISA-101 (HMI Design)](https://www.isa.org/standards-and-publications/isa-standards/isa-standards-committees/isa101) — High-performance HMI design standard (grayscale hierarchy, alarm salience, operator navigation) used as a deterministic rubric when auditing AI-generated HMI screens.

---

## Before Connecting an Agent to a Real Project

1. **Work on a copy first** — never point an agent at a live production `.ap*` / `.project` / `.ACD` without version control or a verified backup.
2. **Require dry-run & compile gates** — preview every write (`--dry-run` / `--rehearse`), then run a full project compile and cross-reference audit before saving.
3. **Keep project files local** — industrial plants and OEM IP rarely permit uploading PLC projects to third-party cloud MCP brokers; prefer local loopback or on-premises CLIs.
4. **Verify on a simulator before hardware** — validate logic on PLCSIM Advanced, CODESYS SoftPLC, TcUnit, or Modbus Studio before touching a physical rack.

## Contributing

Contributions are welcome! Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Disclosure

This list is maintained by [START Automação Industrial](https://startautomation.com.br/) ([Codyte](https://github.com/Codyte)). Products authored by the maintainer (`Tia-Portal-CLI`, `Codesys-CLI`, `Elipse-CLI`, and `Modbus-Studio`) are listed under the same technical criteria and transparency rules as third-party projects.

# Awesome PLC Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of **AI agent skills, deterministic CLIs, MCP bridges, and protocol gateways** for **PLC, HMI, and industrial automation engineering** — Siemens TIA Portal, CODESYS, Elipse E3, Modbus, OPC UA/DA, and IEC 61131-3 workflows.

Designed for engineers using coding agents (**Claude Code, Codex, Cursor, Windsurf, GitHub Copilot, Antigravity**) on real industrial control projects.

**Scope:**
- **Agent skills & deterministic CLIs** that connect AI coding agents to vendor engineering APIs (TIA Portal Openness, CODESYS scripting, SCADA/HMI tools).
- **MCP servers & protocol bridges** for live commissioning, simulation, and diagnostics (Modbus TCP/RTU, OPC DA, OPC UA).
- **Open-source IEC 61131-3 compilers, simulators, and static-analysis tools** usable in agent verification loops.

**Out of scope:** marketing pages without runnable software, generic IIoT/BI dashboards, and unverified prompt collections.

> **Safety first.** PLC code controls physical machinery. AI agents are draft generators, not engineering authorities. Always enforce dry-run previews, compile gates, simulation (PLCSIM / SoftPLC), and human review before downloading to any controller. Safety functions belong in certified safety hardware (safety relays / F-PLC) and hardwired interlocks.

## Contents

- [Siemens TIA Portal](#siemens-tia-portal)
- [CODESYS & Multi-OEM IEC 61131-3](#codesys--multi-oem-iec-61131-3)
- [SCADA & HMI](#scada--hmi)
- [Industrial Protocols & Commissioning (Modbus / OPC)](#industrial-protocols--commissioning-modbus--opc)
- [Open-Source IEC 61131-3 Compilers & Runtimes](#open-source-iec-61131-3-compilers--runtimes)
- [Official Vendor CLI Tools](#official-vendor-cli-tools)
- [Before Connecting an Agent to a Real Project](#before-connecting-an-agent-to-a-real-project)
- [Contributing](#contributing)
- [Disclosure](#disclosure)

---

## Siemens TIA Portal

- [Tia-Portal-CLI](https://github.com/Codyte/Tia-Portal-CLI) *(Commercial, 14-day trial, on-prem)* — Deterministic CLI & agent skill over TIA Portal Openness (V19–V21): 388 JSON verbs across Ring 0 (offline XML/index/rules/HMI preview), Ring 1 (live Openness with `--rehearse` and `--atomic` transactions), and Ring 2 (PLCSIM Advanced). Covers LAD/SCL blocks, DBs, UDTs, PROFINET hardware, SINAMICS drives, Motion, WinCC Classic & Unified, Safety, and Multiuser. Dry-run by default. ([AGENTS.md](https://github.com/Codyte/Tia-Portal-CLI/blob/main/docs/AGENTS.md) · [VERBS.md](https://github.com/Codyte/Tia-Portal-CLI/blob/main/docs/VERBS.md))
- [TIA_Portal_Openness_MCP](https://github.com/bulaofen0036-coder/TIA_Portal_Openness_MCP) *(Open source, MIT)* — MCP server driving TIA Portal V20/V21 through Openness for MCP clients (Cursor, VS Code, Claude Desktop), with declarative CLI, skills, and Git version control.
- [tiaportal-mcp](https://github.com/heilingbrunner/tiaportal-mcp) *(Open source, MIT)* — MCP server for TIA Portal project browsing, block import/export, and compilation.
- [tia-portal-mcp](https://github.com/Czarnak/tia-portal-mcp) *(Open source, MIT)* — MCP server focused on LLM and agent workflows around Siemens TIA Portal.
- [vscode-tiaportal-mcp](https://github.com/heilingbrunner/vscode-tiaportal-mcp) *(Open source, MIT)* — VS Code extension exposing TIA Portal operations to AI agents over MCP.
- [tiacommander-mcp](https://github.com/a4webdev/tiacommander-mcp) *(Source-available)* — Connects MCP-capable assistants to TIA Portal Openness.
- [tia-copilot-genai-bridge](https://github.com/feelautom/tia-copilot-genai-bridge) *(Open source, MIT)* — Bridges generative AI to TIA Portal for SCL generation and project-structure inspection.

## CODESYS & Multi-OEM IEC 61131-3

- [Codesys-CLI](https://github.com/Codyte/Codesys-CLI) *(Commercial, 14-day trial, on-prem)* — Deterministic CLI & agent skill for CODESYS V3.5 and multi-OEM IDEs (Altus MasterTool, Schneider Machine Expert, WAGO, WEG, ABB, Eaton, Festo, Turck, Lenze, Bosch Rexroth): 53 JSON verbs across Ring 0 offline PLCopen XML/ST analysis, Ring 1 headless IDE scripting, and Ring 2 SoftPLC/OPC UA simulation. Dry-run by default. ([AGENTS.md](https://github.com/Codyte/Codesys-CLI/blob/main/docs/AGENTS.md) · [VERBS.md](https://github.com/Codyte/Codesys-CLI/blob/main/docs/VERBS.md))
- [codesys-mcp-toolkit](https://github.com/johannesPettersson80/codesys-mcp-toolkit) *(Open source, MIT)* — MCP server toolkit for automating CODESYS projects from AI coding agents.
- [Codesys-MCP](https://github.com/luke-harriman/Codesys-MCP) *(Open source, MIT)* — Exposes CODESYS V3.5 scripting API tools over MCP with ready-to-use `.mcp.json` configuration.

## SCADA & HMI

- [Elipse-CLI](https://github.com/Codyte/Elipse-CLI) *(Commercial, on-prem)* — Command-line automation and agent skill for Elipse E3 with 47 JSON verbs, dry-run safety, and bounded token-safe output.

## Industrial Protocols & Commissioning (Modbus / OPC)

- [Modbus-Studio](https://github.com/Codyte/Modbus-Studio) *(Open source, MIT)* — Cross-platform Modbus TCP/RTU client, multi-unit simulator, and OPC DA (COM x86) / OPC UA gateway featuring an opt-in loopback Local API (`127.0.0.1`, 256-bit Bearer auth) and zero-dependency MCP server (`stdio` and Streamable HTTP `/mcp`) for AI agents. Read-only by default with UI Safe Write gating, register discovery, live trends, and HTML commissioning reports.
- [pymodbus](https://github.com/pymodbus-dev/pymodbus) *(Open source, BSD-3-Clause)* — Full-featured Python Modbus protocol implementation (sync/async client & server, TCP/RTU/ASCII) widely used in automated PLC test harnesses.
- [opcua-asyncio](https://github.com/FreeOpcUa/opcua-asyncio) *(Open source, LGPL-3.0)* — Pure-Python async OPC UA client and server library for browsing PLC nodes, reading/writing tags, and automated verification scripts.

## Open-Source IEC 61131-3 Compilers & Runtimes

- [RuSTy](https://github.com/PLC-lang/rusty) *(Open source, Apache-2.0)* — Structured Text (IEC 61131-3) compiler written in Rust; useful as a fast offline syntax/type checker in AI agent pipelines.
- [OpenPLC_v3](https://github.com/thiagoralves/OpenPLC_v3) *(Open source, GPL-3.0)* — Open-source IEC 61131-3 SoftPLC runtime supporting Modbus/TCP and DNP3 for headless simulation and testing.
- [Beremiz](https://github.com/beremiz/beremiz) *(Open source, GPL-2.0)* — Open-source IEC 61131-3 IDE and runtime built around PLCopen XML and MATIEC.

## Official Vendor CLI Tools

- [Siemens TIA Portal Mass Operation Tool](https://support.industry.siemens.com/cs/document/109986645/tia-portal-mass-operation-tool) *(Official Siemens)* — GUI and CLI utility for batch operations (copying drives, technology objects, parameters, and downloads).
- [Siemens TIA Project-Server CLI (`prjsrv` / `pspt`)](https://docs.tia.siemens.cloud/r/en-us/v20/working-with-the-tia-project-server/configuring-and-managing-the-project-server/using-the-command-line-tools/introduction-to-the-command-line-tools) *(Official Siemens)* — Official command-line tools for managing Multiuser Server repositories, revisions, certificates, and local sessions.

---

## Before Connecting an Agent to a Real Project

1. **Work on a copy first** — never point an agent at a live production `.ap*` / `.project` without version control or a verified backup.
2. **Require dry-run & compile gates** — preview every write (`--dry-run` / `--rehearse`), then run a full project compile and cross-reference audit before saving.
3. **Keep project files local** — industrial plants and OEM IP rarely permit uploading PLC projects to third-party cloud MCP brokers; prefer local loopback or on-premises CLIs.
4. **Verify on a simulator before hardware** — validate logic on PLCSIM Advanced, CODESYS SoftPLC, or Modbus Studio before touching a physical rack.

## Contributing

Contributions are welcome! Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Disclosure

This list is maintained by [START Automação Industrial](https://startautomation.com.br/) ([Codyte](https://github.com/Codyte)). Products authored by the maintainer (`Tia-Portal-CLI`, `Codesys-CLI`, `Elipse-CLI`, and `Modbus-Studio`) are listed under the same technical criteria and transparency rules as third-party projects.

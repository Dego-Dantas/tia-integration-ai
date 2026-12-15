# tia-integration-ai (v3.0)

> High-level conceptual overview of a portable agentic architecture integrating Artificial Intelligence with **Siemens TIA Portal (V20 / V21)** through the **Model Context Protocol (MCP)**.

[![Português](https://img.shields.io/badge/lang-Português-green.svg)](README.md)
[![English](https://img.shields.io/badge/lang-English-blue.svg)](README.en.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository outlines the core conceptual architecture used to assist industrial automation engineering, analysis, and maintenance in **Siemens TIA Portal** with AI agents operating inside isolated environments.

---

## Conceptual Architecture

```text
┌──────────────────────────────────────────────────────────┐
│                       LLM Providers                      │
│                (Cloud or Local / VM Models)              │
└────────────────────────────┬─────────────────────────────┘
                             │
┌────────────────────────────▼─────────────────────────────┐
│             Portable Agentic Runtime (VM)                │
│  ├── Agentic Clients & Modular Skills                    │
│  ├── Context Management & Persistent Memory              │
│  └── Governance & Deterministic Safety Guardrails        │
└────────────────────────────┬─────────────────────────────┘
                             │  Local MCP Layer
       ┌─────────────────────┼─────────────────────┐
       ▼                     ▼                     ▼
┌──────────────┐     ┌───────────────┐     ┌───────────────┐
│  TIA-PORTAL  │     │ PLC-ENGINEER  │     │ MAGIC-CONTEXT │
│     MCP      │     │     MCP       │     │     MCP       │
│  (Openness)  │     │  (Analysis &  │     │  (Persistent  │
│              │     │  Validation)  │     │    Memory)    │
└──────┬───────┘     └───────┬───────┘     └───────────────┘
       │                     │
       ▼                     ▼
┌──────────────────────────────────────────────────────────┐
│       Siemens TIA Portal (V20 / V21) & Snapshots         │
│       PLC Logic (LAD/SCL/DB), Hardware, HMI, Git         │
└──────────────────────────────────────────────────────────┘
```

---

## Core Architectural Pillars

| Pillar | Overview |
|---|---|
| **Portable & Isolated Runtime** | Self-contained setup built to run inside offline industrial VMs, keeping the OS and TIA Portal network-isolated while routing only the AI runtime through a controlled channel. |
| **Multi-MCP Separation** | Clear separation of concerns between TIA Portal Openness automation (`TIA-PORTAL MCP`), a dedicated in-house PLC engineering and static analysis layer (`PLC-ENGINEER MCP`), and cross-session memory persistence (`MAGIC-CONTEXT`). |
| **`PLC-ENGINEER MCP` (In-House Layer)** | Dedicated MCP server designed for Siemens PLC engineering: local indexing and targeted network/tag lookup without saturating the AI context window, deterministic pre-import validation, and structural data-block integrity checks. |
| **Deterministic Guardrails** | Independent protection layer tailored for industrial systems, including strict read-only boundaries around Safety / F-Blocks and pre-import checks before applying project changes. |
| **Traceability & Diagnostics** | Read-only local Git snapshots and non-invasive diagnostics for change auditing during commissioning. |

---

## Components & References

| Component | Origin / Reference | Role in Architecture |
|---|---|---|
| **PLC-ENGINEER MCP** | **In-house / Original** | Local static analysis, targeted network/tag lookup, pre-import validation, and data-contract integrity checks |
| **TIA Portal Openness MCP** | [bulaofen0036-coder/TIA_Portal_Openness_MCP](https://github.com/bulaofen0036-coder/TIA_Portal_Openness_MCP) | Direct interface to the Siemens TIA Portal Openness API (V20 / V21) |
| **Magic Context** | [cortexkit/magic-context](https://github.com/cortexkit/magic-context) | Long-term context management and persistent project memory |
| **OpenCode** | [opencode.ai](https://opencode.ai) | Portable agentic CLI |
| **MCP Standard** | [Model Context Protocol](https://modelcontextprotocol.io) | Open protocol connecting AI clients with local tool servers |

---

## License

MIT — see [LICENSE](LICENSE).

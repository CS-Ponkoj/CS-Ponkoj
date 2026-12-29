# AI-Assisted PCB Design

**[Home](../README.md) · [Projects](../projects.md) · [Research](../research.md) · [Experience](../experience.md)**

[Live demo](https://ai-assisted-pcb-design.streamlit.app/) · [Repository](https://github.com/CS-Ponkoj/AI-Assisted-PCB-Design)

| At a glance | Details |
| :--- | :--- |
| **Type** | Public generative-engineering prototype |
| **Role** | Designer and developer |
| **Timeline** | May 2026–Present |
| **Status** | Live public prototype; not a fabrication-ready board design |
| **Validation** | Structured schema, sensor-library checks, deterministic review and unsupported-request rejection |

[![Live demo](https://img.shields.io/badge/LIVE-Streamlit%20demo-0F766E?style=flat-square&logo=streamlit)](https://ai-assisted-pcb-design.streamlit.app/) [![Source](https://img.shields.io/badge/SOURCE-GitHub-2563EB?style=flat-square&logo=github)](https://github.com/CS-Ponkoj/AI-Assisted-PCB-Design)

## Problem

Natural-language hardware requests are ambiguous, while unconstrained LLM output can invent components, connections, or unsupported capabilities. Engineering handoff requires explicit structure, validation, traceability, and clear failure states.

## System

The application converts a sensor-board request into validated engineering artifacts using controlled parsing or optional LLM extraction.

```mermaid
flowchart LR
    A["Natural-Language<br/>Requirement"] --> B["Base / Ollama / Gemini<br/>Extraction"]
    B --> C["Schema + Component<br/>Validation"]
    C --> D["PCB Handoff<br/>Generator"]
    D --> E["BOM + Pin Map<br/>Netlist + Power"]
    D --> F["Interactive PCB<br/>Visualization"]
    E --> G["Review Copilot<br/>Source-Grounded Checks"]
    F --> G
    classDef entry fill:#dceaff,stroke:#80a7de,color:#173b66,stroke-width:1px;
    classDef process fill:#f1f6fc,stroke:#9bb0cb,color:#263c59,stroke-width:1px;
    classDef result fill:#def7f3,stroke:#70bdb2,color:#14534f,stroke-width:1px;
    class A entry;
    class B,C,D,E,F process;
    class G result;
```

## What I Built

- Folder-based sensor definitions and validation for supported components
- Deterministic base parsing plus optional Ollama and Gemini extraction modes
- Fallback behavior that keeps the application usable when an external model is unavailable
- Structured BOM, pin map, netlist, power budget, schematic notes, layout notes, and build checks
- Interactive PCB visualization with component/trace inspection, dimensions, antenna keepout, and mounting-hole coordinates
- Source-grounded PCB review with Gemini support and deterministic local checks
- CSV, Markdown, and JSON exports
- Tests and explicit rejection of unsupported requests rather than fabricated hardware

## Review boundaries

- **Ready / Needs Review / Blocked** is based on available design-handoff checks, not a guarantee that the board has been manufactured or electrically validated.
- Optional model extraction must pass controlled validation. If the provider fails, use the deterministic fallback rather than inventing parts or connections.
- Fabrication, electrical simulation, routing and physical hardware validation remain separate engineering steps.

## Technology

Python, Streamlit, Gemini API, Ollama, Graphviz, structured validation, pytest.

## Evidence

- [Try the live Streamlit application](https://ai-assisted-pcb-design.streamlit.app/)
- [Review the public source and tests](https://github.com/CS-Ponkoj/AI-Assisted-PCB-Design)

---

[↑ Back to project portfolio](../projects.md) · [Research record](../research.md) · [Experience](../experience.md) · [Profile home](../README.md)

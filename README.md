# FAE# Silicon Systems Playbooks

A structured engineering portfolio focused on **Semiconductor Architecture, Field Application Engineering (FAE), and Technical Product Management (TPM)**.

Instead of passive coursework, this repository documents first-principles technical briefs, silicon economics analyses, datasheet teardowns, and customer-facing architectural trade-off studies aligned with modern Edge AI, Automotive, and Data Center semiconductor ecosystems.

---

## Core Focus Areas

| Track | Scope & Technical Focus |
| :--- | :--- |
| **`01-silicon-physics-and-ppa`** | Transistor scaling (Planar → FinFET → GAA), leakage physics, Process Node economics, and Power-Performance-Area (PPA) trade-offs. |
| **`02-architecture-and-interfaces`** | Heterogeneous SoCs (Cortex-A/M + NPU), Memory Wall, Digital In-Memory Computing (D-IMC), Memory Hierarchy (SRAM/LPDDR5/HBM), and high-speed interconnects (PCIe, MIPI, SerDes). |
| **`03-fae-case-studies`** | Simulated customer design-in scenarios translating silicon physics into actionable architectural recommendations. |
| **`04-datasheet-teardowns`** | System-level reviews of commercial SoCs and AI inference accelerators (block diagrams, power domains, bottlenecks). |
| **`05-pm-prds-and-economics`** | Wafer cost modeling, yield dynamics, SKU/form-factor strategy (Chip-down vs. PCIe cards), and sample Product Requirements Documents (PRDs). |
| **`tools`** | Lightweight Python utilities and AI-assisted scripts for PPA estimation, wafer economics, and technical documentation analysis. |

---

## Completed FAE Case Studies

1. **[5W Portable Medical Ultrasound — Overcoming the Power & Memory Wall](./03-fae-case-studies/01-medical-ultrasound-5w-ppa-and-memory-wall.md)**  
   *Topics: Dynamic Power Equation, Von Neumann Bottleneck, Heterogeneous SoC, NPU / D-IMC.*
2. **[2027 Industrial Robotics — 7nm Mature FinFET vs. 3nm Leading-Edge Selection](./03-fae-case-studies/02-industrial-robotics-7nm-vs-3nm-node-selection.md)**  
   *Topics: Process Node Reality, Leakage Control, NRE & Wafer Economics, Supply Chain Risk, Industrial Qualification.*

---

## Methodology

Every document in this repository follows a strict engineering discipline:
- **First-Principles Analysis:** Grounded in physical constraints (thermal envelopes, voltage scaling, data movement energy) rather than marketing metrics.
- **Commercial Awareness:** Balances silicon capability with ASP, BoM impact, qualification timelines, and supply-chain resilience.
- **Customer-Centric Clarity:** Written to bridge the gap between silicon architects and customer CTOs.

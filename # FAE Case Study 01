
# FAE Case Study 01: Architecting a 5W AI-Enabled Portable Medical Ultrasound

**Vertical:** Healthcare / Edge AI  
**Role Context:** Field Application Engineer (FAE) — Pre-Sales Design-In  
**Key Concepts:** PPA Triangle, Dynamic Power Equation ($P = \alpha C V^2 f$), Power Wall, Memory Wall (Von Neumann Bottleneck), Heterogeneous SoC, D-IMC

---

## 1. Customer Scenario & Challenge

A medical device manufacturer is designing a handheld, battery-powered ultrasound probe featuring real-time on-device AI image segmentation.

- **Hard Thermal & Power Budget:** Maximum **5W total system power** (handheld ergonomics prevent active fan cooling; skin-contact thermal limits are strictly regulated).
- **Customer Proposal:** The customer's lead engineer proposes using a standard **5 GHz high-clock general-purpose CPU** paired with low-cost **external DRAM** to run the AI model quickly and avoid adopting a specialized SoC.

---

## 2. First-Principles Technical Diagnosis

The proposed architecture fails against two fundamental laws of silicon physics:

### A. The Power Wall ($P = \alpha C V^2 f$)
- Pushing a general-purpose core to **5 GHz** requires elevating the supply voltage ($V$) to maintain transistor switching speed.
- Because dynamic power scales with the **square of voltage ($V^2$)**, thermal dissipation spikes non-linearly (typically 30W–65W for high-clock CPUs).
- Within a **5W handheld envelope**, the device would immediately experience severe thermal throttling, fail medical surface-temperature compliance, and exhaust its battery within minutes.

### B. The Memory Wall (Von Neumann Bottleneck)
- AI inference requires streaming millions of model weights for matrix multiplication.
- In a classic separated CPU + external DRAM architecture, **moving data off-chip consumes 100x to 1000x more energy than the arithmetic operation itself**.
- Even with modern DRAM, continuous off-chip memory traffic dominates the power budget while leaving compute units stalled waiting for data.

---

## 3. Recommended FAE Architecture

Instead of brute-force clock frequency, the design must optimize the **PPA (Power, Performance, Area)** envelope via specialization:

1. **Heterogeneous SoC Architecture:**
   - **Low-Voltage Parallel NPU (Neural Processing Unit):** Executes AI matrix operations at low frequency and low voltage, eliminating the $V^2$ thermal penalty.
   - **Cortex-A / Cortex-M Subsystem:** Offloads OS/UI tasks and real-time sensor control to dedicated, power-gated cores.
2. **Data-Movement Minimization:**
   - Utilize ample **on-chip SRAM** or **Digital In-Memory Computing (D-IMC)** architectures to keep AI weights localized near or inside compute elements, cutting off-chip DRAM energy overhead.

---

## 4. Business & Product Impact

- **Compliance & Reliability:** Meets the 5W passive-cooling envelope required for medical certification.
- **Future-Proofing:** Preserves thermal headroom for over-the-air (OTA) deployment of larger AI diagnostic models in future software updates without redesigning the hardware.
- **Total Cost of Ownership:** Slightly higher initial silicon ASP is offset by eliminating complex thermal management hardware and securing a reliable, market-leading form factor.

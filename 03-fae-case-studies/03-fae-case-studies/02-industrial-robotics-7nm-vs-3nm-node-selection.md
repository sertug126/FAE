# FAE Case Study 02: Process Node Selection for 2027 Industrial Robotics (7nm vs. 3nm)

**Vertical:** Industrial Automation & Robotics  
**Role Context:** Field Application Engineer (FAE) / Technical Product Management  
**Key Concepts:** Process Node Naming vs. Physics, FinFET vs. GAA, Leakage Current, Silicon Economics (NRE, Wafer Cost, Yield), Industrial Qualification, Supply Chain Risk

---

## 1. Customer Scenario & Challenge

A German industrial robotics OEM is selecting the primary Edge AI compute platform for its 2027 robot lineup (10+ year expected field lifecycle).

- **Our Offering:** Proven **7nm FinFET** Edge AI SoC.
- **Competitor Pitch:** Leading-edge **3nm** SoC.
- **Customer Objection (CTO):** *"Your competitor is offering 3nm, which is physically less than half the size of your 7nm chip and far more modern. Why should we build our 2027 robots on an 'older' 7nm node?"*

---

## 2. Technical & Economic Reality Check

An effective FAE response never denies competitor physics—it reframes the decision around **system-level PPA, qualification, and risk**:

### A. Demystifying the "Nanometer" Label
- Modern **Process Node** names (7nm, 3nm, 2nm) are generational PPA marketing labels, not literal gate lengths. A 3nm chip is **not** physically half the dimensions of a 7nm chip.
- While 3nm (GAA/advanced FinFET) does deliver higher digital logic density, raw peak transistor density is rarely the primary bottleneck in industrial robotics.

### B. Silicon Economics & Non-Scaling Blocks
- **NRE & Wafer Cost:** Leading-edge 3nm requires extensive EUV lithography layers, driving mask/NRE costs and per-wafer pricing dramatically higher. This directly inflates chip **ASP** and the robot's Bill of Materials (**BoM**).
- **Analog & I/O Do Not Scale:** Robotics platforms rely heavily on motor-control interfaces, sensors, and ruggedized I/O. Analog and I/O blocks shrink minimally at 3nm, meaning the customer pays a leading-edge silicon premium for circuitry that gains almost zero area reduction.

### C. Reliability, Qualification & Supply Chain
- **Industrial Qualification:** 7nm FinFET is a **Mature Node** with optimized **Yield**, well-characterized **Leakage Current** profiles, and proven 10–15 year reliability under continuous thermal and mechanical stress.
- **Allocation Risk:** Leading-edge 3nm foundry capacity is overwhelmingly allocated to hyperscalers and mobile flagships. Relying on 3nm exposes a 2027 industrial production line to severe lead-time volatility and supply bottlenecks.

---

## 3. FAE Recommendation & Value Proposition

| Decision Factor | 3nm Leading-Edge | 7nm Mature FinFET (Recommended) |
| :--- | :--- | :--- |
| **Digital Logic Density** | Higher | Sufficient for target Edge AI workloads |
| **BoM / Chip ASP** | High (EUV wafer & NRE overhead) | Optimized for industrial margins |
| **Analog / I/O Efficiency** | Poor scaling ROI | Balanced cost-to-area ratio |
| **Industrial Reliability** | Newer qualification history | Proven 10+ year field lifecycle |
| **2027 Supply Security** | High allocation risk | Mature capacity & stable yield |

**Conclusion:** Selecting 7nm FinFET is not settling for legacy technology—it is making a disciplined engineering trade-off that hits the exact Edge AI PPA target while protecting product margins, industrial reliability, and 2027 manufacturing continuity.

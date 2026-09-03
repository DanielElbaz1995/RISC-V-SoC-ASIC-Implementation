# RISC-V SoC Full-Flow ASIC Implementation (RTL-to-GDS)

[![Technology](https://img.shields.io/badge/Process-TSMC%2065nm%20LP-blue.svg)]()
[![EDA](https://img.shields.io/badge/EDA%20Tools-Cadence%20Genus%20%7C%20Innovus%20%7C%20Xcelium-orange.svg)]()
[![Core](https://img.shields.io/badge/Architecture-32--bit%20RISC--V%20(RI5CY)-green.svg)]()
[![Signoff](https://img.shields.io/badge/Timing%20Closure-15.3ns%20(MET)-brightgreen.svg)]()

A complete, production-grade **RTL-to-GDS** ASIC physical design implementation of a 32-bit **RISC-V (RI5CY RV32IMC core)** System-on-Chip (SoC) using the **Cadence EDA Toolchain** (Genus, Innovus, Xcelium).

The project spans the full silicon design cycle: embedded C compilation, RTL simulation, multi-corner logic synthesis, floorplanning, power distribution networks, clock tree synthesis (CTS), detailed routing, electrical signoff, and tapeout-ready GDSII delivery.

> [!NOTE]
> **Foundry NDA & Intellectual Property Notice:**  
> Due to strict commercial Non-Disclosure Agreements (NDAs) covering TSMC PDK technology files and ARM Physical IP (.lib / LEF / QRC techfiles), proprietary setup files and raw databases are maintained in a **Private Repository**. Access to full implementation scripts, timing logs, and testbenches can be granted to engineering recruiters and technical interviewers upon direct request.

---

## 📊 Key Results & Design Metrics

| Metric | Specification / Silicon Result |
| :--- | :--- |
| **Processor Architecture** | 32-bit RISC-V (RI5CY Core — 4-stage pipeline, RV32IMC ISA) |
| **Technology Node** | TSMC 65nm LP (Low Power) 1P9M (9 Metal Layers) |
| **Target Clock Period** | **15.3 ns** (~65.4 MHz operating frequency) |
| **Core Dimensions** | **1300 µm × 950 µm** (Aspect Ratio ~1.37) |
| **Die Dimensions** | **1600 µm × 1250 µm** (150 µm IO Ring margin) |
| **Memory Subsystem** | **3 SRAM Banks (64 KB total):** 2× 16KB Inst (`imem0`, `imem1`) + 1× 32KB Data (`dmem0`) |
| **Worst-Case Setup Slack** | **+0.091 ns (MET)** @ Worst-Case Corner ($0.9\text{V}, 125^\circ\text{C}$) |
| **Worst-Case Hold Slack** | **+0.000 ns (MET)** @ Best-Case Corner ($1.32\text{V}, -40^\circ\text{C}$) |
| **Physical Signoff** | **Clean Timing Closure & Tapeout Ready GDSII Export** |
| **Electrical DRVs** | **0 Max Cap / 0 Max Fanout / 0 Max Transition Violations** |
| **Embedded Benchmark** | In-memory BubbleSort ($N=24$ elements) verified via Self-Checking TB |

---

## 🖼️ Physical Silicon Layout (Cadence Innovus)

<p align="center">
  <img src="chip_layout.png" alt="RISC-V SoC Chip Layout" width="750"/>
  <br>
  <em>Figure: Complete 1600µm × 1250µm Tapeout-Ready GDSII Floorplan & Routed Layout with I/O Ring and 3 Embedded SRAM Macros.</em>
</p>

---

## 🏛️ SoC Architecture & Subsystems

```text
+-----------------------------------------------------------------------------------+
|                                     I/O PAD RING                                  |
|  +-----------------------------------------------------------------------------+  |
|  |                                  CORE AREA                                  |  |
|  |  +-----------------------------------------------------------------------+  |  |
|  |  |                     Data SRAM (dmem0 — 32 KB)                         |  |  |
|  |  |                 TSMC 65nm Single-Port Macro (8192x32)                 |  |  |
|  |  +-----------------------------------------------------------------------+  |  |
|  |                                      ^                                      |  |
|  |                                      | Data Read/Write (LSU Bus)            |  |
|  |                                      v                                      |  |
|  |                         +-------------------------+                         |  |
|  |                         |    RI5CY Core Logic     |                         |  |
|  |                         |  • 32-bit RV32IMC CPU   |                         |  |
|  |                         |  • 4-Stage Pipeline     |                         |  |
|  |                         |  • 32x32 HW Multiplier  |                         |  |
|  |                         |  • Memory Interconnect  |                         |  |
|  |                         +-------------------------+                         |  |
|  |                                  /       \                                  |  |
|  |         Inst Fetch (Bank 0)     /         \    Inst Fetch (Bank 1)          |  |
|  |                                v           v                                |  |
|  |  +-----------------------------------+   +-------------------------------+  |  |
|  |  |   Instruction SRAM (imem0 — 16 KB)|   |Instruction SRAM (imem1 — 16KB)|  |  |
|  |  |   TSMC 65nm SP Macro (4096x32)    |   |   TSMC 65nm SP Macro (4096x32)|  |  |
|  |  +-----------------------------------+   +-------------------------------+  |  |
|  +-----------------------------------------------------------------------------+  |
|                                                                                   |
+-----------------------------------------------------------------------------------+
```

### 1. Processor & System Architecture
* **Core:** 32-bit RI5CY open-source processor with custom hardware extensions (RV32IMC instruction set support).
* **Application Execution:** Autonomous boot-up executing compiled RISC-V binary (BubbleSort algorithm with automated result verification).
* **I/O Subsystem:** Full-chip I/O pad ring containing bidirectional I/O pads, dedicated Power/Ground pads (`VDD`, `VSS`, `VDDIO`, `VSSIO`), ESD clamp cells, and Power-on-Control (`POC`) cells.

### 2. Multi-Bank SRAM Memory Architecture
* **Instruction Memory (32 KB total):** Partitioned into two dual-bank macros of 16 KB each (`imem0` and `imem1` – `sram_sp_4096x32_m32`).
* **Data Memory (32 KB total):** Single 32 KB high-density macro (`dmem0` – `sram_sp_8192x32_m32`).
* **Memory Protection & Control:** Integrated active-low chip-enable (`!CEN`) logic and byte-write masking in Verilog RTL wrappers to guarantee zero bus contention and reliable access cycles.

---

## ⚙️ ASIC Implementation Flow

```text
   C Application (apps/)
            |
            v
   RTL Verification (Xcelium)  <--- Testbench & SLM Memory Image
            |
            v
   Logic Synthesis (Genus)     <--- SDC Timing Constraints & Liberty (.lib)
            |
            v
   Place & Route (Innovus)     <--- LEF Abstracts & MMMC Definitions
      ├── Floorplanning & Power Rings
      ├── Macro Placement & Halos
      ├── Standard Cell Placement
      ├── Clock Tree Synthesis (CTS)
      └── Post-Route Timing Optimization
            |
            v
   Signoff & Tape-Out Ready    ---> GDSII, Post-Route Netlist, SDF, Timing/DRC Reports
```

### 1. Logic Synthesis (`Cadence Genus`)
* Elaborated full SoC hierarchy and mapped RTL logic to target standard cell libraries.
* Defined Multi-Mode Multi-Corner (**MMMC**) analysis views for setup and hold corners.
* Optimized logic for area, dynamic/leakage power, and timing paths under strict SDC clock constraints.
* Integrated latch-based Integrated Clock Gating (ICG) for power reduction.

### 2. Physical Design & Implementation (`Cadence Innovus`)
* **Floorplanning:** Configured a $1300\,\mu\text{m} \times 950\,\mu\text{m}$ core area with $150\,\mu\text{m}$ margins for pad integration.
* **Macro Placement:** Positioned the three SRAM macros along core boundaries with $25\,\mu\text{m}$ margins, $10\,\mu\text{m}$ placement halos, and dedicated $M_1/M_2$ power rings to isolate high-current memory switching.
* **Power Distribution Network (PDN):** Structured global Power & Ground mesh using upper metal layers ($M_8/M_9$ power stripes, $M_1/M_2$ standard cell rails).
* **Clock Tree Synthesis (CTS):** Generated balanced clock tree distribution using `clock_opt_design` to minimize clock insertion delay and control clock skew across registers and memory macros.
* **Routing & Optimization:** Performed concurrent timing and DRC-driven detailed routing using `route_opt_design`, resolving all signal integrity (SI), crosstalk, and transition violations.
* **Signoff & DRC Verification:** Inserted decoupling capacitors (DECAP) and boundary filler cells; executed design rule checks (DRC) and connectivity verification to achieve tapeout-ready GDSII signoff.

---

## 🎓 Author & Attribution

* **Engineering Implementation:** **Daniel Elbaz**
* **Academic Framework:** Advanced Digital VLSI Design — **Bar-Ilan University (EnICS Labs)**.
* **Core Architecture:** Open-source **RI5CY (RV32IMC)** core.

# RISC-V SoC Full-Flow ASIC Implementation (RTL-to-GDS)

[![Technology](https://img.shields.io/badge/Process-TSMC%2065nm%20LP-blue.svg)]()
[![EDA](https://img.shields.io/badge/EDA%20Tools-Cadence%20Genus%20%7C%20Innovus%20%7C%20Xcelium-orange.svg)]()
[![Core](https://img.shields.io/badge/Architecture-32--bit%20RISC--V%20(RI5CY)-green.svg)]()
[![Signoff](https://img.shields.io/badge/Timing%20Closure-5.3ns%20(MET)-brightgreen.svg)]()

A complete **RTL-to-GDS** ASIC physical design implementation of a 32-bit **RISC-V (RI5CY RV32IMC core)** System-on-Chip (SoC) with **eight SRAM macros**, using the **Cadence EDA Toolchain** (Genus, Innovus, Xcelium).

The project spans the full design cycle: embedded C compilation, RTL simulation, logic synthesis, I/O ring design, floorplanning, power distribution network, clock tree synthesis (CTS), routing, timing closure and GDSII export.

> [!NOTE]
> **Foundry NDA & Intellectual Property Notice:**  
> Due to Non-Disclosure Agreements (NDAs) covering TSMC PDK technology files and ARM Physical IP (.lib / LEF / QRC techfiles), proprietary setup files and raw databases are maintained in a **Private Repository**. Access to implementation scripts, timing logs, and testbenches can be granted upon direct request.

---

## Key Results & Design Metrics

| Metric | Result |
| :--- | :--- |
| **Processor Architecture** | 32-bit RISC-V (RI5CY Core — 4-stage pipeline, RV32IMC ISA) |
| **Technology Node** | TSMC 65nm LP (Low Power) 1P9M (9 Metal Layers) |
| **Clock Period** | **5.3 ns** (~189 MHz) |
| **Core Dimensions** | **2100 µm × 1750 µm** |
| **Die Dimensions** | **2400 µm × 2050 µm** (150 µm I/O ring margin) |
| **Memory Subsystem** | **8 SRAM macros (256 KB total):** 4× 32 KB Instruction (high-speed) + 4× 32 KB Data (high-density) |
| **Worst Setup Slack** | **+0.003 ns (MET)** @ Worst-Case corner (0.9 V, 125 °C) |
| **Worst Hold Slack** | **+0.010 ns (MET)** @ Best-Case corner (1.32 V) |
| **Clock Tree** | 156 buffers, 65 clock gates, 2,189 flip-flops + 8 SRAM clock pins, 163 ps skew |
| **DRC** | **0 violations** |
| **Electrical DRVs (core)** | **0 Max Cap / 0 Max Fanout / 0 Max Transition** |
| **Embedded Benchmark** | In-memory BubbleSort ($N=24$ elements) verified via Self-Checking TB |

---

## Physical Layout

<p align="center">
  <img src="chip_layout.png" alt="RISC-V SoC Chip Layout" width="750"/>
  <br>
  <em>Figure: 2400 µm × 2050 µm routed layout: custom I/O pad ring, 4 instruction SRAMs (top-left), 4 data SRAMs (top-right) and the RISC-V core logic below them.</em>
</p>

---

## SoC Architecture & Floorplan

```text
+-------------------------------------------------------------------------------+
|                    I/O PAD RING (power pads only on this side)                |
|  +-------------------------------------------------------------------------+  |
|  |  +-----------------------+         +---------------------------------+  |  |
|  |  | imem3  Inst SRAM 32KB |         |  dmem3   Data SRAM 32KB         |  |  |
|  |  |=====  channel 60um ===|         |========  channel 60um  =========|  |  |
|  |  | imem2  Inst SRAM 32KB |         |  dmem2   Data SRAM 32KB         |  |  |
|  |  +-----------------------+         +---------------------------------+  |  |
|  |  +-----------------------+         +---------------------------------+  |  |
|  |  | imem1  Inst SRAM 32KB |         |  dmem1   Data SRAM 32KB         |  |  |
|  |  |=====  channel 60um ===|         |========  channel 60um  =========|  |  |
|  |  | imem0  Inst SRAM 32KB |         |  dmem0   Data SRAM 32KB         |  |  |
|  |  +-----------------------+         +---------------------------------+  |  |
|  |          |  Inst Fetch                      ^  Data Read/Write (LSU)    |  |
|  |          v                                  v                          |  |
|  |               +-------------------------------------+                  |  |
|  |               |          RI5CY Core Logic           |                  |  |
|  |               |  • 32-bit RV32IMC CPU               |                  |  |
|  |               |  • 4-Stage Pipeline                 |                  |  |
|  |               |  • 32x32 HW Multiplier              |                  |  |
|  |               |  • 4-bank memory wrappers / muxes   |                  |  |
|  |               +-------------------------------------+                  |  |
|  +-------------------------------------------------------------------------+  |
|                  I/O PAD RING (CLK / RST / control / programming)             |
+-------------------------------------------------------------------------------+
```

### 1. Processor & System Architecture
* **Core:** 32-bit RI5CY open-source processor (RV32IMC instruction set support).
* **Application Execution:** Boot-up executing a compiled RISC-V binary (BubbleSort algorithm with automated result verification).
* **I/O Subsystem:** Full-chip I/O pad ring (68 cells) with bidirectional signal pads, dedicated power/ground pads (`VDD`, `VSS`, `VDDIO`) on all four sides, a Power-on-Control (`POC`) cell, corner and filler cells.

### 2. Multi-Bank SRAM Memory Architecture
* **Instruction Memory (128 KB):** Four 8192×32 high-speed macros (`imem0`–`imem3`, mux 16).
* **Data Memory (128 KB):** Four 8192×32 high-density macros (`dmem0`–`dmem3`, mux 32).
* **Memory Wrappers:** Verilog RTL wrappers decode the upper address bits into per-bank chip-enables (`CEN`), apply byte-write masking and select the read-data output of the active bank.

---

## ASIC Implementation Flow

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
      ├── I/O Ring & Floorplanning
      ├── Macro Placement, Halos & Block Rings
      ├── Power Grid (core ring, follow pins, stripes)
      ├── Standard Cell Placement
      ├── Clock Tree Synthesis (CTS)
      ├── Routing
      └── Post-Route Timing / DRV Optimization
            |
            v
         Signoff  ---> GDSII, Post-Route Netlist, SDF, Timing/DRC Reports
```

### 1. Logic Synthesis (`Cadence Genus`)
* Elaborated the full SoC hierarchy and mapped RTL logic to the target standard cell libraries.
* Defined Multi-Mode Multi-Corner (**MMMC**) analysis views for setup and hold corners.
* Optimized timing paths under SDC clock constraints, with Integrated Clock Gating (ICG) for power reduction.

### 2. Physical Design & Implementation (`Cadence Innovus`)
* **I/O Ring:** Designed a custom pad ring: signal pads placed only on ring segments facing the core logic, power pads spread on all sides, clock pad near the logic center, and all pad spacing on a 5 µm grid so gaps are filled with standard I/O filler cells.
* **Floorplanning:** $2100\,\mu\text{m} \times 1750\,\mu\text{m}$ core with $150\,\mu\text{m}$ margins for the pad ring.
* **Macro Placement:** Both SRAM columns aligned to the top of the core, leaving one contiguous logic region below. Macros placed in face-to-face pairs (MX/R0) so their pins share $60\,\mu\text{m}$ routing channels; $10\,\mu\text{m}$ placement halos and $M_1/M_2$ block rings around each macro.
* **Power Distribution Network (PDN):** $8\,\mu\text{m}$ $M_1/M_2$ core ring, $M_1$ standard cell rails, $M_2$ vertical stripes every $60\,\mu\text{m}$, well taps and end caps. Fixed dangling ground stripes at the SRAM block rings (floating-stripe connection and trimming).
* **Clock Tree Synthesis (CTS):** Built the clock tree with `clock_opt_design` across 2,189 registers, 65 clock gates and 8 memory macros (163 ps skew).
* **Timing Closure:** Added post-CTS setup optimization before hold fixing, and positive setup/hold target slack so the margin absorbs post-route wire delays; post-route setup, hold and DRV optimization.
* **Signoff:** Filler insertion, ECO routing for DRC fixes, DRC and connectivity verification, GDSII / netlist / SDF export.

### 3. Signoff Notes
* **Connectivity:** One reported item on the `VDDIO` net. The I/O supply is distributed through rails inside the abutted I/O cells, which are not modeled in the I/O library LEF abstract, so the router cannot see them; this connection is verified at LVS on the full GDS.

---

## Author & Attribution

* **Engineering Implementation:** **Daniel Elbaz**
* **Academic Framework:** Advanced Digital VLSI Design — **Bar-Ilan University (EnICS Labs)**.
* **Core Architecture:** Open-source **RI5CY (RV32IMC)** core.

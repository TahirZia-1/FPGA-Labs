# Digital System Design (DSD) Lab Projects & Codes

A comprehensive repository containing Verilog and SystemVerilog code, Xilinx Vivado projects, testbenches, and documentation for various Digital System Design (DSD) laboratory sessions.

## 📁 Repository Structure

The repository is organized into two primary directories, alongside some miscellaneous root files:

1. **`DSD Lab Project Files/`**
   - Contains complete, ready-to-run Xilinx Vivado project files (`.xpr`, `.srcs`, `.sim`, etc.).
   - Ideal for opening directly in Vivado to synthesize, simulate, or generate bitstreams.

2. **`My Codes/`**
   - Contains clean source code (`.v`, `.sv`), testbenches (often in `.txt` format), and lab manuals (`.pdf`, `.docx`).
   - Best for referencing specific logic designs without opening a full Vivado project.

## 🔬 Lab Topics & Contents

The labs progress from basic combinational logic to advanced digital systems, covering a wide range of hardware design concepts:

- **Lab 1:** Introduction to Vivado and basic logic gates.
- **Lab 2:** Combinational Logic (Switches, Lights, Multiplexers, Encoders, Barrel Shifters).
- **Lab 3:** Numbers and Displays (HEX seven-segment displays, BCD, Ripple Adders).
- **Lab 4:** Sequential Logic (Latches, Flip-flops, JK-FF, SIPO Registers).
- **Lab 5:** Clock Dividers, Synchronous/Asynchronous Counters (Zero to 99, Up/Down).
- **Lab 6:** Digital Clock implementation.
- **Lab 7:** Hardware Multipliers (Array 4x4, Carry-Save Adder (CSA), 6x6 Multipliers).
- **Lab 8:** Various sequential and combinational design tasks.
- **Lab 9:** Finite State Machines (FSM).
- **VGA Lab:** VGA Interfacing with FPGA (Nexys 4 DDR).

## 🛠️ Requirements & Tools

- **Xilinx Vivado:** The primary IDE used for synthesis and simulation of the HDL designs in this repository.
- **FPGA Board:** Projects are primarily targeted towards the **Nexys 4 DDR** (Artix-7) FPGA board, as evidenced by the `.xdc` constraint files included in the directories.

## 🚀 How to Use

1. **Using Vivado Projects:**
   - Navigate to any sub-folder in `DSD Lab Project Files/` (e.g., `Lab # 02/project_1`).
   - Open the `.xpr` file in Xilinx Vivado.
   - Run simulation or synthesis directly.
2. **Reusing Source Code:**
   - Navigate to `My Codes/` to find standalone `.v`, `.sv`, or text files containing module declarations and testbenches.
   - Copy these into your own Vivado or EDA Playground projects.

## 📄 Root Files
- `OEL Solution Pipelined_6x6_Multiplier_Verilog.pdf`: Documentation for an Open-Ended Lab (OEL) detailing a pipelined 6x6 multiplier.
- `simple 6x6 mult.txt`: Standalone Verilog source and testbench for a basic 6x6 multiplier implementation.

# SAP-1 Architecture-Based 6-bit Computer


Design and implementation of a **6-bit computer based on the SAP-1 (Simple-As-Possible) architecture**, built from digital logic ICs and simulated in **Proteus**.
Every major module was designed and tested on its own, then joined through a **common bus** and a **controller sequencer** into a working computer. The finished system **runs addition and subtraction** correctly.

📄 **Full report:** [SAP-1 Architecture-Based 6-bit Computer Design and Implementation.pdf](SAP-1%20Architecture-Based%206-bit%20Computer%20Design%20and%20Implementation.pdf)

---

## Architecture

```
                              ┌─────────────┐
 Clock ──► Program Counter ──►│             │◄──► Accumulator (A) ──┐
                              │             │                        ▼
 MAR ◄────────────────────────│             │◄──── ALU (A + B / A − B)
  │                           │   COMMON    │                        ▲
  ▼                           │     BUS     │                        │
 RAM ◄───────────────────────►│             │────► B Register ───────┘
                              │             │
 Instruction Register ◄──────►│             │────► Output Register ──► Result
  │                           └─────────────┘
  ▼
 Controller / Sequencer ──► control signals to all modules (T-states)
```

All modules share one **common bus**. **Buffer ICs (74HC245)** and control signals make sure only one module drives the bus at a time and that data flows in the right direction.

---

## System modules

| Module | What it does | Implementation notes |
|---|---|---|
| **Program Counter (PC)** | Points to the next instruction | Output goes to the bus through a **74HC245** buffer (one direction only); tested with logic states before integration |
| **Memory Address Register (MAR)** | Holds the RAM address | Bus bits wired in order to the MAR inputs; checked with manual connections |
| **RAM** | Stores program instructions and data | **74LS89** used for read/write; a 74LS189 was tried first but did not store data correctly on the bus |
| **Instruction Register (IR)** | Holds the current instruction | Input/output control; the lower nibble goes back to the bus when output is enabled |
| **Controller / Sequencer** | Produces the timing and control signals | Opcodes tested manually with logic states; control signals checked in each T-state |
| **Accumulator (A)** | Main working register | Bus connection through controlled switching; feeds the ALU |
| **B Register** | Second ALU operand | Loaded from the bus by the **BI** control signal; feeds the ALU |
| **Arithmetic Logic Unit (ALU)** | Adds and subtracts A and B | Output goes to the bus; replacing a 74HC365 buffer with a **74HC245** fixed incorrect outputs |
| **Output Register** | Holds the final result | Driven by the main clock and controlled by the sequencer |
| **Clock** | Synchronises all modules | Provides the timing for every sequential operation |

---

## Design and verification process

Each module went through the same steps before it was added to the system:

1. Build the module in **Proteus**.
2. Apply inputs manually with **logic states**.
3. Check the outputs with **logic probes**.
4. Fix any circuit or component problems.
5. Connect the module to the **common bus**.
6. Connect it to the **controller sequencer**.
7. Test it as part of the complete SAP-1 system.

### Running a program
1. Put the RAM in **programming mode** and store the instructions and data at the required addresses.
2. Switch to **run mode** and start the **clock**.
3. The computer fetches and executes the instructions, and the result appears in the **output register**.

**Result:** the completed system ran **addition and subtraction** operations correctly.

---

## Problems solved during debugging

| Problem | Fix |
|---|---|
| The 74LS189 RAM did not store data correctly when connected to the bus | Replaced it with a **74LS89** |
| The ALU gave wrong output in some cases | Replaced the 74HC365 buffer with a **74HC245** |

---

## Components and tools

**Main ICs:** 74HC245 (bus buffer), 74LS89 (RAM), 74HC173 (registers), 74HC04 (inverters)

**Other:** clock circuit, registers and control logic, common bus wiring, and logic states and probes for testing

**Tools:** **Proteus** for schematic design, digital logic simulation and PCB layout of selected modules

---

## Highlights

- Designed a complete SAP-1-based 6-bit computer at the circuit level
- Built and tested each CPU and memory module separately
- Implemented a common-bus architecture with controlled data flow
- Designed the control and sequencing logic (T-state timing)
- Debugged component-level problems in simulation
- Designed PCB layouts for selected modules
- Integrated all modules into a working computer that adds and subtracts

---

## Repository contents

| File | Description |
|---|---|
| `SAP-1 Architecture-Based 6-bit Computer Design and Implementation.pdf` | Full project report: module designs, schematics, testing and results |

---

*Academic project, Department of Electrical and Electronic Engineering, Islamic University of Technology (IUT)*

# SAP-1 Architecture-Based 6-bit Computer

![Simulation](https://img.shields.io/badge/Simulation-Proteus%208-green)
![Design](https://img.shields.io/badge/Design-Digital%20Logic-blue)
![Architecture](https://img.shields.io/badge/Architecture-SAP--1-orange)

Design and implementation of a **6-bit computer based on the SAP-1 (Simple-As-Possible) architecture**, built from 74-series logic ICs and simulated in **Proteus**.
Each block was designed and tested on its own, then joined to a **common 6-bit bus** and a **controller-sequencer**. The finished computer **runs addition and subtraction programs** correctly.

📄 **Full report:** [SAP-1_6-bit_Computer_Report.pdf](SAP-1_6-bit_Computer_Report.pdf)
📦 **Proteus project files:** [All files of sap 2.zip](All%20files%20of%20sap%202.zip)

---

## Complete system (Proteus)

![Complete integrated SAP-1 computer in Proteus](img%201.webp)

The integrated schematic contains:
- clock
- program counter (3-bit)
- MAR
- address selector
- RAM (8 × 6-bit)
- instruction register
- controller-sequencer (13 control outputs)
- accumulator, ALU and B register
- output register

All blocks share one common bus.

---

## Key specifications

| Parameter | Value |
|---|---|
| Data bus and registers | 6 bits |
| Instruction word | 6 bits: 3-bit opcode + 3-bit address |
| Memory | 8 words × 6 bits |
| Program counter | 3 bits |
| Arithmetic | Two's complement, −32 to +31 |
| Instruction cycle | 5 T-states (2 fetch + 3 execute) |
| Control outputs | 12 control bits + HLT |

### Instruction set

| Mnemonic | Opcode | Operation |
|---|:---:|---|
| LDA | 000 | A ← RAM[address] |
| ADD | 001 | A ← A + RAM[address] |
| SUB | 010 | A ← A − RAM[address] |
| OUT | 011 | Output register ← A |
| HLT | 111 | Stop the clock |

---

## Modules

| Module | Main ICs | Control | Role |
|---|---|---|---|
| Clock | 555, 74HC04/08/32 | HLT | Main clock; HLT stops it |
| Program counter | 74HC107, 74HC245 | CE, CO | 3-bit counter for the next instruction address |
| MAR | 74HC273, 74HC08 | MI | Holds the RAM address |
| Input unit and address selector | Logic states, 74HC157 | Run/Prog, R/W | Switches load RAM in Prog mode; MAR addresses RAM in Run mode |
| RAM | 74LS89, 74HC245 ×2 | RO | 8 × 6-bit program and data memory |
| Instruction register | 74HC173, 74HC245 | II, IO | Opcode goes to the controller, address goes to the bus |
| Controller-sequencer | 74HC107, 74HC08/11/32/4072/4075 | – | 5-state ring counter + decoding logic |
| Accumulator | 74HC173, 74HC365 | AI, AO | Working register; feeds the ALU |
| B register | 74HC173 | BI | Second ALU operand |
| ALU | 74HC283 ×2, 74HC86, 74HC245 | SU, EO | Add or subtract (XOR + carry-in gives two's complement) |
| Output register | 74HC173 ×2, 6 LEDs (280 Ω) | OI | Shows the result |

### Control bits in each T-state

| T-state | LDA | ADD | SUB | OUT |
|---|---|---|---|---|
| T1 (fetch) | CO, MI | CO, MI | CO, MI | CO, MI |
| T2 (fetch) | CE, RO, II | CE, RO, II | CE, RO, II | CE, RO, II |
| T3 | IO, MI | IO, MI | IO, MI | AO, OI |
| T4 | RO, AI | RO, BI | RO, BI | – |
| T5 | – | EO, AI | EO, AI, SU | – |

The standard six-T-state cycle was shortened to five by moving RO and II from T3 into T2.

---

## How it was built

| Phase | Work |
|---|---|
| A | Clock, program counter, MAR, input unit |
| B | RAM, accumulator, B register, output register |
| C | Instruction register, controller-sequencer, PCB layouts |
| D | ALU, output unit, 6-bit bus wiring, PCB layouts |
| E | Full integration, debugging, add/subtract verification |

Each block was tested with **logic states** and **logic probes** before it was connected to the bus. Single-sided **PCB layouts** were designed in Proteus for the instruction register, controller-sequencer, ALU and output unit.

### Problems solved
- **RAM:** the 74LS189 did not store data correctly on the bus, so it was replaced with a **74LS89**.
- **ALU:** it showed `111000` when the answer was `000000`. Changing its output buffer from a 74HC365 to a **74HC245** fixed it.
- **PCB:** design-rule errors after autorouting (117 on the controller board) were cleared with guard traces and manual fixes.

---

## Running the simulation

1. Unzip **All files of sap 2.zip** and open `Phase E/SAP FINAL PROJECT phase e debugged[388].pdsprj` in **Proteus 8**.
2. Stop the clock and reset all modules.
3. Set the address selector to **Prog** mode. Enter each address and 6-bit word on the input switches, then write it (R/W = 0).
4. Switch to **Run** mode and start the clock.
5. The output register's LEDs show the result.

---

## Repository contents

| File | Description |
|---|---|
| `SAP-1_6-bit_Computer_Report.pdf` | Full project report |
| `img 1.webp` | Screenshot of the complete integrated schematic |
| `All files of sap 2.zip` | Proteus projects for phases A–E, phase reports and project backups |

---

*Academic project, Department of Electrical and Electronic Engineering, Islamic University of Technology (IUT)*

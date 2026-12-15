# 16-Bit Single-Cycle MIPS Processor in VHDL

A custom **16-bit single-cycle MIPS-like processor** designed and verified in **VHDL** (Computer Architecture / Digital Systems Design, Computer & Systems Engineering, Helwan University).

The processor fetches 16-bit instructions from an on-chip Instruction ROM, decodes 16 opcodes across R-type, I-type, memory, branch, and jump formats, executes 8 arithmetic/logic operations in a custom ALU with status flags, and interfaces with an 8-register file and synchronous Data SRAM.

## Architecture Overview

| Module | File | Description |
| :--- | :--- | :--- |
| **Top-Level Datapath** | `MIPS_VHDL.vhd` | Integrates the 4-bit Program Counter (`PC`), PC+1/branch/jump multiplexers, sign/zero extender, and all processor submodules into a single-cycle datapath. |
| **Control Unit** | `control_unit_VHDL.vhd` | Decodes the 4-bit opcode (`instr[15:12]`) into 11 control signals (`reg_dst`, `mem_to_reg`, `alu_op`, `jump`, `branch`, `branch_g`, `branch_l`, `mem_read`, `mem_write`, `alu_src`, `reg_write`). |
| **ALU Control** | `ALU_Control_VHDL.vhd` | Maps `ALUOp` (3-bit) and R-type `Funct` (`instr[2:0]`) to the 3-bit `ALU_Control` selector. |
| **16-Bit ALU** | `ALU.vhdl` | Executes 8 arithmetic and bitwise operations and outputs `zero_flag` (`result == 0`) and `sign_flag` (`A < B`). |
| **Register File** | `register_file_VHDL.vhd` | 8 x 16-bit dual-read, single-write register bank (`R0` hardwired to `0x0000` on read). |
| **Instruction Memory** | `Instruction_Memory_VHDL.vhd` | 16 x 16-bit ROM preloaded with an executable test program. |
| **Data Memory (SRAM)** | `sRam.vhdl` | Parameterized 8 x 16-bit synchronous RAM (`width=16`, `depth=8`, 3-bit address) with tri-state (`Z`) output when idle. |
| **Testbench** | `tb_MIPS_VHDL.vhd` | Behavioral simulation testbench (`10 ns` clock period, `100 ns` initial reset) observing `pc_out` and `alu_result`. |

## Instruction Format (16-Bit)

| Bits `[15:12]` | Bits `[11:9]` | Bits `[8:6]` | Bits `[5:3]` | Bits `[2:0]` |
| :---: | :---: | :---: | :---: | :---: |
| `Opcode` (4-bit) | `Rs` (3-bit) | `Rt` (3-bit) | `Rd` (3-bit) / Imm | `Funct` (3-bit) / Imm |

- **R-Type (`reg_dst = 1`):** Uses `Rs`, `Rt`, writes to `Rd`, and selects the ALU operation with `Funct[2:0]`.
- **I-Type / Memory / Branch / Jump (`reg_dst = 0`):** Zero-extends `instr[5:0]` to 16 bits (`sign_ext_im`); branch and jump instructions use `instr[3:0]` as the 4-bit target PC address.

## Supported Instruction Set (ISA)

### Control Unit Opcodes (`instr[15:12]`)
| Opcode | Mnemonic | Description |
| :---: | :---: | :--- |
| `0000` | `NOP` | No operation / idle |
| `0001` | `R-Type` | Register-to-register ALU operation (controlled by `Funct[2:0]`) |
| `0010` | `ADDI` | Add immediate |
| `0011` | `SUBI` | Subtract immediate |
| `0100` | `ANDI` | Bitwise AND immediate |
| `0101` | `ORI` | Bitwise OR immediate |
| `0110` | `XORI` | Bitwise XOR immediate |
| `0111` | `LI` | Load immediate |
| `1000` | `LW` | Load word from Data SRAM into register |
| `1001` | `SW` | Store register word into Data SRAM |
| `1010` | `BEQ` | Branch if equal (`zero_flag = 1`) |
| `1011` | `BG` | Branch if greater (`sign_flag = 0`) |
| `1100` | `BL` | Branch if less (`sign_flag = 1`) |
| `1101` / `1110` | `BC` / `BZ` | Conditional branch instructions |
| `1111` | `J` | Unconditional jump to 4-bit PC target |

### ALU Operations (`ALU_Control[2:0]`)
| Code | Operation | Expression |
| :---: | :--- | :--- |
| `000` | Addition | `A + B` |
| `001` | Subtraction | `A - B` |
| `010` | Multiplication | `A * B` |
| `011` | Division | `A / B` |
| `100` | Bitwise AND | `A and B` |
| `101` | Bitwise OR | `A or B` |
| `110` | Bitwise XOR | `A xor B` |
| `111` | Bitwise NOT | `not A` |

## Preloaded Demo Program (`Instruction_Memory_VHDL.vhd`)
The Instruction ROM comes preloaded with a 9-instruction loop program (`PC = 0..8`) that verifies arithmetic, immediate, conditional branch, and jump execution:
1. Initializes values using `LI`, `SUB`, `MUL`, and `ADDI` to compute a loop counter (`7`).
2. Iteratively accumulates the first 7 odd numbers (`1 + 3 + 5 + 7 + 9 + 11 + 13 = 49`) while decrementing the counter (`SUBI`) and incrementing the odd term by `+2` (`ADDI`).
3. Branches out via `BEQ` once the counter reaches zero, or loops back via `J 4`.

## Design Diagrams & Simulation Results

![Processor Block Diagram](https://user-images.githubusercontent.com/101186125/209860912-6a4035bb-fa74-4d04-bd93-fe10a3fc6e19.png)

![Datapath Schematic](https://user-images.githubusercontent.com/101186125/209860914-e6ae5cf5-2c6d-419c-9e02-30d95c2fd5cd.jpg)

![ISA & Control Design](https://user-images.githubusercontent.com/101186125/209860920-646f76d6-ea1d-4501-ab41-80447fb392be.jpg)

![Waveform Simulation 1](https://user-images.githubusercontent.com/101186125/209860925-0d244eb6-d4b3-425d-b7fc-fc02566d9576.jpg)

![Waveform Simulation 2](https://user-images.githubusercontent.com/101186125/209866620-32cb464d-91be-444f-a187-edf507303bf7.jpeg)

## How to Simulate
1. Open the `.vhd` / `.vhdl` files in **ModelSim / QuestaSim**, **Intel Quartus**, **Xilinx Vivado**, or **GHDL**.
2. Compile all design modules (`ALU.vhdl`, `ALU_Control_VHDL.vhd`, `control_unit_VHDL.vhd`, `Instruction_Memory_VHDL.vhd`, `register_file_VHDL.vhd`, `sRam.vhdl`, `MIPS_VHDL.vhd`) followed by `tb_MIPS_VHDL.vhd`.
3. Run behavioral simulation on `tb_MIPS_VHDL` and inspect `pc_out`, `alu_result`, and internal register/memory signals.

## Credits
Built as a team university project. Original team repository: [Abdu117/MIPS_processor_using_VHDL](https://github.com/Abdu117/MIPS_processor_using_VHDL).

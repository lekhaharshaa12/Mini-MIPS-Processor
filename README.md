# Mini-MIPS Microprocessor

![Verilog](https://img.shields.io/badge/Language-Verilog_2001-blue.svg)
![Architecture](https://img.shields.io/badge/Architecture-MIPS--I32-orange.svg)
![Synthesis](https://img.shields.io/badge/Simulation-Icarus_Verilog_|_ModelSim_|_Vivado-green.svg)
![License](https://img.shields.io/badge/License-MIT-brightgreen.svg)

A complete hardware implementation of a 32-bit **Mini-MIPS Microprocessor** in Verilog HDL. Designed with a multi-state Finite State Machine (FSM) controller, integrated register file, ALU, Big-Endian unified memory system, interactive I/O syscall engine, and hardware performance counters.

---

## 📌 Table of Contents
- [Architecture Overview](#-architecture-overview)
- [Key Features](#-key-features)
- [Directory Structure](#-directory-structure)
- [Instruction Set Architecture (ISA)](#-instruction-set-architecture-isa)
- [FSM Controller & State Machine](#-fsm-controller--state-machine)
- [Memory & Big-Endian Alignment](#-memory--big-endian-alignment)
- [I/O Subsystem & Syscall Engine](#-io-subsystem--syscall-engine)
- [Simulation & Getting Started](#-simulation--getting-started)
- [Performance Tracking](#-performance-tracking)
- [Resume & Portfolio Highlights](#-resume--portfolio-highlights)

---

## 🏗 Architecture Overview

The system consists of a top-level System-on-Chip ([`computer.v`](computer.v)) encapsulating the core processor ([`Processor.v`](Processor.v)) and memory matrix ([`Memory.v`](Memory.v)).

```
                  +-------------------------------------------------------------+
                  |                      Computer (SoC)                         |
                  |                                                             |
                  |  +--------------------+             +--------------------+  |
  clk ------------+->|                    |<-- PC/Addr -|                    |  |
  reset ----------+->|     Processor      |-- WriteData>|       Memory       |  |
  done_storing ---+->|                    |<-- LoadVal -|     (256 x 32)     |  |
                  |  |  +--------------+  |             +--------------------+  |
                  |  |  | RegisterFile |  |                        ^            |
                  |  |  |  (32 x 32)   |  |                        | (prog ins) |
                  |  |  +--------------+  |                        |            |
                  |  |  +--------------+  |  ins / ins_addr -------+            |
                  |  |  |     ALU      |  |                                     |
                  |  |  +--------------+  |                                     |
                  |  +--------------------+                                     |
                  |        |        |                                           |
                  |     IO Regs   Stall/Wait                                    |
                  +--------|--------|-------------------------------------------+
                           v        v
                      Output Ports Handshake
```

---

## ✨ Key Features

- **32-Bit MIPS ISA Subset**: Supports R-Type, I-Type, and J-Type instructions including arithmetic, logical, shift (static and variable), comparison, branch, jump, and memory instructions.
- **Multi-State FSM Control**: Clean cycle-accurate control unit managing instruction fetch, decode, ALU execution, memory access, writeback, and IO handshakes.
- **Dual-Phase Memory Controller**: Allows dynamic program loading before triggering CPU execution via the `done_storing` signal.
- **Big-Endian Subword Memory Access**: Full byte and half-word alignment and formatting support (`LB`, `LBU`, `LH`, `LHU`, `SB`, `SH`, `SW`).
- **Integrated Hardware Syscall Engine**: Operating system syscall emulation for program termination (`SYS_exit`), output buffering (`SYS_write`), and input polling (`SYS_read`).
- **Hardware Performance Counters**: Dedicated 32-bit hardware counters tracking total clock cycles vs active CPU execution cycles (excluding IO stall cycles).
- **Hazard-Free Register File**: 32 general-purpose 32-bit registers with `$zero` hardwired to `0x00000000`, using negedge writeback timing isolation.

---

## 📁 Directory Structure

| File | Description |
| :--- | :--- |
| [`defs.vh`](defs.vh) | Global macros for opcodes, function codes, memory commands, and syscall IDs. |
| [`ALU.v`](ALU.v) | 32-bit Arithmetic Logic Unit supporting arithmetic, bitwise, shift, set-on-less, and branch evaluation. |
| [`RegisterFile.v`](RegisterFile.v) | 32x32-bit dual-read single-write register file with `$0` tied to ground. |
| [`Memory.v`](Memory.v) | 256-word (32-bit) single-port RAM supporting full word and sub-word accesses. |
| [`Processor.v`](Processor.v) | Core processor FSM controller, instruction decoder, load/store formatter, and IO interface. |
| [`computer.v`](computer.v) | Top-level system connecting CPU, Memory, instruction loading muxes, and cycle counters. |

---

## 📜 Instruction Set Architecture (ISA)

### Supported Instructions

#### R-Type Format
`| Opcode (6) | rs (5) | rt (5) | rd (5) | shamt (5) | funct (6) |`

| Instruction | Opcode | Funct | Description |
| :--- | :---: | :---: | :--- |
| `SLL` | `0x00` | `0x00` | Shift Left Logical static (`rd = rt << shamt`) |
| `SRL` | `0x00` | `0x02` | Shift Right Logical static (`rd = rt >> shamt`) |
| `SRA` | `0x00` | `0x03` | Shift Right Arithmetic static (`rd = $signed(rt) >>> shamt`) |
| `SLLV` | `0x00` | `0x04` | Shift Left Logical Variable (`rd = rt << rs[4:0]`) |
| `SRLV` | `0x00` | `0x06` | Shift Right Logical Variable (`rd = rt >> rs[4:0]`) |
| `SRAV` | `0x00` | `0x07` | Shift Right Arithmetic Variable (`rd = $signed(rt) >>> rs[4:0]`) |
| `JR` | `0x00` | `0x08` | Jump Register (`PC = rs[7:0]`) |
| `JALR` | `0x00` | `0x09` | Jump and Link Register (`$31 = PC + 1`, `PC = rs[7:0]`) |
| `SYSCALL` | `0x00` | `0x0C` | Trigger System Call (evaluates `$v0` / `src1`) |
| `ADD` | `0x00` | `0x20` | Signed Addition (`rd = rs + rt`) |
| `SUB` | `0x00` | `0x22` | Signed Subtraction (`rd = rs - rt`) |
| `AND` | `0x00` | `0x24` | Bitwise AND (`rd = rs & rt`) |
| `OR` | `0x00` | `0x25` | Bitwise OR (`rd = rs \| rt`) |
| `XOR` | `0x00` | `0x26` | Bitwise XOR (`rd = rs ^ rt`) |
| `NOR` | `0x00` | `0x27` | Bitwise NOR (`rd = ~(rs \| rt)`) |
| `SLT` | `0x00` | `0x2A` | Set Less Than Signed (`rd = ($signed(rs) < $signed(rt))`) |
| `SLTU` | `0x00` | `0x2B` | Set Less Than Unsigned (`rd = (rs < rt)`) |

#### I-Type Format
`| Opcode (6) | rs (5) | rt/rd (5) | Immediate (16) |`

| Instruction | Opcode | Description |
| :--- | :---: | :--- |
| `BLTZ / BGEZ` | `0x01` | Branch on `< 0` (`rt=0`) or `>= 0` (`rt=1`) |
| `BEQ` | `0x04` | Branch if Equal (`rs == rt`) |
| `BNE` | `0x05` | Branch if Not Equal (`rs != rt`) |
| `BLEZ` | `0x06` | Branch if Less Than or Equal to Zero (`$signed(rs) <= 0`) |
| `BGTZ` | `0x07` | Branch if Greater Than Zero (`$signed(rs) > 0`) |
| `ADDI` | `0x08` | Add Immediate Sign-Extended |
| `SLTI` | `0x0A` | Set Less Than Immediate Signed |
| `SLTIU` | `0x0B` | Set Less Than Immediate Unsigned |
| `ANDI` | `0x0C` | Bitwise AND Immediate Zero-Extended |
| `ORI` | `0x0D` | Bitwise OR Immediate Zero-Extended |
| `XORI` | `0x0E` | Bitwise XOR Immediate Zero-Extended |
| `LUI` | `0x0F` | Load Upper Immediate (`rt = {imm, 16'b0}`) |
| `LB` | `0x20` | Load Byte (Sign-Extended, Big-Endian) |
| `LH` | `0x21` | Load Halfword (Sign-Extended, Big-Endian) |
| `LW` | `0x23` | Load Word (32-Bit) |
| `LBU` | `0x24` | Load Byte Unsigned (Zero-Extended) |
| `LHU` | `0x25` | Load Halfword Unsigned (Zero-Extended) |
| `SB` | `0x28` | Store Byte (Big-Endian Masked Write) |
| `SH` | `0x29` | Store Halfword (Big-Endian Masked Write) |
| `SW` | `0x2B` | Store Word (32-Bit) |

#### J-Type Format
`| Opcode (6) | Jump Target Address (26) |`

| Instruction | Opcode | Description |
| :--- | :---: | :--- |
| `J` | `0x02` | Unconditional Jump (`PC = target[7:0]`) |
| `JAL` | `0x03` | Jump and Link (`$31 = PC + 1`, `PC = target[7:0]`) |

---

## 🔄 FSM Controller & State Machine

The processor operates via a multi-state finite state machine ([`Processor.v`](Processor.v)):

```mermaid
stateDiagram-v2
    [*] --> S000: Reset / Clock Start
    S000 --> S001: Fetch & Decode (state 3'b000)
    
    state S001_choice <<choice>>
    S001 --> S001_choice: Evaluate Opcode/Func
    
    S001_choice --> S101: Syscall SYS_read (1003)
    S001_choice --> S011: Syscall SYS_write (1004) & Buffer Full
    S001_choice --> S010: Normal ALU / Load / Store Execution
    
    S101 --> S110: Waiting for Valid Input
    S110 --> S010: Input Received & Writeback
    
    S011 --> S100: IO Stall Cleared (copied_io_regs)
    S100 --> S010: Resume Output Stream
    
    S010 --> S000: Update PC & Reset State
```

- **`3'b000` (FETCH)**: Fetches instruction from memory at `pc`, latches opcode, source registers, immediate values, and jump targets.
- **`3'b001` (EXECUTE / MEM)**: Runs ALU calculations, evaluates branch conditions, or prepares memory load/store requests. Checks for system calls.
- **`3'b010` (WRITEBACK & PC UPDATE)**: Writes results back to the register file and updates `pc` (taking branches/jumps if triggered).
- **`3'b011` / `3'b100` (IO STALL HANDSHAKE)**: Manages output buffer flushing when 4 words have been queued in `io_reg[0:3]`.
- **`3'b101` / `3 me110` (INPUT HANDSHAKE)**: Pauses execution until `input_value_valid` is asserted, then writes `input_value` to the target register.

---

## 💾 Memory & Big-Endian Alignment

The memory architecture utilizes a unified 256-word array (`Mem[0:255]`) with Big-Endian subword addressing:

```
Address Offset:      Byte 0       Byte 1       Byte 2       Byte 3
Word Layout:     [ 31    24 ] [ 23    16 ] [ 15     8 ] [ 7      0 ]
```

- **Byte Operations (`LB`, `LBU`, `SB`)**: Uses `dest_data[1:0]` to select target byte within the 32-bit word. Sign/zero-extension is automatically applied on reads, and read-modify-write masking is executed for subword stores (`SUBWORD_WRITE_COMMAND`).
- **Halfword Operations (`LH`, `LHU`, `SH`)**: Uses `dest_data[1]` to target top (`[31:16]`) or bottom (`[15:0]`) halfwords.

---

## 🔌 I/O Subsystem & Syscall Engine

System calls are invoked using the `SYSCALL` instruction (`opcode=0x00`, `func=0x0C`), reading the syscall code from `$rs` (`src1`):

1. **`SYS_exit` (`1001`)**: Asserts `halt = 1`, freezing state transitions and stopping cycle counters.
2. **`SYS_write` (`1004`)**: Pushes `$rt` into the 4-register output array (`io_reg[0:3]`). When all 4 registers are filled, `io_stall` is asserted until the external controller acknowledges by toggling `copied_io_regs`.
3. **`SYS_read` (`1003`)**: Asserts `waiting_for_input = 1`, placing the processor in a stall state until external hardware supplies `input_value` and asserts `input_value_valid`.

---

## 🚀 Simulation & Getting Started

### Prerequisites
- **Icarus Verilog (`iverilog`)**: Verilog compiler and simulator.
- **GTKWave**: Waveform viewer for `.vcd` files.

### 1. Compile the Processor
Compile the top-level SoC module ([`computer.v`](computer.v)):

```bash
iverilog -o mini_mips_sim.vvp computer.v
```

### 2. Example Testbench (`tb_computer.v`)
Create a testbench file `tb_computer.v` to load program instructions and drive the simulation:

```verilog
`timescale 1ns/1ps
module tb_computer;
    reg clk;
    reg reset;
    reg [7:0] ins_addr;
    reg [31:0] ins;
    reg done_storing;
    reg copied_io_regs;
    reg [31:0] input_value;
    reg input_value_valid;

    wire done;
    wire [31:0] out_reg1, out_reg2, out_reg3, out_reg4;
    wire [31:0] total_cycles, proc_cycles;
    wire io_stall, waiting_for_input;

    // Instantiate Computer Top Module
    Computer uut (
        .clk(clk),
        .reset(reset),
        .ins_addr(ins_addr),
        .ins(ins),
        .done_storing(done_storing),
        .copied_io_regs(copied_io_regs),
        .input_value(input_value),
        .input_value_valid(input_value_valid),
        .done(done),
        .out_reg1(out_reg1),
        .out_reg2(out_reg2),
        .out_reg3(out_reg3),
        .out_reg4(out_reg4),
        .total_cycles(total_cycles),
        .proc_cycles(proc_cycles),
        .io_stall(io_stall),
        .waiting_for_input(waiting_for_input)
    );

    // Clock Generation (100MHz -> 10ns period)
    always #5 clk = ~clk;

    initial begin
        $dumpfile("mini_mips.vcd");
        $dumpvars(0, tb_computer);

        clk = 0;
        reset = 1;
        done_storing = 0;
        copied_io_regs = 0;
        input_value = 0;
        input_value_valid = 0;

        #10 reset = 0;

        // Load Instruction 1: ADDI $1, $0, 15  (0x2001000F)
        ins_addr = 8'd0; ins = 32'h2001000F; #10;
        // Load Instruction 2: ADDI $2, $0, 25  (0x20020019)
        ins_addr = 8'd1; ins = 32'h20020019; #10;
        // Load Instruction 3: ADD  $3, $1, $2  (0x00221820)
        ins_addr = 8'd2; ins = 32'h00221820; #10;
        // Load Instruction 4: SYSCALL (Exit)  (0x0000000C with $src1 = 1001)

        done_storing = 1; // Hand over memory to CPU execution

        wait(done);
        $display("Execution Complete!");
        $display("Total Cycles: %d | Processor Cycles: %d", total_cycles, proc_cycles);
        $finish;
    end
endmodule
```

### 3. Run Simulation & View Waveforms
```bash
iverilog -o tb_mips.vvp tb_computer.v
vvp tb_mips.vvp
gtkwave mini_mips.vcd
```

---

## 📊 Performance Tracking

The top-level `Computer` module integrates cycle counters for benchmarking:

- **`total_cycles`**: Increments on every positive clock edge following reset release.
- **`proc_cycles`**: Increments strictly when the CPU is performing active computation (`done_storing && !halt && !io_stall && !waiting_for_input`).

Comparing `proc_cycles` against `total_cycles` provides immediate visibility into I/O overhead and pipeline stall penalties.

---

## 🛠 Resume & Portfolio Highlights

If featuring this project on a resume or portfolio, consider highlighting the following technical competencies:

- **Hardware Description Language (HDL)**: Advanced Verilog 2001 modular design, hierarchical module instantiation, parameterized macro definitions.
- **Computer Architecture**: Designed a multi-cycle MIPS CPU featuring custom FSM control units, register file design, ALU implementation, and Memory Muxing.
- **Memory Systems & ISA**: Implemented Big-Endian sub-word memory access routines (`LB`, `LH`, `SB`, `SH`), handling sign extensions and byte alignment.
- **System-Level Handshaking**: Built asynchronous/synchronous IO handshaking protocols for dynamic instruction loading, IO output buffering, and user input polling.
- **Verification & Debugging**: Functional verification using Icarus Verilog simulation and GTKWave logic timing analysis.

---

## 📄 License
Distributed under the **MIT License**. See `LICENSE` for more information.
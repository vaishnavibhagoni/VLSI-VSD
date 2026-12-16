
# RISC-V ISA and Basic Verification Flows
## Anurag Institute Chip Design Program | RV Day 2

> Understanding Application Binary Interface (ABI), memory allocation, RISC-V load/store instructions, assembly function calls, and basic verification using Icarus Verilog.

---

# Table of Contents

1. [Introduction to Day 2](#introduction-to-day-2)
2. [RV-D2SK1 - Application Binary Interface (ABI)](#rv-d2sk1---application-binary-interface-abi)
   - Lesson 1: Introduction to Application Binary Interfaces
   - Lesson 2: Memory Allocation for Double Words
   - Lesson 3: Load, Add and Store Instructions
   - Lesson 4: Concluding 32 Registers and Their ABI Names
3. [RV-D2SK2 - Lab Work Using ABI Function Calls](#rv-d2sk2---lab-work-using-abi-function-calls)
   - Lesson 1: New Algorithm for Sum 1 to N Using Assembly
   - Lesson 2: Review Assembly Function Calls
   - Lesson 3: Simulate New C Program With Function Call
4. [RV-D2SK3 - Basic Verification Flow Using Icarus Verilog](#rv-d2sk3---basic-verification-flow-using-icarus-verilog)
   - Lesson 1: Lab to Run C Program on RISC-V CPU
5. [Day 2 Learning Outcomes](#day-2-learning-outcomes)

---

# Introduction to Day 2

Day 2 focuses on understanding how software communicates with processor hardware through the Application Binary Interface (ABI).

It introduces memory organization, register conventions, load/store operations, assembly language function calls, and basic verification concepts.

### Main Topics

- Application Binary Interface (ABI).
- RISC-V register conventions.
- Memory allocation and double-word operations.
- Load, Add, and Store instructions.
- Assembly language function calls.
- C and Assembly language interaction.
- RISC-V program simulation.
- Introduction to Icarus Verilog verification flow.

---

# RV-D2SK1 - Application Binary Interface (ABI)

## Lesson 1: Introduction to Application Binary Interfaces

### 1. What is ABI?

ABI stands for Application Binary Interface.

It defines the rules that allow compiled software components to communicate with each other and interact with the operating system or execution environment.

ABI acts as an interface between application software and the processor's execution environment.

### 2. Important Functions of ABI

ABI defines:

- Function calling conventions.
- Register usage.
- Stack organization.
- Data type sizes and alignment.
- Function argument passing.
- Return value handling.
- Binary compatibility.

### 3. ABI in RISC-V

RISC-V uses specific register conventions for function calls.

For example:

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Constant zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x5-x7 | t0-t2 | Temporary registers |
| x8-x9 | s0-s1 | Saved registers |
| x10-x17 | a0-a7 | Function arguments and return values |
| x18-x27 | s2-s11 | Saved registers |
| x28-x31 | t3-t6 | Temporary registers |

### 4. Function Calling Convention

The RISC-V calling convention specifies how functions communicate.

Important rules:

- The first eight integer arguments are passed using a0-a7.
- Integer return values are generally placed in a0 and a1.
- The `ra` register stores the return address.
- The `sp` register points to the stack.
- Saved registers must be restored by the function that modifies them.
- Temporary registers do not need to be preserved across function calls.

### 5. Caller-Saved and Callee-Saved Registers

**Caller-Saved Registers**

These registers may be modified by a called function. The caller must save their values if they are needed later.

Examples:
- a0-a7
- t0-t6
- ra

**Callee-Saved Registers**

These registers must be restored by the called function if it modifies them.

Examples:
- s0-s11

### 6. Why ABI Is Important in VLSI?

ABI helps us understand how compiled software interacts with processor hardware.

It is useful for:
- Processor architecture.
- Assembly programming.
- Software and hardware integration.
- Debugging processor execution.
- Understanding register transfers.
- Developing and verifying processor designs.

---

## Lesson 2: Memory Allocation for Double Words

### 1. What is Memory Allocation?

Memory allocation is the process of assigning memory locations to program data and instructions.

A processor accesses memory using addresses.

Each memory location is identified by an address.

### 2. What is a Double Word?

In a 64-bit RISC-V architecture:

- 1 Byte = 8 bits.
- 1 Halfword = 16 bits.
- 1 Word = 32 bits.
- 1 Double Word = 64 bits.

Therefore:

\[
1\ Double\ Word = 8\ Bytes
\]

### 3. Memory Representation

Example: A 64-bit value occupies 8 consecutive byte addresses.

```text
Memory Address       Data
---------------------------
0x1000               Byte 0
0x1001               Byte 1
0x1002               Byte 2
0x1003               Byte 3
0x1004               Byte 4
0x1005               Byte 5
0x1006               Byte 6
0x1007               Byte 7
---------------------------
Total = 8 Bytes
```

A naturally aligned double word begins at an address divisible by 8.

### 4. Example of Double Word Storage

Consider:

```text
Value = 0x1122334455667788
```

In a little-endian RISC-V system, the lowest-addressed byte contains the least significant byte.

```text
Address       Stored Byte
--------------------------
0x1000        0x88
0x1001        0x77
0x1002        0x66
0x1003        0x55
0x1004        0x44
0x1005        0x33
0x1006        0x22
0x1007        0x11
```

### 5. Important Load and Store Instructions

| Instruction | Operation |
|---|---|
| LB | Load Byte |
| LH | Load Halfword |
| LW | Load Word |
| LD | Load Double Word |
| SB | Store Byte |
| SH | Store Halfword |
| SW | Store Word |
| SD | Store Double Word |

In RV64, `LD` loads 64 bits from memory, while `SD` stores 64 bits into memory.

---

## Lesson 3: Load, Add and Store Instructions With Examples

### 1. Introduction

RISC-V follows a Load-Store architecture.

Arithmetic instructions generally operate on registers rather than directly on memory.

Therefore:
- Load instructions transfer data from memory to registers.
- Arithmetic instructions perform operations on registers.
- Store instructions transfer data from registers to memory.

### 2. Load Instruction

The `ld` instruction loads a 64-bit value from memory into a register.

Syntax:

```asm
ld destination_register, offset(base_register)
```

Example:

```asm
ld x5, 0(x10)
```

Explanation:

- `x10` contains the base memory address.
- `0` represents the offset.
- Data from memory is loaded into `x5`.

### 3. Add Instruction

The `add` instruction performs addition between two registers.

Syntax:

```asm
add destination, source1, source2
```

Example:

```asm
add x7, x5, x6
```

Operation:

```text
x7 = x5 + x6
```

### 4. Store Instruction

The `sd` instruction stores a 64-bit register value into memory.

Syntax:

```asm
sd source_register, offset(base_register)
```

Example:

```asm
sd x7, 8(x10)
```

The value in `x7` is stored at the memory address `x10 + 8`.

### 5. Complete Load, Add and Store Example

```asm
.section .text
.globl _start

_start:

    ld x5, 0(x10)
    ld x6, 8(x10)

    add x7, x5, x6

    sd x7, 16(x10)
```

Explanation:

1. Load the first double word into x5.
2. Load the second double word into x6.
3. Add both register values.
4. Store the result in memory.

### 6. Execution Flow

```text
       Memory
          |
          | LD
          v
      Register x5
          |
          |
       ADD Operation
          |
          v
      Register x7
          |
          | SD
          v
       Memory
```

### 7. Important Concepts

- Load instructions access memory.
- Add instructions perform register arithmetic.
- Store instructions write results into memory.
- Registers provide fast access to operands.
- Memory addresses determine where data is stored.

---

## Lesson 4: Concluding 32 Registers and Their Respective ABI Names

### 1. Introduction

RISC-V provides 32 general-purpose integer registers.

They are identified as x0 through x31.

In RV64, each general-purpose integer register is 64 bits wide.

### 2. Complete RISC-V Register Table

| Register | ABI Name | Description |
|---|---|---|
| x0 | zero | Always zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5 | t0 | Temporary register |
| x6 | t1 | Temporary register |
| x7 | t2 | Temporary register |
| x8 | s0/fp | Saved register / Frame pointer |
| x9 | s1 | Saved register |
| x10 | a0 | Argument / Return value |
| x11 | a1 | Argument / Return value |
| x12 | a2 | Argument |
| x13 | a3 | Argument |
| x14 | a4 | Argument |
| x15 | a5 | Argument |
| x16 | a6 | Argument |
| x17 | a7 | Argument |
| x18 | s2 | Saved register |
| x19 | s3 | Saved register |
| x20 | s4 | Saved register |
| x21 | s5 | Saved register |
| x22 | s6 | Saved register |
| x23 | s7 | Saved register |
| x24 | s8 | Saved register |
| x25 | s9 | Saved register |
| x26 | s10 | Saved register |
| x27 | s11 | Saved register |
| x28 | t3 | Temporary register |
| x29 | t4 | Temporary register |
| x30 | t5 | Temporary register |
| x31 | t6 | Temporary register |

### 3. Register Categories

| Category | Registers | Purpose |
|---|---|---|
| Zero | zero | Constant zero |
| Return Address | ra | Stores return address |
| Stack Pointer | sp | Manages stack |
| Global Pointer | gp | Global data access |
| Thread Pointer | tp | Thread-local storage |
| Temporary | t0-t6 | Temporary calculations |
| Saved | s0-s11 | Preserve values across calls |
| Arguments | a0-a7 | Pass arguments and return values |

### 4. Key Observations

- x0 always contains zero.
- x1 stores the return address.
- x2 stores the stack pointer.
- a0-a7 are used for function arguments.
- s0-s11 are callee-saved registers.
- t0-t6 are caller-saved temporary registers.

---

# RV-D2SK2 - Lab Work Using ABI Function Calls

## Lesson 1: Study New Algorithm for Sum 1 to N Using ASM

### 1. Objective

Understand how to calculate the sum of natural numbers from 1 to N using RISC-V Assembly Language.

The program demonstrates:
- Register usage.
- Arithmetic operations.
- Loop implementation.
- Conditional branching.
- Function return values.

### 2. Mathematical Formula

\[
Sum = \frac{N(N+1)}{2}
\]

For N = 10:

\[
Sum = \frac{10(11)}{2} = 55
\]

### 3. Assembly Algorithm

The algorithm follows these steps:

1. Initialize the sum register to zero.
2. Initialize the counter to one.
3. Compare the counter with N.
4. Add the counter to the sum.
5. Increment the counter.
6. Repeat until the counter exceeds N.
7. Return the final sum.

### 4. RISC-V Assembly Program

```asm
.globl sum_to_n

sum_to_n:

    li t0, 1
    li t1, 0

loop:
    bgt t0, a0, done

    add t1, t1, t0
    addi t0, t0, 1

    j loop

done:
    mv a0, t1
    ret
```

### 5. Instruction Explanation

| Instruction | Description |
|---|---|
| li | Load immediate value |
| bgt | Branch if greater than |
| add | Add two registers |
| addi | Add immediate value |
| j | Unconditional jump |
| mv | Move register value |
| ret | Return from function |

### 6. Register Usage

| Register | Purpose |
|---|---|
| a0 | Input N and return value |
| t0 | Loop counter |
| t1 | Sum |

### 7. Example

Input:

```text
N = 10
```

Output:

```text
Sum = 55
```

---

## Lesson 2: Review ASM Function Call

### 1. What is a Function Call?

A function is a reusable block of instructions that performs a specific operation.

In RISC-V assembly, the `call` instruction is commonly used to transfer control to a function.

The `ret` instruction returns control to the calling function.

### 2. Function Calling Process

```text
       Main Function
             |
             |
          Call
             |
             v
       Function Entry
             |
             |
       Execute Instructions
             |
             |
        Calculate Result
             |
             v
         Return
             |
             v
       Main Function
```

### 3. Important Instructions

**CALL**

Transfers control to a function and saves the return address in `ra`.

**RET**

Returns to the address stored in `ra`.

**JAL**

Jump and Link instruction. It performs a jump and saves a return address.

**JALR**

Jump and Link Register instruction. It supports register-based jumps and returns.

### 4. Function Call Example

```asm
.globl main

main:

    li a0, 10

    call sum_to_n

    ret
```

The value 10 is passed through `a0`.

The function calculates the sum and returns the result through `a0`.

### 5. Stack and Function Calls

The stack is a memory area used to store temporary function information.

The stack pointer is stored in the `sp` register.

Functions may use the stack to preserve:
- Return addresses.
- Saved registers.
- Local variables.
- Temporary data.

When a function modifies callee-saved registers, it must restore their original values before returning.

---

## Lesson 3: Simulate New C Program With Function Call

### 1. Objective

Understand how a C program calls a function written in RISC-V assembly.

This demonstrates communication between C code and assembly code through the ABI.

### 2. C Program

**File Name:** `main.c`

```c
#include <stdio.h>

extern long long sum_to_n(long long n);

int main()
{
    long long n = 10;

    long long result = sum_to_n(n);

    printf("Sum from 1 to %lld = %lld\n", n, result);

    return 0;
}
```

### 3. Assembly Function

**File Name:** `sum_to_n.s`

```asm
.globl sum_to_n

sum_to_n:

    li t0, 1
    li t1, 0

loop:
    bgt t0, a0, done

    add t1, t1, t0
    addi t0, t0, 1

    j loop

done:
    mv a0, t1
    ret
```

### 4. Compilation

Compile both files together:

```bash
riscv64-unknown-elf-gcc \
-O0 \
-march=rv64imac \
-mabi=lp64 \
main.c sum_to_n.s \
-o sum_function.elf
```

### 5. Disassemble the Program

```bash
riscv64-unknown-elf-objdump -d sum_function.elf
```

### 6. Run Using Spike

For a compatible executable and installed proxy kernel:

```bash
spike pk sum_function.elf
```

### 7. Expected Output

```text
Sum from 1 to 10 = 55
```

### 8. Understanding C and Assembly Interaction

```text
          C PROGRAM
              |
              v
        main() Function
              |
              v
       sum_to_n(10)
              |
              v
        ABI Function Call
              |
              v
       RISC-V Assembly
              |
              v
        Calculate Sum
              |
              v
        Return Result
              |
              v
          C PROGRAM
              |
              v
        Display Output
```

### 9. Learning Outcome

Understand how:
- C programs call assembly functions.
- Function arguments are passed using registers.
- Return values are transferred through registers.
- ABI conventions support software interoperability.
- Assembly functions can be simulated using Spike.

---

# RV-D2SK3 - Basic Verification Flow Using Icarus Verilog

## Lesson 1: Lab to Run C Program on RISC-V CPU

### 1. Introduction to Verification

Verification is the process of checking whether a design behaves according to its expected functionality.

In digital design, verification helps identify errors before hardware implementation.

### 2. What is Icarus Verilog?

Icarus Verilog is an open-source Verilog HDL simulator.

It is used to:
- Compile Verilog source files.
- Simulate digital logic.
- Run testbenches.
- Verify hardware functionality.
- Generate simulation output files.

### 3. Important Verification Tools

| Tool | Purpose |
|---|---|
| Icarus Verilog | Verilog simulation |
| VVP | Executes compiled simulation |
| GTKWave | Waveform visualization |
| RISC-V GCC | Compiles C programs |
| Spike | Simulates RISC-V ISA execution |

### 4. Basic Verification Flow

```text
       Verilog Design
              |
              v
         Testbench
              |
              v
       Icarus Verilog
              |
              v
       Compiled Simulation
              |
              v
             VVP
              |
              v
       Simulation Output
              |
              v
          GTKWave
              |
              v
       Waveform Analysis
```

### 5. Check Icarus Verilog Installation

```bash
iverilog -V
```

Check VVP:

```bash
vvp -V
```

Check GTKWave:

```bash
gtkwave --version
```

### 6. Basic Verilog Example

**File Name:** `adder.v`

```verilog
module adder(
    input  wire [3:0] a,
    input  wire [3:0] b,
    output wire [4:0] sum
);

assign sum = a + b;

endmodule
```

### 7. Testbench

**File Name:** `adder_tb.v`

```verilog
module adder_tb;

reg [3:0] a;
reg [3:0] b;

wire [4:0] sum;

adder uut (
    .a(a),
    .b(b),
    .sum(sum)
);

initial begin

    $dumpfile("adder.vcd");
    $dumpvars(0, adder_tb);

    a = 4'd5;
    b = 4'd3;

    #10;

    $display("A = %d, B = %d, SUM = %d", a, b, sum);

    if (sum == 5'd8)
        $display("TEST PASSED");
    else
        $display("TEST FAILED");

    #10;
    $finish;

end

endmodule
```

### 8. Compile the Verilog Design

```bash
iverilog -o adder_sim adder.v adder_tb.v
```

### 9. Execute Simulation

```bash
vvp adder_sim
```

Expected output:

```text
A =  5, B =  3, SUM =  8
TEST PASSED
```

### 10. Generate and View Waveforms

The testbench generates a VCD file.

```bash
gtkwave adder.vcd
```

GTKWave helps visualize:
- Input signals.
- Output signals.
- Signal transitions.
- Timing behavior.
- Simulation results.

### 11. Important Clarification: RISC-V C Program vs Verilog Simulation

Icarus Verilog does not directly execute a compiled C program on a RISC-V processor.

There are two different flows:

**Software Simulation Flow**

```text
C Program
    |
    v
RISC-V GCC
    |
    v
RISC-V Executable
    |
    v
Spike Simulator
    |
    v
Program Execution
```

**Hardware Verification Flow**

```text
Verilog RTL
    |
    v
Testbench
    |
    v
Icarus Verilog
    |
    v
VVP Simulator
    |
    v
Waveform Analysis
```

To run a C program on a RISC-V CPU implemented in Verilog, an actual RISC-V RTL core, memory model, suitable testbench, and a compatible program-loading mechanism are required.

### 12. Learning Outcome

Understand the basic Verilog verification environment and the difference between software-level RISC-V instruction simulation and hardware-level RTL simulation.

---

# Day 2 Learning Outcomes

After completing RV Day 2, the following concepts and practical skills were covered:

- [x] Introduction to Application Binary Interface.
- [x] Understanding RISC-V ABI conventions.
- [x] Learning caller-saved and callee-saved registers.
- [x] Understanding memory allocation.
- [x] Understanding double-word memory representation.
- [x] Learning Load, Add and Store instructions.
- [x] Understanding all 32 RISC-V registers.
- [x] Learning RISC-V assembly algorithms.
- [x] Implementing sum of 1 to N using assembly.
- [x] Understanding assembly function calls.
- [x] Understanding C and assembly interaction.
- [x] Compiling and simulating programs using RISC-V GCC and Spike.
- [x] Introduction to Icarus Verilog.
- [x] Creating a basic Verilog design and testbench.
- [x] Running simulations using VVP.
- [x] Viewing waveforms using GTKWave.
- [x] Understanding software simulation versus hardware verification.

---

# Conclusion

RV Day 2 provided practical knowledge of how software communicates with processor hardware using Application Binary Interface conventions.

The sessions covered RISC-V register usage, memory allocation, double-word operations, and Load, Add and Store instructions.

The assembly programming exercises demonstrated how functions are implemented and called using the RISC-V ABI. The C and assembly integration exercise showed how arguments and return values are transferred between programming languages.

The verification session introduced Icarus Verilog, testbench development, simulation execution, and waveform analysis using GTKWave.

These concepts provide an important foundation for understanding processor architecture, RTL verification, and VLSI design.

---



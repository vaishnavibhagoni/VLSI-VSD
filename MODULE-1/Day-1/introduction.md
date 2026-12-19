
# RISC-V ISA and GNU Compiler Toolchain
## Anurag Institute Chip Design Program | RV Day 1

> A practical introduction to RISC-V architecture, instruction set architecture, GNU compiler toolchains, software simulation, and integer number representation.

---

# Table of Contents

1. [Introduction to RISC-V](#introduction-to-risc-v)
2. [RV-D1SK1 - Introduction to RISC-V Basic Keywords](#rv-d1sk1---introduction-to-risc-v-basic-keywords)
   - Lesson 1: Introduction
   - Lesson 2: From Applications to Hardware
   - Lesson 3: Detailed Description of Course Content
3. [RV-D1SK2 - Labwork for RISC-V Software Toolchains](#rv-d1sk2---labwork-for-risc-v-software-toolchains)
   - Lesson 1: C Program to Compute Sum from 1 to N
   - Lesson 2: RISC-V GCC Compile and Disassemble
   - Lesson 3: Spike Simulation and Debug
4. [RV-D1SK3 - Integer Number Representations](#rv-d1sk3---integer-number-representations)
   - Lesson 1: 64-bit Unsigned Number System
   - Lesson 2: 64-bit Signed Number System
   - Lesson 3: Lab for Signed and Unsigned Numbers
5. [Day 1 Learning Outcomes](#day-1-learning-outcomes)

---

# Introduction to RISC-V

RISC-V is an open-standard Instruction Set Architecture (ISA) based on the Reduced Instruction Set Computer (RISC) principles.

It defines the instructions that a processor understands and executes.

Unlike proprietary architectures, RISC-V is an open ISA that allows researchers, students, engineers, and companies to design and develop custom processors.

### Key Features

- Open-standard Instruction Set Architecture.
- Simple and modular instruction set.
- Supports 32-bit, 64-bit, and 128-bit address-space variants.
- Supports custom instruction extensions.
- Suitable for embedded systems, processors, and advanced computing applications.
- Used in hardware design, processor verification, and computer architecture research.

### Important RISC-V Terminology

| Keyword | Description |
|---|---|
| ISA | Instruction Set Architecture |
| RISC | Reduced Instruction Set Computer |
| CISC | Complex Instruction Set Computer |
| ABI | Application Binary Interface |
| RTL | Register Transfer Level |
| GCC | GNU Compiler Collection |
| ELF | Executable and Linkable Format |
| Spike | RISC-V ISA Simulator |
| GNU | GNU's Not Unix |
| GDB | GNU Debugger |

---
**Course reference: Architecture Overview**

<img width="1257" height="705" alt="Screenshot 2026-12-19 184137" src="https://github.com/user-attachments/assets/54bf6781-5448-4ede-b6e0-61e9f4357357" />



# RV-D1SK1 - Introduction to RISC-V Basic Keywords

## Lesson 1: Introduction to RISC-V

### 1. What is an ISA?

An Instruction Set Architecture is the interface between software and hardware.

It defines:
- Processor instructions.
- Registers.
- Data types.
- Memory access operations.
- Addressing modes.
- Exception and interrupt handling.

The ISA tells software developers what instructions the processor can execute.

### 2. What is RISC?

RISC stands for Reduced Instruction Set Computer.

It follows a design philosophy that uses a relatively simple and regular instruction set.

Important characteristics:
- Simple instruction formats.
- Load-store architecture.
- Large register set.
- Efficient instruction execution.
- Modular instruction extensions.

<img width="1418" height="802" alt="Screenshot 2026-12-19 184309" src="https://github.com/user-attachments/assets/505ed7ab-737a-461f-b8e8-9bb049b38ab8" />


### 3. RISC-V Base Integer Extensions

| Extension | Description |
|---|---|
| RV32I | 32-bit base integer instruction set |
| RV64I | 64-bit base integer instruction set |
| RV128I | 128-bit base integer instruction set (defined in the ISA specification) |
| M | Integer multiplication and division |
| A | Atomic instructions |
| F | Single-precision floating point |
| D | Double-precision floating point |
| C | Compressed instructions |

### 4. RISC-V Register Overview

RISC-V provides 32 general-purpose integer registers.

In RV64, each integer register is 64 bits wide.

Important registers:

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Always contains zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5-x7 | t0-t2 | Temporary registers |
| x8-x9 | s0-s1 | Saved registers |
| x10-x17 | a0-a7 | Function arguments and return values |
| x18-x27 | s2-s11 | Saved registers |
| x28-x31 | t3-t6 | Temporary registers |

---

## Lesson 2: From Applications to Hardware

Understanding how a C program becomes processor-executable instructions is essential in computer architecture.

### 1. Software-to-Hardware Flow

```text
       User Application
              |
              v
          C Program
              |
              v
       C Compiler (GCC)
              |
              v
        Assembly Code
              |
              v
        Assembler
              |
              v
        Object Code
              |
              v
          Linker
              |
              v
       Executable File
              |
              v
       RISC-V Processor
              |
              v
       Hardware Execution
```

### 2. Important Stages

**Application Layer**

The user writes a program using a high-level language such as C.

**Compiler**

The compiler translates C source code into assembly or machine-code object files.

**Assembler**

The assembler converts assembly instructions into machine-code instructions.

**Linker**

The linker combines object files and required libraries to create an executable.

**Processor**

The processor fetches, decodes, and executes instructions according to the RISC-V ISA.

### 3. Compilation Toolchain

The GNU toolchain contains several important utilities:

| Tool | Function |
|---|---|
| riscv64-unknown-elf-gcc | RISC-V C compiler for bare-metal targets |
| riscv64-unknown-elf-as | Assembler |
| riscv64-unknown-elf-ld | Linker |
| riscv64-unknown-elf-objdump | Disassembler |
| riscv64-unknown-elf-gdb | Debugger |
| Spike | RISC-V ISA simulator |

*Note: The exact toolchain depends on the target environment and installed software.*

---

## Lesson 3: Detailed Description of Course Content

The first day introduces the RISC-V architecture and the software tools required to compile and execute RISC-V programs.

### Topics Covered

1. Introduction to RISC-V ISA.
2. Basic processor architecture concepts.
3. Understanding the software-to-hardware flow.
4. Introduction to GNU compiler toolchains.
5. C program compilation.
6. Assembly code generation.
7. Object code disassembly.
8. RISC-V instruction simulation using Spike.
9. Signed and unsigned integer representations.
10. Understanding 64-bit number systems.

### Objective

To understand how a high-level C program is translated into RISC-V machine instructions and how those instructions are executed by a processor.

---

# RV-D1SK2 - Labwork for RISC-V Software Toolchains

## Lesson 1: C Program to Compute Sum from 1 to N

### 1. Objective

Write a C program to calculate the sum of natural numbers from 1 to N.

### 2. C Program

**File Name:** `sum1ton.c`

```c
#include <stdio.h>

int main()
{
    int n, sum = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    for (int i = 1; i <= n; i++)
    {
        sum = sum + i;
    }

    printf("Sum from 1 to %d = %d\n", n, sum);

    return 0;
}
```

### 3. Program Explanation

- `#include <stdio.h>` includes standard input/output functions.
- `int main()` is the program execution entry point.
- `scanf()` accepts input from the user.
- The `for` loop iterates from 1 to N.
- `sum = sum + i` calculates the cumulative sum.
- `printf()` displays the final result.
- `return 0` indicates successful program termination.

### 4. Sample Output

```text
Enter a number: 10
Sum from 1 to 10 = 55
```

### 5. Mathematical Formula

The sum of the first N natural numbers is:

\[
S = \frac{N(N+1)}{2}
\]

For N = 10:

\[
S = \frac{10(11)}{2} = 55
\]

---

## Lesson 2: RISC-V GCC Compile and Disassemble

### 1. Objective

Compile a C program using the RISC-V GCC compiler and examine its corresponding assembly and machine instructions.

### 2. Check Compiler Availability

```bash
which riscv64-unknown-elf-gcc
```

Check the compiler version:

```bash
riscv64-unknown-elf-gcc --version
```

### 3. Compile the C Program

```bash
riscv64-unknown-elf-gcc -O0 -march=rv64imac -mabi=lp64 -o sum1ton.elf sum1ton.c
```

**Command Explanation:**

- `-O0`: Disables compiler optimization.
- `-march=rv64imac`: Selects RV64 with I, M, A and C extensions.
- `-mabi=lp64`: Specifies the 64-bit integer ABI.
- `-o sum1ton.elf`: Specifies the output executable name.
- `sum1ton.c`: Input C source file.

### 4. Generate Assembly Code

```bash
riscv64-unknown-elf-gcc -O0 -S -march=rv64imac -mabi=lp64 sum1ton.c -o sum1ton.s
```

The generated `.s` file contains RISC-V assembly instructions.

### 5. Disassemble the Executable

```bash
riscv64-unknown-elf-objdump -d sum1ton.elf
```

To generate a disassembly file:

```bash
riscv64-unknown-elf-objdump -d sum1ton.elf > disassembly.txt
```

### 6. Understanding Disassembly

Disassembly converts machine-code instructions into human-readable assembly instructions.

Example:

```asm
addi a0, zero, 10
addi a1, zero, 20
add  a2, a0, a1
```

Explanation:

- `addi`: Adds an immediate value.
- `add`: Adds two register values.
- `zero`: Always contains zero.
- `a0`, `a1`, `a2`: General-purpose registers with ABI names.

The example performs:

```text
a0 = 10
a1 = 20
a2 = a0 + a1
```

---

## Lesson 3: Spike Simulation and Debug

### 1. Objective

Understand how RISC-V instructions are executed using Spike, an instruction set simulator.

### 2. What is Spike?

Spike is a functional RISC-V ISA simulator.

It simulates RISC-V processor behavior and allows developers to execute and debug RISC-V programs without requiring a physical RISC-V processor.

### 3. Check Spike Installation

```bash
which spike
spike --help
```

### 4. Run a RISC-V Program

For a compatible bare-metal executable:

```bash
spike pk sum1ton.elf
```

The exact command depends on the executable format and whether the RISC-V proxy kernel (`pk`) is installed.

### 5. Debug Using Spike

Start Spike in interactive debug mode:

```bash
spike -d pk sum1ton.elf
```

Useful debugging commands include:

| Command | Description |
|---|---|
| `help` | Displays debugger commands |
| `reg 0` | Displays register values |
| `fregs 0` | Displays floating-point registers |
| `rs` | Steps through an instruction |
| `q` | Exits the debugger |

### 6. What to Observe

During simulation, examine:

- Program counter (PC).
- Register values.
- Instruction execution.
- Arithmetic operations.
- Control flow.
- Memory operations.

### 7. Learning Outcome

Understand how compiled RISC-V instructions are simulated and how processor registers and instructions can be examined during execution.

---

# RV-D1SK3 - Integer Number Representations

## Lesson 1: 64-bit Number System for Unsigned Numbers

### 1. What is an Unsigned Integer?

An unsigned integer represents only non-negative numbers.

It does not use a bit to represent a negative sign.

For a 64-bit unsigned integer:

\[
Range = 0 \text{ to } 2^{64}-1
\]

Therefore:

\[
Maximum = 18,446,744,073,709,551,615
\]

### 2. Binary Representation

A 64-bit unsigned number contains 64 binary digits.

Each bit represents a power of 2.

Example:

```text
Binary: 00000000 00000000 00000000 00000000
        00000000 00000000 00000000 00001010

Decimal: 10
```

### 3. Important Properties

- All 64 bits represent the numeric value.
- The most significant bit is not a sign bit.
- Negative values cannot be represented.
- Overflow wraps around in standard unsigned arithmetic.

### 4. C Program Example

```c
#include <stdio.h>

int main()
{
    unsigned long long int num = 100;

    printf("Unsigned Number: %llu\n", num);

    return 0;
}
```

Output:

```text
Unsigned Number: 100
```

---

## Lesson 2: 64-bit Number System for Signed Numbers

### 1. What is a Signed Integer?

A signed integer represents both positive and negative numbers.

Most modern computer architectures, including RISC-V, use Two's Complement representation for signed integers.

### 2. 64-bit Signed Integer Range

\[
Range = -2^{63} \text{ to } 2^{63}-1
\]

Minimum value:

```text
-9,223,372,036,854,775,808
```

Maximum value:

```text
 9,223,372,036,854,775,807
```

### 3. Two's Complement Representation

Two's Complement is a method of representing negative numbers in binary.

Steps to obtain the negative representation:

1. Convert the positive number into binary.
2. Invert every bit (0 becomes 1 and 1 becomes 0).
3. Add 1 to the result.

Example: Represent -5 using 8 bits.

**Step 1: Positive 5**

```text
00000101
```

**Step 2: Invert all bits**

```text
11111010
```

**Step 3: Add 1**

```text
11111010
       +1
---------
11111011
```

Therefore:

```text
-5 = 11111011
```

### 4. C Program Example

```c
#include <stdio.h>

int main()
{
    long long int num = -100;

    printf("Signed Number: %lld\n", num);

    return 0;
}
```

Output:

```text
Signed Number: -100
```

---

## Lesson 3: Lab for Signed and Unsigned Numbers

### 1. Objective

Understand the difference between signed and unsigned integers through C programming experiments.

### 2. C Program

```c
#include <stdio.h>

int main()
{
    int signed_num = -10;
    unsigned int unsigned_num = 10;

    printf("Signed Integer: %d\n", signed_num);
    printf("Unsigned Integer: %u\n", unsigned_num);

    return 0;
}
```

### 3. Output

```text
Signed Integer: -10
Unsigned Integer: 10
```

### 4. Compare Signed and Unsigned Integers

| Feature | Signed | Unsigned |
|---|---|---|
| Negative values | Yes | No |
| Positive values | Yes | Yes |
| Sign representation | Two's Complement | No sign bit |
| 64-bit minimum | -2^63 | 0 |
| 64-bit maximum | 2^63 - 1 | 2^64 - 1 |

### 5. Important C Programming Experiment

```c
#include <stdio.h>

int main()
{
    unsigned int num = 0;

    num = num - 1;

    printf("Result: %u\n", num);

    return 0;
}
```

Expected output on a system with 32-bit `unsigned int`:

```text
Result: 4294967295
```

Explanation:

Unsigned integer arithmetic wraps around modulo \(2^{32}\) in this example.

### 6. Important Concepts Learned

- Difference between signed and unsigned data types.
- Binary number representation.
- Two's Complement representation.
- Integer ranges.
- Unsigned arithmetic overflow.
- How C data types are represented in computer memory.

---

# Day 1 Learning Outcomes

After completing RV Day 1, the following concepts and practical skills were covered:

- [x] Introduction to RISC-V ISA.
- [x] Understanding RISC and CISC concepts.
- [x] Learning RISC-V registers and extensions.
- [x] Understanding the application-to-hardware flow.
- [x] Introduction to GNU compiler toolchains.
- [x] Writing a C program to calculate the sum from 1 to N.
- [x] Compiling C programs using RISC-V GCC.
- [x] Generating RISC-V assembly code.
- [x] Disassembling machine-code instructions.
- [x] Introduction to Spike simulation.
- [x] Understanding processor registers and debugging.
- [x] Learning 64-bit unsigned number representation.
- [x] Learning 64-bit signed number representation.
- [x] Performing signed and unsigned integer experiments.

---

# Conclusion

RV Day 1 provided the foundation for understanding the RISC-V Instruction Set Architecture and its software development environment.

The practical sessions demonstrated how C programs are compiled into RISC-V instructions, how assembly and machine code can be examined, and how processor execution can be simulated using Spike.

The integer representation experiments provided an understanding of how computers represent signed and unsigned numbers using binary.

These concepts form the foundation for further learning in computer architecture, processor design, RTL development, and VLSI engineering.

---

**Program:** Anurag Institute Chip Design Program  
**Module:** RISC-V  
**Day:** 1  
**Focus:** RISC-V ISA, GNU Toolchain and Integer Number Representation

## architecture

How does a CPU execute this instruction?

```asm
    ADD x1, x2, x3
```

The processor needs to:
1. Fetch the instruction from instruction memory.
2. Decode the instruction.
3. Read x2 and x3 from the register file.
4. Add the two values.
5. Write the result into x1.

**A multicycle processor** divides them into separate steps.

| Clock cycle | State | Operation |
|---|---|---|
| 1 | Instruction Fetch | Fetch instruction |
| 2 | Instruction Decode | Decode and read registers |
| 3 | Execute | Perform addition |
| 4 | Write Back | Store result in destination register |

> Different instructions follow different execution paths.*SW doesn't need a write-back stage because it writes directly to memory*

## hardware components

| Component | Purpose |
|---|---|
| Program Counter (PC) | Holds the address of the current instruction |
| Instruction Memory | Stores program instructions |
| Instruction Register (IR) | Holds the currently fetched instruction |
| Register File | Contains 32 general-purpose registers |
| A Register | Temporarily stores the first register operand |
| B Register | Temporarily stores the second register operand |
| ALU | Performs arithmetic and logical operations |
| ALUOut Register | Stores intermediate ALU results |
| Data Memory | Stores program data |
| Memory Data Register (MDR) | Holds data read from memory |
| Immediate Generator | Extracts and sign-extends immediate values |
| Control Unit | Generates control signals |
| Multiplexers | Select between different data inputs |

Temporary registers
-------------------

This is particularly important in a multicycle processor.
Why do we need A, B, ALUOut, IR and MDR?
Because different operations happen in different clock cycles.
We need somewhere to temporarily store intermediate results.

### How our instructions travel through the datapath

Let's understand the execution paths before drawing anything.
Instruction 1: ADD

```asm
ADD x1, x2, x3
```

Execution:
```
State	Operation
FETCH	Read instruction memory and load IR
DECODE	Decode instruction and read x2, x3
EXECUTE	ALU performs x2 + x3
WRITEBACK	Write ALU result into x1
```

Instruction 2: LW
``` asm
LW x5, 8(x2)
```

Execution:
```
State	Operation
FETCH	Fetch instruction
DECODE	Decode and read x2
ADDRESS	Calculate x2 + 8
MEMORY READ	Read data memory
WRITEBACK	Write loaded value into x5
```
> [!NOTE]
> Notice that the ALU calculates the memory address rather than performing a conventional arithmetic operation.

Instruction 3: SW
```asm
SW x5, 8(x2)
```

Execution:
```
State	Operation
FETCH	Fetch instruction
DECODE	Decode and read registers
ADDRESS	Calculate x2 + 8
MEMORY WRITE	Store x5 into memory
```
> [!NOTE]
> There is no register write-back stage.

Instruction 4: BEQ
```asm
BEQ x1, x2, LABEL
```

Execution:
```
State	Operation
FETCH	Fetch instruction
DECODE	Read x1 and x2
BRANCH	Compare registers and update PC if equal
```

Instruction 5: JAL
```asm
JAL x1, LABEL
```
Execution:
1. Fetch the instruction.
2. Decode it and calculate the jump target.
3. Save the return address (PC + 4) in x1.
4. Update the PC to the jump target.
This demonstrates why different instructions require different execution sequences.

## Control signals
These are the signals that coordinate the datapath.

| Signal | Purpose |
|---|---|
| PCWrite | Enables updating the PC |
| IRWrite | Enables loading the instruction register |
| RegWrite | Enables writing to the register file |
| MemRead | Enables reading data memory |
| MemWrite | Enables writing data memory |
| ALUSrcA | Selects the first ALU operand |
| ALUSrcB | Selects the second ALU operand |
| ALUControl | Selects the ALU operation |
| ResultSrc | Selects the value written back to the register file |
| PCSrc | Selects the next PC source |
| ImmSrc | Selects the immediate encoding format |

*Some signals are single-bit enables, while others are multi-bit selection signals.*

For example:

ALUControl might be encoded as:
| ALUControl | Operation |
|---|---|
| 0000 | ADD |
| 0001 | SUB |
| 0010 | AND |
| 0011 | OR |
| 0100 | XOR |
| 0101 | SLL |
| 0110 | SRL |
| 0111 | SRA |

## Memory architecture

- Unified memory: One memory shared between instructions and data.
- Harvard architecture: Separate instruction and data memories.
Both are possible. A unified memory more closely follows the traditional textbook multicycle architecture, but Harvard memory can simplify the implementation.

## Hardware inventory

| No. | Component | Width | Purpose |
|---|---|---|---|
| 1 | Program Counter (PC) | 32-bit | Holds current instruction address |
| 2 | Instruction Memory | 32-bit output | Supplies instructions |
| 3 | Instruction Register (IR) | 32-bit | Holds current instruction |
| 4 | Register File | 32 × 32-bit | Stores general-purpose registers |
| 5 | A Register | 32-bit | Stores first register operand |
| 6 | B Register | 32-bit | Stores second register operand |
| 7 | Immediate Generator | 32-bit output | Generates sign-extended immediates |
| 8 | ALU | 32-bit | Performs arithmetic and logical operations |
| 9 | ALUOut Register | 32-bit | Stores intermediate ALU results |
| 10 | Data Memory | 32-bit data interface | Stores and retrieves data |
| 11 | Memory Data Register (MDR) | 32-bit | Holds data read from memory |
| 12 | Control Unit | FSM | Controls instruction execution |
| 13 | Multiplexers | Various | Selects datapath inputs |


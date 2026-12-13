## Introduction

since we are making a multicycle RISC V processor we need to select a variant
we will select the RV32I

| Term | Meaning |
|---|---|
| RV | RISC-V |
| 32 | 32-bit architecture |
| I | Base integer instruction set |

## Describe the instructions

RISC-V main instruction formats

| Format | Typical purpose |
|---|---|
| R-type | Register-to-register operations |
| I-type | Immediate operations and loads |
| S-type | Store instructions |
| B-type | Conditional branches |
| U-type | Upper immediate operations |
| J-type | Unconditional jumps |

Let's go over each one

**R-Type : register type**
> Used when an operation involves two source registers and a destination register

ex:-
```asm
    ADD rs2, rs1, rd
```

```
 31       25 24    20 19    15 14   12 11     7 6       0
+-----------+--------+--------+-------+---------+---------+
|  funct7   |  rs2   |  rs1   | funct3|   rd    | opcode  |
+-----------+--------+--------+-------+---------+---------+
     7         5        5        3       5         7
```


Fields:
- opcode: Identifies the general instruction category.
- rd: Destination register.
- rs1: First source register.
- rs2: Second source register.
- funct3: Further identifies the operation.
- funct7: Provides additional operation identification.
Notice that ADD and SUB share an opcode but have different function fields.

**I-Type : Immediate type**
> Used for instructions involving an immediate value.
> Instead of reading the second operand from a register, the CPU uses an immediate value encoded inside the instruction.

ex:-
```asm
    ADDI x1, x2, 10
```

```
 31          20 19    15 14   12 11     7 6       0
+--------------+--------+-------+---------+---------+
|  imm[11:0]   |  rs1   | funct3|   rd    | opcode  |
+--------------+--------+-------+---------+---------+
      12           5       3       5         7
```

**S-type : Store type**
> Used for storing data into memory.

ex:-
```asm
    SW x5, 8(x2)
```
just means 
> MEM[x2 + 8] = x5

**B-type : Branch type**
> Used for conditional branching.
> The immediate is distributed across different bit positions, allowing the instruction to encode a branch offset.

ex:-
```
    BEQ x1, x2, LABEL
```

meaning
```
    if (x1 == x2)
    PC = PC + offset
```

**U-type : Upper immediate**
> Used for loading an immediate value into the upper 20 bits

```asm
    LUI x1, 0x12345
```
This instruction places the immediate value in the upper portion of the destination register.

**J-type : Jump type**
> Used for unconditional jumps.

```asm
    JAL x1, LABEL
```
This instruction:
- Stores the return address in x1.
- Jumps to the target address.
Its immediate is also distributed across multiple bit positions.


## opcodes
Every standard 32-bit RISC-V instruction has a 7-bit opcode in bits [6:0].

| Instruction | Opcode (binary) | Format |
|---|---|---|
| ADD | 0110011 | R |
| SUB | 0110011 | R |
| AND | 0110011 | R |
| OR | 0110011 | R |
| ADDI | 0010011 | I |
| LW | 0000011 | I |
| SW | 0100011 | S |
| BEQ | 1100011 | B |
| LUI | 0110111 | U |
| JAL | 1101111 | J |

multiple instructions can share the same opcode.

| Instruction | Opcode | funct3 | funct7 |
|---|---|---|---|
| ADD | 0110011 | 000 | 0000000 |
| SUB | 0110011 | 000 | 0100000 |
| AND | 0110011 | 111 | 0000000 |
| OR | 0110011 | 110 | 0000000 |

## What exactly is included in RV32I

According to the official [RISC-V specification](RISC-V Official RV32I Specification)


RV32I has four core instruction formats, not six:
1. R-type
2. I-type
3. S-type
4. U-type

> [!IMPORTANT]
> B-type and J-type are additional formats derived from the S-type and U-type layouts, respectively.







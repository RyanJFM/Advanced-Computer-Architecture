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

 31       25 24    20 19    15 14   12 11     7 6       0
+-----------+--------+--------+-------+---------+---------+
|  funct7   |  rs2   |  rs1   | funct3|   rd    | opcode  |
+-----------+--------+--------+-------+---------+---------+
     7         5        5        3       5         7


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




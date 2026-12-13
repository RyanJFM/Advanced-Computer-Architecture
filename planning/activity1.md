# Introduction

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

# Proposed RV32I instruction subset for the  CPU

| Category | Instructions | Purpose |
|---|---|---|
| Arithmetic | ADD, SUB, ADDI | Addition and subtraction |
| Logical | AND, OR, XOR | Bitwise operations |
| Shifts | SLL, SRL, SRA | Bit manipulation |
| Comparison | SLT, SLTU | Signed and unsigned comparisons |
| Load | LW | Read from memory |
| Store | SW | Write to memory |
| Branch | BEQ, BNE, BLT, BGE | Conditional branching |
| Jump | JAL, JALR | Unconditional jumps |
| Upper immediate | LUI, AUIPC | Construct immediate values and addresses |

## Instruction Descriptions

The processor will implement a selected subset of the RV32I base integer instruction set. The selected instructions cover arithmetic, logical operations, shifting, comparisons, memory access, branching, jumping and immediate generation.

### 1. Arithmetic Instructions

| Instruction | Syntax | Description | Operation |
|---|---|---|---|
| ADD | ADD rd, rs1, rs2 | Adds two register values. | rd = rs1 + rs2 |
| SUB | SUB rd, rs1, rs2 | Subtracts the second register value from the first. | rd = rs1 - rs2 |
| ADDI | ADDI rd, rs1, imm | Adds a sign-extended immediate to a register. | rd = rs1 + imm |

### 2. Logical Instructions

| Instruction | Syntax | Description | Operation |
|---|---|---|---|
| AND | AND rd, rs1, rs2 | Performs bitwise AND. | rd = rs1 & rs2 |
| OR | OR rd, rs1, rs2 | Performs bitwise OR. | rd = rs1 \| rs2 |
| XOR | XOR rd, rs1, rs2 | Performs bitwise exclusive OR. | rd = rs1 ^ rs2 |

### 3. Shift Instructions

| Instruction | Syntax | Description | Operation |
|---|---|---|---|
| SLL | SLL rd, rs1, rs2 | Shifts the first operand left logically. | rd = rs1 << rs2[4:0] |
| SRL | SRL rd, rs1, rs2 | Shifts the first operand right logically, filling vacant bits with zeros. | rd = rs1 >> rs2[4:0] |
| SRA | SRA rd, rs1, rs2 | Shifts the first operand right arithmetically, preserving the sign bit. | rd = signed(rs1) >>> rs2[4:0] |

### 4. Comparison Instructions

| Instruction | Syntax | Description | Operation |
|---|---|---|---|
| SLT | SLT rd, rs1, rs2 | Sets the destination register to 1 if the first operand is signed less than the second. | rd = (signed(rs1) < signed(rs2)) |
| SLTU | SLTU rd, rs1, rs2 | Sets the destination register to 1 if the first operand is unsigned less than the second. | rd = (unsigned(rs1) < unsigned(rs2)) |

If the comparison is false, the destination register receives 0.

### 5. Load Instructions

| Instruction | Syntax | Description | Operation |
|---|---|---|---|
| LW | LW rd, imm(rs1) | Loads a 32-bit word from memory into a register. | rd = MEM[rs1 + sign_extend(imm)] |

### 6. Store Instructions

| Instruction | Syntax | Description | Operation |
|---|---|---|---|
| SW | SW rs2, imm(rs1) | Stores a 32-bit word from a register into memory. | MEM[rs1 + sign_extend(imm)] = rs2 |

### 7. Branch Instructions

| Instruction | Syntax | Description | Operation |
|---|---|---|---|
| BEQ | BEQ rs1, rs2, offset | Branches if both register values are equal. | if (rs1 == rs2), PC = PC + offset |
| BNE | BNE rs1, rs2, offset | Branches if register values are not equal. | if (rs1 != rs2), PC = PC + offset |
| BLT | BLT rs1, rs2, offset | Branches if the first register is signed less than the second. | if (signed(rs1) < signed(rs2)), PC = PC + offset |
| BGE | BGE rs1, rs2, offset | Branches if the first register is signed greater than or equal to the second. | if (signed(rs1) >= signed(rs2)), PC = PC + offset |

If the branch condition is false, execution continues with the next sequential instruction.

### 8. Jump Instructions

| Instruction | Syntax | Description | Operation |
|---|---|---|---|
| JAL | JAL rd, offset | Performs an unconditional PC-relative jump and stores the return address. | rd = PC + 4; PC = PC + offset |
| JALR | JALR rd, imm(rs1) | Performs an indirect jump using a register and immediate offset. | rd = PC + 4; PC = (rs1 + sign_extend(imm)) & ~1 |

### 9. Upper Immediate Instructions

| Instruction | Syntax | Description | Operation |
|---|---|---|---|
| LUI | LUI rd, imm | Loads an upper immediate value into the destination register. | rd = imm << 12 |
| AUIPC | AUIPC rd, imm | Adds an upper immediate value to the current PC. | rd = PC + (imm << 12) |

This gives us coverage of:
- All six instruction encoding formats.
- Register-register operations.
- Immediate operations.
- Memory access.
- Conditional branching.
- Unconditional jumps.
- Signed and unsigned comparisons.
> [!NOTE]
> One deliberate simplification: we're initially excluding byte/halfword memory operations, FENCE, ECALL and EBREAK.

*The selection is intentional.*
For example:
- ADD and SUB: Demonstrate different ALU operations.
- ADDI: Demonstrates immediate generation and sign extension.
- LW and SW: Demonstrate memory access.
- BEQ, BNE, BLT, BGE: Demonstrate conditional branching and comparison.
- JAL and JALR: Demonstrate jump operations and PC updates.
- LUI and AUIPC: Demonstrate upper immediate generation and PC-relative addressing.

## All 21 instrctions
| Instruction | Assembly syntax | Operation | Format |
|---|---|---|---|
| ADD | `ADD rd, rs1, rs2` | rd = rs1 + rs2 | R |
| SUB | `SUB rd, rs1, rs2` | rd = rs1 - rs2 | R |
| ADDI | `ADDI rd, rs1, imm` | rd = rs1 + imm | I |
| AND | `AND rd, rs1, rs2` | rd = rs1 & rs2 | R |
| OR | `OR rd, rs1, rs2` | rd = rs1 \| rs2 | R |
| XOR | `XOR rd, rs1, rs2` | rd = rs1 ^ rs2 | R |
| SLL | `SLL rd, rs1, rs2` | Logical left shift | R |
| SRL | `SRL rd, rs1, rs2` | Logical right shift | R |
| SRA | `SRA rd, rs1, rs2` | Arithmetic right shift | R |
| SLT | `SLT rd, rs1, rs2` | Signed less-than comparison | R |
| SLTU | `SLTU rd, rs1, rs2` | Unsigned less-than comparison | R |
| LW | `LW rd, imm(rs1)` | Load word from memory | I |
| SW | `SW rs2, imm(rs1)` | Store word into memory | S |
| BEQ | `BEQ rs1, rs2, offset` | Branch if equal | B |
| BNE | `BNE rs1, rs2, offset` | Branch if not equal | B |
| BLT | `BLT rs1, rs2, offset` | Branch if signed less-than | B |
| BGE | `BGE rs1, rs2, offset` | Branch if signed greater-than or equal | B |
| JAL | `JAL rd, offset` | Jump and link | J |
| JALR | `JALR rd, imm(rs1)` | Jump and link register | I |
| LUI | `LUI rd, imm` | Load upper immediate | U |
| AUIPC | `AUIPC rd, imm` | Add upper immediate to PC | U |

## opcode table

| Instruction | Opcode | funct3 | funct7 |
|---|---|---|---|
| ADD | 0110011 | 000 | 0000000 |
| SUB | 0110011 | 000 | 0100000 |
| AND | 0110011 | 111 | 0000000 |
| OR | 0110011 | 110 | 0000000 |
| XOR | 0110011 | 100 | 0000000 |
| ADDI | 0010011 | 000 | N/A |
| LW | 0000011 | 010 | N/A |
| SW | 0100011 | 010 | N/A |
| BEQ | 1100011 | 000 | N/A |
| BNE | 1100011 | 001 | N/A |

## Opcode and Function Field Table

The opcode field occupies bits `[6:0]` of every 32-bit instruction. It identifies the general instruction category.

The `funct3` and `funct7` fields provide additional information to distinguish between instructions that share the same opcode.

### 1. R-Type Instructions

R-type instructions use two source registers and one destination register.

| Instruction | Opcode [6:0] | funct3 [14:12] | funct7 [31:25] |
|---|---|---|---|
| ADD | 0110011 | 000 | 0000000 |
| SUB | 0110011 | 000 | 0100000 |
| SLL | 0110011 | 001 | 0000000 |
| SLT | 0110011 | 010 | 0000000 |
| SLTU | 0110011 | 011 | 0000000 |
| XOR | 0110011 | 100 | 0000000 |
| SRL | 0110011 | 101 | 0000000 |
| SRA | 0110011 | 101 | 0100000 |
| OR | 0110011 | 110 | 0000000 |
| AND | 0110011 | 111 | 0000000 |

### 2. I-Type Instructions

I-type instructions use a 12-bit immediate or other instruction-specific immediate fields.

| Instruction | Opcode [6:0] | funct3 [14:12] | funct7 |
|---|---|---|---|
| ADDI | 0010011 | 000 | N/A |
| LW | 0000011 | 010 | N/A |
| JALR | 1100111 | 000 | N/A |

### 3. S-Type Instructions

S-type instructions are used for storing data into memory.

| Instruction | Opcode [6:0] | funct3 [14:12] | funct7 |
|---|---|---|---|
| SW | 0100011 | 010 | N/A |

### 4. B-Type Instructions

B-type instructions are used for conditional branching.

| Instruction | Opcode [6:0] | funct3 [14:12] | funct7 |
|---|---|---|---|
| BEQ | 1100011 | 000 | N/A |
| BNE | 1100011 | 001 | N/A |
| BLT | 1100011 | 100 | N/A |
| BGE | 1100011 | 101 | N/A |

### 5. U-Type Instructions

U-type instructions contain a 20-bit upper immediate.

| Instruction | Opcode [6:0] | funct3 | funct7 |
|---|---|---|---|
| LUI | 0110111 | N/A | N/A |
| AUIPC | 0010111 | N/A | N/A |

### 6. J-Type Instructions

J-type instructions are used for unconditional PC-relative jumps.

| Instruction | Opcode [6:0] | funct3 | funct7 |
|---|---|---|---|
| JAL | 1101111 | N/A | N/A |

> [!IMPORTANT]
> key distinguishments

> Same opcode, different instructions

All ten R-type instructions share:
```
    opcode = 0110011
```

The funct3 and funct7 fields distinguish them.

> Same opcode, different branch conditions

All four branch instructions share:
```
    opcode = 1100011
```

Their funct3 values determine the branch condition.

> Immediate fields occupy positions otherwise used by function fields

For I, S, B, U and J formats, the upper bits are used for immediate values rather than funct7.

This is why we use N/A in those columns.

These encodings follow the official RISC-V specification.

> [!WARNING]
> confirm that the 21-instruction subset is acceptable





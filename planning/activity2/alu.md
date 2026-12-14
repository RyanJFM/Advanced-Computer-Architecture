# ALU

The ALU is being reused for completely different purposes.
We therefore need **multiplexers** to select its inputs.

| Operation | ALU Input A | ALU Input B |
|---|---|---|
| PC increment | PC | 4 |
| ADD | Register A | Register B |
| SUB | Register A | Register B |
| ADDI | Register A | Immediate |
| LW | Register A | Immediate |
| SW | Register A | Immediate |
| Branch target | PC | Branch immediate |
| JAL target | PC | Jump immediate |
| JALR target | Register A | Immediate |

## ALU input A multiplexer


![PC Input A MUX](../components/mux_a.drawio.png)

*selection signal ALUSrcA determines which input reaches the ALU.*

| ALUSrcA | Selected input |
|---|---|
| 0 | PC |
| 1 | A register |


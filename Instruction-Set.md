| Instruction | op(6) | (5) | (5) | (5) | (11)  | pseudo code |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| LW rd, offset(base) | 000001 | rd | base || offset(16) | rd <- M[base + offset] |
| SW rt, offset(base) | 000000 | rt | base || offset(16) | M[base + offset] <- rt |
| LF rd, offset(base) | 100001 | rd | base || offset(16) | rd <- M[base + offset] |
| SF rt, offset(base) | 010000 | rt | base || offset(16) | M[base + offset] <- rt |
| ADD rd, rs, rt | 000010 | rd | rs | rt | \* | rd <- rs + rt |
| SUB rd, rs, rt | 000011 | rd | rs | rt | \* | rd <- rs - rt |
| MUL rd, rs, rt | 000100 | rd | rs | rt | \* | rd <- rs * rt |
| XOR rd, rs, rt | 000101 | rd | rs | rt | \* | rd <- rs XOR rt |
| ADDI rd, rs, immediate | 001000 | rd | rs || immediate(16) | rd <- rs + immediate |
| SLLI rd, rs, immediate | 001001 | rd | rs | \* | immediate(5) | rd <- rs << immediate |
| ORI rd, rs, immediate | 001010 | rd | rs || immediate(16) | rd <- rs OR immediate |
| FADD rd, rs, rt | 110010 | rd | rs | rt | \* | rd <- rs + rt |
| FSUB rd, rs, rt | 110011 | rd | rs | rt | \* | rd <- rs - rt |
| FMUL rd, rs, rt | 110100 | rd | rs | rt | \* | rd <- rs * rt |
| FDIV rd, rs, rt | 110101 | rd | rs | rt | \* | rd <- rs / rt |
| FNEG rd, rs | 110110 | rd | rs | \* | \* | rd <- -rs |
| FABS rd, rs | 110111 | rd | rs | \* | \* | rd <- ABS(rs) |
| SQRT rd, rs | 111000 | rd | rs | \* | \* | rd <- SQRT(rs) |
| FLOOR rd, rs | 111001 | rd | rs | \* | \* | rd <- FLOOR(rs) |
| FTOI rd, rs | 011010 | rd | rs | \* | \* | rd <- FTOI(rs) |
| ITOF rd, rs | 101010 | rd | rs | \* | \* | rd <- ITOF(rs) |
| MOVF rd, rs | 111010 | rd | rs | \* | \* | rd <- rs |
| J address | 001011 |||| address(26) | pc <- address << 2 |
| JAL address | 001100 |||| address(26) | pc <- address << 2; r31 <- pc + 4 |
| JALR rd, rs | 001101 | rd | rs | \* | \* | pc <- rs; rd <- pc + 4 |
| SLTF rd, rs, rt | 010010 | rd | rs | rt | \* | \* | rd[0] <- rs < rt |
| BNE rs, rt, offset | 101100 | rs | rt || offset(16) | pc <- pc + (offset << 2) if rs != rt |
| BGE rs, rt, offset | 101101 | rs | rt || offset(16) | pc <- pc + (offset << 2) if rs >= rt |
| BLE rs, rt, offset | 101110 | rs | rt || offset(16) | pc <- pc + (offset << 2) if rs <= rt |
| BEQF rs, rt, offset | 011100 | rs | rt || offset(16) | pc <- pc + (offset << 2) if rs == rt |
| BLTF rs, rt, offset | 011101 | rs | rt || offset(16) | pc <- pc + (offset << 2) if rs < rt |
| OUTB rs | 001110 | \* | rs | \* | \* | out(byte) <- rs |
| INF rd | 111111 | rd | \* | \* | \* | rd <- in(word) |
| IN rd | 001111 | rd | \* | \* | \* | rd  <- in(word) |

MOV rd, rs = ADD rd, rs, $0

NOP = SLLI $0, $0, 0

JR rs = JALR $0, rs
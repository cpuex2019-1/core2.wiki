| Instruction | op(6) | (5) | (5) | (5) | (11)  | pseudo code |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| SW rt, offset(rs) | 000000 | rt | base || offset(16) | M[rs + offset] <- rt |
| SF ft, offset(rs) | 010000 | ft | base || offset(16) | M[rs + offset] <- ft |
| LW rd, offset(rs) | 000001 | rd | base || offset(16) | rd <- M[rs + offset] |
| LF fd, offset(rs) | 100001 | fd | base || offset(16) | fd <- M[rs + offset] |
| LWR rd, rs, rt | 010001 | rd | rs | rt | \* | rd <- M[rs + rt] |
| LFR fd, rs, rt | 110001 | fd | rs | rt | \* | fd <- M[rs + rt] |
| ADD rd, rs, rt | 000010 | rd | rs | rt | \* | rd <- rs + rt |
| SUB rd, rs, rt | 000011 | rd | rs | rt | \* | rd <- rs - rt |
| MUL rd, rs, rt | 000100 | rd | rs | rt | \* | rd <- rs * rt |
| XOR rd, rs, rt | 000101 | rd | rs | rt | \* | rd <- rs XOR rt |
| ADDI rd, rs, immediate | 001000 | rd | rs || immediate(16) | rd <- rs + immediate |
| SLLI rd, rs, immediate | 001001 | rd | rs | \* | ****00 immediate(5) | rd <- rs << immediate |
| SRLI rd, rs, immediate | 001001 | rd | rs | \* | ****01 immediate(5) | rd <- rs >> immediate |
| SRAI rd, rs, immediate | 001001 | rd | rs | \* | ****11 immediate(5) | rd <- rs >>> immediate |
| ORI rd, rs, immediate | 001010 | rd | rs || immediate(16) | rd <- rs OR immediate |
| FADD fd, fs, ft | 110010 | fd | fs | ft | \* | fd <- fs + ft |
| FSUB fd, fs, ft | 110011 | fd | fs | ft | \* | fd <- fs - ft |
| FMUL fd, fs, ft | 110100 | fd | fs | ft | \* | fd <- fs * ft |
| FDIV fd, fs, ft | 110101 | fd | fs | ft | \* | fd <- fs / ft |
| FNEG fd, fs | 110110 | fd | fs | \* | \* | fd <- -fs |
| FABS fd, fs | 110111 | fd | fs | \* | \* | fd <- ABS(fs) |
| SQRT fd, fs | 111000 | fd | fs | \* | \* | fd <- SQRT(fs) |
| FLOOR fd, fs | 111001 | fd | fs | \* | \* | fd <- FLOOR(fs) |
| FTOI rd, fs | 011010 | rd | fs | \* | \* | rd <- FTOI(fs) |
| ITOF fd, rs | 101010 | fd | rs | \* | \* | fd <- ITOF(rs) |
| MOVF fd, fs | 111010 | fd | fs | \* | \* | fd <- fs |
| J address | 001011 |||| address(26) | pc <- address << 2 |
| JAL address | 001100 |||| address(26) | pc <- address << 2; r31 <- pc + 4 |
| JALR rd, rs | 001101 | rd | rs | \* | \* | pc <- rs; rd <- pc + 4 |
| SLT rd, rs, rt | 000111 | rd | rs | rt | \* | rd[0] <- rs < rt |
| SLTF rd, fs, ft | 010010 | rd | fs | ft | \* | rd[0] <- fs < ft |
| BNE rs, rt, offset | 101100 | rs | rt || offset(16) | pc <- pc + (offset << 2) if rs != rt |
| BLE rs, rt, offset | 101110 | rs | rt || offset(16) | pc <- pc + (offset << 2) if rs <= rt |
| BEQF fs, ft, offset | 011100 | fs | ft || offset(16) | pc <- pc + (offset << 2) if fs == ft |
| BLTF fs, ft, offset | 011101 | fs | ft || offset(16) | pc <- pc + (offset << 2) if fs < ft |
| OUTB rs | 001110 | \* | rs | \* | \* | out(byte) <- rs |
| INF fd | 111111 | fd | \* | \* | \* | fd <- in(word) |
| IN rd | 001111 | rd | \* | \* | \* | rd  <- in(word) |

\* ...... don't care

MOV rd, rs = ADD rd, rs, $0

NOP = SLLI $0, $0, 0

JR rs = JALR $0, rs

BGE rs, rt, offset = BLE rt, rs, offset

### Opcode Matrix

| **2nd byte🠖**<br>**1st byte🠗** | **0** | **1** | **2** | **3** | **4** | **5** | **6** | **7** | **8** | **9**   | **A** | **B** | **C** | **D** | **E** | **F** |
| ------------------------------ | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ------- | ----- | ----- | ----- | ----- | ----- | ----- |
| **0**                          | NOP   | STORE | LOAD  | IN    | OUT   |       |       |       |       |         |       |       |       |       |       |       |
| **1**                          |       | ADD   | SUB   | MUL   | DIV   | MOD   | AND   | OR    | XOR   | SHL     | SHR   | NOT   | SHRA  |       |       | COMP  |
| **2**                          | JUMP  | JNEG  | JZER  | JPOS  | JNNEG | JNZER | JNPOS | JLES  | JEQU  | JGRE    | JNLES | JNEQU | JNGRE |       |       |       |
| **3**                          |       | CALL  | EXIT  | PUSH  | POP   | PUSHR | POPR  |       |       | (IEXIT) |       |       |       |       |       |       |
| **4\***                        |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **5**                          |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **6**                          |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **7**                          | SVC   | (HLT) | (HCF) |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **8**                          |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **9**                          |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **A**                          |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **B**                          |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **C**                          |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **D**                          |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **E**                          |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |
| **F**                          |       |       |       |       |       |       |       |       |       |         |       |       |       |       |       |       |

*Reserved for floating point extension.  
Data in (parentheses) is subject to change.

### Instruction List

| Oper  | Hex    | P   | Desc.                               |
| ----- | ------ | --- | ----------------------------------- |
| NOP   | 0x00   |     |                                     |
| STORE | 0x01   |     |                                     |
| LOAD  | 0x02   |     |                                     |
| IN    | 0x03   |     |                                     |
| OUT   | 0x04   |     |                                     |
| ADD   | 0x11   |     |                                     |
| SUB   | 0x12   |     |                                     |
| MUL   | 0x13   |     |                                     |
| DIV   | 0x14   |     |                                     |
| MOD   | 0x15   |     |                                     |
| AND   | 0x16   |     |                                     |
| OR    | 0x17   |     |                                     |
| XOR   | 0x18   |     |                                     |
| SHL   | 0x19   |     |                                     |
| SHR   | 0x1A   |     |                                     |
| NOT   | 0x1B   |     |                                     |
| SHRA  | 0x1C   |     |                                     |
| COMP  | 0x1F   |     |                                     |
| JUMP  | 0x20   |     |                                     |
| JNEG  | 0x21   |     |                                     |
| JZER  | 0x22   |     |                                     |
| JPOS  | 0x23   |     |                                     |
| JNNEG | 0x24   |     |                                     |
| JNZER | 0x25   |     |                                     |
| JNPOS | 0x26   |     |                                     |
| JLES  | 0x27   |     |                                     |
| JEQU  | 0x28   |     |                                     |
| JGRE  | 0x29   |     |                                     |
| JNLES | 0x2A   |     |                                     |
| JNEQU | 0x2B   |     |                                     |
| JNGRE | 0x2C   |     |                                     |
| CALL  | 0x31   |     | Subroutine call                     |
| EXIT  | 0x32   |     | Subroutine return                   |
| PUSH  | 0x33   |     | SP is incremented *before* writing. |
| POP   | 0x34   |     | SP is decremented *after* reading.  |
| PUSHR | 0x35   |     | Push registers R0..R6 to stack.     |
| POPR  | 0x36   |     |                                     |
| IEXIT | (0x39) | *   | Interrupt return                    |
| SVC   | 0x70   |     | Supervisor call                     |
| HLT   | (0x71) | *   | Halt                                |
| HCF   | (0x72) | *   | Irrecoverable halt                  |
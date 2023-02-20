### Instructions Basics:

An instruction contains three parts:  
`Command`, `1st operand`, and `2nd operand`

Example instruction that adds 2 to Register 1: `ADD R1, =2`  
Example instruction that adds value of R2 to R1: `ADD R1, R2`  
Example instruction that does both: `ADD R1, =2(R2)`  

### Full Syntax:
`OPER Rj, MADDR(Ri)`, where
* `OPER` is the command
* `Rj` is the 1st operand. It can only be a register R0..R7 (inclusive)
* `M` is the addressing mode. Value can be 0..2 (inclusive)
* `ADDR` is the address.
* `Ri` is the second register.

Mode has 3 possible values:
0: Immediate operand.
1: Direct addressing (points to a value in memory).
2: Indirect addressing (points to a pointer in memory).

The second operand consists of `M` `ADDR` `Ri`.  
0: The final value is simply `ADDR`+`Ri`.  
1: We do the above, but treat the result as a pointer. The value is fetched from memory. 
2: We do the above, but treat the result as a pointer. The value is fetched from memory (again). 

By default, mode is 1. Adding a mode sign "=", or "@" will decrement or increment the mode.  

`ADD R2, =2` Immediate  
`ADD R2, 2`  Direct  
`ADD R2, @2` Indirect  

The 32 bit instruction is structured the following way:
| Opcode      | Rj      | Mode   | Ri     | Address |
| ----------- | ------- | ------ | ------ | ------- |
| 8 bits      | 3 bits  | 2 bits | 3 bits | 16 bits |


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
| HLT   | (0x71) | *   | Halt. An interrupt will wake the CPU.                               |
| HCF   | (0x72) | *   | Halt & Catch Fire. Emulation will be stopped.       |
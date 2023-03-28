# Syntax Reference
## Basics:
An instruction contains three parts:  
`Command`, `1st operand`, and `2nd operand`

Example instruction that adds 2 to Register 1: `ADD R1, =2`  
Example instruction that adds value of R2 to R1: `ADD R1, R2`  
Example instruction that does both: `ADD R1, =2(R2)`  

## Full Syntax:
`OPER Rj, MADDR(Ri)`, where
* `OPER` is the command
* `Rj` is the 1st operand. It can only be a register R0..R7 (inclusive)
* `M` is the addressing mode. Value can be 0..2 (inclusive)
* `ADDR` is the address.
* `Ri` is the second register.

### Second operand and addressing mode
  
The second operand consists of `M` `ADDR` `Ri`.
* **Mode 0 - Immediate operand:**  
The value of second operand is simply `ADDR+Ri`. 
* **Mode 1 - Direct addressing:**  
The value is fetched from memory (from address `ADDR+Ri`). 
* **Mode 2 - Indirect addressing:**  
`ADDR+Ri` points to a pointer (we do the fetch twice).

By default, mode is 1. Adding a mode sign "=", or "@" will let you change that.  
* `ADD R2, =2` Mode 0: Immediate  
* `ADD R2,  2` Mode 1: Direct  
* `ADD R2, @2` Mode 2: Indirect   

Note that if you don't specify an address, the mode is decremented by 1:
* `ADD R2, =R1` Mode -1: Illegal, this will not compile  
* `ADD R2,  R1` Mode 0: Immediate  
* `ADD R2, @R1` Mode 1: Direct  

For some instructions, such as `STORE` and `JUMP` default is 0:
* `STORE R2, =2` Mode -1: You can't store a value into a value! It has to be an address.
* `STORE R2,  2` Mode 0
* `STORE R2, @2` Mode 1
* `STORE R2, =R1` Mode -2: Super illegal.
* `STORE R2,  R1` Mode -1: Still illegal.
* `STORE R2, @R1` Mode 0: R1 tells the address

Other examples:
* `ADD R2, R0   ` Mode 0
* `ADD R2, 0    ` Mode 1
* `ADD R2, (R0) ` Mode 1
* `ADD R2, 0(R0)` Mode 1

### R0 in second operand
Ri is 3 bits long, which means that there are exactly 8 different combinations. Each of these maps to one of the 8 registers. But what if you don't specify a register? There's no room for such state! Therefore R0 is ignored in the second operand. The following have the same effect regardless of what value R0 holds:
* `ADD R2, =7(R0)`
* `ADD R2, =7    `

## Instruction binary layout
The 32 bits of an instruction is structured the following way:
| Opcode | Rj     | Mode   | Ri     | Address |
| ------ | ------ | ------ | ------ | ------- |
| 8 bits | 3 bits | 2 bits | 3 bits | 16 bits |

Note that unlike some real architectures, addressing mode and registers are not in the opcode. It is technically possible to use undocumented modes for some instructions, if you get around the compiler restrictions.

# Instructions Reference
## Opcode Matrix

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

## Instruction List
#### Data transfer
| Oper  | Value | P   | M   | Description | Note |
| ----- | ----- | --- | --- | ----------- | ---- |
| STORE | 0x01  |     | 0   |             |      |
| LOAD  | 0x02  |     | 1   |             |      |
| IN    | 0x03  |     | 1   |             |      |
| OUT   | 0x04  |     | 1   |             |      |
#### Arithmetic and logic
| Oper | Value | P   | M   | Description | Note                     |
| ---- | ----- | --- | --- | ----------- | ------------------------ |
| ADD  | 0x11  |     | 1   |             |                          |
| SUB  | 0x12  |     | 1   |             |                          |
| MUL  | 0x13  |     | 1   |             |                          |
| DIV  | 0x14  |     | 1   |             |                          |
| MOD  | 0x15  |     | 1   |             |                          |
| AND  | 0x16  |     | 1   |             |                          |
| OR   | 0x17  |     | 1   |             |                          |
| XOR  | 0x18  |     | 1   |             |                          |
| SHL  | 0x19  |     | 1   |             |                          |
| SHR  | 0x1A  |     | 1   |             |                          |
| NOT  | 0x1B  |     | 1   |             | 2nd operand is not used. |
| SHRA | 0x1C  |     | 1   |             |                          |
| COMP | 0x1F  |     | 1   |             |                          |
#### Branching
| Oper  | Value | P   | M   | Description                         | Note           |
| ----- | ----- | --- | --- | ----------------------------------- | -------------- |
| JUMP  | 0x20  |     | 0   | Jump to address                     | Rj is not used |
| JNEG  | 0x21  |     | 0   | Jump if Rj is negative              |                |
| JZER  | 0x22  |     | 0   | Jump if Rj is zero                  |                |
| JPOS  | 0x23  |     | 0   | Jump if Rj is positive              |                |
| JNNEG | 0x24  |     | 0   | Jump if Rj is not negative          |                |
| JNZER | 0x25  |     | 0   | Jump if Rj is not zero              |                |
| JNPOS | 0x26  |     | 0   | Jump if Rj is not positive          |                |
| JLES  | 0x27  |     | 0   | Jump if comparison resulted L       | Rj is not used |
| JEQU  | 0x28  |     | 0   | Jump if comparison resulted E       | Rj is not used |
| JGRE  | 0x29  |     | 0   | Jump if comparison resulted G       | Rj is not used |
| JNLES | 0x2A  |     | 0   | Jump if comparison did not result L | Rj is not used |
| JNEQU | 0x2B  |     | 0   | Jump if comparison did not result E | Rj is not used |
| JNGRE | 0x2C  |     | 0   | Jump if comparison did not result G | Rj is not used |
#### Subroutines
| Oper  | Value  | P   | M   | Description       | Note |
| ----- | ------ | --- | --- | ----------------- | ---- |
| CALL  | 0x31   |     | 0   | Subroutine call   |      |
| EXIT  | 0x32   |     | 1   | Subroutine return |      |
| IEXIT | (0x39) | *   | 1   | Interrupt return  |      |
#### Stack
| Oper  | Value | P   | M   | Description                             | Note                        |
| ----- | ----- | --- | --- | --------------------------------------- | --------------------------- |
| PUSH  | 0x33  |     | 1   | SP is incremented *before* writing.     |                             |
| POP   | 0x34  |     | 1   | SP is decremented *after* reading.      | 2nd operand must be Ri only |
| PUSHR | 0x35  |     | 1   | Push registers R0..R6 (incl.) to stack. | 2nd operand is not used.    |
| POPR  | 0x36  |     | 1   |                                         | 2nd operand is not used.    |
#### System
| Oper | Value  | P   | M   | Description                             | Note |
| ---- | ------ | --- | --- | --------------------------------------- | ---- |
| SVC  | 0x70   |     | 1   | Supervisor call                         |      |
| HLT  | (0x71) | *   | 1   | Halt. An interrupt will wake the CPU.   |      |
| HCF  | (0x72) | *   | 1   | Halt & Catch Fire. Emulation will stop. |      |
#### Misc
| Oper | Value | P   | M   | Description               | Note                     |
| ---- | ----- | --- | --- | ------------------------- | ------------------------ |
| NOP  | 0x00  |     | 1   | No operation. Do nothing. | Neither operand is used. |

P: Privileged instruction  
M: Default Mode
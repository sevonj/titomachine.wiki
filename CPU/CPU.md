A simple 32-bit CPU with 8 general purpose registers (GPR)

![image](https://github.com/sevonj/titomachine/wiki/CPU/cpu_diagram.drawio.png)

Every register in the diagram is 32 bits wide.

# CPU Components

## Arithmetic Logic Unit (ALU)
ALU is responsible for performing arithmetic and bitwise operations on integers.

## Floating Point Unit (FPU)
FPU is responsible for operating on floating point values. This does not exist in Titomachine implementation. Floating point support may be added in future.

## General Purpose Registers (GPR)
| Name    | Description                                                                                              |
| ------- | -------------------------------------------------------------------------------------------------------- |
| R0      | Always returns zero in 2nd operand. This is because there is no room for a separate "no register" state. |
| R1      |                                                                                                          |
| R2      |                                                                                                          |
| R3      |                                                                                                          |
| R4      |                                                                                                          |
| R5      |                                                                                                          |
| R6 (SP) | Works the same as any GPR, but used for Stack Pointer.                                                   |
| R7 (FP) | Works the same as any GPR, but used for Frame Pointer.                                                   |

## Control Unit (CU)
| Name                      | Description                                                                  |
| ------------------------- | ---------------------------------------------------------------------------- |
| PC (Program Counter)      | PC contains the memory address of the next instruction.                      |
| IR (Instruction Register) | In execution, the first step is to load the instruction pointed by PC to IR. |
| TR (Temporary Register)   | Value of the second operand is loaded here.                                  |
| SR (Status Register)      | Individual bits of this register correspond to current state of operation    |

### SR bits:
| idx | Name | Description                                                    |
| --- | ---- | -------------------------------------------------------------- |
| 31  | G    | Comparison result (Greater)                                    |
| 30  | E    | Comparison result (Equal)                                      |
| 29  | L    | Comparison result (Less)                                       |
| 28  | O    | Overflow: Triggers exception                                   |
| 27  | Z    | Zero division: Triggers exception                              |
| 26  | U    | Unknown instruction: Triggers exception                        |
| 25  | M    | Memory protection error: Triggers exception                    |
| 24  | I    | Interrupt: Triggers exception                                  |
| 23  | S    | SVC: Triggers exception                                        |
| 22  | P    | Privileged mode: If not set, privileged instructions trigger U |
| 21  | D    | Disable interrupts: I does not result in an exception          |
| ..  | -    | unused bits                                                    |
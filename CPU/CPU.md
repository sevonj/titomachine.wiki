A simple 32-bit CPU with 8 programmer visible registers.

![image](https://github.com/sevonj/titomachine/wiki/CPU/cpu_diagram.drawio.png)

Every register shown in the diagram is 32 bits wide. The diagram omits some of the more advanced topics.

# CPU Components

## ALU
The Arithmmetic Logical Unit is responsible for performing arithmetic and bitwise operations on integers.

## FPU
The Floating Point Unit is responsible for operating on floating point values. This does not exist in Titomachine implementation. Floating point support may be added in future.

## GPRs
The General Purpose Registers are your local workspace. If you want to operate on a value stored in memory, you need to load to a register first, and store it back to memory once you're done.
The stack pointer is (TODO explanation) ... fp ...

| Register | Description                                                                                                       |
| -------- | ----------------------------------------------------------------------------------------------------------------- |
| R0       | Always returns zero in 2nd operand. Because there is no room for a separate "no register" state, R0 acts as such. |
| R1       |                                                                                                                   |
| R2       |                                                                                                                   |
| R3       |                                                                                                                   |
| R4       |                                                                                                                   |
| R5       |                                                                                                                   |
| R6 (SP)  | Works the same as any GPR, but used for Stack Pointer.                                                            |
| R7 (FP)  | Works the same as any GPR, but used for Frame Pointer.                                                            |

## CU
The Control Unit mainly commands other components.

| Register                  | Description                                                                                                     |
| ------------------------- | --------------------------------------------------------------------------------------------------------------- |
| PC (Program Counter)      | PC contains the memory address of the next instruction. Incremented right after fetching the instruction to IR. |
| IR (Instruction Register) | In execution, the first step is to load the instruction pointed by PC to IR.                                    |
| TR (Temporary Register)   | Value of the second operand is loaded here.                                                                     |
| SR (Status Register)      | Individual bits of this register correspond to current state of operation                                       |

### Status Bits
|                      ![image](https://user-images.githubusercontent.com/100710152/229309442-9f34d042-2e7d-410d-9b3b-9151442d2b7e.png)                       |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *If your program fails, you can look at the Status Register for clues. In this example the letter Z tells us that the program attempted to divide by zero.* |

| idx | Name | Description                                                                               |
| --- | ---- | ----------------------------------------------------------------------------------------- |
| 31  | G    | Comparison result (Greater)                                                               |
| 30  | E    | Comparison result (Equal)                                                                 |
| 29  | L    | Comparison result (Less)                                                                  |
| 28  | O    | Integer overflow (or underflow)                                                           |
| 27  | Z    | Zero division                                                                             |
| 26  | U    | Unknown instruction                                                                       |
| 25  | M    | Memory protection error                                                                   |
| 24  | I    | An Interrupt is waiting.                                                                  |
| 23  | S    | SVC - SuperVisor Call                                                                     |
| 22  | P    | Privileged mode: If not set, privileged instructions won't execute and instead set bit U. |
| 21  | D    | Disable interrupts: If set, status bits won't trigger an exception.                       |



Status bits GEL are set and cleared by `COMP` instruction. They are used by conditional branching instructions, such as `JLES` (jump if less). If any of the status bits OZUMIS are set, the CPU will move to an exception handler instead of fetching the next instruction. See [[Exceptions]].

Currently there is no method to access P or D.

## MMU
The Memory Management Unit Reaponsible for memory access.

| Register                      | Description                                   |
| ----------------------------- | --------------------------------------------- |
| BASE                          | The base is the offset of virtual address.    |
| LIMIT                         | Highest virtual address allowed.              |
| MAR (Memory Address Register) | When accessing memory, the address goes here. |
| MBR (Memory Buffer Register)  | When accessing memory, the value goes here.   |
| BUSCTL (Bus Control Register) | When accessing memory, the command goes here  |

### Virtual addresses
todo explanation
Currently there is no way to access BASE and LIMIT registers.

### MAR, MBR, and BUSCTL
The CPU is connected to the **System Bus** via the MMU. The system bus consists of **Address Bus**, **Data Bus**, and **Control Bus**. 

- MAR is directly wired to the address bus.
- MBR is directly wired to the data bus.
- BUSCTL is directly wired to the control bus.

The point of these registers is probably best explained by giving an example.

Steps taken when the CPU writes to memory:
1. MMU writes the address to MAR.
2. MMU writes the value to MBR.
3. MMU writes "write" command to BUSCTL.
4. Memory device sees command, address, and value. It writes the value to the address.

Steps taken when the CPU reads from memory:
1. MMU writes the address to MAR.
2. MMU writes "read" command to BUSCTL.
4. Memory device sees command, address, and value. It reads the specified address and sends the value to Data Bus.
5. MMU sees the value in MBR and sends it to CU.

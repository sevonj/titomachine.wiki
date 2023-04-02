When any of the status bits OZUMIS are set in the [[SR|CPU#CU]], the CPU will jump to an exception handler. The check can be disabled by setting interrupt disable on the SR.

# Exception Handlers
An exception handler is a piece of TTK-code that determines what to do in case of an exception.

On TTK-91, there are three types of exceptions:
- **Trap:**  
The program has done something that triggered an exception.
- **Interrupt:**  
A device has caused an exception. See [[PIC]] for details on how to use interrupts.
- **Supervisor Call (SVC):**  
The program has explicitly called the system software with `SVC` instruction.

By default, Titomachine sneaks in a basic set of handlers to address 0x1800. The default SVCs are intended follow the function of the faux SVCs in Titokone. Most of exception handlers are placeholders consisting of a single HCF instruction that kills your instance. Source code for default handlers can be found [here](https://github.com/sevonj/titomachine/blob/master/samples/svc.k91). Notice how status bits I and S have multiple handlers. When an interrupt, or an SVC occurs, The CPU will find the index from TR.


# Interrupt Vector Table
The Interrupt Vector Table (IVT) is a set of CPU registers that contains the memory location of each exception handler. When compiling a program. If you write your own exception handlers, the compiler will set the IVT entries for you. Just label them accordingly (labels are subject to change).
        
| Entry | SR  | TR  | Type      | Handler                 | Behaviour                                                                                               | Label | Notes                                            |
| ----- | --- | --- | --------- | ----------------------- | ------------------------------------------------------------------------------------------------------- | ----- | ------------------------------------------------ |
| 0     | O   | any | Trap      | Overflow                | HCF (placeholder)                                                                                       | todo  |                                                  |
| 1     | Z   | any | Trap      | Zero div                | HCF (placeholder)                                                                                       | ..    |                                                  |
| 2     | U   | any | Trap      | Unknown instruction     | HCF (placeholder)                                                                                       |       |                                                  |
| 3     | M   | any | Trap      | Forbidden Memory access | HCF (placeholder)                                                                                       |       |                                                  |
| 4     | -   | -   | -         | unused                  | HCF (placeholder)                                                                                       |       |                                                  |
| 5     | I   | 5   | Interrupt | Memory parity error     | HCF (placeholder)                                                                                       |       | Seems rather unlikely to achieve in an emulator. |
| 6     | I   | 6   | Interrupt | Timer interrupt         | Clear interrupt and return. This is useful for a basic delay using timer which wakes the CPU from halt. |       |                                                  |
| 7     | I   | 7   | Interrupt | Keyboard                | HCF (placeholder)                                                                                       |       |                                                  |
| 8     | I   | 8   | Interrupt | Mouse                   | HCF (placeholder)                                                                                       |       |                                                  |
| 9     | I   | 9   | Interrupt | Disc drive              | HCF (placeholder)                                                                                       |       |                                                  |
| 10    | I   | 10  | Interrupt | Printer                 | HCF (placeholder)                                                                                       |       |                                                  |
| 11    | S   | 11  | SVC       | HALT                    | HCF                                                                                                     |       |                                                  |
| 12    | S   | 12  | SVC       | READ                    | todo                                                                                                    |       |                                                  |
| 13    | S   | 13  | SVC       | WRITE                   | todo                                                                                                    |       |                                                  |
| 14    | S   | 14  | SVC       | TIME                    | todo                                                                                                    |       |                                                  |
| 15    | S   | 15  | SVC       | DATE                    | todo                                                                                                    |       |                                                  |
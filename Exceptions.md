When any of the status bits OZUMIS are set in the [SR](CPU#CU), the CPU will jump to an exception handler. The check can be disabled by setting interrupt disable on the SR.

# Exception Handlers
An exception handler is a piece of TTK-code that determines what to do in case of an exception.

On TTK-91, there are three types of exceptions:
- **Trap:**  
The program has done something that triggered an exception.
- **Interrupt:**  
A device has caused an exception. See [PIC](PIC) for details on how to use interrupts.
- **Supervisor Call (SVC):**  
The program has explicitly called the system software with `SVC` instruction.

By default, Titomachine sneaks in a basic set of handlers to address 0x1E00. The default intends to follow the function of the faux exception handlers in Titokone. Most of exception handlers are placeholders that just kill your instance. Notice how status bits I and S have multiple handlers. When an interrupt, or an SVC occurs, The CPU will find the index from TR.

[Source file for default handlers](https://github.com/sevonj/titomachine/blob/master/programs/default/default_os.k91)


# Interrupt Vector Table
The Interrupt Vector Table (IVT) is a set of CPU registers that contains the memory location of each exception handler. When compiling a program. If you write your own exception handlers, the emulator will load the IVT entries for you,just label them accordingly.
        
| Entry | SR  | TR  | Type | Handler                 | Behaviour                                                                                               | Label             |
| ----- | --- | --- | ---- | ----------------------- | ------------------------------------------------------------------------------------------------------- | ----------------- |
| 0     | O   | any | Trap | Overflow                | HCF (placeholder)                                                                                       | \__IVT_ENTRY_0__  |
| 1     | Z   | any | Trap | Zero div                | HCF (placeholder)                                                                                       | \__IVT_ENTRY_1__  |
| 2     | U   | any | Trap | Unknown instruction     | HCF (placeholder)                                                                                       | \__IVT_ENTRY_2__  |
| 3     | M   | any | Trap | Forbidden Memory access | HCF (placeholder)                                                                                       | \__IVT_ENTRY_3__  |
| 4     | -   | -   | -    | unused                  | HCF (placeholder)                                                                                       | \__IVT_ENTRY_4__  |
| 5     | I   | 5   | Int  | Memory parity error     | HCF (placeholder)                                                                                       | \__IVT_ENTRY_5__  |
| 6     | I   | 6   | Int  | Timer interrupt         | Clear interrupt and return. This is useful for a basic delay using timer which wakes the CPU from halt. | \__IVT_ENTRY_6__  |
| 7     | I   | 7   | Int  | Keyboard                | HCF (placeholder)                                                                                       | \__IVT_ENTRY_7__  |
| 8     | I   | 8   | Int  | Mouse                   | HCF (placeholder)                                                                                       | \__IVT_ENTRY_8__  |
| 9     | I   | 9   | Int  | Disc drive              | HCF (placeholder)                                                                                       | \__IVT_ENTRY_9__  |
| 10    | I   | 10  | Int  | Printer                 | HCF (placeholder)                                                                                       | \__IVT_ENTRY_10__ |
| 11    | S   | 11  | SVC  | HALT                    | HCF                                                                                                     | \__IVT_ENTRY_11__ |
| 12    | S   | 12  | SVC  | READ                    | todo                                                                                                    | \__IVT_ENTRY_12__ |
| 13    | S   | 13  | SVC  | WRITE                   | todo                                                                                                    | \__IVT_ENTRY_13__ |
| 14    | S   | 14  | SVC  | TIME                    | todo                                                                                                    | \__IVT_ENTRY_14__ |
| 15    | S   | 15  | SVC  | DATE                    | todo                                                                                                    | \__IVT_ENTRY_15__ |
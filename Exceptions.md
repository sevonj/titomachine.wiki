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
        
| Entry | SR  | TR  | Type | Handler                 | Behaviour                                                                                               | Label                |
| ----- | --- | --- | ---- | ----------------------- | ------------------------------------------------------------------------------------------------------- | -------------------- |
| 0     | O   | any | Trap | Overflow                | HCF (placeholder)                                                                                       | \_\_IVT_ENTRY_0\_\_  |
| 1     | Z   | any | Trap | Zero div                | HCF (placeholder)                                                                                       | \_\_IVT_ENTRY_1\_\_  |
| 2     | U   | any | Trap | Unknown instruction     | HCF (placeholder)                                                                                       | \_\_IVT_ENTRY_2\_\_  |
| 3     | M   | any | Trap | Forbidden Memory access | HCF (placeholder)                                                                                       | \_\_IVT_ENTRY_3\_\_  |
| 4     | -   | -   | -    | unused                  | HCF (placeholder)                                                                                       | \_\_IVT_ENTRY_4\_\_  |
| 5     | I   | 5   | Int  | Memory parity error     | HCF (placeholder)                                                                                       | \_\_IVT_ENTRY_5\_\_  |
| 6     | I   | 6   | Int  | Timer interrupt         | Clear interrupt and return. This is useful for a basic delay using timer which wakes the CPU from halt. | \_\_IVT_ENTRY_6\_\_  |
| 7     | I   | 7   | Int  | Keyboard                | HCF (placeholder)                                                                                       | \_\_IVT_ENTRY_7\_\_  |
| 8     | I   | 8   | Int  | Mouse                   | HCF (placeholder)                                                                                       | \_\_IVT_ENTRY_8\_\_  |
| 9     | I   | 9   | Int  | Disc drive              | HCF (placeholder)                                                                                       | \_\_IVT_ENTRY_9\_\_  |
| 10    | I   | 10  | Int  | Printer                 | HCF (placeholder)                                                                                       | \_\_IVT_ENTRY_10\_\_ |
| 11    | S   | 11  | SVC  | HALT                    | HCF                                                                                                     | \_\_IVT_ENTRY_11\_\_ |
| 12    | S   | 12  | SVC  | READ                    | todo                                                                                                    | \_\_IVT_ENTRY_12\_\_ |
| 13    | S   | 13  | SVC  | WRITE                   | todo                                                                                                    | \_\_IVT_ENTRY_13\_\_ |
| 14    | S   | 14  | SVC  | TIME                    | todo                                                                                                    | \_\_IVT_ENTRY_14\_\_ |
| 15    | S   | 15  | SVC  | DATE                    | todo                                                                                                    | \_\_IVT_ENTRY_15\_\_ |
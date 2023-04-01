When any of the status bits OZUMIS are set in the [[SR|CPU#CU]], the CPU will jump to an exception handler. The check can be disabled by setting interrupt disable on the SR.

# Exception Handlers
An exception handler is a piece of TTK-code that determines what to do in case of an interrupt or an error.

On TTK-91, there are three types of exceptions:
- **Trap:**  
The program has done something that triggered an exception.
- **Interrupt:**  
A device has caused an exception.
- **Supervisor Call (SVC):**  
The program has explicitly called the system software with `SVC` instruction.

Titomachine by default sneaks in a basic set of handlers to address 0x1800. The default SVCs are intended follow the function of the faux SVCs in Titokone. Most of exception handlers are placeholders consisting of a single HCF instruction that kills your instance. Source code for default handlers can be found [here](https://github.com/sevonj/titomachine/blob/master/samples/svc.k91).


# Interrupt Vector Table
The Interrupt Vector Table (IVT) is a set of CPU registers that contains the memory location of each exception handler. When compiling a program. If you write your own exception handlers, the compiler will set the IVT entries for you. Just label them accordingly. (labels are subject to change)
        
| Entry | SR  | TR  | Handler                 | Behaviour | Label | Notes                               |
| ----- | --- | --- | ----------------------- | --------- | ----- | ----------------------------------- |
| 0     | O   | any | Overflow                | HCF       | todo  |                                     |
| 1     | Z   | any | Zero div                | HCF       | ..    |                                     |
| 2     | U   | any | Unknown instruction     | HCF       |       |                                     |
| 3     | M   | any | Forbidden Memory access | HCF       |       |                                     |
| 4     |     | -   | unused                  | HCF       |       |                                     |
| 5     | I   | 5   | Memory parity error     | HCF       |       | Seems rather unlikely to get in an emulator.|
| 6     | I   | 6   | Timer interrupt         | HCF       |       |                                     |
| 7     | I   | 7   | Keyboard                | HCF       |       |                                     |
| 8     | I   | 8   | Mouse                   | HCF       |       |                                     |
| 9     | I   | 9   | Disc drive              | HCF       |       |                                     |
| 10    | I   | 10  | Printer                 | HCF       |       |                                     |
| 11    | S   | 11  | HALT                    | HCF       |       |                                     |
| 12    | S   | 12  | READ                    | todo      |       |                                     |
| 13    | S   | 13  | WRITE                   | todo      |       |                                     |
| 14    | S   | 14  | TIME                    | todo      |       |                                     |
| 15    | S   | 15  | DATE                    | todo      |       |                                     |
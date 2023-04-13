Programmable Interrupt Controller. This allows devices to trigger interrupts. It also contains a simple builtin timer. 

The PIC contains two registers:
- Mask Register: Determines which interrupts can fire
- Flag Register: Tells currently firing interrupts

Interrupt map (subject to change):
| Bit | Device                                           | Mask default |
| --- | ------------------------------------------------ | ------------ |
| 0   |                                                  | 0            |
| 1   | Timer                                            | 1            |
| 2   | [Display](Display_Classic#Interrupts) (untested) | 0            |
| 3   |                                                  | 0            |
| 4   |                                                  | 0            |
| 5   |                                                  | 0            |
| 6   |                                                  | 0            |
| 7   |                                                  | 0            |
| ..  |                                                  |              |

Ports:
| Port | CPU Port | type | Name    |
| ---- | -------- | ---- | ------- |
| 0    | 0x20     | RW   | Command |
| 1    | 0x21     | RW   | Mask    |
| 2    | 0x22     | RW   | Timer   |

Read Behaviour:
| Port        | Effect                |
| ----------- | --------------------- |
| 0 (Command) | Returns Flag Register |
| 1 (Mask)    | Returns Mask Register |
| 2 (Timer)   | Returns Timer value   |

Write Behaviour:
| Port        | Value | Effect                                                                      |
| ----------- | ----- | --------------------------------------------------------------------------- |
| 0 (Command) | 0     | Clear Flag Register                                                         |
| 0 (Command) | 1     | Disable PIC (doesn't affect Mask or Flag registers)                         |
| 0 (Command) | 2     | Enable PIC (doesn't affect Mask or Flag registers)                          |
| 1 (Mask)    | any   | Set Mask Register. If a bit is cleared, it is also cleared in Flag Register |
| 2 (Timer)   | any   | Set Timer Reload Value. Resets timer.                                       |

Read more about interrupt handling at [Exceptions](Exceptions) page.

# Timer
The builtin timer decrements every millisecond. When it reaches 0, it sets the timer interrupt flag and resets to its reload value. The timer is an unsigned 32-bit integer. Reload value 0 disables the timer. The reload value is by default 0.

Example usage:
```
LOAD R1, =5000  ; 5000 ms
OUT  R1, =0x22  ; Send wait time to timer
HLT             ; Halt
LOAD R1, =420   ; The machine should continue after 5 seconds.
OUT  R1, =CRT   ; 
HCF             ; End
```
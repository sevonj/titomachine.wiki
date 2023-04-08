Programmable Interrupt Controller. This allows devices to trigger interrupts. It also contains a simple builtin timer. 

The PIC contains two 8-bit registers:
- Mask Register: Which interrupts can fire
- Flag Register: Currently firing interrupts

Size of the registers may be increased later.

Interrupt map (subject to change):
| Bit | Device |
| --- | ------ |
| 0   |        |
| 1   | Timer  |
| 2   |        |
| 3   |        |
| 4   |        |
| 5   |        |
| 6   |        |
| 7   |        |

Ports:
| Port | CPU Port | Name    |
| ---- | -------- | ------- |
| 0    | 0x20     | Command |
| 1    | 0x21     | Mask    |
| 2    | 0x22     | Timer   |

Read Behaviour:
| Port | Effect                |
| ---- | --------------------- |
| 0    | Returns Flag Register |
| 1    | Returns Mask Register |
| 2    | Returns Timer value   |

Write Behaviour:
| Port | Value | Effect                                                                      |
| ---- | ----- | --------------------------------------------------------------------------- |
| 0    | 0     | Clear Flag Register                                                         |
| 0    | 1     | Disable PIC (doesn't affect Mask or Flag registers)                         |
| 0    | 2     | Enable PIC (doesn't affect Mask or Flag registers)                          |
| 1    | any   | Set Mask Register. If a bit is cleared, it is also cleared in Flag Register |
| 2    | any   | Set Timer Reload Value. Resets timer.                                       |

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
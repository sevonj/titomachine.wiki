The machine has both memory mapped (MMIO), and port mapped (PMIO) devices. MMIO is accessed like any memory, while ports are accessed using IN / OUT instructions. 

Some ports and addresses are read or write only. Don't write into the keyboard, for example. The device page should have an explanation on R/W behaviour.

### Memory Map
| Addr range (hex) | (decimal)     | Name                                                          | Description     |
| ---------------- | ------------- | ------------------------------------------------------------- | --------------- |
| 0x0000..=0x1FFF  | 0000..=8191   | RAM                                                           | 32 kB of ram    |
| 0x2000..=0x6AFF  | 8192..=27391  | [[Display_Classic]]                                           | Graphics screen |
| 0x6B00..=0x6B0F  | 27392..=27407 | [[Interrupt Vector Table\|Exceptions#Interrupt-Vector-Table]] | (TODO)          |

### Port Map
| Port | (dec) | Device             | Symbol | Desc                                                  |
| ---- | ----- | ------------------ | ------ | ----------------------------------------------------- |
| 0x00 | 0     | [[CRT\|Legacy IO]] | CRT    | Legacy output device. Easiest way to output a number. |
| 0x01 | 1     | [[KBD\|Legacy IO]] | KBD    | Legacy input device. Easiest way to input a number.   |
| 0x02 | 2     | [[RTC]]            | RTC    | Real-Time Clock. Returns local Unix time (32-bit)     |
| ..   | ..    |                    |        |                                                       |
| 0x06 | 6     | STDIN              | -      | Dummy device. Don't use.                              |
| 0x07 | 7     | STDOUT             | -      | Dummy device. Don't use.                              |
| ..   | ..    |                    |        |                                                       |
| 0x20 | 32    | [[PIC]]            | -      | PIC 0: Command port                                   |
| 0x21 | 33    | [[PIC]]            | -      | PIC 1: Mask port                                      |
| 0x22 | 34    | [[PIC]]            | -      | PIC 2: Interrupt timer                                |

The compiler has builtin symbols for some ports.

Example usage:
- `IN R1, =KBD` will read from port 1, which is the keyboard device. 
- `OUT R1, =34` will write to interrupt timer.

### List of planned ports
| Port | Symbol  | Desc                                                         |
| ---- | ------- | ------------------------------------------------------------ |
| ?    | GAMEPAD | Pollable gamepad device for an actually usable input method. |
| ?    | MIDI    | Midi input / output controller.                              |
| ?    | SID?    | Simple sound chip                                            |
| 6    | STDIN   | IO device that exists in titokone. Probably will be dropped. |
| 7    | STDOUT  | IO device that exists in titokone. Probably will be dropped. |
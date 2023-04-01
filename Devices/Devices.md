The machine has both memory mapped (MMIO), and port mapped (PMIO) devices. MMIO is accessed like any memory, while ports are accessed using IN / OUT instructions. 

R/W columns describe behaviour on read / write. "-" means that access results in a memory protection error, so don't try to write into the keyboard or something.

The device page will contain explanation for any asterisk*.

### Memory Map
| Addr range (hex) | (decimal)    | Name                                 | Description     |
| ---------------- | ------------ | ------------------------------------ | --------------- |
| 0x0000..=0x1FFF  | 0000..=8191  | RAM                                  | 32 kB of ram    |
| 0x2000..=0x6AFF  | 8192..=27391 | [[Display_Classic\|Display_Classic]] | Graphics screen |

### Port Map
| Port | Symbol             | Desc                                                  |
| ---- | ------------------ | ----------------------------------------------------- |
| 0    | [[CRT\|Legacy IO]] | Legacy output device. Easiest way to output a number. |
| 1    | [[KBD\|Legacy IO]] | Legacy input device. Easiest way to input a number.   |
| 2    | RTC                | Real-Time Clock. Returns local Unix time (32-bit)     |
| 6    | STDIN              | Dummy device. Don't use.                              |
| 7    | STDOUT             | Dummy device. Don't use.                              |

The compiler has builtin symbols for each port. For example, ```IN R1, =KBD``` will read from port 1, which is the keyboard device.

### List of not-yet implemented PMIO devices
| Port | Symbol  | Desc                                                         |
| ---- | ------- | ------------------------------------------------------------ |
| ?    | PIC     | Programmable Interrupt Controller                            |
| ?    | GAMEPAD | Pollable gamepad device for an actually usable input method. |
| ?    | MIDI    | Midi input / output controller.                              |
| ?    | SID?    | Simple sound chip                                            |
| 6    | STDIN   | IO device that exists in titokone. Probably will be dropped. |
| 7    | STDOUT  | IO device that exists in titokone. Probably will be dropped. |
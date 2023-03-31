# Devices
The machine has both memory mapped (MMIO), and port mapped (PMIO) devices. MMIO is accessed like any memory, while ports are accessed using IN / OUT instructions. 

R/W columns describe behaviour on read / write. "-" means that access results in a memory protection error, so don't try to write into the keyboard or something.

The device page will contain explanation for any asterisk*.

### Memory Map
| Addr range (hex) | (decimal)    | R    | W    | Name                                 | Description     |
| ---------------- | ------------ | ---- | ---- | ------------------------------------ | --------------- |
| 0x0000..=0x1FFF  | 0000..=8191  | Yes  | Yes  | RAM                                  | 32 kB of ram    |
| 0x2000..=0x6AFF  | 8192..=27391 | Yes* | Yes* | [[Display_Classic\|Display_Classic]] | Graphics screen |

### Port Map
| Port | Symbol             | R   | W   | Desc                                                  |
| ---- | ------------------ | --- | --- | ----------------------------------------------------- |
| 0    | [[CRT\|Legacy IO]] | -   | Yes | Legacy output device. Easiest way to output a number. |
| 1    | [[KBD\|Legacy IO]] | Yes | -   | Legacy input device. Easiest way to input a number.   |
| 2    | RTC                | Yes | -   | Real-Time Clock. Returns local Unix time (32-bit)     |
| 6    | STDIN              | -   | -   | Dummy device. Don't use.                              |
| 7    | STDOUT             | -   | -   | Dummy device. Don't use.                              |

The compiler has builtin symbols for each port. For example, ```IN R1, =KBD``` will read from port 1, which is the keyboard device.

### List of not-yet implemented PMIO devices
| Port | Symbol  | R    | W   | Desc                                                         |
| ---- | ------- | ---- | --- | ------------------------------------------------------------ |
| ?    | PIC     | Yes? | Yes | Programmable Interrupt Controller                            |
| ?    | GAMEPAD | Yes  | -   | Pollable gamepad device for an actually usable input method. |
| ?    | MIDI    | Yes  | Yes | Midi input / output controller.                              |
| ?    | SID?    | -?   | Yes | Simple sound chip                                            |
| 6    | STDIN   | Yes  | -   | IO device that exists in titokone. Probably will be dropped. |
| 7    | STDOUT  | -    | Yes | IO device that exists in titokone. Probably will be dropped. |
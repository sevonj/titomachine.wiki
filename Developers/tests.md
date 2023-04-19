The project contains tests for some of the fundamental components. Run tests with `cargo test`

# Tested modules
The tests are focused on well defined functionality that should not change in the future. I have had too many bugs appear sometime after initially verifying that the code works.

All sample files are located in [programs/tests/](https://github.com/sevonj/titomachine/tree/master/programs/tests)

## Compiler
The compiler is tested by compiling sample files and checking that the binary is identical to expected.

src/editor.rs  
- fn test_compiler_variables()

samples:
 - test_compiler_variables.k91


## Disassembler
The disassembler is tested against the compiler:  
A sample is compiled, then the compiled binary is disassembled, and finally the disassembly is compiled again.
If both binaries are identical, the test passes.

src/editor.rs  
- fn test_compiler_disassembler()

samples:
- test_compiler_addressing.k91  
- test_compiler_opcodes.k91

The location of the test code is somewhat stupid for the disassembler. I plan on breaking off the both the compiler and the disassembler into a library; this can be moved then.

## Loader
To be moved to loader.rs
### IVT
src/emulator/tests.rs
- fn test_loader_ivt()

samples:
- test_loader_ivt.k91

Tests whether interrupt vector table entries in the program are identified and that IVT is correctly initialized.

## CPU
The CPU is tested by running sample files and evaluating the result.

src/emulator/tests.rs
- fn test_cpu_mmio()
- fn test_cpu_arithmetic()  
- fn test_cpu_logical()
- fn test_cpu_jumps()
- fn test_cpu_subroutines()
- fn test_cpu_stack()
- fn test_cpu_halt()
 
samples:
- test_cpu_arithmetic.k91
- test_cpu_logical.k91
- test_cpu_jumps.k91
- test_cpu_subroutines.k91
- test_cpu_stack.k91

Most instructions are tested:
| Command | Tested?                | Covered by                 |
| ------- | ---------------------- | -------------------------- |
| NOP     | <ul><li>[ ] </li></ul> | -                          |
| STORE   | <ul><li>[x] </li></ul> | test_cpu_mmio              |
| LOAD    | <ul><li>[x] </li></ul> | test_cpu_mmio              |
| IN      | <ul><li>[x] </li></ul> | [#Devices](#Devices)       |
| OUT     | <ul><li>[x] </li></ul> | [#Devices](#Devices)       |
| ADD     | <ul><li>[x] </li></ul> | test_cpu_arithmetic        |
| SUB     | <ul><li>[x] </li></ul> | test_cpu_arithmetic        |
| MUL     | <ul><li>[x] </li></ul> | test_cpu_arithmetic        |
| DIV     | <ul><li>[x] </li></ul> | test_cpu_arithmetic        |
| MOD     | <ul><li>[x] </li></ul> | test_cpu_arithmetic        |
| AND     | <ul><li>[x] </li></ul> | test_cpu_logical           |
| OR      | <ul><li>[x] </li></ul> | test_cpu_logical           |
| XOR     | <ul><li>[x] </li></ul> | test_cpu_logical           |
| SHL*    | <ul><li>[x] </li></ul> | test_cpu_logical           |
| SHR*    | <ul><li>[x] </li></ul> | test_cpu_logical           |
| NOT     | <ul><li>[x] </li></ul> | test_cpu_logical           |
| SHRA*   | <ul><li>[x] </li></ul> | test_cpu_logical           |
| COMP    | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JUMP    | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JNEG    | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JZER    | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JPOS    | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JNNEG   | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JNZER   | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JNPOS   | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JLES    | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JEQU    | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JGRE    | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JNLES   | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JNEQU   | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| JNGRE   | <ul><li>[x] </li></ul> | test_cpu_jumps             |
| CALL    | <ul><li>[x] </li></ul> | test_cpu_subroutines       |
| EXIT    | <ul><li>[x] </li></ul> | test_cpu_subroutines       |
| PUSH    | <ul><li>[x] </li></ul> | test_cpu_stack             |
| POP     | <ul><li>[x] </li></ul> | test_cpu_stack             |
| PUSHR   | <ul><li>[x] </li></ul> | test_cpu_stack             |
| POPR    | <ul><li>[x] </li></ul> | test_cpu_stack             |
| IEXIT   | <ul><li>[ ] </li></ul> | [#Exceptions](#Exceptions) |
| SVC     | <ul><li>[x] </li></ul> | [#Exceptions](#Exceptions) |
| HLT     | <ul><li>[x] </li></ul> | test_cpu_halt              |
| HCF     | <ul><li>[x] </li></ul> | test_cpu_halt              |

TODO:
- *Tests for shift instructions should be examined in more detail.
- Test remaining instructions
- Test that appropriate instructions can trigger traps (overflow, zerodiv)

### Exceptions
src/emulator/tests.rs
- fn test_cpu_exceptions()

samples:
- test_cpu_exceptions.k91

Verify that once triggered, exceptions load and execute the correct handler. (Note: This tests the capability to load a handler, not the handlers in default_os.k91!)

| IVT idx | Exception  | tested?                |
| ------- | ---------- | ---------------------- |
| 0       | Trap: O    | <ul><li>[x] </li></ul> |
| 1       | Trap: Z    | <ul><li>[x] </li></ul> |
| 2       | Trap: U    | <ul><li>[x] </li></ul> |
| 3       | Trap: M    | <ul><li>[x] </li></ul> |
| 4       | unused     | -                      |
| 5       | unused IRQ | -                      |
| 6       | IRQ (PIC)  | <ul><li>[ ] </li></ul> |
| 7       | unused IRQ | -                      |
| 8       | unused IRQ | -                      |
| 9       | unused IRQ | -                      |
| 10      | unused IRQ | -                      |
| 11      | SVC =HALT  | <ul><li>[x] </li></ul> |
| 12      | SVC =READ  | <ul><li>[x] </li></ul> |
| 13      | SVC =WRITE | <ul><li>[x] </li></ul> |
| 14      | SVC =TIME  | <ul><li>[x] </li></ul> |
| 15      | SVC =DATE  | <ul><li>[x] </li></ul> |


## Devices
### CRT
src/emulator/devices/tests.rs
- fn test_dev_crt()

Test tells the CPU to output 55 to CRT. Test passes if CRT sends 55 to the channel.

### KBD
src/emulator/devices/tests.rs
- fn test_dev_kbd()

Test has the CPU execute `IN R2, =KBD`. Test passes if input request is sent and the response is stored to R2.

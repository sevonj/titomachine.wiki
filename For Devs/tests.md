The project contains tests for some of the fundamental components. Run tests with `cargo test`

# Tested modules
All sample files are located in programs/tests/

## Compiler
The compiler is tested by compiling sample files and checking that the binary is identical to expected.

test code: src/editor.rs  
samples:
 - test_compiler_addressing.k91 (no test written for this sample yet) 
 - test_compiler_opcodes.k91 (no test written for this sample yet) 
 - test_compiler_variables.k91 


## Disassembler
The disassembler is tested against the compiler:  
A sample is compiled, then the compiled binary is disassembled, and finally the disassembly is compiled again.
If both binaries are identical, the test passes.

test code: src/editor.rs  
samples:
- test_compiler_addressing.k91  
- test_compiler_opcodes.k91  

The location of the test code is somewhat stupid for the disassembler. I plan on breaking off the both the compiler and the disassembler into a library; this can be moved then.


## CPU
The CPU is tested by running sample files and evaluating the result.

Test code: src/emulator/tests.rs  
samples:
- test_cpu_arithmetic.k91
- test_cpu_logical.k91
- test_cpu_jumps.k91
- test_cpu_stack.k91

Most instructions are tested:
| Command | Tested?                | Covered by              |
| ------- | ---------------------- | ----------------------- |
| NOP     | <ul><li>[ ] </li></ul> | -                       |
| STORE   | <ul><li>[ ] </li></ul> | -                       |
| LOAD    | <ul><li>[ ] </li></ul> | -                       |
| IN      | <ul><li>[ ] </li></ul> | -                       |
| OUT     | <ul><li>[ ] </li></ul> | -                       |
| ADD     | <ul><li>[x] </li></ul> | test_cpu_arithmetic.k91 |
| SUB     | <ul><li>[x] </li></ul> | test_cpu_arithmetic.k91 |
| MUL     | <ul><li>[x] </li></ul> | test_cpu_arithmetic.k91 |
| DIV     | <ul><li>[x] </li></ul> | test_cpu_arithmetic.k91 |
| MOD     | <ul><li>[x] </li></ul> | test_cpu_arithmetic.k91 |
| AND     | <ul><li>[x] </li></ul> | test_cpu_logical.k91    |
| OR      | <ul><li>[x] </li></ul> | test_cpu_logical.k91    |
| XOR     | <ul><li>[x] </li></ul> | test_cpu_logical.k91    |
| SHL*    | <ul><li>[x] </li></ul> | test_cpu_logical.k91    |
| SHR*    | <ul><li>[x] </li></ul> | test_cpu_logical.k91    |
| NOT     | <ul><li>[x] </li></ul> | test_cpu_logical.k91    |
| SHRA*   | <ul><li>[x] </li></ul> | test_cpu_logical.k91    |
| COMP    | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JUMP    | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JNEG    | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JZER    | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JPOS    | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JNNEG   | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JNZER   | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JNPOS   | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JLES    | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JEQU    | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JGRE    | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JNLES   | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JNEQU   | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| JNGRE   | <ul><li>[x] </li></ul> | test_cpu_jumps.k91      |
| CALL    | <ul><li>[ ] </li></ul> | -                       |
| EXIT    | <ul><li>[ ] </li></ul> | -                       |
| PUSH    | <ul><li>[x] </li></ul> | test_cpu_stack.k91      |
| POP     | <ul><li>[x] </li></ul> | test_cpu_stack.k91      |
| PUSHR   | <ul><li>[x] </li></ul> | test_cpu_stack.k91      |
| POPR    | <ul><li>[x] </li></ul> | test_cpu_stack.k91      |
| IEXIT   | <ul><li>[ ] </li></ul> | -                       |
| SVC     | <ul><li>[ ] </li></ul> | -                       |
| HLT     | <ul><li>[ ] </li></ul> | -                       |
| HCF     | <ul><li>[ ] </li></ul> | -                       |

TODO:
- *Shift instructions should be examined in more detail.
- Test remaining instructions
- Test interrupt handling
- Test traps for all appropriate instructions (overflow, zerodiv)

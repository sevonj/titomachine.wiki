The project contains tests for some of the fundamental components. Run tests with `cargo test`

# Tested modules
All sample files are located in programs/tests/

## Compiler
The compiler is tested by compiling sample files.

Test code:
 - src/editor.rs
Samples:
 - test_compiler_addressing.k91 (no test written for this sample yet) 
 - test_compiler_opcodes.k91 (no test written for this sample yet) 
 - test_compiler_variables.k91 


## Disassembler
The disassembler is tested against the compiler:  
The compiled binary is disassembled, and the disassembly is compiled again.
If both binaries are identical, the test passes.

Test code:
- src/editor.rs
Samples:
- test_compiler_addressing.k91  
- test_compiler_opcodes.k91  

The location of the test code is somewhat stupid. I plan on breaking off the compiler into a library; this can be moved then.


## CPU
The CPU is tested by running sample files and evaluating the result.

Test code: src/emulator/tests.rs

Most instructions are tested:
| Command | Tested?       | Sample file             |
| ------- | ------------- | ----------------------- |
| NOP     | <li>[ ] </li> | ?                       |
| STORE   | <li>[ ] </li> | (IO file)               |
| LOAD    | <li>[ ] </li> | (IO file)               |
| IN      | <li>[ ] </li> | (IO file)               |
| OUT     | <li>[ ] </li> | (IO file)               |
| ADD     | <li>[x] </li> | test_cpu_arithmetic.k91 |
| SUB     | <li>[x] </li> | test_cpu_arithmetic.k91 |
| MUL     | <li>[x] </li> | test_cpu_arithmetic.k91 |
| DIV     | <li>[x] </li> | test_cpu_arithmetic.k91 |
| MOD     | <li>[x] </li> | test_cpu_arithmetic.k91 |
| AND     | <li>[x] </li> | test_cpu_logical.k91    |
| OR      | <li>[x] </li> | test_cpu_logical.k91    |
| XOR     | <li>[x] </li> | test_cpu_logical.k91    |
| SHL*    | <li>[x] </li> | test_cpu_logical.k91    |
| SHR*    | <li>[x] </li> | test_cpu_logical.k91    |
| NOT     | <li>[x] </li> | test_cpu_logical.k91    |
| SHRA*   | <li>[x] </li> | test_cpu_logical.k91    |
| COMP    | <li>[x] </li> | test_cpu_jumps.k91      |
| JUMP    | <li>[x] </li> | test_cpu_jumps.k91      |
| JNEG    | <li>[x] </li> | test_cpu_jumps.k91      |
| JZER    | <li>[x] </li> | test_cpu_jumps.k91      |
| JPOS    | <li>[x] </li> | test_cpu_jumps.k91      |
| JNNEG   | <li>[x] </li> | test_cpu_jumps.k91      |
| JNZER   | <li>[x] </li> | test_cpu_jumps.k91      |
| JNPOS   | <li>[x] </li> | test_cpu_jumps.k91      |
| JLES    | <li>[x] </li> | test_cpu_jumps.k91      |
| JEQU    | <li>[x] </li> | test_cpu_jumps.k91      |
| JGRE    | <li>[x] </li> | test_cpu_jumps.k91      |
| JNLES   | <li>[x] </li> | test_cpu_jumps.k91      |
| JNEQU   | <li>[x] </li> | test_cpu_jumps.k91      |
| JNGRE   | <li>[x] </li> | test_cpu_jumps.k91      |
| CALL    | <li>[ ] </li> | (subroutine file)       |
| EXIT    | <li>[ ] </li> | (subroutine file)       |
| PUSH    | <li>[x] </li> | test_cpu_stack.k91      |
| POP     | <li>[x] </li> | test_cpu_stack.k91      |
| PUSHR   | <li>[x] </li> | test_cpu_stack.k91      |
| POPR    | <li>[x] </li> | test_cpu_stack.k91      |
| IEXIT   | <li>[ ] </li> | ?                       |
| SVC     | <li>[ ] </li> | ?                       |
| HLT     | <li>[ ] </li> | ?                       |
| HCF     | <li>[ ] </li> | ?                       |

TODO:
- *Shift instructions should be examined in more detail.
- Test remaining instructions
- Test interrupt handling
- Test traps for all appropriate instructions (overflow, zerodiv)

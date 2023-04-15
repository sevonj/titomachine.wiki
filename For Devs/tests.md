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
| Command | Tested? | Sample file             |
| ------- | ------- | ----------------------- |
| NOP     | []      | ?                       |
| STORE   | []      | (IO file)               |
| LOAD    | []      | (IO file)               |
| IN      | []      | (IO file)               |
| OUT     | []      | (IO file)               |
| ADD     | - [x]   | test_cpu_arithmetic.k91 |
| SUB     | - [x]   | test_cpu_arithmetic.k91 |
| MUL     | - [x]   | test_cpu_arithmetic.k91 |
| DIV     | - [x]   | test_cpu_arithmetic.k91 |
| MOD     | - [x]   | test_cpu_arithmetic.k91 |
| AND     | - [x]   | test_cpu_logical.k91    |
| OR      | - [x]   | test_cpu_logical.k91    |
| XOR     | - [x]   | test_cpu_logical.k91    |
| SHL*    | - [x]   | test_cpu_logical.k91    |
| SHR*    | - [x]   | test_cpu_logical.k91    |
| NOT     | - [x]   | test_cpu_logical.k91    |
| SHRA*   | - [x]   | test_cpu_logical.k91    |
| COMP    | - [x]   | test_cpu_jumps.k91      |
| JUMP    | - [x]   | test_cpu_jumps.k91      |
| JNEG    | - [x]   | test_cpu_jumps.k91      |
| JZER    | - [x]   | test_cpu_jumps.k91      |
| JPOS    | - [x]   | test_cpu_jumps.k91      |
| JNNEG   | - [x]   | test_cpu_jumps.k91      |
| JNZER   | - [x]   | test_cpu_jumps.k91      |
| JNPOS   | - [x]   | test_cpu_jumps.k91      |
| JLES    | - [x]   | test_cpu_jumps.k91      |
| JEQU    | - [x]   | test_cpu_jumps.k91      |
| JGRE    | - [x]   | test_cpu_jumps.k91      |
| JNLES   | - [x]   | test_cpu_jumps.k91      |
| JNEQU   | - [x]   | test_cpu_jumps.k91      |
| JNGRE   | - [x]   | test_cpu_jumps.k91      |
| CALL    | - []    | (subroutine file)       |
| EXIT    | - []    | (subroutine file)       |
| PUSH    | - [x]   | test_cpu_stack.k91      |
| POP     | - [x]   | test_cpu_stack.k91      |
| PUSHR   | - [x]   | test_cpu_stack.k91      |
| POPR    | - [x]   | test_cpu_stack.k91      |
| IEXIT   | - []    | ?                       |
| SVC     | - []    | ?                       |
| HLT     | - []    | ?                       |
| HCF     | - []    | ?                       |

TODO:
- *Shift instructions should be examined in more detail.
- Test remaining instructions
- Test interrupt handling
- Test traps for all appropriate instructions (overflow, zerodiv)

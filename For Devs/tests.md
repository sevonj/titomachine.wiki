The project contains tests for some of the fundamental components. Run tests with `cargo test`

# Tested modules
All sample files are located in programs/tests/

## Compiler
The compiler is tested by compiling sample files.
Test code: src/editor.rs

sample: test_compiler_addressing.k91 (not implemented) 
sample: test_compiler_opcodes.k91 (not implemented) 
sample: test_compiler_variables.k91 


## Disassembler
The disassembler is tested against the compiler:  
The compiled binary is disassembled, and the disassembly is compiled again.
If both binaries are identical, the test passes.

Test code: src/editor.rs

sample: test_compiler_addressing.k91  
sample: test_compiler_opcodes.k91  

The location of the test code is somewhat stupid. I plan on breaking off the compiler into a library; this can be moved then.


## CPU
The CPU is tested by running sample files and evaluating the result.

Test code: src/emulator/tests.rs

Most instructions are tested:

[] NOP
[] STORE
[] LOAD
[] IN
[] OUT

sample: test_cpu_arithmetic.k91
[x] ADD
[x] SUB
[x] MUL
[x] DIV
[x] MOD

sample: test_cpu_logical.k91
[x] AND
[x] OR
[x] XOR
[x] SHL*
[x] SHR*
[x] NOT
[x] SHRA*

sample: test_cpu_jumps.k91
[x] COMP
[x] JUMP
[x] JNEG
[x] JZER
[x] JPOS
[x] JNNEG
[x] JNZER
[x] JNPOS
[x] JLES
[x] JEQU
[x] JGRE
[x] JNLES
[x] JNEQU
[x] JNGRE

[] CALL
[] EXIT

sample: test_cpu_stack.k91
[x] PUSH
[x] POP
[x] PUSHR
[x] POPR

[] IEXIT
[] SVC
[] HLT
[] HCF

TODO:
- *Shift instructions should be examined in more detail.
- Test remaining instructions
- Test interrupt handling
- Test traps for all appropriate instructions (overflow, zerodiv)

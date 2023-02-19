Opcode Matrix

|       | **0\_** | **1\_** | **2\_** | **3\_** | **4\_** | **5\_** | **6\_** | **7\_** | **8\_** | **9\_** | **A\_** | **B\_** | **C\_** | **D\_** | **E\_** | **F\_** |
| :---: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: |
|  \_0  |   NOP   |         |  JUMP   |         |         |         |         |   SVC   |         |         |         |         |         |         |         |         |
|  \_1  |  STORE  |   ADD   |  JNEG   |  CALL   |  FADD*  |         |         |  (HLT)  |         |         |         |         |         |         |         |         |
|  \_2  |  LOAD   |   SUB   |  JZER   |  EXIT   |  FSUB*  |         |         |  (HCF)  |         |         |         |         |         |         |         |         |
|  \_3  |   IN    |   MUL   |  JPOS   |  PUSH   |  FMUL*  |         |         |         |         |         |         |         |         |         |         |         |
|  \_4  |   OUT   |   DIV   |  JNNEG  |   POP   |  FDIV*  |         |         |         |         |         |         |         |         |         |         |         |
|  \_5  |         |   MOD   |  JNZER  |  PUSHR  |         |         |         |         |         |         |         |         |         |         |         |         |
|  \_6  |         |   AND   |  JNPOS  |  POPR   |         |         |         |         |         |         |         |         |         |         |         |         |
|  \_7  |         |   OR    |  JLES   | (IEXIT) |         |         |         |         |         |         |         |         |         |         |         |         |
|  \_8  |         |   XOR   |  JEQU   |         |         |         |         |         |         |         |         |         |         |         |         |         |
|  \_9  |         |   SHL   |  JGRE   |         |         |         |         |         |         |         |         |         |         |         |         |         |
|  \_A  |         |   SHR   |  JNLES  |         |         |         |         |         |         |         |         |         |         |         |         |         |
|  \_B  |         |   NOT   |  JNEQU  |         |         |         |         |         |         |         |         |         |         |         |         |         |
|  \_C  |         |  SHRA   |  JNGRE  |         |         |         |         |         |         |         |         |         |         |         |         |         |
|  \_D  |         |         |         |         |         |         |         |         |         |         |         |         |         |         |         |         |
|  \_E  |         |         |         |         |         |         |         |         |         |         |         |         |         |         |         |         |
|  \_F  |         |  COMP   |         |         |         |         |         |         |         |         |         |         |         |         |         |         |

*Floating point extension, not used.

(Entries in parentheses are subject to change.)
# Registers in an [as yet unnamed] processor
There are 15 registers accessible to an [as yet unnamed] based processor. 14 are 16 bit registers, and one is a 32 bit register addressable as rHigh and rLow
There is 1 inaccessible register, the instruction register, plus a number of intercyclic registers.
| Register | Name (if applicable) |             Type              | RW perms |                                 Uses                                 |
| :------: | :------------------: | :---------------------------: | :------: | :------------------------------------------------------------------: |
|    r0    |        rZero         |           Constant            |    R-    |                                                                      |
|    r1    |         rPC          |        Program counter        |    RW    |                                                                      |
|    r2    |      rAssembler      |           Reserved            |    --    | Reserved for assembler, available for use if raw bytecode is written |
|    r3    |                      |        General purpose        |    RW    |        Pass parameter to [syscall](syscall), other functions         |
|    r4    |                      |        General purpose        |    RW    |        Pass parameter to [syscall](syscall), other functions         |
|    r5    |                      |        General purpose        |    RW    |        Pass parameter to [syscall](syscall), other functions         |
|    r6    |                      |        General purpose        |    RW    |        Pass parameter to [syscall](syscall), other functions         |
|    r7    |                      |        General purpose        |    RW    |                                                                      |
|    r8    |                      |        General purpose        |    RW    |                                                                      |
|    r9    |                      |        General purpose        |    RW    |                                                                      |
|   r10    |                      |        General purpose        |    RW    |                                                                      |
|   r11    |        rStack        |         Stack pointer         |    RW    |                   Points to last element of stack                    |
|   r12    |        rFrame        |         Frame pointer         |    RW    |                Points to base of current stack frame                 |
|   r13    |       rReturn        |        Return address         |    RW    |                Stores location of last function call                 |
|   r14    |        rHigh         | Hight part of 32 bit register |    RW    |      Upper 16 bits of result from multiply, quotient for divide      |
|   r15    |         rLow         |  Low part of 32 bit register  |    RW    |     Lower 16 bits of result from multiply, remainder for divide      |
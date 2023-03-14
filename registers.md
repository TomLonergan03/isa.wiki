# Registers in an [as yet unnamed] processor
There are 15 registers accessible to an [as yet unnamed] based processor. 14 are 16 bit registers, and one is a 32 bit register addressable as rHigh and rLow
There is 1 inaccessible register, the instruction register, plus a number of intercyclic registers.
| Register | Name (if applicable) |             Type              | Preserved | RW perms |                                 Uses                                 |
| :------: | :------------------: | :---------------------------: | :-------: | :------: | :------------------------------------------------------------------: |
|    r0    |        rZero         |           Constant            |    Yes    |    R-    |                                                                      |
|    r1    |         rPC          |        Program counter        |    Yes    |    RW    |                                                                      |
|    r2    |      rAssembler      |           Reserved            |    Yes    |    --    | Reserved for assembler, available for use if raw bytecode is written |
|    r3    |                      |        General purpose        |    Yes    |    RW    |       Pass parameter to [syscall](syscall.md), other functions       |
|    r4    |                      |        General purpose        |    Yes    |    RW    |       Pass parameter to [syscall](syscall.md), other functions       |
|    r5    |                      |        General purpose        |    Yes    |    RW    |       Pass parameter to [syscall](syscall.md), other functions       |
|    r6    |                      |        General purpose        |    Yes    |    RW    |       Pass parameter to [syscall](syscall.md), other functions       |
|    r7    |                      |        General purpose        |    No     |    RW    |                                                                      |
|    r8    |                      |        General purpose        |    No     |    RW    |                                                                      |
|    r9    |                      |        General purpose        |    No     |    RW    |                                                                      |
|   r10    |                      |        General purpose        |    No     |    RW    |                                                                      |
|   r11    |        rStack        |         Stack pointer         |    Yes    |    RW    |                   Points to last element of stack                    |
|   r12    |        rFrame        |         Frame pointer         |    Yes    |    RW    |                Points to base of current stack frame                 |
|   r13    |       rReturn        |        Return address         |    No     |    RW    |                Stores location of last function call                 |
|   r14    |        rHigh         | Hight part of 32 bit register |    No     |    RW    |      Upper 16 bits of result from multiply, quotient for divide      |
|   r15    |         rLow         |  Low part of 32 bit register  |    No     |    RW    |     Lower 16 bits of result from multiply, remainder for divide      |
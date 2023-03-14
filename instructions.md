# Instructions in the [as as yet unnamed] ISA
An example instruction looks like:

Hex - 8 3 7 2

Dec - 1000 0011 0111 0010

Shift r7 left 2 bits and store result in r3

## Opcodes
| Opcode |     Instruction      |
| :----: | :------------------: |
|   0    |         Add          |
|   1    |       Subtract       |
|   2    |       Multiply       |
|   3    |        Divide        |
|   4    |         And          |
|   5    |          Or          |
|   6    |      SetIfLess       |
|   7    |      SetIfEqual      |
|   8    |      ShiftLeft       |
|   9    |  ShiftRightLogical   |
|   A    | ShiftRightArithmetic |
|   B    |       SetLower       |
|   C    |       SetUpper       |
|   D    |       LoadWord       |
|   E    |       SaveWord       |
|   F    |       Syscall        |

## Register instructions
Instruction in form:
| Opcode | Destination register (d) | Source register 1 (s1) | Source register 2 (s2) |
| :----: | :----------------------: | :--------------------: | :--------------------: |

| Opcode |     Instruction      |            Operation             |                                                    Notes                                                     |
| :----: | :------------------: | :------------------------------: | :----------------------------------------------------------------------------------------------------------: |
|   0    |         Add          |           d = s1 + s2            |
|   1    |       Subtract       |           d = s1 - s2            |
|   2    |       Multiply       |      rHigh, rLow = s1 * s2       | The upper 16 bits of result are stored in rHigh and the lower 16 bits in rLow regardless of what d is set to |
|   3    |        Divide        | rHigh = s1 // s2, rLow = s1 % s2 |                              The quotient is stored in rHigh, remainder in rLow                              |
|   4    |         And          |           d = s1 & s2            |                                                                                                              |
|   5    |          Or          |           d = s1 \| s2           |                                                                                                              |
|   6    |      SetIfLess       |  d = 1 if s1 < s2, 0 otherwise   |                                                                                                              |
|   7    |      SetIfEqual      |  d = 1 if s1 = s2, 0 otherwise   |                                                                                                              |
|   8    |      ShiftLeft       |           d = s1 << s2           |                                      Fills new right side bits with 0s                                       |
|   9    |  ShiftRightLogical   |           d = s1 >> s2           |                                       Fills new left side bits with 0s                                       |
|   A    | ShiftRightArithmetic |           d = s1 >> s2           |                              Fills new left side bits with most significant bit                              |

## Set instructions
Instruction in form:
| Opcode | Destination register (d) | 16 bits value (v) |
| :----: | :----------------------: | :---------------: |

| Opcode | Instruction |         Operation          | Notes |
| :----: | :---------: | :------------------------: | :---: |
|   B    |  SetLower   | Lower 8 bits of d set to v |       |
|   C    |  SetUpper   | Upper 8 bits of d set to v |       |

## Memory instructions
Instruction in form:
| Opcode | Target register (t) | Address register (addr) | Offset value (off) |
| :----: | :-----------------: | :---------------------: | :----------------: |

| Opcode | Instruction |        Operation        |                       Notes                        |
| :----: | :---------: | :---------------------: | :------------------------------------------------: |
|   D    |  LoadWord   | Loads addr + off into t | Addresses in bytes, address must be 2 byte aligned |
|   E    |  SaveWord   | Saves t into addr + off | Addresses in bytes, address must be 2 byte aligned |

## Special instructions
Instruction in form:
| Opcode | Suboperation | Padding | Padding |
| :----: | :----------: | :-----: | :-----: |

See: [syscalls](syscall.md)

### Suboperations
| Subopcode |         Instruction         |
| :-------: | :-------------------------: |
|     0     |         OS syscall          |
|     1     | Clear unpreserved registers |
TBC
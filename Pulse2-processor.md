## Architecture

### ROM
The ROM is the simplest part of the processor. It consists of the ROM itself and an instruction pointer accumulator. The first six bits of an incoming signal are added to the accumulator, and the resulting value is sent. A switch at the lower left controls whether the value is sent to the data bus or the instruction decoder.
### Instruction decoder
The instruction decoder consists of the instruction register, an instruction table, and some other circuitry. Instructions are held in the instruction register, which sends 
### Data bus
### Registers and Arithmetic register
### IO ports

## Machine language

The processor has 64 16-bit words  of instruction memory, which wrap around when the program counter reaches the end. All instructions are 1 word long (unless they use an immediate value), and use the same fields, each 4 bits long:

Opcode - (ignored) - R1 - R2


### Opcodes

|Op  |0x|0b  |Behavior                                   |
|----|--|----|-------------------------------------------|
|MOV |0 |0000|Writes the value of R1 to R2               |
|SWP |1 |0001|Swaps the values of the A and B registers  |
|ADD |4 |0100|Adds R1 to the A register                  |
|SUB |5 |0101|Subtracts R1 from the A register           |
|NEG |6 |0110|Negates the A register                     |
|JGZ |9 |1001|Reads from R1 and jumps if A > zero        |
|JEZ |a |1010|Reads from R1 and jumps if A = zero        |
|JGEZ|b |1011|Reads from R1 and jumps if A >= zero       |
|JLZ |c |1100|Reads from R1 and jumps if A < zero        |
|JNZ |d |1101|Reads from R1 and jumps if A != zero       |
|JLEZ|e |1110|Reads from R1 and jumps if A <= zero       |
|JMP |f |1111|Performs a relative jump by the value of R1|

### Addressing modes

|Name |0x|0b  |Behavior                             |
|-----|--|----|-------------------------------------|
|IMM  |0 |0000|Reads the next word of program memory|
|0    |1 |0001|Returns 0                            |
|1    |2 |0010|Returns 1                            |
|-1   |3 |0011|Returns -1 (0xffff)                  |
|A    |4 |0100|Read/write A register                |
|B    |5 |0101|Read/write B register                |
|C    |6 |0110|Read/write C register                |
|D    |7 |0111|Read/write D register                |
|UP   |8 |1000|Read/write top IO                    |
|LEFT |9 |1001|Read/write left IO                   |
|DOWN |a |1010|Read/write bottom IO                 |
|RIGHT|b |1011|Read/write right IO                  |

Attempting to write to IMM or any of the constant modes will discard the value with no side effects.

IO ports block on read and write, waiting until the adjacent node does the opposite. If both nodes attempt to read or write, they will deadlock.

Modes 1100 and 1101 were originally meant to correspond to TIS-100's ANY and LAST, but this behavior has not been implemented.

### Jumps

All jumps are relative jumps. For example, JMP 0 (0xf010 or 0b1111 0000 0001 0000) will put the processor in an infinite loop. If a jump uses an immediate value, then the jump is relative to the value, not the instruction itself. This means that JMP -1 would be an infinite loop if it used immediate addressing (0xf000 ffff) but would jump to the last instruction if it used the -1 constant (0xf030). The value for a relative jump can also be provided by a register or IO.

There are seven conditional jump instructions, one of which (0x8) is essentially a no-op. The 2nd, 3rd, and 4th bits determine whether A should be less than, equal to, or greater than zero for the jump to be performed. The input value is always read, but is discarded if the condition does not match.

### Example
This script writes 1 to the right output five times:

    MOV 5 A     # 0004 0005
    MOV 1 RIGHT # 002b
    ADD 1       # 4020
    JGZ -5      # 9000 fffb

## Other units
A few other devices can use the same IO ports that the processors do. No extra instructions are required to support them.
### RAM stick

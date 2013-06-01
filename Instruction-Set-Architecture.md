The Octavo instruction set architecture has 3 operands and addresses directly into 3 memories: Instruction (I), and Data (A and B).

The instruction format goes like so:
```
MSB                               LSB
| 4 bits | N bits | N bits | N bits |
   OP        D        A        B
```

A and B are the source operands, fetched from the A and B Data Memories, and D is the destination operand, which by default writes to all memories (I, A, and B). In other words: D = A OP B.

Where for a word-width W, N = floor((W-4)/3), so for example, at the "vanilla" word-width of 36 bits, N=10, allowing you to address up to 1024 (2^N) words of instruction or data memory (for A and B each). Any remaining bits (2, in this case) remain unused (but see Issues!).

I had to choose the encoding of the opcodes carefully to avoid making decoding a critical path:

### Logic Operations
The Bitwise module deals with the logic operations, and uses the 3 lowest opcode bits.
``` 
XOR  0000
AND  0001
OR   0010   
```
The encoding of XOR matters: an all-zero instruction (XOR 0, 0, 0) acts as a NOP and zeroes out memory address 0, which then functions like the MIPS register zero (for reads only).
```
SUB  0011
ADD  0100
```
The third bit selects between addition or subtraction in the AddSub module. The result passes through the Bitwise module, which acts as a mux in this case.
```
UND1 0101
UND2 0110
UND3 0111 
```
Undefined, unused opcodes, left for future use. :)

### Multiplication
Multiplication provides a double-word result, but we can only work with words, so we have two versions: one returns the 

```
// Multiplication (MSB === 1, LO/HI selected by opcode[0] inverse, signed/unsigned selected by opcode[1] inverse) 
MHS 1000 // opcode[1:0] === {0,0} signed, high
MLS 1001 // opcode[1:0] === {0,1} signed, low
MHU 1010 // opcode[1:0] === {1,0} unsigned, high
```

### Flow Control
```
// Flow Control (MSB === 1, remaining 5 opcodes, wren to mem === 0)
`define JMP     `OPCODE_WIDTH'hB
`define JZE     `OPCODE_WIDTH'hC
`define JNZ     `OPCODE_WIDTH'hD
`define JPO     `OPCODE_WIDTH'hE
`define JNE     `OPCODE_WIDTH'hF
```
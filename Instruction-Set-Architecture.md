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
Undefined, unused opcodes, left for future use. Nominally these would define logical operations, but not necessarily. 

### Multiplication
Multiplication provides a double-word product, but we can only work with words, so we have two versions: one returns the High word (MH), and the other the Low word (ML) of the product. Furthermore, we have signed (S) and unsigned (U) versions, but we only need Multiply-High-Unsigned (MHU), since Multiply-Low-Signed and Multiply-Low-Unsigned work identically in a word-wide system. The first bit selects the High/Low product word, and the second bit selects Signed/Unsigned operation.

These three versions also provide full arithmetic and logical bit shifts:
* Logical Shift Left: multiply by the appropriate power of 2 using MLS
* Logical Shift Right: multiply by 2^(word_width-shift), and pick result from upper word using MHU
* Arithmetic Shift Right: as above, but use MHS instead.

```
MHS 1000 
MLS 1001
MHU 1010
```

### Flow Control
The remaining 5 opcodes don't mean anything to the ALU (they return nonsense, for now, and so disable writes to memory), but the Controller uses them to alter the Program Counter. The conditional jumps use the fetched value of A as a condition, and ignore the fetched value of B altogether.

(NB: The fetch from address B still happens, so if it points to an I/O port, a read will occur and the input data lost. Thus, the B field in a Flow Control operation should contain zero.)

Conditionals:
* Jump on ZEro
* Jump on Non-Zero
* Jump on POsitive
* Jump on NEgative 

```
JMP  1011
JZE  1100
JNZ  1101
JPO  1110
JNE  1111
```
(Adding CALL/RET is a planned option.)
Because of direct memory addressing, tightly-coupled memory-mapped I/O, round-robin multi-threaded operation, and hardware configurability, programming Octavo at the assembly level requires a different mindset, and carries a different set of trade-offs than your garden-variety MIPS-like processor.

#### A Note on Timing
Octavo runs an instruction from one of (normally) 8 threads, every clock cycle, in a round-robin fashion, without any interruption or variation. Thus, "clock cycles" refer to the actual clock rate of Octavo, while "thread cycles" refer to the clock cycles spent on a given thread. For example, if 10 thread cycles have passed in a given thread, then at least 73 clock cycles have passed total (9 groups of 8 thread cycles, plus the 10th thread cycle of that first thread), and all other threads have also seen at least 9 thread cycles pass. I may use "cycle" by itself where context makes it clear which kind.

### Bit-Banging
Say, to blink a light, or send data to a UART, or do digital-to-analog with just a low-pass filter on a pin, you have a 36-bit word in memory, 0xADEADBEEF. The raw binary form looks like this:
```
101011011110101011011011111011101111
```
( *By the way, that's 46,685,601,519 in unsigned decimal. 36-bit words have their advantages...* )

We can efficiently send this bit-pattern out a single I/O line with a simple (optional) hardware customization, the kind we can get away with because we're on an FPGA, and some straightforward code. For the hardware, we use a normal I/O write port, but we deliberately don't bring any but the first (lowest) bit to the output. *The remaining I/O bits will optimize away during synthesis and so cost nothing*. We must also make sure no I/O read port exists at the same address, as we want to read back what we write to the I/O write port.

For the software, we simply write out the word to the I/O port, thus sending the lowest bit out, then shift the word one bit left, then write out the word again. After 36 such steps, we'll have sent out the entire word one-bit-at-a-time, lowest bit first. 

Let's assume we stored our word at location `W`, and placed our I/O write port at location `P`. Also, since we want to shift **left** by 1 bit, we'll need to multiply unsigned with the constant 2<sup>36-1</sup> and take the upper-word of the result. We'll store that left-shift constant at location `C`. Remember that, by convention, address `0` must always contain zero.
```
ADD P, W, 0  // Copy word to port, outputs lowest bit
MHU P, P, C  // Read memory at same address as port, shift left by 1, write back to port, outputs second  lowest bit
MHU P, P, C  // As above, outputs third lowest bit 
<repeat another 33 times, or place in a loop>
```
Voila! 36 bits bit-banged through a single line in 36 thread cycles, all in software. Within a single thread, on real hardware running at (<i>i.e.</i>) 500 MHz, that's a bit every 16ns, or 62.5 Mb/s. To keep this routine well-fed, you could use a second thread to get the data and update the word at `W` at the right time (every 36 thread cycles or less). *Spreading this technique across multiple threads to send data faster is left as an exercise for the reader, and may require different hardware customizations.* 

Lastly, keeping the *highest* bit of the I/O write port and shifting right by 1 (`MLS P, P, C` where `C` contains 2<sup>1</sup>) would output the word in the reverse order, highest bit first. Also, using an I/O read port the same way and running a similar instruction stream (but shifting right by 1 and doing `ADD W, P, 0` last) could serially *receive* a word, assuming a synchronous sender...
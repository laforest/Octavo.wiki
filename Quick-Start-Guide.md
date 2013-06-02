Assuming you've got a checked-out instance of the repository, here's how you get an instance of Octavo up and ready for testing. You will require Python and Bash at a minimum, and the resulting test harness and test bench will be for Quartus and Modelsim respectively.

Go to your working directory and run:
```
python <path to your Octavo repository>/Generator/cpu.py
```
It should print something like "Octavox36_A1i1o_B1i1o_SIMD0x0x36", and have created everything under a directory of the same name. You can move this directory if you want, but not the repository, as all paths to the source in the various files are absolute.

Incidentally, the name encodes the salient configuration features: "Octavo, 36-bit word, A Memory has 1 input and 1 output port, B Memory has 1 input and 1 output port, SIMD lanes of 0 by 0 layers (i.e.: none), 36-bit word width.", which is the default "vanilla" configuration.

The top-level directory contains something like:
* Octavox36_A1i1o_B1i1o_SIMD0x0x36_parameters.py (a Python dict containing all settings)
* Octavox36_A1i1o_B1i1o_SIMD0x0x36.v (The parameterized instance of Octavo, ready to use)
* test_bench (A Modelsim test bench, for testing correctness, execute "./run_test_bench")
* test_harness (A Quartus test harness, for testing synthesis, area, and speed, execute "./run_test_harness")

*(Side-note: test your Verilog under __both__ Modelsim and Quartus. They complain about different things.)*

You can configure Octavo by passing arguments to the `cpu.py` generator script, using the same names as in the `*_parameters.py`. For example, here's how you add 4 lanes of 18-bit SIMD datapaths, leaving the main Octavo untouched, configured as above (the order doesn't matter):
```
.../cpu.py SIMD_LAYER_COUNT=1 SIMD_LANES_PER_LAYER=4 SIMD_WORD_WIDTH=18
```
You can also pass the name of a `_parameters.py` file using `-f <filename>` as the first argument.
Note that `cpu_parameters.py` will do *some* checking for inconsistent/incompatible parameters, but nothing formal or exhaustive, so be sure you know what you're doing.
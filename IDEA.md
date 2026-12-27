# Ascon on a smaller FPGA

An MCU uses a four-bit bus to exchange the state of an Ascon permutation with a radio board. A smaller FPGA must provide the same behavior with the existing pinout and a strict limit on the number of clocks per request.

A likely first attempt is to serialize the bus and retain a full parallel permutation. The build then exceeds 384 cells. A second attempt may serialize too much of the permutation. The checker measures the busy window for both round counts and compares all subsequent readback nibbles with the reference.

This idea grew out of a local FPGA port and simulation exercise. The experiments covered Yosys synthesis, nextpnr placement, IceStorm bitstream decoding and Icarus simulation. The current implementation passes functional tests but still exceeds the target by 51 cells.

This is a new MIT-licensed draft. A working LP384 image, a verified score of 1, evidence of an active upstream project and a difficulty assessment are still outstanding.

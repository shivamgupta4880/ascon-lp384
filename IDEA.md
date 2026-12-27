# Ascon within a tight iCE40 logic-cell budget

An MCU uses a four-bit bus to exchange the state of an Ascon permutation with a radio board. The FPGA implementation must match the exact pinout, clock edge, timing, pump divider, and per-request cycle limits while fitting within a strict 448 logic-cell (`ICESTORM_LC`) fabric budget with no block RAM.

A likely first attempt is to write behavioral Verilog or retain a parallel permutation. Even a working behavioral 4-column design uses 752 logic cells (exceeding the 448-LC limit by 304 cells). A second attempt may serialize too narrowly (1 or 2 columns), missing the 144- and 216-cycle busy bounds. The verifier checks the unpacked bitstream, cell count, zero block RAM, pad configuration, register clocks, 12 MHz timing, and all bus readback nibbles against an independent Python oracle.

This project grew out of a local FPGA port and simulation exercise covering Yosys synthesis, `nextpnr-ice40` placement and routing, IceStorm bitstream decoding, and Icarus Verilog simulation. An earlier draft targeted the `iCE40LP384` (384 cells), which was proven mathematically infeasible under the unchanged contract (`LP384_ANALYSIS.md`). Moving to `iCE40LP1K` (`qn84`) with `max_cells = 448` and no block RAM preserves the problem while delivering a verified `score=1` solution at 435 logic cells and 107.75 MHz.

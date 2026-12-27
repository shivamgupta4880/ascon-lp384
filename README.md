# Ascon on the iCE40LP384

**Draft.** The current RTL uses 435 of 384 logic cells. Placement fails, so there is no production bitstream or production timing result. The local checker currently scores the project **0**.

The task in [PROMPT.md](PROMPT.md) is to fit the complete Ascon permutation and its four-bit MCU interface into a QN32 device. [board.pcf](board.pcf) lists all permitted pins. Only `q`, `busy` and `pump` are outputs. Use the rising edge of `clk` for every register, including any registers in the I/O pads.

## MCU contract

- The state is five 64-bit words, x0 through x4. A frame sends 16 nibbles per word, starting at bits 3 through 0. The initial state is unspecified. The first frame writes all 80 nibbles with `rep=1`.
- Sample `q` in the same cycle as `dv=1`. It equals the old nibble XOR `d`. Store that value on the rising edge unless `rep=1`, which stores `d` instead. Each asserted `dv` advances the frame by one nibble. Gaps leave the frame position unchanged.
- Between complete frames the MCU may request any number of permutations. It pulses `go` for one cycle and sets `p8` for Ascon-p[8] or clears it for Ascon-p[12]. The eight-round variant uses rounds 4 through 11 of the twelve-round schedule.
- `busy` starts low. It is high from the cycle after `go` through the last processing cycle, at most 144 cycles for eight rounds or 216 for twelve. The MCU may send `dv` or another `go` on the first low cycle. It keeps both low while busy.
- The MCU pulses `clr` between frames or during a permutation. This clears all 320 bits and ends processing by the next cycle. The next frame can begin immediately. The MCU never asserts `clr`, `dv` or `go` together.
- Unused inputs may change at any time. The pump starts low and alternates every 16,384 rising edges, independent of bus traffic and clearing.

## Reproduce the checks

Use Python 3.11 or newer, Yosys, nextpnr-ice40, IceStorm with the 384 chip database, and Icarus Verilog. The Dockerfile installs the toolchain at build time. The checks use local files and run offline.

```sh
./build.sh
./check.sh
```

The build only installs `ascon.bin` after placement, routing and verification succeed. To test a separate binary, pass its path to `./check.sh`. The checker unpacks the binary, inspects the pads and register clocks, checks 12 MHz timing, and simulates the extracted logic. All four checks must pass for score 1. An absent file scores 0.

```sh
docker build -t ascon-lp384 .
docker run --rm --network none ascon-lp384
```

## Current results

The RTL processes four columns per clock. Its simulated busy intervals are 144 and 208 clocks. The 435-cell build exceeds the device by 51 cells. The functional test passed on a word-level simulation of the RTL with 22,000 transfers, 255 complete permutations and eight clears.

See [check rationale](CHECKS.md), [negative tests](TESTING.md) and [the idea description](IDEA.md). The local [check configuration](checks.toml) defines the scoring used here.

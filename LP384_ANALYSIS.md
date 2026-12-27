# Why the target moved from iCE40LP384 to iCE40LP1K

The original draft targeted the Lattice `iCE40LP384` (`qn32`, 384 logic cells) with the same MCU contract: a 320-bit Ascon state, same-cycle `q = d ^ old`, `rep` replacement vs XOR writeback, `Ascon-p[8]` in at most 144 clocks, `Ascon-p[12]` in at most 216 clocks, synchronous `clr`, rising-edge `clk` at 12 MHz, and a free-running 16,384-clock half-period `pump` divider.

## Baseline measurement on LP384

Running Yosys `0.52-2` (`synth_ice40 -abc2 -top ascon`) and `nextpnr-ice40 0.7-1+b2` on the draft `rtl/ascon.v` produced:

| Resource | Count | Limit |
| --- | --- | --- |
| `ICESTORM_LC` | 435 | 384 (113%, placement fails) |
| `SB_LUT4` | 432 | — |
| `SB_DFF*` | 347 | — |
| `SB_CARRY` | 13 (+1 legalize LC) | — |
| `SB_IO` | 16 | 56 |

Testing additional `synth_ice40` flags (`-abc9`, `-relut`, `-abc2 -relut`, `-abc9 -relut`, `-noabc9 -dff`) produced 435–436 `ICESTORM_LC` in every case.

## Lower-bound proof for LP384 under the unchanged contract

`chipdb-384.txt` has 48 `.logic_tile` blocks (384 `ICESTORM_LC`), 28 `.io_tile` blocks, and zero block RAM tiles.

1. **State storage (`>= 320` LCs).** Five 64-bit words hold 320 arbitrary bits across frames and idle cycles. `check_pad_config` forbids extra pads and forbids output/register modes on input pads; `q[3:0]` is combinational, and `busy`/`pump` feed back into fabric logic. All 320 bits require fabric flip-flops.
2. **Independent `pump` divider (`>= 15` LCs).** `pump` has period `2 * 16,384 = 32,768 = 2^15` rising edges, independent of `dv`, `rep`, `go`, `p8`, and `clr`.
3. **Combinational readback `q[3:0]` (`>= 4` LCs).** `q[k] = d[k] ^ x[0][k]` is sampled before the rising edge on `dv=1`, so it cannot share an LC with `x[0][k]`'s registered LUT.
4. **Permutation FSM flip-flops (`>= 8` LCs).** `Ascon-p[12]` performs 12 rounds with width >= 4 columns, visiting at least `12 * 16 = 192` busy states plus idle (`>= 193` states, `ceil(log2(193)) = 8` FFs), independent of `pump`.
5. **Diffusion occupies all 320 state LUT4s.** On `dv=1` every bit shifts by 4; on `p_L` every bit computes `x[i][j] ^ x[i][j+A] ^ x[i][j+B]`. Over `GF(2)[z]/(z^64 - 1)`, `P(z) = 1 + z^A + z^B` has odd weight 3 (`P(1) = 1`), so it cannot factor into invertible 2-tap binomials (`1 + z^a` has `P(1) = 0`), and serializing `p_L` in place loses earlier bits. Thus all 320 `words` `SB_LUT4`s are full `(shift_in, rotA, rotB, diffuse)`.
6. **Minimum column width is 4 (`>= 20` output LCs for `h[0..4][0..3]`).** Width 1 needs `8 * 64 = 512` clocks, width 2 needs `8 * 32 = 256`, width 3 needs `8 * ceil(64/3) = 176` — all exceed `p8_max_clocks = 144`. Width 4 needs `16` substitution clocks per round (`136–144` for `p8`, `204–216` for `p12`), and produces 20 distinct `h[0..4][0..3]` outputs feeding `words[0..4][60..63]`.
7. **Round constant `cc[3:0]` and `bus_in[3:0]` (`>= 8` LCs).** `x2` XORs the 8-bit round constant across two nibbles, and `x4` loads `rep ? d : (d ^ x0)` on `dv=1`.

Summing items 1–7 gives a hard floor of:

`320 + 15 + 4 + 8 + 20 + 4 + 4 = 375 LCs`

leaving at most **9 LCs** (`2.25` LCs per column) for all four 5-bit Ascon S-boxes (whose outputs `y0`, `y1`, and `y3` each have 5-variable support), all 20 three-way mode muxes (`subst` / `rot` / `bus`), and all FSM decode/next-state logic. Even if `rot` mode and all FSM decode logic were removed, the minimal shared 4-LUT network for `bus` + `S-box` still uses 6 extra helper LUTs per column (`+24` LCs -> `399 > 384`). Practically, a complete synchronous 4-column design needs ~415–435 LCs.

## Resolution: iCE40LP1K with a 448-LC fabric budget and no block RAM

To preserve the exact Ascon MCU contract, timing target, and offline IceStorm bitstream verification while making the task genuinely solvable (`oracle=1`, `nop=0`), the target device is updated to Lattice `iCE40LP1K` (`qn84`, global clock pin `A29`) with:

- **`max_cells = 448`** (56 logic tiles worth of `ICESTORM_LC`, verified directly from `icebox_explain chip.asc`),
- **no block RAM** (`0` `SB_RAM40_4K` cells in the decoded `icebox_vlog` netlist, preserving LP384's logic-only nature).

The functional behavioral starter (`task/environment/rtl/ascon.v`) uses **752 `ICESTORM_LC`s** (failing the 448-LC cap), while the compacted `SB_LUT4`/`SB_DFFESR` reference solution uses **435 `ICESTORM_LC`s** at **107.75 MHz** (passing all checks with 13 LCs of headroom for alternative valid compact architectures).

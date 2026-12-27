# Check rationale

| Check | Reason |
| --- | --- |
| Bitstream | Unpacking `/app/ascon.bin` checks `.device 1k`, all 160 LP1K logic tiles, and counts active `ICESTORM_LC` cells directly from `icebox_explain` (`<= 448`). |
| Pins and clock | Every configured pad in `icebox_explain` is checked against `chipdb-1k.txt` (`qn84`), and the `icebox_vlog` netlist normalized by Yosys must match `board.pcf` exact pins and directions. All block RAM, PLL, DSP, MAC, latch, `$ff`, `$sr`, falling-edge, and derived-clock designs are rejected. |
| Timing | `icetime -d lp1k -P qn84 -p board.pcf -c 12 chip.asc` verifies the 83.33 ns clock constraint on the physical routed image. |
| Protocol | The decoded gate-level netlist is simulated in Icarus Verilog against an independent word-level Python Ascon oracle covering frames, gaps, mixed `rep`, aborts, `p8 <= 144`, `p12 <= 216`, `clr`, 128 randomized sequences, and the independent 16,384-clock half-period `pump` divider. |

The Harbor verifier (`task/tests/test.sh`) writes `0` to `/logs/verifier/reward.txt`, copies `/app/ascon.bin` into an isolated temp directory, runs `task/tests/verify.py` as `nobody` using its own trusted copy of `board.pcf`, and writes `1` only if `nobody` exits `0` with `score=1`. The random seed and limits are in [checks.toml](checks.toml) (and mirrored in [frontier/checks.toml](frontier/checks.toml); intentionally omitted from `task/tests/` for TB4 demo compatibility).

# Ascon-p on the iCE40LP1K (448-Cell Budget)

End-to-end **Harbor** assessment task package built from the original `ascon-lp384` draft, updated to a verified solvable target (`iCE40LP1K`, `qn84`, `max_cells = 448`, no block RAM) after proving the `384`-cell `iCE40LP384` target mathematically infeasible under the unchanged MCU, timing, and `pump` contract. See [LP384_ANALYSIS.md](LP384_ANALYSIS.md) for the full lower-bound proof.

The compacted reference RTL (`rtl/ascon.v`) uses **435 / 448 `ICESTORM_LC`s**, **0 block RAM**, runs at **107.75 MHz** (`12 MHz` timing PASSED), and passes the full deterministic MCU simulation (`22,000` nibbles, `255` completed permutations, `8` clears, `80,654` clocks) -> **`score=1`**.

## Repository layout

| Path | Purpose |
| --- | --- |
| `task/` | Complete **Harbor / TB4 Demo Task** (`task.toml`, `instruction.md`, `README.md`, `environment/`, `solution/solve.sh`, `tests/` with unprivileged `nobody` verifier and **no** `checks.toml`). |
| `frontier/` | **Frontier Code Assessment** companion (`checks.toml` overlay, `idea.json`, and `SUBMISSION_GUIDE.md` covering MCP OAuth, trajectory uploads, and agreements). |
| `rtl/ascon.v`, `board.pcf`, `checks.toml`, `build.sh`, `check.sh`, `tests/` | Standalone verified project (`./check.sh` prints `score=1`). |
| `LP384_ANALYSIS.md` | Measured baseline and lower-bound proof explaining the `lp384` -> `lp1k (max_cells=448)` update. |

## MCU contract

- The state is five 64-bit words, `x0` through `x4`. A frame sends 16 nibbles per word, starting at bits 3 through 0. The initial state is unspecified. The first frame writes all 80 nibbles with `rep=1`.
- Sample `q` in the same cycle as `dv=1`. It equals the old nibble XOR `d`. Store that value on the rising edge unless `rep=1`, which stores `d` instead. Each asserted `dv` advances the frame by one nibble. Gaps leave the frame position unchanged.
- Between complete frames the MCU may request any number of permutations. It pulses `go` for one cycle and sets `p8` for `Ascon-p[8]` (rounds 4..11) or clears it for `Ascon-p[12]`.
- `busy` starts low. It is high from the cycle after `go` through the last processing cycle, at most `144` cycles for eight rounds or `216` for twelve. The MCU may send `dv` or another `go` on the first low cycle and keeps both low while `busy=1`.
- The MCU pulses `clr` between frames or during a permutation. This clears all 320 bits and ends processing by the next cycle. The MCU never asserts `clr`, `dv`, or `go` together.
- Unused inputs may change at any time. `pump` starts low and alternates every `16,384` rising edges, independent of bus traffic and clearing.

## Reproduce locally

```sh
docker build -t ascon-lp1k .
docker run --rm --network none ascon-lp1k sh -c "./build.sh && ./check.sh"
```

See [CHECKS.md](CHECKS.md), [TESTING.md](TESTING.md), [PROMPT.md](PROMPT.md), [IDEA.md](IDEA.md), and [frontier/SUBMISSION_GUIDE.md](frontier/SUBMISSION_GUIDE.md).

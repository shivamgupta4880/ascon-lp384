# Check rationale

| Check | Reason |
| --- | --- |
| Bitstream | The board needs a flash image. Unpacking it checks the device identifier and the 48 logic tiles of the LP384. A Verilog file or a larger device build cannot establish fit. |
| Pins and clock | The pad configuration and decoded port directions must agree with the QN32 pin map. A falling-edge register or a clock derived from a control input changes the MCU timing contract. |
| Timing | The physical paths must meet the 83.33 ns clock period. The checker uses IceStorm timing analysis on the unpacked image at 12 MHz. |
| Protocol | The checker runs the decoded chip against a separate Python reference. The MCU reads the result while sending data, so the test compares each valid nibble before the rising edge. |

The first frame initializes the state with replacement writes. Its output is unspecified because the old state is unknown. Every subsequent valid nibble is checked. A readback frame exposes incorrect feedback, even when the first transfer had the right `q`.

The schedule includes uninterrupted frames, gaps, changes to `rep` within a frame, and zero to four consecutive permutation requests. Both round counts are tested from a zero state and in sequences with nonzero data. The MCU resumes on the first available clock. The test checks `busy` at launch, enforces its limit and checks cancellation at several points.

The pump check uses the elapsed clock count independently of the command stream. It checks the level before and after each rising edge across at least two complete periods. This catches a divider that pauses on idle cycles or restarts on a clear.

The local score is binary. A failed check stops the run and returns 0. A complete pass returns 1. The random seed and all clock limits are in [checks.toml](checks.toml).

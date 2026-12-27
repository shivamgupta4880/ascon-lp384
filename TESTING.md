# Negative tests

I built small test images for the LP384 and ran the local checker against them. These are the observed failures. All returned score 0.

| Deliberate fault | Observed result |
| --- | --- |
| No image | Missing `ascon.bin` |
| Image cut to 200 bytes | IceStorm reported an unexpected end of file |
| Additional output on pin 8 | Rejected the pad configuration |
| Clock registers from `go` | Rejected the register clock |
| Use the falling edge of `clk` | Rejected the edge polarity |
| Insert a long combinational path | 290.27 ns against the 83.33 ns budget |
| Reverse replacement and XOR writes | A later frame differed at nibble 0 |
| Ignore `clr` during a permutation | `busy` stayed high after the clear |
| Use divider bit 9 for the pump | First incorrect edge at clock 512 |
| Keep `busy` high for 145 cycles on p8 | Exceeded the 144-clock bound |
| Skip the permutation while obeying the busy limit | Incorrect readback at nibble 1 |

I also checked the Python oracle against the five output words for each zero-state permutation. A word-level simulation of the current RTL passed the deterministic MCU schedule, including the pump checks. It used 80,654 clocks.

The full hardware path still needs a passing image. The current synthesis uses 435 cells and nextpnr reports that no logic cells remain during placement. The test images above exercise rejection paths only.

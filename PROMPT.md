# Fit an Ascon permutation into 384 logic cells

Build `/app/ascon.bin` for the iCE40LP384 in QN32 using `board.pcf`. Use only the assigned pins and the rising edge of the 12 MHz clock.

Store five 64-bit words. Each frame transfers 80 nibbles, x0 through x4, least significant first. On every `dv` cycle return the old nibble XOR `d` on `q`. Write that result back unless `rep` is high, then write `d`. Allow gaps and changes of `rep`.

Between frames, `go` requests Ascon-p[12] or, with `p8`, the last eight rounds. Assert `busy` from the next cycle until completion, for at most 216 or 144 cycles respectively. Accept consecutive requests. Clear the state and cancel any permutation on `clr`. Accept new data immediately afterward.

Keep `pump` low for 16,384 clocks, then high for 16,384, repeating continuously. Follow the bus contract in `README.md`.

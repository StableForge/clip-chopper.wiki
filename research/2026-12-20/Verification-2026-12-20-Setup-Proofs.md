# Setup proof obligations

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

Each obligation asks Z3 for an input that meets the premise. It then
asks for an input that also violates the claim. The runner (`setup/run.py`)
requires `sat` then `unsat`. A timeout or `unknown` fails the run.
These are solver verdicts on handwritten formulas. No compiler proof or
independent proof certificate connects those formulas to C#.

## Search

search.py (`setup/search.py`) represents a path by an integer. Zero means absent.
Equal integers denote identical path strings. Qualification and binary
compatibility are arbitrary stable predicates. This abstraction allows the
same path in multiple roles. The C# correspondence starts after
`FFmpegInstallation.ForProcess` constructs the roles.

The model unfolds the four iterations of `Find` and counts compatibility
calls. The specification chooses the least eligible rank in the order
developer, selected or saved, user, machine. For each rank, a witness
satisfies eligibility and excludes all earlier choices. A fifth case
covers no eligible folder. Automatic install requires valid settings,
a user destination and no match. Together they also suffice.
A failed engine start preserves the attempted folder and forbids install.
If both roles qualify, swapping them picks path 2 instead of path 1.

### Cost witness

Take just a saved path and a user path with the same absolute name.
If it is incompatible, the C# probe (`setup/Policy.cs`) observes two calls.
The model proves that a single call gives the same choice for both stable
answers. A single role cannot duplicate a call. This refutes a minimum
call count under the snapshot assumption. It says nothing about elapsed
time or a changing directory. No product requirement sets this minimum.

## Progress

progress.py (`setup/progress.py`) models the download at a fixed positive size
`n` up to 256 MiB. A read returns zero or a count from 1 to 65,536.
The [integer model][z3] agrees with C# division here because the dividend
is positive and the divisor is 100. The proof bounds even the addition
before the size guard below the signed 64-bit limit.

The initial zero report is separate. Before completion let `k` count
positive reports, `r` be the last reported count and `h` be bytes read.
Set `q = max(1, floor(n / 100))`. Each step preserves these conditions.

- `0 <= k < 199`, `k <= r`, `k*q <= r <= h < n` and `h - r < q`.
- At zero reports, `r = 0`.
- At sizes of at least 9,900, `k <= 100`.

The base case sets all three counters to zero. Z3 proves preservation
or the final report for each possible `k`. Splitting on this counter
keeps multiplication linear. The induction covers every read sequence,
without fixing its length. Every positive accepted read decreases
`n - h`. Overrun throws. A zero read exits, then a size mismatch throws.
A complete transfer reports exactly `n` last. Omitting the final clause
misses the last byte at 201 bytes and one-byte reads.

There are at most 199 positive reports. From 9,900 bytes the bound is 101.
The C# probe reaches both bounds. One byte per read at size 199 produces
199 reports before ZIP validation fails. A valid synthetic ZIP of 10,001
bytes read 100 bytes at a time gives 101 reports and installs. The first
excess over 100 is at 101 bytes because each positive report advances by
at least one byte. The guide sets no such cap.
Callbacks counted here can differ from updates a user actually sees.

## Extraction

At each accepted entry, subtracting its positive length from a remaining
budget of at most 512 MiB leaves a smaller nonnegative budget.
For a single entry, `copied + left = length` starts with zero copied.
A positive read up to the smaller of the remaining length and 65,536
preserves the sum and decreases `left`. At zero left the count equals
the length.
An early zero read or extra data after the loop causes rejection in C#.
The proof covers the budget and the positive read step. It assumes
faithful stream counts, completed writes, finite entries and returning
calls. It leaves ZIP semantics and actual I/O progress open.

[z3]: https://microsoft.github.io/z3guide/docs/theories/Arithmetic/

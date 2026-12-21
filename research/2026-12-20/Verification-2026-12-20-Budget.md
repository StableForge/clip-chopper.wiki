# Largest whole bitrate under a nominal size limit

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

## TLDR

- [The inequality](#mathematical-specification) gives an exact nominal
  maximum, including per-track audio and the container reserve.
- [The probe](#replay) checks both numeric boundaries and seven faults.
- [The limits](#limits) separate rate selection from measured bytes.

[TargetSizeBudget.Calculate][code] starts from a duration and the rates
of the audio tracks in the output. [The acceptance criteria][issue]
and [tests][tests] require a minimum size and whole video rate. The
calculation has no production caller in this revision. A separate
[retry task][retry] concerns the measured output size.

## Mathematical specification

Let B be the allowed whole bytes after truncating decimal MB, T the
positive tick count, A the sum of all positive output audio rates in
bits per second, and q a positive integer in kbit/s. Let p be 2 for
MP4 or MOV and 3 for MKV or WebM. The independent feasibility test
counts bits and reserves p percent of the requested size.

```text
(A + 1000 q) × 100 T ≤ B × 8 × (100 − p) × 10,000,000
```

The left side includes all audio. A silent output has sum zero. A mix
supplies a single rate. The caller must supply the actual output list.

Budget.dfy (`budget/Budget.dfy`) defines `Fits` by this inequality with two
independently evaluated capacity constants. `Adequate` describes five
mutually exclusive outcomes. Invalid tracks take precedence. An
unrepresentable minimum is an error. A smaller limit gives the first
feasible byte count with no video rate. An optimum above Int32 is an
error. Otherwise the result includes the minimum and the maximum rate.

The loop invariant is the exact sum of the valid prefix. Each step
consumes one rate. `Floor` and `Ceiling` derive the two order equivalences
from Euclidean division. A rate k fits for all and only the integers
up to the result. The byte counts that permit one kbit/s are precisely
the integers at or above the minimum. Thus the adjacent units are
decisive. `Repeat` proves determinism. `Examples` reaches all outcomes.

## Connection to the implementation

The adapter (`budget/run.py`) pins the C# source and reads ten implementation
expressions, including the margin, scaled duration, minimum, limit
comparison, both upper bounds, sum update and video calculation. It substitutes them into
the Dafny methods and requires equality with the reviewed file. The
specification and helper lemmas stay fixed during mutation. The adapter
trusts the surrounding control flow, casts and library semantics.

precision.py (`budget/precision.py`) splits a [decimal][decimal] input into a
96-bit coefficient and a divisor 10^s. On each allowed scale from 0 to
28, the admitted value times a million has an exact representation.
For s ≥ 6, reduce the scale by six. Otherwise multiply the coefficient
by the remaining power of ten. Both the limit and the scaled coefficient
fit. The proof assumes exact representable decimal operations and a
positive truncating cast. [BigInteger division][division] on nonnegative
operands agrees with the model. The successful video branch first needs
enough capacity for the audio and one whole kbit/s.

## Replay

Run the [full kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay#replay) for the paired K01–K05 queries
and media case. Run this command for the model and C# oracle alone.

```powershell
python3 -B artifacts/verification/budget/run.py
```

Program.cs (`budget/Program.cs`) reconstructs the byte limit from decimal bits.
Two independent binary searches use the feasibility test. One finds
the first admissible byte and the other finds the greatest rate. The
trace (`evidence/budget.log`) covers the real assembly, a clean copy
and seven compiled faulty copies. The same seven changes must fail a
specific Dafny obligation. The restored assembly and proof must pass.
Two additional C# copies exchange the names in the range exceptions,
one at a time. The oracle must reject each wrong argument name.
Those messages are outside the mathematical model.

### Exact integer boundaries

At 98 seconds, a silent MP4 needs exactly 12500 bytes per whole
kbit/s. A limit of 26843545587500 bytes permits Int32.MaxValue.
At 7.84 seconds, the minimum in bytes equals the total rate in bits/s,
including one kbit/s of video. An audio rate of Int64.MaxValue minus
1000 therefore makes the minimum exactly Int64.MaxValue bytes.
`ExactLimits` proves both successes. The C# probe covers both adjacent
values of each boundary. Changing either rejection from greater than to
greater than or equal fails the corresponding proof and compiled case.

## Limits

K03–K04 locate the first byte limit with a rate too high for Int32.
At one tick without audio in MP4, 27391 bytes give 2147454400 kbit/s.
At 27392 bytes, the optimum is 2147532800, so the API rejects the input.
That policy differs from a hypothetical cap at Int32.MaxValue.

The CPU experiment (`probe/Exports.cs`) supplies the calculated rate
to the existing export API by hand. A 40 ms frame at 1000 kbit/s exceeds
5103 bytes after encoding. ffprobe (`core/ffmpeg_probe.py`) reports
one frame and the same duration in both files. This is a counterexample
to a hard byte guarantee. It does not refute nominal optimality.
The formulas do not choose a perceptual optimum or certify codec output.

K21 and K22 compare two different feasible sets. For the 20 MB example
in the unit tests, the largest whole rate is 1045 kbit/s. With no audio
and 150 seconds in MP4, 1000 kbit/s is the largest offered fixed rate
that fits. RateContract (`probe/Media.cs`) shows that the command
builder rejects 1045 and accepts 1000. This test connects the production
APIs only in the probe.

[code]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Compression/TargetSizeBudget.cs
[tests]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Tests/ClipChopper.Compression.Tests/TargetSizeBudgetTests.cs
[issue]: https://github.com/valery-kirichenko/clip-chopper/issues/217
[retry]: https://github.com/valery-kirichenko/clip-chopper/issues/218
[decimal]: https://learn.microsoft.com/en-us/dotnet/fundamentals/runtime-libraries/system-decimal
[division]: https://learn.microsoft.com/en-us/dotnet/api/system.numerics.biginteger.divide?view=net-10.0

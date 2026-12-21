# Review and replay record

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

## TLDR

- [Three earlier reviews](#first-snapshot) established the baseline.
- [The second snapshot](#second-snapshot) adds a budget, mix and history.
- [Independent replay](#independent-review-of-the-second-snapshot) found
  no blocking discrepancy. The extra review targeted range limits.
- [The follow-up](#follow-up-audit) covered both maximum values and the
  two new menu claims.
- [Replay limitations](#replay-limitations) distinguish a failed check from a detected defect.

## First snapshot

Three independent technical reviewers repeated the components or the
complete kit at `aae5b61`. They examined the symbolic execution, named
proof goals, negative controls and correspondence with C#. The earlier
kit contains the detailed audit. A separate automated review covered the
scripts and sensitivity tests. These reviews predate the second snapshot.

## Decisions carried into the second snapshot

- APPLY. Require the exact Git tree, proof file manifest and Release IL.
  Compare new solver assertions, verdicts and traces with the record.
  Reject unknown operands, wrong exception types and unsatisfied premises.
- APPLY. Require a trace event at the planner call. A satisfiable input
  alone does not demonstrate that the call ran.
- APPLY. Cancel the synthetic ZIP transfer while its byte count is
  positive and strictly smaller than the total size.
- APPLY. Limit U17 to a displayed dialog. An earlier close request can
  still wait for the modal slot after the session returns.
- PARTIAL. The API tests use exact exception types. R30 concerns parser
  acceptance, so the JSON probe catches the documented exception family.
- PARTIAL. The two-solver comparison covers the emitted queries. The
  separate download arithmetic uses Z3 alone. Only models that receive
  a translated C# input can expose a changed implementation expression.
- REJECT for the pinned IL. Integer equality instructions do not compare
  floating-point operands here. Reject a future unsupported type.

## Second snapshot

The [revision comparison](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Revisions) lists the evidence that needs
fresh review. The [budget](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Budget) has an independent
binary-search oracle, seven compiled faults and seven corresponding Dafny
failures. The [stream model](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Audio) adds six controls.
The [protocol](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Protocol) now checks the disabled-history path.

The original product test projects ran at `0ae7d50` before the research
console ran. The result lines (`evidence/tests.txt`) record a Release x64
build, separate compression tests and the serialized hidden desktop run.
The study never ran the real installer or enabled NVENC.

## Independent review of the second snapshot

A separate automated reviewer ran the complete 281-row kit,
including five suites, with exit code zero. It reproduced the 15793-byte
output, checked the 29 decimal scales, the stream remap, history off,
the editor decisions, setup and diagnostics, and found no blocking
defect. The following items are the audit before the final amendments.

- APPLY. The budget adapter (`budget/run.py`) did not bind the two
  upper-limit comparisons. A strict versus inclusive guard matters
  exactly at the maximum. Bind both comparisons, test the maxima and
  their neighbors and run matching C# and Dafny faults.
- APPLY. The search oracle (`budget/Program.cs`) accepted either range
  exception for an unrepresentable result. Record the expected parameter
  for every case and require it on rejection.
- APPLY. K05 tests an alternative rounding rule. Make the hypothesis
  explicit in the row. The real method truncates correctly.
- APPLY. Name the Q04 query after the above-threshold duration.
- PARTIAL. The manifest detects drift. Keep the external archive
  checksum separate and retain the trust warning. No signature is
  claimed.

The follow-up proof binds both range checks. On the changed comparisons
Dafny rejects symbolic postconditions of Solve. The unmodified proof
includes ExactLimits. The compiled mutants fail at the two exact maxima.
The oracle distinguishes the expected parameter for every range error.

The author also added K21–K22 for the fixed menu and a negative media
control that deliberately mixes a third tone. These additions were
outside the initial 281-row review.

## Follow-up audit

Another automated reviewer examined the 283-row amendments and compared
the recorded diagnostics to the code. It judged all five earlier points
resolved. It performed a static review and checked the kit digests.
It did not repeat the full execution.

- APPLY. Separate the symbolic failures in Solve from the concrete
  successes in ExactLimits and the failures in the C# boundary cases.
- APPLY. Add two compiled copies with the wrong rejection parameter.
  Keep these separate from the seven translated arithmetic faults.
  The diagnostic replay (`evidence/budget.log`) rejected both copies on
  the expected cases, first-above-int and above-max-bytes.
- APPLY. Count completed named cases and parameter rejections at runtime.
- APPLY. Point K21 at the throwing builder. The rate list is in
  [VideoSettings.cs](https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Domain/VideoSettings.cs).
- PARTIAL. The selected-output ratio is the primary discrimination test.
  Require comparable positive amplitudes in the deliberate three-tone
  control instead of relying on a near-zero absolute threshold.

The author ran the 283-row kit after removing local copies of the
solvers and FFmpeg from their expected locations. The pinned bootstrap
and solution build succeeded. The five verdict traces matched, including
the nominal cap counterexample. The system SDK and package caches were
already present.

## Replay limitations

These follow-up observations do not change the recorded claim counts. The published scripts retain the behavior of the tested snapshot.

- A forced interruption can leave a scratch directory under `setup/replay-*`. The next manifest check can reject the extra files. Use a fresh copy. A future runner can move temporary work outside the manifest.
- A timeout on a command does not guarantee that its descendants stopped. Check the process tree before retrying. Add an interruption test before using this runner in unattended jobs.
- A changed comparison can generate an unsupported IL instruction. For example, changing the repeated-percent guard from `<=` to `<` can introduce `clt`. Rejection by the translator alone cannot demonstrate that the forecast property detected the fault.

For a separate C# control, use 0%, 50%, 50% at elapsed seconds 0, 1, 2 in one stage. Inspect the remaining time at the last sample. The original implementation has no positive time left at that point. The faulty comparison recomputes two seconds remaining. Both still display 50%. Target the forecast, not just the percentage. This extra control is a follow-up experiment outside the pinned replay.

# Clip Chopper verification report

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

For the later source review and changes to crop and audio, see [the backlog decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions). The original claims below apply only to the tested revision.

## TLDR

- [Results](#results) support a useful proof boundary around clip times,
  routing, naming and status transitions at `0ae7d50`.
- [The size budget](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Budget) maximizes whole kbit/s in the
  nominal model. A real one-frame export breaks a hard byte guarantee.
- [The most actionable findings](#findings) concern crop preview and
  output. A one-pixel request reaches the encoder and fails.
- [Evidence](#evidence) separates compiled methods, models, bounded
  runs and unresolved claims. [Replay everything](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay#replay).
- [Next steps](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Roadmap) prioritize user-visible discrepancies and
  file ownership before further proof coverage.

## Results

This second snapshot used a detached worktree at
`0ae7d50c9d7bb71395e9b9f499a04c875840aa90`. The local and remote
default tips agreed at the [second snapshot](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Revisions). The original experiments ran locally.
The study changed no production file or remote reference.

[The matrix](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) gives each property its own verdict, object,
input domain, assumptions, source location and evidence. Use the
[CSV](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) for analysis. The rows have different scopes and
costs. A file can contribute to several rows. They cannot establish a
percentage of the application that is correct.

| Verdict | Rows | Interpretation |
| --- | ---: | --- |
| Formally verified | 85 | A checker established the stated property of the specified model or language. |
| Conditionally verified | 78 | Transfer or completion requires the additional contracts in that row. |
| Bounded verification | 61 | The named graph, input family or concrete fixture passed. |
| Counterexample found | 34 | A witness refutes that specific statement. Several statements test stronger hypotheses. |
| Not verified | 25 | An obligation remains open, with its reason and next step. |

### What the checks establish

- **Size limit.** Under the fixed audio and container reserve, the
  greatest nominal whole video rate and the least required byte count
  are unique. The proof covers arbitrary positive ticks in the API
  range and finite rate lists. It rejects missing and invalid rates.
  An independent C# binary search agrees over 2,376 grid cases.
- **Clip times.** The two extracted patterns agree with the field
  grammar. The Release IL projection checks intervals, preserves
  both marks on rejection, and commits the exact pair on success.
  Notifications must return without intervention. The button path
  permits equality. The independent export guard rejects it.
- **Stream selection.** For arbitrary finite model lists, the algorithms
  preserve the specified order, remap IDs and produce the unique sorted
  set of selected audio IDs. The minimum explicit map count assumes one
  ID per map. A real two-stage CPU export preserved the requested audio
  from an interleaved input. In the mixed copy both selected tones
  exceeded the excluded tone by over 20 times in measured amplitude.
  Other muxers require an order contract.
- **Name search.** The IL step and Dafny model connect the search to
  a decreasing index budget. The model stops at the least available suffix,
  the length limit or index exhaustion. Every successful certificate
  must observe the whole prefix in the unknown-membership model.
  The implementation can start a retry above a newly freed name.
- **Geometry.** Separate integer-axis proofs cover containment, minimum
  margin imbalance and minimum displacement at fixed size. Exact-edge
  rounding can overrun an odd frame by one. Native rendering and display
  changes remain external.
- **Progress.** The code projection excludes stale trim samples and
  separates finishing, countdown and overdue states. The estimator
  has a unique solution at constant rate. This leaves real encoding
  duration unpredictable.
- **Lifecycle.** Three finite graphs cover publication, cleanup and
  one editor session. They test opt-in history, partial success,
  cancellation, warnings, close decisions and late callbacks. Liveness needs
  returning operations, fair dispatch and a user decision.
- **Setup.** Arithmetic induction covers accepted reads and extraction
  budgets. Exhaustive startup combinations and real ZIP fixtures use
  substitute dependencies. A separate installer decision model covers
  consent, failed removal and repeated attempts.

## Findings

The [counterexample report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Counterexamples) lists all 34 negative
rows. U09 and R28 present two views of the same ownership issue.

1. The original C# event bodies can keep a 16×16 preview visible after
   a drag to 8×8. A 2.5-pixel width displays as 3 but commands 2.
   These are replicated with inert controls. Test a real pointer path
   on an isolated desktop before claiming a live UI reproduction.
2. With the pinned CPU encoder and yuv420p media, preview accepts a 1×1
   crop that fails during save. The failed run leaves the folder empty.
   A 3×3 request produces 2×2. The [filter contract][crop] explains why
   subsampling matters. This behavior needs a visible policy.
3. Filesystem guarantees narrow under concurrent changes. A replacement
   at an unpublished temporary path can disappear during first cleanup.
   An unchanged identity, size and timestamp can mask different bytes.
   Both are controlled disk fixtures. No user file participated.
4. Clock formatting exceeds the parser limit at 1000 hours. The delay
   estimator can exceed Int64 capacity by one tick on an artificial
   elapsed time of about 11,800 years. These have very different practical
   significance from the crop results.
5. A 40 ms MP4 at a calculated 1000 kbit/s measured 15793 bytes for a
   5103-byte request. The study manually passed the result to ClipExport.
   The calculator has no production caller in this revision. The source
   already cautions about actual size. This example motivates a separate
   post-encode size policy.
6. The 20 MB, 150-second silent MP4 example gives 1045 kbit/s.
   The existing fixed profile validator rejects that value. Among the
   eight menu rates, only 1000 kbit/s satisfies the nominal inequality.
   This is a risk for future integration.

## Evidence

| Area | Machine evidence | Remaining gap |
| --- | --- | --- |
| [Size budget](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Budget) | 38 Dafny batches, 29 decimal scales, seven paired faults and two C# diagnostics. | Rate inputs, API transfer and measured output. |
| [Core](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Core) | 59 decoded method bodies. 178 paired SMT-LIB files. | Interpreter and BCL call contracts. |
| Name and option models (`core/Names.dfy`) | 22 and 6 Dafny verification batches. | Hand correspondence to C# and OS input. |
| [Streams](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Audio) | 128 Dafny batches over 49 symbols. Four C# sources feed the adapter. | Full LINQ, native tools and identity after muxing. |
| [Publication](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Protocol) | 350 states and 390 labeled edges. | Atomic move and external token model. |
| [Cleanup](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Protocol#cleanup) | 22 states and 24 edges. | One path, two disposals and one replacement. |
| [Editor](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Protocol#editor) | 3,768 states and 11,710 edges. | One active session and explicit external outcomes. |
| [Setup](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Setup) | 216 solver obligations. 32,768 startup combinations twice, 14,580 metadata cases and 48 installation cases. | Stub HTTP, bound preferences and native compatibility. |

Z3 and cvc5 agreed on 148 unsatisfiable violation queries and 30
satisfiable examples, including reachability and controls. Each file
also requires a satisfiable domain. For 66 unsatisfiable results the
runner enabled additional [internal proof checks][cvc]. This is a
cross-solver comparison on shared formulas. It does not certify the
translation. The expected answers (`evidence/expected.json`) keep solver
witnesses separate from the [coverage rows](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims).

The budget log (`evidence/budget.log`), core log (`evidence/core.log`), stream log (`evidence/streams.log`),
graph log (`evidence/protocol.log`) and setup log (`evidence/setup.log`)
include targeted negative controls and restored runs. The Dafny audit
reported zero findings. No unproved assumption was admitted as a theorem.

### Inconclusive attempts

The first direct query for clock division timed out. The final T07
queries prove the quotient and remainder steps separately over the same
nonnegative Int64 domain. The first SMT export used Z3-specific operators.
The portable export removes those forms. Extra cvc5 proof generation
on the full bit-vector and floating-point examples did not finish in
the exploratory limits. Only the 66 named by the replay filter receive
that additional check. All 178 final pairs run on both solvers.

The project tests (`evidence/tests.txt`) added 71 compression passes and
369 passes from the WinUI test project with no failures. The hidden
desktop run skipped three opt-in NVENC cases and the administrator
picker. The x64 Release build reported zero warnings and errors.
These results supply regression evidence only.

## Selection of tools

The source inventory (`inventory.csv`) covers 87 non-test C# files plus
XAML, configuration, build and setup inputs. The project targets .NET 10
and WinUI on Windows. The [architecture audit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Architecture) identifies
the effect boundaries and cost of extension. The [saving guide][saving],
[configuration guide][preferences], call sites and tests define the starting
contracts. A plausible stronger property stays a hypothesis until the
product requires it.

No pre-existing Dafny, Lean, TLA+ or SMT-LIB proof file appeared in the tracked tree.
Tool references and direct local runs supplied the evidence.

- [Z3][z3] supports fixed-width and floating-point obligations. A second
  [SMT implementation][cvc] reads the same generated files.
- [Dafny][dafny] fits loop invariants, recursive specifications and
  decrease measures. The proof file stays close to the data flow.
  [Lean][lean] or [F*][fstar] can add a separate logical development
  when a project needs one. Neither was necessary to run this baseline.
- Explicit Python graph enumeration records every reachable edge and
  shortest traces at these bounds. [TLC][tlc] is a candidate for larger
  protocols. [Alloy][alloy] is an option for bounded relations. Neither
  substitutes for an implementation correspondence argument.
- The selected production code is C#. No C or Rust port was justified
  for [CBMC][cbmc] or [Kani][kani]. Testing an invented port adds
  another translation boundary.

## Limits and decision

Keep the kit as a reproducible experiment. After assigning maintainers,
adopt the small guard and sequence proofs first. Keep
the claims specific to this revision. The [independent review](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Review) and
[follow-up plan](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Roadmap) explain the checks and open questions.
Neither the complete application nor the native media stack has a proof
of freedom from defects.

[crop]: https://ffmpeg.org/ffmpeg-filters.html#crop
[cvc]: https://cvc5.github.io/docs/latest/options.html
[z3]: https://microsoft.github.io/z3guide/docs/theories/Bitvectors/
[dafny]: https://dafny.org/dafny/DafnyRef/DafnyRef
[lean]: https://lean-lang.org/doc/reference/latest/
[fstar]: https://fstar-lang.org/
[tlc]: https://lamport.azurewebsites.net/tla/tools.html
[alloy]: https://alloytools.org/about.html
[cbmc]: https://www.cprover.org/cbmc/
[kani]: https://model-checking.github.io/kani/
[saving]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/Docs/Clip%20Chopper%20-%20Setup%20and%20Saving.md
[preferences]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Configuration/README.md

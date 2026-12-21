# Algorithm proofs and source correspondence

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

## TLDR

- [Read the exact program slice](#from-c-to-symbolic-paths). The
  interpreter is small and trusted. Its limits matter for each verdict.
- [Inspect the clock contracts](#clock-and-marks), the [save decisions](#save-and-playback)
  and the [time estimate](#progress-and-estimates).
- [Review name optimality](#file-names), [geometry](#geometry),
  [event ordering](#editor-and-settings) and [the control faults](#controls).

Run [the full kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay#replay) or, after bootstrap and build,
run this from the linked worktree root.

```powershell
python3 -B artifacts/verification/core/run.py
```

The output (`evidence/core.log`), matrix (`core/matrix.csv`) and
SMT-LIB files (`evidence/queries`) describe the same revision.

## From C# to symbolic paths

ProofProbe.csproj (`probe/ProofProbe.csproj`) builds in its own output
tree. It references the real Editing project and its dependencies.
EditingAccess.cs (`probe/EditingAccess.cs`) invokes a few internal
helpers through reflection. This requires no change to class or assembly
access. The probe links the UI helpers directly and runs outside
the test host. No window is created.

IlReader.cs (`probe/IlReader.cs`) reads Release method bodies through
[reflection][reflection]. It records instruction offsets, branch
targets, member signatures, constants and regexes in il.json (`evidence/il.json`).
An unexpected instruction operand or ambiguous signature stops extraction.
The full runner (`verify.py`) compares the new projection with the
recorded one. This omits debug information, raw tokens, local variable
types and unrelated methods.

cil.py (`core/cil.py`) executes the selected [CIL instructions][cil] on a
symbolic evaluation stack. It follows internal methods, forks at branches
and carries a guard, a field map and a history of observable writes.
The current projection has one modeled object per declaring type.
By-reference loads here serve read-only getters or immediate initialization.
General aliasing, arbitrary pointers, exception regions, concurrency and
polymorphic dispatch are outside this interpreter.

- Integers use signed [bit vectors][bv] where overflow matters.
  Addition of versions wraps. TimeSpan arithmetic has separate overflow
  obligations. The parser uses mathematical integers with representation
  bounds on the concrete intermediate operations.
- Only a guard that simplifies to false removes a branch.
  A depth above 12 or more than 200 steps in one frame records a cutoff.
  The totality query excludes every reachable cutoff. The replay produced
  no such cut. Leaf counts include inconsistent paths.
- At fixed inputs, unique control flow and deterministic primitives
  determine the result. A separate query requires exactly one final path.
  An intentional observation point can be a rejection or call boundary.
  The estimate prefix has its own explicit stop before the forecast.
- Calls such as Trim, Parse, Round, Clear and event notification have
  contracts. The projection omits resource exhaustion, native failures
  and callbacks that throw or reenter. An unmodeled CLR behavior can
  invalidate the transfer to a running application.

obligations.py (`core/obligations.py`) first requires a nonempty domain.
It then asks for a violation or a named witness. Each exported file has
a domain query, a reset and the second query. Both CLI solvers must return
the exact pair in expected.json (`evidence/expected.json`).
The generated formula is shared, so the two solvers cannot detect the
same translation error. No independent proof of this translator exists.

## Clock and marks

The [saving guide][guide] requires invalid edits to leave both marks
unchanged. [MarkTimeTests][marks] supplies absolute and relative examples
and rejection order. A valid interval has 0 ≤ start < stop ≤ duration.
The end can be absolute or an offset from the requested start.

clockproof.py (`core/clockproof.py`) extracts the two regex languages from the
probe. The decoder only accepts the bounded expression subset in this
revision. It expands each to a union of words of character sets. A product
search compares their suffixes with the independent field grammar.
Each state tests acceptance of the empty suffix and every outgoing
character class. Ten digits, colon, dot and one catch-all cover all code
units for these patterns. The empty language forms a sink, so this covers
arbitrarily long inputs. The products closed at 22 and 18 states.
This proves language equality for the patterns. Runtime regex execution,
whitespace trimming and invariant numeric parsing remain contracts.

The parser interpreter considers hours, minutes, bare seconds, malformed
clock and malformed plain input. Each valid shape gets scales 0 to 7.
Both contexts yield 52 cases with satisfiable numerical domains.
Splitting by colon and IL array indexing select the fields. T03–T06
bound decimal coefficients and intermediate times, and compare the
result with the sum of individual field values in ticks.

contracts.py (`core/contracts.py`) uses these input bounds for SetMarks.
M01–M05 cover arbitrary old tick fields, all mark errors, absolute and
relative success, safe addition and the final values. Rejected calls
make no store or notification. A successful edit can expose intermediate
values. B01–B14 separately check the mutually recursive button setters.
Their state invariant is non-strict. The planner enforces a positive
interval before touching storage. The C# replay counts 22,308 calls,
including duplicate initial states produced by the public setters.

state.py (`core/state.py`) proves the decimal scale and quotient identities
in T07–T08. Each positive radix yields a quotient and remainder.
The three steps reconstruct the original ticks. The result also proves
the four-digit boundary. The proof leaves the .NET formatter as a
contract. R02 tests it at consecutive ticks. For duration below one
hour the display omits the hour field. Ordered nonnegative ticks then
have hour zero. At one hour and above the display includes total hours.
A02 concerns the optional automation label. The original C# statements
in the event probe reproduce the conversion at two adjacent ticks.

## Save and playback

V01–V09 use independent truth conditions for which files exist, their
source and the need for a bitrate or crop encoder. P01–P06 cover every
signed range triple with a null or non-null crop. A success must emit
one planner call with the original arguments and the correct mode.
Rejection emits none. The interpreter ends at this call. Destination
selection, encoder checks and FFmpeg occur beyond the proof.

C01–C03 model [nearest-even rounding][round] on binary64 inputs. Positive
rounded dimensions imply neither a valid crop origin nor a usable
pixel format. Q01–Q04 cover every signed tick count. In Auto without
Shift, the duration must be positive and strictly below sixty seconds.
Always or Shift overrides that test. Q05–Q07 cover key changes,
deactivation and applying defaults. Q08 recognizes the two selection
modes. Q09–Q11 separate a skipped write from a successful change or a
failed attempt. The record equality and storage outcomes are inputs.
A no-op write does not prove that the file on disk matches memory.

## Progress and estimates

estimate.py (`core/estimate.py`) checks the prefix of Report through the first
TotalSeconds call or a return. E01–E05 cover the stage, percent,
baseline, forecast reset and calculation guard, including absent,
nonfinite, decreasing and reordered samples. E06–E08 separately cover
Read for all states satisfying its invariants. They do not predict the
encoder or model the dispatcher.

E09–E10 prove a unique positive remaining time for a constant slope over
exact reals. E11 replays a binary64 overflow on an extreme elapsed time.
For E12–E13 let the remaining tick capacity be at least
`2^39 × 10000000`. In that region the tick grid step is 1024. The step
in seconds is 2^-13. At exactly 2^39 seconds the predecessor is only
2^-14 seconds below. Both nearest tie choices are allowed in the model.

The greatest double below the seconds guard gives the largest possible
accepted product by monotonicity. The integer constraints bound this
product after rounding back to ticks. These constraints cover that grid
region only. E11 is 8193 ticks below its lower capacity boundary.
See the [.NET TimeSpan source][time]. No claim covers all conversions
in Report or a real completion deadline.

## File names

names_il.py (`core/names_il.py`) splits the actual Automatic loop at offset
12. J01 proves the first state. J02 executes FileName including its
exception paths. J03 establishes the step relation for every signed
previous index from −1 to Int32.MaxValue and all occupancy responses.
It checks short-circuit order, the temporary name and both fields of
the returned plan. J04 establishes path uniqueness. J05 checks probe
identity through the safety conditions and proves that every back edge raises
the signed index. Thus the mathematical rank Int32.MaxValue minus the
previous index strictly decreases. A wrap exits before another probe.
J06 covers the sum used by Candidate for numbered files.

The queries (`evidence/queries`) use a J01–J06 prefix and an extension
suffix for MP4, MOV, MKV and WebM. MP4 exercises the null backing field.
The stem is nonempty and leaves 18 Int32 units for the longest possible
decoration and extension. The proof assumes successful string allocation,
ordinary decimal formatting, record constructors, path combination and
returning OS calls. It does not interpret a path on a particular volume.
The step checker and the Dafny contracts use the same decimal thresholds.
The argument that relates the two specifications is a manual refinement.

Names.dfy (`core/Names.dfy`) models two scans. In planning the start is zero.
An occupied file, directory or reserved other path makes a candidate busy.
Publication starts at the planned index and uses a new table. It treats
a move as one outcome, with a collision leading to a retry. The proof
assumes stable observations during each scan. Other I/O errors can abort.

`Best` specifies feasibility and minimum index. `Stops` locates the
first terminating condition. The loop preserves a prefix of busy, legal
candidates. Its remaining index budget decreases strictly. `Prefix` rules
out later names after a length failure. `FirstOverflow` proves that the
next signed index is negative at exhaustion. In C# FileName rejects it.
The model uses distinct names and UTF-16 lengths, including the extension.
It leaves template expansion, path normalization and volume semantics open.

For a successful answer, `Certificate` proves that the observed prefix
suffices. `LowerBound` proves that omitting any of those observations
permits an indistinguishable table with a different answer. This is
optimal query count for initially unknown membership bits. This says
nothing about OS calls, latency or the cost of a directory listing.

## Geometry

geometry.py (`core/geometry.py`) proves one axis at a time. With representable
work edges, centering minimizes the absolute margin difference. The
clamped position uniquely minimizes displacement at fixed size.
W07 assumes both DPI values are 96–480. Only the stored value carries
the validator. W08 uses exact reals. C04–C07 use exact edge subtraction
and separate tie-to-even rounding. C08 models a two-pixel grid.

## Editor and settings

G01–G04 interpret the Select stores and a returning Clear on the linked
helper. G05–G07 require one version increment per change. Both refresh
and invalidation advance the preview version. events.py (`core/events.py`)
extracts exact C# fragments from these locations.

| File | Lines | Role |
| --- | --- | --- |
| MainWindow.xaml.cs | 341–344, 886–889 | Wire the initial rectangle and read the crop |
| MainWindow.xaml.cs | 1125–1212, 1224–1228 | Press, move and notify |
| MainWindow.xaml.cs | 380–382 | Convert test status to signed milliseconds |
| AdvancedSaveWindow.xaml.cs | 51–57 | Invalidate the selected preview |
| AdvancedSavePreviewPage.xaml.cs | 14–15, 31–134 | Match the generation and display a result |

Events.cs.in (`probe/Events.cs.in`) supplies inert controls, fixed
player dimensions, a neutral color space and controlled task completion.
It omits rendering, XAML construction and real pointer delivery.
G08 reproduces a missed invalidation. An explicit invalidation works.

D01 models disjoint normalized settings keys as array stores.
D02 enumerates the 20 ways to interleave two read, merge and replace
sequences. Options.dfy (`core/Options.dfy`) compares the consuming option parser
with a fold over adjacent tokens. Its loop advances by one or two tokens.
The last valid pair wins. Token classification and OS quoting stay external.

installer.py (`core/installer.py`) models the two Inno Setup decisions. It reads
the connectives and default answer from the pinned script. The other
control flow is a hand translation. I05 is an inductive step for every
subsequent page. Native prompts and removals are never executed.

## Media controls

The command probe (`probe/Media.cs`) compares the nominal optimum
with the eight fixed profile rates. The media fixture (`core/ffmpeg_probe.py`)
decodes the mix to mono samples at 8 kHz. In the middle 4000 samples,
each selected tone must exceed the excluded bin by a factor above 20.
A separate FFmpeg command mixes all three tones on purpose. The same
criterion must reject it. The control also requires a positive peak
and all three amplitudes within a factor of two. In the initial run
the three control amplitudes were about 1361, 1365 and 1371 in signed
16-bit sample units. These samples test signal separation only.

## Controls

run.py (`core/run.py`) builds four separate C# edits. Equal marks become
acceptable, automatic seeking includes 60 seconds, second 60 matches and the
name scan skips the unnumbered candidate.
The miniature clean assembly must first match the production projection.
Each edited assembly must both change the projection and return the
specific unexpected result in a direct call. The event probe separately
admits a stale success by changing the equality guard. Its process must
return 19 with the intended diagnostic.

dafny.py (`core/dafny.py`) rejects choosing a busy name, a stalled scan,
rejecting length 255 and dropping the UI flag. The first three target
postconditions or termination. The fourth breaks the loop invariant.
The remaining SMT controls (`evidence/expected.json`) shift a centered
position, ignore a saved position, lose a merged setting, assume consent
or combine removal failures with the wrong connective. These are faults
in model expressions or a translated guard. They do not modify product
files. The runner repeats the original obligations after the controls.

[reflection]: https://learn.microsoft.com/en-us/dotnet/api/system.reflection.methodbody.getilasbytearray?view=net-10.0
[cil]: https://ecma-international.org/publications-and-standards/standards/ecma-335/
[bv]: https://microsoft.github.io/z3guide/docs/theories/Bitvectors/
[round]: https://learn.microsoft.com/en-us/dotnet/api/system.math.round?view=net-10.0
[time]: https://github.com/dotnet/runtime/blob/v10.0.0/src/libraries/System.Private.CoreLib/src/System/TimeSpan.cs
[guide]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/Docs/Clip%20Chopper%20-%20Setup%20and%20Saving.md
[marks]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Tests/ClipChopper.WinUIApp.UiTests/Tests/MarkTimeTests.cs

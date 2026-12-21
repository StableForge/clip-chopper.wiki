# Save, cancellation and close

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

## TLDR

The [editor](#editor) waits for the choice and protects warnings in this
model. A [published file](#publication) survives a failed second stage.
[Temporary path reuse](#cleanup) breaks an unconditional ownership claim.

- [Replay](#replay)
- [Publication](#publication)
- [Cleanup](#cleanup)
- [Editor](#editor)
- [Progress](#progress)
- [Witnesses](#witnesses)
- [Gaps](#gaps)

## Replay

From revision `0ae7d50c9d7bb71395e9b9f499a04c875840aa90`, run this command.
The run used CPython 3.15.0 and its standard library.

```powershell
python3 -B artifacts/verification/protocol/run.py
```

The runner (`protocol/run.py`) explores each graph, activates one fault at a time
in memory, then repeats the clean run. Each fault must fail the named
property. A different failure, missing witness, dead end, or changed
summary fails the run. The faults change only the models.

| Model | States | Labeled edges | Terminal states | Faults |
| --- | ---: | ---: | ---: | ---: |
| Publication | 350 | 390 | 194 | 6 |
| Cleanup | 22 | 24 | 7 | 2 |
| Editor | 3,768 | 11,710 | 780 | 12 |

The explorer (`protocol/explore.py`) visits every reachable state by breadth-first
search. It compares all fields, inspects edges to old states and keeps a
shortest path to each state. There is no depth cutoff. U25 requires a
unique label for each outgoing edge of a state. Labels include external
outcomes. The environment can choose among many edges.

The matrix (`protocol/matrix.csv`) names the C# locations for each claim.
The correspondence is manual. The counts apply to three separate graphs.
The runner feeds the editor the set of publication results, projected
onto cancellation requested, outcome and warning. This loses timing and
file details. Cleanup runs separately.

## Publication

Publication (`protocol/publication.py`) starts at `ClipExport.SaveAsync` with a
fixed plan. T means trim and S means share. Trim and ShareOnly use one
slot each. Both two-file modes use TS. Each slot can fail at the probe,
during the write, or at the move. An external caller can cancel once,
also between the token read, move and history call. A worker step never
assumes that FFmpeg will notice cancellation during a write.

U01 requires a valid permit before a move. At the start of the save,
the request fixes the history choice. With history on, U02 compares
the sequence of append attempts with the successful moves. U03 retains
earlier warnings. With history off, U26 excludes attempts and warnings.
The graph requires successful and partial runs in both modes. Stage log
calls must return normally. Their file contents are outside the graph.
U06 compares returned paths with moved files on success and failure.
Coverage requires both two-file plans to reach a kept trim after an error,
cancellation and a missing encoder. It also requires a failed first append
followed by a successful second append.

A move either succeeds once or fails without moving the file. The model
collapses name retries, file identity, probing and FFmpeg into outcomes.
Each append returns success or a warning. A warning can include a partial
write. No external process alters a final path. Cleanup cannot throw into
the caller. These contracts exclude unhandled exceptions and process exit.

## Cleanup

Cleanup (`protocol/cleanup.py`) starts just before the first disposal, with either
a published output or an owned temporary file. The only other writer can
replace the temporary path once. The model separates the disposed flag,
the existence test and the delete. A delete can fail. The test sees the
current path accurately. Both disposal calls run in sequence.

U07 protects a reused name after publication. U08 protects it on a second
call. The search must reach reuse after a successful cleanup.
`PendingOutputTests.cs` covers the latter case and a locked file. The
first call has a different risk. See U09 below and the `TempReuse` probe
in Files.cs (`probe/Files.cs`).

## Editor

Session (`protocol/session.py`) starts after the editor assigns one active export.
The editor dispatches one event at a time. Async boundaries allow a new
event. The model merges dialog release with reading its decision and
collapses the calls that render an update into one step.

- U12 and U13 cover normal close requests, restoration, and one dialog
  slot. A second request during Finish dismissal can wait for the slot.
  Another modal can hold it. An open close dialog disables the editor.
- U14 compares the final close request with a separate record of user
  intent. Stay, Escape and bar cancellation revoke the request. Finish
  and Cancel and close set it. U15 gives an error, a missing encoder, a
  warning or a failed cancellation callback veto power.
- U16 models one shared token. A request takes effect immediately. Its
  callbacks can finish or fail before or after the export returns.
  U17 requires a clean result to keep an unanswered dialog open with
  cancellation disabled. The session waits for dismissal before return.
  A request that still waits for the dialog slot can outlive the session.
  The runner prints a shortest example under `gate-waiter`.
- U18 explores delivery of one queued report after detach. U21 tracks
  cancellation display while attached. It hides the measured progress.
  The timer and delivered reports can repeat without a fixed count.

The search reaches a fresh question after Finish and a repeated close
while minimized. It also reaches revocation and completion before a choice.
After a clean cancellation, both exits remain possible.
Tests that motivate these
claims include `CloseDuringSaveTests.cs`, `CancelExportTests.cs`,
`SaveFailureTests.cs` and `ExportCancellationTests.cs`.

## Progress

U04, U11 and U19 assume weak fairness for the named actors. An actor
that stays enabled must eventually take a step. Each graph assigns an
integer rank to every state. The explorer requires a positive rank and
an enabled designated actor at each nonterminal state. No edge increases
rank. Every step by that actor lowers it. An equal-rank edge keeps the
same designated actor. Thus an infinite nonterminal path must eventually
keep one rank and starve that actor. Fairness rules out that path.

The save rank counts remaining phases across both slots. Cleanup counts
steps to the second return. The editor waits in order for the export,
pending callbacks, finalization, any remaining user choice, dismissal
and return. Progress needs terminating I/O, callback delivery, a working
dispatcher and a user who answers a remaining question. Return means a
decision to close or stay. It gives no time bound or proof of OS exit.

## Witnesses

The runner prints the first shortest trace for each of these stronger
claims. U20 and U22 repeat the entire final state with their last edge.

- U05. After a successful token read, an external request can precede
  the move. The output can still appear. The request misses the cutoff.
  This models an external token, without a claim about a UI click.
- U09. Another writer replaces the temporary file before first disposal.
  The existence test passes and cleanup deletes the replacement.
- U10. A denied delete can leave the temporary file. The next disposal
  returns immediately. The code deliberately preserves the first error.
- U20. The result appears before a choice. If the user never answers,
  repeated close requests leave the question open.
- U22. After Cancel, timer ticks can continue without a worker result
  if the scheduler or external process makes no progress.

## Gaps

U23 leaves rendering, focus, real key input, forced shutdown, multiple
sessions, lost callbacks and exceptions from WinUI outside the proof.
The UI summaries permit more schedules than a captured dispatcher can
necessarily realize. A UI trace needs an independent implementation run.

U24 leaves crash durability open. A move and a journal append are separate
operations. `SaveHistory.CanAppend` tests a prefix and a final line break.
The HistoryPrefix probe (`probe/Files.cs`) tests a malformed past line.
The model counts attempts and warnings, without parsing any JSON.

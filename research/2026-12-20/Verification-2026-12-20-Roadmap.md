# Formal verification roadmap

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

For the later source review and changes to crop and audio, see [the backlog decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions). The original claims below apply only to the tested revision.

Start with the cases that can change what a user sees or saves.
For each completed proof task, a clean runner must accept the intended
revision, reject a relevant fault and state its remaining assumptions.
Use the [claim IDs](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) to find the evidence.

## Order of work

1. **Crop preview and export.** Reproduce G08 on the hidden desktop with
   a testable crop command. Use R23–R25 to decide the display, grid and
   minimum-size rules. Prove that the requested and displayed rectangles
   have one representation. Require the same output dimensions from a
   software encode at odd, even and tie inputs. A failure can change the
   picture or prevent a save. Cost is medium because the format matters.
2. **Publication and recovery.** Separate the cancellation cutoff from the
   move and the history write. If another writer reuses the temporary name,
   changes a selected file or edits settings, define the guarantee.
   Require a test for R28–R30 and D02 under each supported contract. Use
   U01–U11 and N01–N10 as the baseline. Cost is high because the OS sets
   the available guarantees.
3. **Keep the algorithm proofs current.** Use the symbolic clock, range,
   mode, estimator and seek checks on changes to Domain and Editing.
   Keep S01–S31 and the CPU remap fixtures together. Require a reviewed
   field map for any new compiler output. Cost is low for the existing
   fragment and higher for new IL instructions or calls.
4. **Review result delivery.** Connect the preview, metadata and close
   protocols to an explicit reducer. Exercise a late success, a late
   error, a waiting modal and a detached progress callback. Prove the
   intended single-session invariants before adding multiple exports.
   Cost is medium for the reducer and high for the full dispatcher.
5. **Keep failure boundaries visible.** Extend the setup stub with
   controlled delays, an interrupted read and a failed cleanup. After
   a metadata change, recheck the release policy. Include F03 and F18
   only if the product takes on a new cost or progress promise.
   Cost is medium with the current fixtures.

## Size limits

First choose between a derived whole rate and a fixed menu rate.
K21 shows that directly assigning the computed rate to an ordinary
profile can fail validation. If the menu is mandatory, select the
greatest offered rate that fits or report an unavailable choice.
Give the measured output size a separate acceptance test before wiring
the [calculator](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Budget) to the editor. K19 supplies a small
CPU counterexample. The [retry design](https://github.com/valery-kirichenko/clip-chopper/issues/218)
calls for at most two retries. Test nonmonotone byte counts, an early fit,
a failed attempt and cancellation. Keep the smallest finished candidate
after exhausting the budget and publish at most one main file. No retry
state machine was present in the measured calculator.

## Open obligations

- O01–O02, S24 and K20 need a checked correspondence argument for more of the
  runtime. Start with one change at a time. Compare source, signatures,
  all call sites and exception edges before extending the IL interpreter.
  Independent translation validation can reduce the trusted code.
- O03, O09, O12, O13, O16, U24 and F25 need an explicit file identity,
  ordering, storage and interruption contract. Test on a disposable disk
  fixture with two actors and labeled failure points. Model the recovery
  state after each write. Treat an acknowledged history attempt and a
  durable log entry as separate properties.
- O04–O07, O17, S32, F23 and F24 depend on data or execution outside the
  process. Define tolerances for size and keyframe offset. Keep bitrate
  prediction, encoder availability and the time-to-finish estimate
  separate. Use reference media and real process traces. A proof about a
  filter list cannot certify the native encoder or predict wall time.
- O08, O10, O14, O15 and U23 cover event delivery, command-line input,
  layout and exception handling. Replay on a hidden desktop. Use an
  isolated host for hardware. More processes, retries and fairness
  constraints can justify a TLA+ model with TLC. Include the environment
  as actions and keep the bounds in the same record as each verdict.
- O11 covers native prerequisite installation and uninstall effects. The
  decision model needs an independent execution of the Pascal test and
  controlled process doubles. A machine upgrade needs a disposable VM.

## Candidate CI sequence

No workflow or repository settings changed. These steps are a local
proposal for [unit-tests.yml](https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/.github/workflows/unit-tests.yml).

1. First make the kit an approved, versioned test asset. Key caches by the
   solver digests, SDK and source tree. Run the two-solver replay and
   finite graphs in a read-only job without deployment credentials.
2. In a Windows x64 job build the exact candidate. Compare the projected
   IL, source expressions, dependency versions and public fixtures with
   the last accepted snapshot. Make drift a visible review item. Do not
   silently update the reference to the latest commit.
3. Run Dafny with its pinned solver and audit. Then run the fault copies,
   the clean replay and the CPU media cases. Fail on missing evidence,
   unexpected errors, timeouts, an unknown answer or a surviving fault.
4. Keep desktop runs serialized and local. Keep NVENC opt-in on an
   isolated machine. Archive verdicts, non-sensitive traces, tool
   versions, generated SMT-LIB and the reviewed source map together.

Reopen dependent claims after a change to arithmetic, accepted input,
a caller, a writer, output ordering, the compiler, the OS contract or a
solver. First replay the previous kit against its pinned tree.

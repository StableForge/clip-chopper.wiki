# Counterexamples and reproduction

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

For the later source review and changes to crop and audio, see [the backlog decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions). The original claims below apply only to the tested revision.

## TLDR

- [Size limit](#size-limit) separates the exact mathematical optimum
  from the observed size and the range that the API can return.
- [Crop](#crop) gives the clearest user-facing discrepancies. The
  real CPU export can reject an accepted crop or change its size.
- [Files](#files) identifies ownership and recovery assumptions for
  paths that have another writer.
- [Time](#time), [tracks](#tracks), [protocols](#protocols) and
  [setup](#setup) include boundary inputs and hypothetical guarantees.

Each ID names a claim in the [matrix](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims). The 34 negative
rows include two views of one replacement scenario, deliberate stress
inputs and proposed properties. Several rows concern the same behavior.
The [full replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay#replay) runs every case below.
The [original C#](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper) stays unchanged.

An example is a small sufficient witness. A minimum is claimed only
where a bound, the input format or breadth-first search establishes it.
The [control faults](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Core#controls) are separate from these
witnesses. They do not describe the original product.

## Size limit

The [calculation proof](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Budget), C# search (`budget/Program.cs`)
and CPU fixture (`probe/Exports.cs`) concern different claims.

- **K04.** At one tick, no audio and MP4, 27392 whole bytes allow
  2147532800 kbit/s. This exceeds Int32.MaxValue. A smaller rate can
  fit but the implementation rejects the request. K03 proves that
  no smaller byte count has this problem under either reserve.
  The API makes this policy explicit through a range error.
- **K05.** At one second and 195000 bits/s of audio, MOV needs 25000
  bytes for 1 kbit/s of video. The decimal value 0.0249999 MB gives
  24999 whole bytes. Rounding to nearest invents an extra byte and
  incorrectly makes the request feasible. The actual code truncates.
- **K19.** Set the MP4 limit to 0.005103 MB for one silent video
  frame. At 25 fps the frame lasts 40 ms. The nominal optimum is
  1000 kbit/s. Supply that value manually to an uncropped CPU export
  with libx264 and the ultrafast preset. The measurement (`evidence/core.log`)
  was 15793 bytes. ffprobe confirmed a single 640×360 input and output
  frame of 40 ms. The target is an estimate. A hard limit needs a
  separate policy for actual outputs. This code revision does not
  automatically pass the calculator result to the exporter.
- **K21.** For a silent 150-second MP4 at 20 MB the result is 1045
  kbit/s. A direct handoff to a libx264 ultrafast profile fails. The
  [profile](https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Domain/VideoSettings.cs)
  accepts only the fixed menu values. In the same case (`probe/Media.cs`)
  only 1000 kbit/s fits among those eight values. The user-facing
  integration must choose the rate domain explicitly.

## Crop

Reproduce with the core runner (`core/run.py`). Read
the core trace (`evidence/core.log`), the extracted event code (`probe/Events.cs.in`)
and the FFmpeg probe (`core/ffmpeg_probe.py`).

### A crop can change without invalidating the preview

**G08.** Load a 16×16 video, enable crop and open its preview. Press at
(0,0) and move in contact to (8,8). The current region becomes 8×8.
The previous result can stay visible as 16×16. A manual refresh corrects
it. A proposed freshness rule requires a stale marker or updated result.

[MainWindow](https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Applications/ClipChopper.WinUIApp/MainWindow.xaml.cs)
lines 341–344 subscribe to the initial rectangle. Lines 1163–1165
replace it without the subscription. The move changes the new object's
endpoint. Its old subscriber at lines 1224–1228 receives no event.
The C# probe uses the original method bodies with controlled points,
a unit aspect ratio and inert controls. It does not send desktop input.
The experiment establishes the handler behavior. No report here asserts
that a particular display or pointer produced these coordinates.

### A displayed size can differ from the command

**R25.** With height 2, request width 2.5 and force a refresh.
The share description says 3×2. The command contains `crop=2:2:0:0`.
The original [display method][display] uses a custom numeric format.
The [filter builder][filter] rounds ties to even. This is a discrepancy
before FFmpeg starts. Width 0.5 fails the positive-pixel guard and 1.5
rounds up in both paths. Width 2.5 is the first accepted positive half
tie that exposes this difference.

### An accepted command can fail or change size

**R23 and R24.** Create the one-second 16×16 yuv420p MP4 from
ffmpeg_probe.py (`core/ffmpeg_probe.py`). Use `ShareOnly`, libx264,
a fixed bitrate and no scaling. Exports.cs (`probe/Exports.cs`) invokes
the real preview and save. The following outcomes include the CPU tool.

| Square request | Preview | Save and independent readback |
| --- | --- | --- |
| 1×1 | Accepted | Nonpositive size error. No output or history. |
| 2×2 | Accepted | Published. ffprobe reports 2×2. |
| 3×3 | Accepted | Published. ffprobe reports 2×2. |

One is the smallest positive integer extent. Three is the first odd
extent above the passing control. FFmpeg documents [crop alignment][crop]
with exact mode off. If the filter cannot preserve a selected size, give
users an aligned preview or a warning. Other pixel formats can behave
differently. The 1×1 result does not imply a crash.

**C06.** For a frame of width 3, select the interval [1.5,3]. Each of
the origin and width rounds to 2. Their sum is 4. C07 excludes smaller
extents in the exact-edge model. The real C# builder emits
`crop=2:2:2:0` for height 2. No native overrun follows from an argument
alone. A suspected even-width counterexample failed in the probe.
For left 0.50000006 and right 1920 the measured width was
1919.4999999403954 and the command used width 1919 at x=1.

## Files

Files.cs (`probe/Files.cs`) creates only synthetic data under a fresh
worktree folder. The direct probes use the real assembly. D02 and U09 are models.

- **R28 and U09.** Reserve a temporary file. Replace it with another
  file at the same path before the first disposal. The cleanup deletes
  the new file. A replacement after disposal survives the second call.
  The shortest abstract path is in the protocol log (`evidence/protocol.log`).
  The scope is a second writer that knows or reuses the temporary name.
- **R29.** Choose a one-byte destination containing `a`. Replace its
  content with `b` in the same file and restore its last-write time.
  The completed `c` replaces `b`. A changed length blocks replacement.
  The file ID, length and write time are a snapshot. Equal fields do
  not imply equal contents. This was an intentional fixture change.
  A change between inspection and move is a separate, untested concern.
- **R30.** Write the 17 bytes `{"ClipChopper":2,` and one LF. The first
  line cannot parse. The next valid entry appends without a warning.
  A missing LF blocks the append. This 18-byte input is the shortest
  that satisfies the prefix and final-byte tests. The method documents
  a shallow format guard, so this narrows a stronger guarantee.
- **N10.** Occupy `a.mp4` during planning. Free it before publication.
  The actual result remains `a (1).mp4`. One deletion invalidates the
  global minimum across snapshots. N04 and N09 still apply to their
  respective search intervals.
- **R31.** Start with malformed JSON. Change the output type to MOV.
  Repair the file to `{}` and request MOV again. The dirty indicator
  remains and the file stays unchanged. Changing the folder retries the
  combined write. This is an API replay, without a claim about whether
  the control sends a second same-value event.
- **D02.** In the two-writer model (`core/state.py`), both actors read
  the same object. Each prepares a disjoint edit and then replaces the
  file. The last replacement loses the earlier edit. Of 20 legal orders,
  18 allow this outcome under the model. This counts schedules, not
  probabilities. No multi-process loss was induced.

## Time

Use Marks.cs (`probe/Marks.cs`) and Editor.cs (`probe/Editor.cs`).
The arithmetic witnesses also have individual files in
the SMT-LIB folder (`evidence/queries`).

- **B13 and B14.** For a one-tick clip, set Start to 1 or Stop to 0
  immediately after construction. The pair becomes [1,1] or [0,0].
  Both calls to the real save return the end-before-start validation
  error. These are transiently possible states, with a working guard.
- **M06.** On [0,3] ticks, request [1,2]. A listener reads [1,3] and
  then [1,2]. Rejected edits still cause no notifications. A listener
  that reads only later can miss the intermediate pair.
- **T09.** At exactly 1000 hours the formatter first needs four hour
  digits. Reapply the unchanged values `0:00:00` and `1000:00:00`.
  The parser reports `InvalidEnd`. The duration is a synthetic value.
- **A02.** At 21474836480000 ticks the optional automation label first
  wraps to −2147483648 milliseconds. The original C# conversion also
  reproduces this result. Selection fields retain Int64 ticks.
- **E11.** Report zero at time zero. Next report 40.39535522460947
  percent at 3725813897974784000 ticks. The strict floating-point guard
  passes, but the converted interval exceeds remaining capacity by one
  tick. C# throws `OverflowException`. Z3 and cvc5 agree on the
  binary64 witness (`evidence/queries/E11_overflow.smt2`). It needs a
  synthetic elapsed time of roughly 11,800 years. The example is small
  in number of samples. No claim of a minimal elapsed time is made.

## Tracks

The Dafny source (`streams/Streams.dfy`), C# stream cases (`probe/Media.cs`)
and editor cases (`probe/Editor.cs`) keep assumptions explicit.

- **S09.** With a logical video count of 2147483647, position 1 of
  two audio tracks maps to −2147483648. This first unsafe total exceeds
  2³¹ by one. The C# replay uses a logical list, without large allocation.
  The editor uses arrays. No real file at this limit was tested.
- **S19.** Swap two audio tracks in a hypothetical remux from [0,1,2]
  to [0,2,1]. Slot 1 is still valid and now denotes a different track.
  This model needs two audio tracks. The real CPU case R21 preserved
  identity as measured by sample rate. R33 also distinguishes the
  selected tones from a third, excluded tone after mixing.
- **S20.** After one video, negative audio ID −1 remaps to slot 1.
  Direct selection rejects −1. With two videos the C# replay maps the
  same invalid ID to slot 2. This depends on malformed player data.
- **R26.** Give the labeler `SoundHandle /` followed by one space and
  the title `Voice`. It returns an empty label. An upstream metadata
  reader can remove the trailing space.
- **R27.** An artificial subscriber selects the next clip during the
  first Add of two audio tracks. The old second ID appears on the new
  clip. This C# case needs reentry during collection notification. It
  does not establish a matching subscriber in the shipping UI.
- **G06.** One awaiting read and exactly 2³² selections restore the
  original version bits. G05 excludes any shorter positive sequence.
  This is a modular arithmetic witness only.

## Protocols

Use the shortest graph traces (`evidence/protocol.log`) and
[the model assumptions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Protocol). U09 also appears under
[files](#files). These traces alone establish no live UI failure.

- **U05.** An external cancellation arrives after the last token guard
  and before a move. The model still publishes. The source documents
  this cutoff. A dispatcher click cannot necessarily realize this order.
- **U10.** The first delete fails. The second disposal returns without
  another deletion. The temporary file can remain. Cleanup is best effort.
- **U20.** Close is requested, a result appears and the user never
  answers. Repeated close requests can repeat the entire waiting state.
- **U22.** Cancel occurs and only timer ticks follow. The state repeats
  if the worker never progresses. Both examples explain the fairness
  assumptions in the conditional progress argument.

## Setup

See the setup evidence (`evidence/setup.log`) and
[the induction argument](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Setup-Proofs). Both cases use controlled
C# dependencies. Neither cap is a stated product contract.

- **F03.** Let the saved folder equal the user folder. Make it
  incompatible and omit the remaining candidates. The same path gets
  two probes. On a fixed snapshot one suffices. Live disk changes can
  invalidate that alternative.
- **F18.** One-byte reads of 101 bytes produce 101 positive callbacks.
  Smaller bodies cannot exceed 100. At 199 bytes the count reaches 199.
  These two bodies fail later ZIP validation. A valid 10001-byte ZIP
  with 100-byte reads installs with 101 positive callbacks. Each case
  also has one initial zero report. Callback count is distinct from
  visible redraw count.

[display]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Applications/ClipChopper.WinUIApp/AdvancedSavePreviewPage.xaml.cs
[filter]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Compression/VideoArguments.cs
[crop]: https://ffmpeg.org/ffmpeg-filters.html#crop

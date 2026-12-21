# Stream selection and numbering

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

For the later source review and changes to crop and audio, see [the backlog decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions). The original claims below apply only to the tested revision.

The Dafny model (`streams/Streams.dfy`) proves which tracks a selection names in a
planned trim. It covers the copy of selected tracks and the mix of selected
tracks into one AAC track. A second probe can accept a slot after its
contents change. The matrix (`streams/matrix.csv`) separates the model, the
assumptions and the gaps.

## TLDR

- [Replay](#replay) the proof and its fault controls on Windows x64.
- [Source bindings](#source-bindings) derive statements from four C# files.
- [The specification](#specification) distinguishes stream IDs, slots and
  audio ordinals.
- [Selected mix](#selected-mix) covers dispatch, deduplication, direct
  encoding and remapping.
- [Termination](#termination) covers all finite sequences in the model.
- [Limits](#limits) include three concrete counterexamples.

## Replay

From the checkout at `0ae7d50c9d7bb71395e9b9f499a04c875840aa90`, run
these commands with Python 3.15.0. No third-party Python package is needed.

```powershell
python3 -B artifacts/verification/streams/bootstrap.py
python3 -B artifacts/verification/streams/run.py
```

If `artifacts/tools/streams` is absent, bootstrap (`streams/bootstrap.py`) downloads
the [Dafny 4.11.0 Windows x64 archive][release] into that folder.
It matches the SHA-256 digest before extraction. It compares each packaged
file with the archive on reuse. A complete cache works offline.
If the cache differs, use a fresh worktree.

The runner (`streams/run.py`) pins Dafny build `fcb2042` and the bundled Z3 4.12.1.
It runs `audit` and then `verify` with `--analyze-proofs` and
`--enforce-determinism`. It requires all named declarations, the exact
failure for each fault and a new full proof of the unchanged source.
The two full passes each returned 128 verified and zero errors over 49
symbols. The count includes assertion batches. The audit found no issues.
The [Dafny reference][ref] explains verification and termination clauses.

## Source bindings

The adapter (`streams/bindings.py`) reads four files with pinned digests after UTF-8
decoding and newline normalization. It extracts the following expressions
from the known source shapes and regenerates only implementation statements.

- [ClipStreams.cs][clip] lines 18–19 select data tracks. Line 25 skips the
  remap unless the selection uses stream IDs. Line 34 adds the video count
  to the audio position.
- [AudioSelection.cs][selection] line 15 names the modes that use stream
  IDs.
- [ShareEncoder.cs][encoder] line 34 starts the range of audio slots at the
  video count.
- [AudioArguments.cs][audio] line 25 rejects bad IDs. Line 30 removes
  repeats, sorts and names each stream by ID. Line 31 sends only
  `MixSelected` to the mix. Line 46 starts the audio ordinals at zero.
  Lines 51 and 56 pick the empty and the direct branch.

The adapter also requires the exact text of the `Mix` and `Copy` branches,
the shared empty selection and the `amix` arity. It does not translate them.
The runner requires an exact match between the generated and supplied model.
A multiplication or the reverse order `Order().Distinct()` must fail before
Dafny starts. These are guards on the adapter. They do not count as proof
failures.

The controls that change C# text work in memory. The adapter translates
each change into a temporary Dafny copy. The faults shift the audio
position, invert the MP4 filter, shift the preview range, accept a negative
ID or skip ordinal zero. Other faults leave `MixSelected` out of the remap
or send `Selected` to the mix. Some name mixed streams by ordinal, keep
repeats or skip the sort. One fault sends one track to `amix`.
Two controls change Dafny alone. A repeated ID breaks strict order.
A stalled mixer breaks the decrease.
The runner selects the faulty declaration by line for each control.
Each control must fail with its own diagnostic and obligation.
A syntax error, a timeout or an unexpected diagnostic fails the run.

This adapter has no proof of semantic equivalence. It uses mathematical
addition and models `Enumerable.Range` by a loop. It models LINQ
`Distinct` and `Order` by recursive functions. The controls compile no
mutated C#. The C# probes (`probe/Media.cs`) exercise the production
methods separately. Keep the two kinds of evidence distinct.

## Specification

The [audio page][page] says that the trim keeps all audio. The [unit
tests][tests] distinguish the selected IDs from the positions in the audio
list. The [editor][editor] reads the stream lists from the player at lines
891–896. A stream ID identifies a track in the recording. A slot identifies
a position in the ordered trim plan. An audio ordinal counts only the audio
tracks of a file. FFmpeg writes a stream ID as `0:5` and an ordinal as
`0:a:1`.

For video count V and audio list A, audio position i occupies slot V + i.
`ForTrim` preserves the lists and applies a separate container policy to data.
`AudioInTrim` returns `Mix` and `Copy` selections unchanged. For `Selected`
and `MixSelected`, it builds an inverse map and rejects duplicate audio IDs
before any lookup. It preserves request order and repeats. `InTrim` finds
the first primary video ID and enumerates the audio slots. The model omits
bitrate.

`Selected` requires no assumptions about input order. It rejects a negative
or absent ID, silences an empty request and otherwise uses exactly the
requested set in strict numerical order. `Distinct` and `Order` realize
this contract like the C# method. `Canonical` gives an independent
definition. `OnlyOrdering` proves that these requirements permit only one
list. `LeastNumberOfMaps` proves that this list costs no more than any
other list with the same set of IDs. Each explicit map costs one.
Wildcards and exclusions are outside the cost model. This says nothing
about encoder speed or command length in bytes.

`SelectedInTrim` composes the trim plan, the preview, the remap and
`Build`. It needs a selection mode, a present primary ID, unique audio IDs
and a request drawn from them. It proves exact slot membership and both
directions of track coverage. `RoutingWitness` uses video [7, 0], audio
[5, 2] and request [2, 5, 2]. The shifted list is [3, 2, 3]. The explicit
maps are [2, 3]. `MixToAac` instead uses audio ordinals 0 through n − 1.
Its contract covers the count branches and arity.

## Selected mix

`Build` dispatches on all four modes. `Mix` mixes every audio track by
ordinal. `Copy` copies every track or silences an empty list. `Selected`
copies the chosen IDs, and `MixSelected` mixes them. Both selection modes
share the checks above.

For a valid nonempty request, `MixSelected` uses the canonical list of
distinct IDs. One ID gives one direct AAC encode of that stream. Two or
more IDs give one mix with one input for each ID. The arity equals the
number of distinct IDs. `MixInputs` proves these branches for any input
list. A selection never reaches its empty branch. `MixesExactly` names
each input by stream ID, never by ordinal.

From a trim, `SelectedInTrim` proves that the mix inputs are exactly the
slots of the requested tracks. No other audio track enters the mix.
`MixRoutingWitness` mixes slots 2 and 3 for request [2, 5, 2].
`MixSelectedWitness` repeats the unit test case: request [5, 1, 5] mixes
streams 1 and 5. Request [5, 5] encodes stream 5 directly. The witness
also shows that a `Mix` selection stays unchanged in the remap and that
`Mix` mode uses ordinals 0 and 1.

## Termination

Each loop decreases a remaining count. The dictionary covers exactly the
processed audio prefix. During lookup, each slot in the output prefix
already refers to the corresponding request. The preview scan excludes
the primary ID from the scanned prefix. Selection excludes invalid IDs
from its processed prefix.
Recursive definitions shorten a sequence. This includes the models of
`Distinct` and `Order`. `OnlyOrdering` removes both equal heads.
These arguments use finite sequences and unbounded integers.
They do not bound stack, memory, process time or command length in C#.

## Limits

- The audio count must fit Int32. For totals up to 2³¹, `SafeIndex`
  proves signed addition and increment safety.
  `OverflowBoundary` gives the first unsafe total. With 2³¹ − 1 videos
  and two audio tracks, audio position 1 maps to −2³¹ under
  unchecked arithmetic. The C# probe (`probe/Media.cs`) reproduces
  the value with a synthetic list. No editor run used that count.
- `NegativeIdWitness` maps synthetic ID −1 to slot 1 after one video.
  A direct selection rejects −1. The C# probe repeats the discrepancy
  with two videos. An editor path to such an ID remains unknown.
  The remap is the same for `MixSelected`.
- [Preview][preview] predicts positions. [Save][save] passes the
  remapped selection and [probes][encoder] the finished file again.
  `RepeatChoice` proves route stability for valid slots in both selection
  modes. To preserve track identity, `StableSlots` assumes the audio block
  stays in place. `ReorderWitness` swaps the two audio tracks in
  [0, 1, 2]. Both probes still accept slot 1, which now identifies
  track 2. Two distinct audio tracks are the minimum for such a swap.
  This is a hypothetical muxer. The experiment found no such FFmpeg
  failure.
- The model proves the stream ID form for mixed inputs only. A copy map
  uses the same C# list, but its text is outside the proof.
- The [size estimate][preview] at lines 82–85 counts the selected tracks
  and one AAC rate for `MixSelected`. No model covers the estimate.

[FFMpegCore 6.0.0][map] enumerates the requested maps. Its [primary
selection][primary] uses default disposition and then index. The proof
covers neither these external methods nor the container writer nor the
`amix` filter. The model assumes stable snapshots, total library
operations and a complete enumeration. The error variants stand for branch
outcomes. They omit allocation failures and exception messages. Repeat the
proof and probes after a change to the methods, callers, arithmetic, tools
or library versions.

[release]: https://github.com/dafny-lang/dafny/releases/tag/v4.11.0
[ref]: https://dafny.org/dafny/DafnyRef/DafnyRef
[clip]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Editing/ClipStreams.cs
[selection]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Domain/AudioSelection.cs
[encoder]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Editing/ShareEncoder.cs
[audio]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Compression/AudioArguments.cs
[tests]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Tests/ClipChopper.Compression.Tests/AudioArgumentsTests.cs
[editor]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Applications/ClipChopper.WinUIApp/MainWindow.xaml.cs
[page]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Applications/ClipChopper.WinUIApp/AdvancedSaveAudioPage.xaml
[preview]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Editing/ExportDetails.cs
[save]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Editing/ClipExport.cs
[map]: https://github.com/rosenbjerg/FFMpegCore/blob/d4bde3b168e3d4f2bbdb282558d24487fb89ce6f/FFMpegCore/FFMpeg/FFMpegOutputOptions.cs#L163-L166
[primary]: https://github.com/rosenbjerg/FFMpegCore/blob/d4bde3b168e3d4f2bbdb282558d24487fb89ce6f/FFMpegCore/FFProbe/MediaAnalysis.cs#L43-L49

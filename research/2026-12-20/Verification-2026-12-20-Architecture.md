# Architecture and proof boundaries

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

For the later source review and changes to crop and audio, see [the backlog decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions). The original claims below apply only to the tested revision.

The target-size calculator is a separate library algorithm. Domain types, argument builders and
several UI helpers run without a player. Mutable settings, callbacks,
native stream discovery and filesystem choices prevent a single pure
mapping from a clip to a saved file.

## What runs where

```mermaid
flowchart LR
    App["App"] --> Startup["FFmpegStartup"]
    Startup --> Engine["Flyleaf"]
    Startup --> Setup["FFmpegSetupWindow"]
    Setup --> Download["FFmpegDownloader"]
    App --> Editor["MainWindow"]
    Editor --> Open["ClipOpenState"]
    Open --> Marks["FragmentSelection"]
    Editor --> Pref["AdvancedSavePreferences"]
    Editor --> Playback["EditorSession"]
    Playback --> Store["SettingsFile"]
    Pref --> Store
    Editor --> Session["ExportSession"]
    Session --> Save["ClipExport"]
    Editor --> Save
    Save --> Plan["OutputPlan"]
    Save --> Trim["ClipTrimmer"]
    Save --> Encode["ShareEncoder"]
    Encode --> Args["VideoArguments and AudioArguments"]
    Trim --> Tools["FFMpegCore and FFmpeg"]
    Encode --> Tools
    Save --> Publish["PendingOutput"]
    Save -->|History enabled| History["SaveHistory"]
    Save --> Log["OperationLog"]
```

[App](https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Applications/ClipChopper.WinUIApp/App.xaml.cs)
starts the player or shows setup. The editor takes marks and preferences.
It requests previews directly and saves through an export session.
The export prepares names, runs a trim or an encode, publishes each
completed file and then attempts an optional history write. The UI can
change editor preferences. The log records operation outcomes.

## Audit by responsibility

The inventory (`inventory.csv`) assigns source and integration files to
these groups. The [matrix](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) gives exact domains and links.
Low effort means a local formula or finite decision. Medium needs an
adapter or explicit state. High needs a stronger outside contract.

| Area | Intended contract and dependency | Method and cost |
| --- | --- | --- |
| Domain and clock | Keep valid ticks and reject bad edits without a write. Subscribers can reenter. | T, M and B use automata and IL. Medium. |
| Target size | Maximize whole kbit/s under the reserve. Actual encoder output is external. | K uses integer proofs and a separate search oracle. Medium. |
| Video and audio | Keep the requested tracks, encoder family and filter order. Lists must stay stable. | S uses induction. V and R cover decisions and C# cases. Medium. |
| Naming | Find a free component that fits. Creation time, culture and occupied names are inputs. | N proves the scan. Native names and aliases remain high cost. |
| Editing and media | Guard the range and predict stages. Streams, keyframes, clocks and FFmpeg are external. | P, E and Q use IL and arithmetic. Native output is high cost. |
| File publication | Keep a finished trim on later failure. Never assume a shared path stays owned. | U, N and R use graphs, Dafny and disk fixtures. High. |
| Open and preview | Drop stale responses after a selection change. Delivery and invalidation are distinct. | G and R use version arithmetic and handler excerpts. Medium. |
| Windows and input | Fit a work area. Respect launch choices and keyboard updates. | W, L and A use integer geometry and sequence proofs. Low to medium. |
| Export dialog | Respect the choice, detach and stop updating progress. Scheduling is an input. | U exhausts finite models. Dispatcher equivalence is high cost. |
| Preferences | Keep unrelated values and make failed writes visible. JSON and other writers matter. | D, Q and R cover merges, commit order and file fixtures. Medium. |
| Setup | Choose an eligible build and stop on invalid or incomplete data. | F models policy and progress with stubbed HTTP and native calls. Medium. |
| Installer and scripts | Ask before removal and block a failed upgrade. Native prerequisites affect progress. | I proves the decision model. Real effects are high cost. |
| Diagnostics | Try to append without masking a failure. The process can exit during a write. | R20 and R38 cover locks and error fields. O10 leaves crash durability open. High. |

## Recommended changes

These are proposals. The tested production sources remain unchanged.

1. Move crop normalization into a pure operation with a named pixel
   rectangle and a pixel-format contract. Compute the displayed values
   and command from the same result. Invalidate the preview on replacement
   and movement. Bind the version to the entire request snapshot.
2. Give the editor one immutable selection value. Apply both marks before
   publishing an event. Keep a separate range guard at the export boundary
   for button edits, empty clips and programmatic callers.
3. Return a typed export plan from explicit snapshots of streams, settings,
   naming inputs and available encoders. Keep this plan independent of
   native work. Compare track identities after the trim before reusing a
   numbered slot. Preserve the existing separation of Domain from WinUI.
4. Define the file ownership interval and the irreversible publication
   step. Treat a changed identity or lost reservation as a distinct
   outcome. Decide whether history is best effort or requires recovery.
   If settings can have two writers, choose a serialization or conflict
   policy and test it across the whole read, merge and replace operation.
5. Extract the UI transitions for close, cancellation and result delivery.
   Keep dispatcher calls, dialogs and timers in the adapter. Model a
   queued close separately from an already visible question. Preserve
   cancellation after publication as a distinct state from rollback.

The [roadmap](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Roadmap) orders these proposals by impact and cost.

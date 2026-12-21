# Formal verification

Choose a run by its start date. Each row identifies the revision that the study tested.
See [run summaries](https://github.com/valery-kirichenko/clip-chopper/wiki/Research-Run-Report) for the main findings across runs.

| Start date | Scope | Tested revision | Results |
| --- | --- | --- | --- |
| [2026-12-20](#2026-12-20) | Editing and export | [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90) | [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Replay kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay) |

## 2026-12-20

### Formal verification of editing and export

A correct bitrate calculation can still produce an oversized video. A crop can look valid in Preview and fail on Save. This study follows both requests through the app and records where the evidence stops.

| Article | What the study covers |
| --- | --- |
| [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) | Scope, findings, methods and limits of the second snapshot. |
| [Backlog decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) | Each counterexample and open question has a reason to fix, test, accept or revisit it. |
| [Claims and diagrams](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) | Browse 283 claims by verdict, the Target Size plan and the publication model. |
| [Counterexamples](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Counterexamples) | Inspect crop, size, timing, tracks, file ownership, protocols and setup. |
| [Architecture](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Architecture) | Find where pure calculations meet mutable state or external tools. |
| [Roadmap](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Roadmap) | Choose which proof and test investments to make first. |
| [Size calculation](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Budget) | The optimal whole bitrate can still produce an oversized file. |
| [Audio selection](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Audio) | Track numbers, ordering, mixing and a decoded three-tone test. |
| [Core algorithms](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Core) | Compiled methods, clock parsing, geometry and controlled media experiments. |
| [State transitions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Protocol) | Cancellation, cleanup, close requests and delayed callbacks. |
| [Startup and installation](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Setup) | Controlled dependencies, releases and temporary installations. |
| [Setup proofs](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Setup-Proofs) | Search order, progress arithmetic and extraction. |
| [Revision comparison](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Revisions) | Which results needed new evidence after a code change. |
| [Independent review](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Review) | What reviewers reran and what changed after review. |
| [Replay kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay) | Get the kit, interactive matrix, CSV, inventory, proofs and logs. |

# Research

Start with the [run report](https://github.com/valery-kirichenko/clip-chopper/wiki/Research-Run-Report) for the main results across studies.
Each group uses the start date of the study. The wiki repository keeps its pages under `research/<date>/`.

## 2026-12-20

### Formal verification of editing and export

A correct bitrate calculation can still produce an oversized video. A crop can look valid in Preview and fail on Save. This study follows both requests through the app and records where the evidence stops.

| Topic | What the study covers | Page |
| --- | --- | --- |
| Full report | Scope, findings, methods and limits of the second snapshot. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) |
| Backlog decisions | Each counterexample and open question has a reason to fix, test, accept or revisit it. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) |
| Results and diagrams | Browse 283 claims by verdict, the Target Size plan and the publication model. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) |
| Reproduction cases | Inspect crop, size, timing, tracks, file ownership, protocols and setup. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Counterexamples) |
| Architecture | Find where pure calculations meet mutable state or external tools. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Architecture) |
| Roadmap | Choose which proof and test investments to make first. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Roadmap) |
| Size calculation | The optimal whole bitrate can still produce an oversized file. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Budget) |
| Audio selection | Track numbers, ordering, mixing and a decoded three-tone test. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Audio) |
| Core algorithms | Compiled methods, clock parsing, geometry and controlled media experiments. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Core) |
| State transitions | Cancellation, cleanup, close requests and delayed callbacks. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Protocol) |
| Startup and installation | Controlled dependencies, releases and temporary installations. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Setup) |
| Setup proofs | Search order, progress arithmetic and extraction. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Setup-Proofs) |
| Revision comparison | Which results needed new evidence after a code change. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Revisions) |
| Independent review | What reviewers reran and what changed after review. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Review) |
| Download and reproduce | Get the kit, interactive matrix, CSV, inventory, proofs and logs. | [Read](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay) |

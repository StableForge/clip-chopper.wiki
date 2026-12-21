# Formal verification run summaries

The [verification index](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) lists the articles and evidence for each run. Dates mark the start of each study.

- [2026-12-20 · Editing and export](#2026-12-20--formal-verification) covers bitrate, crop, audio, file ownership and cancellation.

## 2026-12-20 · Formal verification

[Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [All findings](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Reproduce the study](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

The study examined two revisions. The final run targeted [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). The later review at [87dacdd](https://github.com/valery-kirichenko/clip-chopper/tree/87dacddcafde09d740ec69b40c03c1ec9fec4a4d) compared source files and backlog items. It did not rerun the proofs on that commit.

```mermaid
pie showData
    title Claims by verdict at 0ae7d50
    "Formally verified" : 85
    "Conditionally verified" : 78
    "Bounded verification" : 61
    "Counterexample found" : 34
    "Not verified" : 25
```

| Evidence | What it tells us |
| --- | --- |
| 85 formal and 78 conditional results | Read the object and assumptions before applying the result to the program. |
| 61 bounded checks | Models and physical samples cover their stated inputs. |
| 34 counterexamples | Some refute proposed stronger rules or describe the same behavior twice. |
| 25 open properties | Each has a next check or a reason to leave it open. |

### What changes for users

- A 3×3 crop produced 2×2 with the tested pixel format. Preview and Save need one rule for alignment.
- One frame produced 15,793 bytes against a nominal 5,103-byte budget. Measure the encoded file.
- A decoded audio test distinguished two selected tones from an excluded tone. Keep that test across audio changes.
- A second writer replaced a temporary output before cleanup. Keep that case separate from confirmation of an existing destination.
- A close request may still be waiting for a dialog slot when the export ends. Test callbacks after the session detaches.

### Follow-up

Start with [#215](https://github.com/valery-kirichenko/clip-chopper/issues/215), [#209](https://github.com/valery-kirichenko/clip-chopper/issues/209), [#46](https://github.com/valery-kirichenko/clip-chopper/issues/46), [#218](https://github.com/valery-kirichenko/clip-chopper/issues/218) and [#212](https://github.com/valery-kirichenko/clip-chopper/issues/212). Review ownership in [#244](https://github.com/valery-kirichenko/clip-chopper/issues/244) and [#245](https://github.com/valery-kirichenko/clip-chopper/issues/245) and close behavior in [#246](https://github.com/valery-kirichenko/clip-chopper/issues/246). The [decision register](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) records the deferred work and the events that justify another look.

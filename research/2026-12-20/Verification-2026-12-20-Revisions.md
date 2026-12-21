# Transfer between revisions

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

The original worktree covers `aae5b6192b3330b28e2aefbeeeed6b740cac7314`.
At the next review the local and remote tips both pointed to
`0ae7d50c9d7bb71395e9b9f499a04c875840aa90`. The latter is the base of
this kit. These snapshots are twelve commits apart. The study has a
fixed end revision. New commits require another source review.

## Transfer rules

The first kit still requires the original revision. This kit has its
own worktree, extracted method bodies, checksums and test results. A
matching name or an unchanged method alone gives no transfer guarantee.
The study compared callers, changed inputs and new writes, then ran
the adapted checks. See [the report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) for verdicts.

| Area | Change in the second kit | Evidence |
| --- | --- | --- |
| Bitrate | Separate the nominal optimum, available menu choices and the measured bytes. | [K01–K22](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Budget) |
| Track selection | Prove dispatch and remapping for MixSelected. Decode three tones to distinguish an excluded track. | [S25–S32](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Audio#selected-mix) and the media probe (`core/ffmpeg_probe.py`) |
| History | Allow history off or on in all modes. Version 2 uses absolute paths in the settings folder. | [U02, U26](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Protocol#publication) and the CPU export (`probe/Exports.cs`) |
| Playback | Replace a previous automatic flag with a duration, user mode and Shift input. | Q01–Q11 (`core/contracts.py`) |
| Clip times | Recheck the shorter display under one hour and the four-digit boundary. | R02 and T09 (`probe/Marks.cs`) |
| Settings | Cover reset, rejection, opt-in and editor reload. | R36–R37 (`probe/Preferences.cs`) |
| Diagnostics | Record startup outcomes and exercise twelve failure categories or inputs. | F26 (`setup/Policy.cs`) and R38 (`probe/Preferences.cs`) |
| Test access | The product drops friend access. The research console calls internal methods by reflection. | EditingAccess.cs (`probe/EditingAccess.cs`) |
| Preview | Re-extract the original event bodies at the new locations. Both discrepancies remain. | [G08 and R25](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Counterexamples#crop) |

## What changed in the results

Q04 now refers to the strict cutoff in EditorSession. The earlier
counterexample no longer applies. In Auto without Shift, one tick
above 60 seconds disables precise seeking. The two crop discrepancies
and the 1000-hour round-trip failure still reproduce.

A02 now includes the original C# conversion. R13 tests the two ticks
at the wrap boundary because the former range formatter no longer
exists in the application. The preview code and event offsets changed.
The publication graph covers both values of the history flag.

The new rows count separate properties, which include proposed stronger
claims. The difference in row counts cannot be interpreted as a gain in
the fraction of code proved or a change in bug rate.

## Revision checks

From the linked checkout, compare the pinned snapshots locally.

```powershell
$first = 'aae5b6192b3330b28e2aefbeeeed6b740cac7314'
$second = '0ae7d50c9d7bb71395e9b9f499a04c875840aa90'
git diff --stat $first $second
git log --oneline "$first..$second"
```

The inventory (`inventory.csv`) maps the 87 non-test C# files at the
second revision plus XAML, scripts and project inputs. It records
unverified boundaries as well as directly tested components.

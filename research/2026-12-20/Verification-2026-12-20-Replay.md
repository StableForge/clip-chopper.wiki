# Clip Chopper verification kit

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

[Download the verification kit](https://raw.githubusercontent.com/wiki/valery-kirichenko/clip-chopper/research/2026-12-20/clip-chopper-current-verification.zip) including the interactive matrix, CSV, proof inputs, C# probes, scripts and logs. Extract the archive before opening `coverage.html`. The matrix works locally. Review scripts before running them.

SHA-256 of the public ZIP: `f200b2bf7233ea0cb0e42ddefbeb0dcce3e61ae95a00e245ae02888e4b8d0b65`.

The public edition removes session and tooling details from two Markdown files and refreshes the manifest. All executable inputs, queries, results and logs match the tested kit byte for byte. The full run below refers to that original snapshot. A matching digest checks the download against this page. It does not authenticate the publisher.

After an interrupted run, start in a fresh directory. A leftover scratch folder can trigger the manifest guard. Check for child processes before cleanup.

## TLDR

- [Read the findings](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report#findings) for the second snapshot.
- [Open the evidence](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) for the claim, its scope and method.
- [Replay the study](#replay) with a local, pinned checkout.

Read the [report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) and open [the interactive matrix](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims)
or [its CSV](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims). The [witnesses](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Counterexamples) distinguish
product behavior, controlled C# fixtures and model counterexamples.
See the source inventory (`inventory.csv`), [architecture](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Architecture),
[roadmap](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Roadmap) and [independent review](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Review).

The study pins the snapshot that includes [the size budget](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Budget).
[Revision notes](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Revisions) explain the changes from the first study.

## Replay

Use a **linked worktree** at the exact commit below. Keep this folder at
`artifacts/verification` there. The bundle contains the research files,
without repository history, SDKs or media binaries. No commit, push or
network write to the project is needed.

From the linked worktree root on Windows x64, run the following command.
The first run needs internet access to obtain missing tools, packages and
the project FFmpeg build. Bootstrap places solver tools under
`artifacts/tools`. It never installs a global tool.

```powershell
python3 -B artifacts/verification/verify.py --bootstrap
```

To use the ZIP in another local clone, run these steps in that clone.
Use an unused short path for the linked checkout. Put a copy of the kit
ZIP in the parent directory of the clone. The commands resolve its path
before switching directories.

```powershell
$zip = (Resolve-Path -LiteralPath ../clip-chopper-current-verification.zip).Path
$sha = '0ae7d50c9d7bb71395e9b9f499a04c875840aa90'
git worktree add --detach ../cc-fv-replay $sha
if ($LASTEXITCODE) { throw 'Worktree creation failed' }
Set-Location ../cc-fv-replay
Expand-Archive -LiteralPath $zip -DestinationPath artifacts -ErrorAction Stop
python3 -B artifacts/verification/verify.py --bootstrap
```

With a prepared cache, omit `--bootstrap`. To keep the fresh traces,
add `--keep`. The output goes to a new `artifacts/replay-*` folder.
Without this flag the runner removes its temporary output on exit.
The normal success line is `PASS clean source checkout`.
Review a mismatch before accepting a new baseline. The K19 trace
compares the byte limit violation across CPUs. Each run preserves its
actual measurement in the log. All other trace lines must match.

The full runner compares the kit with `SHA256SUMS` before
and after a run. Keep the reviewed archive as the reference. The list
detects changed files. It does not authenticate the archive itself.
Only the full runner checks the entire kit. Individual scripts cover
their own components.

## Smaller runs

After bootstrap, the following commands work independently.
The query-only run reads the archived formulas. The normal core run
rebuilds the projected methods and derives new formulas.

```powershell
python3 -B artifacts/verification/verify.py --queries-only
python3 -B artifacts/verification/core/run.py
python3 -B artifacts/verification/streams/run.py
python3 -B artifacts/verification/budget/run.py
python3 -B artifacts/verification/protocol/run.py
python3 -B artifacts/verification/setup/run.py
python3 -B artifacts/verification/matrix.py
```

The [core](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Core) runs only generated CPU media fixtures.
The [stream proofs](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Audio) and size budget use Dafny.
The [protocol graphs](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Protocol) use Python and a Git revision guard.
The [setup probe](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Setup) uses stub HTTP, synthetic ZIP data
and temporary folders. It never installs a real application.

The ordinary [project tests](https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/Docs/Clip%20Chopper%20-%20Build%20and%20Test.md#tests)
are separate. The [WinUI rules][ui] require the hidden desktop and one
run at a time. Use an isolated host for the opt-in hardware tests.
The captured summary (`evidence/tests.txt`) lists the skipped cases.

## Pinned environment

| Component | Version used |
| --- | --- |
| Source | `0ae7d50c9d7bb71395e9b9f499a04c875840aa90` |
| OS | Windows 11 x64, build 26300 |
| Python | CPython 3.15.0 x64 with pip |
| SDK and target | .NET SDK 11.0.101, C# 14, .NET 10.0.16 |
| PowerShell | 7.6.11 |
| Media | FFmpeg and ffprobe 9.0.2 shared, software H.264 |
| SMT | [Z3 4.16.0.0][z3], [cvc5 1.4.2][cvc] |
| Dafny | [4.11.0][dfy] with bundled Z3 4.12.1 |

The [project build guide][build] describes the Windows SDK prerequisites.
Use the recorded SDK to match the IL. A different compiler can change
the instruction layout without a change in behavior.
Bootstrap (`bootstrap.py`), the wheel pin (`core/requirements.txt`) and
the Dafny installer (`streams/bootstrap.py`) record the download digests.
The project owns the FFmpeg version and archive digest in
[Directory.Build.props](https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Directory.Build.props).

[build]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/Docs/Clip%20Chopper%20-%20Build%20and%20Test.md#build-from-source
[ui]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Tests/ClipChopper.WinUIApp.UiTests/README.md
[z3]: https://pypi.org/project/z3-solver/4.16.0.0/
[cvc]: https://github.com/cvc5/cvc5/releases/tag/cvc5-1.4.2
[dfy]: https://github.com/dafny-lang/dafny/releases/tag/v4.11.0

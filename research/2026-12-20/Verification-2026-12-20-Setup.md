# FFmpeg setup

[All runs](https://github.com/valery-kirichenko/clip-chopper/wiki/Research) · [2026-12-20](https://github.com/valery-kirichenko/clip-chopper/wiki/Research#2026-12-20) · [Full report](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Report) · [Decisions](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Decisions) · [Claims](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Claims) · [Replay](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay)

Study at [0ae7d50](https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90). Paths to probes, models and logs refer to the [downloadable kit](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Replay).

## TLDR

- [Startup](#startup) selects the first eligible folder.
- [Release selection](#releases) uses in-memory HTTP responses.
- [Installation](#installation) covers partial transfers, cancellation,
  failure, competing paths and successful publication on disk.

Run `python3 -B artifacts/verification/setup/run.py` from the worktree root.
Use the shared Z3 installation in `artifacts/tools/z3`. The recorded run
used Windows x64, Python 3.15.0, Z3 4.16.0.0, SDK 11.0.101 and .NET 10.0.16.
The SDK needs the .NET 10 reference pack. The probe uses no NuGet packages.

run.py (`setup/run.py`) pins the input files by SHA-256 after CRLF normalization.
It copies their original bytes into a fresh directory under this folder.
It builds SetupProbe.csproj (`setup/SetupProbe.csproj`) in Release x64. A clean
rebuild after the controls must reproduce the first result.
The [proofs](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Setup-Proofs) cover models. The matrix (`setup/matrix.csv`) separates
them from the finite checks below. A disconnected run needs no FFmpeg.

## Startup

Policy.cs (`setup/Policy.cs`) calls the original startup code. It compares all
32,768 combinations twice against a ranked set of eligible folders. It
compares the result, probes, engine calls and save attempts on each run.
The bits of a zero-based case number encode the following inputs.

- Bits 0 and 1 select elevation and an isolated root.
- Bits 2 and 3 select bad settings, no saved folder, or a saved folder
  inside or outside that root.
- Bits 4 and 5 select Start, Retry, or Retry with a folder inside or
  outside that root.
- Bit 6 makes the engine throw. Bit 7 makes a save attempt succeed.
- Bits 8 through 11 mark the developer, chosen, user and machine builds
  compatible. A new choice replaces a saved choice.
- Bits 12 through 14 enable local and machine paths and a developer marker.

Every recovery kind occurs. The run saw 6,860 ready states, 6,860 engine
failures and 960 save attempts. An accepted setup call must reach a
canceled downloader. A disabled one must throw before it reaches that
downloader. A separate install below exercises an active downloader.

Boundary.cs (`setup/Boundary.cs`) supplies the result of binding settings and
records save attempts. Platform.cs (`setup/Platform.cs`) supplies system folder
paths and compatibility results. All available paths are absolute and
distinct here. Log.cs (`setup/Log.cs`) records two events per start. F26
compares their order and failure codes with the expected setup outcome.
The settings stub reports no binding exception. The separate R38
probe uses the real logging library for failure metadata.
SamePath (`setup/Policy.cs`) covers one overlap separately.
The startup domain includes calls the normal UI can exclude. For example,
the UI rejects an incompatible choice before retry. The probe also drives
the actual test-mode path selector over eight combinations of elevation
and two optional roots. The process variables affect only the child.

## Releases

Releases.cs (`setup/Releases.cs`) calls the original release reader. It combines
three selectors and three tags with three values for each publication
flag. It crosses every case with six asset lists, five sizes and six
digest strings.
Only 16 of 14,580 cases qualify. A valid row must return the expected
version, size, digest and archive URL. Invalid rows must raise
`InvalidDataException`. StubHttp.cs (`setup/StubHttp.cs`) answers every request
in memory. The test makes no statement about a live release or its origin.

## Installation

Install.cs (`setup/Install.cs`) combines four targets with twelve inputs.
Targets are absent, empty, nonempty or a file. Inputs cover success
and cancellation before work, during a partial transfer or before
publication. The middle case uses one-byte reads. The last report must
show a positive byte count below the length of the archive.
Other cases include HTTP failure, wrong size or digest, and a missing,
duplicate or empty entry. Two more cases cover incompatibility and
a competing file at publication. The two successes
publish exactly the two required data files. The 46 stops preserve prior
or competing files. Neither outcome leaves staging files in these cases.

The C# downloader reads real ZIPs and writes inside its disposable tree.
The probe substitutes two harmless files and a predicate for native DLLs.
The extra entry must stay out of the installation. A successful retry
also forwards the chosen version and destination for a 10,001-byte ZIP.
For the [progress examples](https://github.com/valery-kirichenko/clip-chopper/wiki/Verification-2026-12-20-Setup-Proofs#progress), the probe uses
one-byte reads on invalid archives and 100-byte reads on the valid ZIP.

## Controls

run.py (`setup/run.py`) changes one site at a time in a separate source copy.
It requires exit 19 and the exact label and case. A build failure, a
different violation or a timeout stops replay. The controls invert the
test root rule, swap two folders or permit retry after engine failure.
Others accept drafts, skip the last cancellation guard, omit final
progress, drop the requested version or log the wrong operation. The script prints the failures.

## Scope

The [setup guide][guide] and the
[settings guide](https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Libraries/ClipChopper.Configuration/README.md)
give the contract.
The [source tests][tests] cover loaded settings, compatibility, startup
and interrupted transfers. These probes exclude actual settings binding,
native loading, UI rendering, arbitrary path syntax, delays, concurrent
setup attempts and unmodeled storage faults. A failed cleanup can retain
staged files. Cancellation after the final guard can still permit a move.

[guide]: https://github.com/valery-kirichenko/clip-chopper/blob/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/Docs/Clip%20Chopper%20-%20Setup%20and%20Saving.md#ffmpeg
[tests]: https://github.com/valery-kirichenko/clip-chopper/tree/0ae7d50c9d7bb71395e9b9f499a04c875840aa90/ClipChopper/Tests/ClipChopper.WinUIApp.UiTests/Tests

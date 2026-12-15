# Building from source

Use Windows and PowerShell. Install the [.NET SDK for the target framework](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Directory.Build.props) and the [Windows App Runtime](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Applications/ClipChopper.WinUIApp/Installer/Setup.iss).

1. Clone the [repository](https://github.com/valery-kirichenko/clip-chopper) and open PowerShell at its root.
2. Follow [Build from source](https://github.com/valery-kirichenko/clip-chopper#build-from-source) for the x64 app. The [download script](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Scripts/Get-FFmpeg.ps1) verifies FFmpeg on the first build.
3. Launch the built app and [save a short clip](https://github.com/valery-kirichenko/clip-chopper/wiki/Using-the-app) under a new name.

## Where to look

| Task | Source |
| --- | --- |
| Find the projects | [Solution](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/ClipChopper.sln) |
| Find a package version | [Central package list](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Directory.Packages.props) |
| Run the tests | [Test guide](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Tests/ClipChopper.WinUIApp.UiTests/README.md) |
| Prepare a change | [Pull request template](https://github.com/valery-kirichenko/clip-chopper/blob/master/.github/pull_request_template.md) and [checks](https://github.com/valery-kirichenko/clip-chopper/wiki/Checks-and-releases) |

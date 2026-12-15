# Checks and releases

A passing build does not publish an installer. A maintainer reviews the change and decides when to release it.

```mermaid
flowchart TD
    A["Pull request"] --> B["Windows build and CodeQL"]
    B -->|Failed| C["Fix the change"]
    C --> B
    B -->|Passed| D["Review and merge"]
    D --> E["Checks on master"]
    E -->|Ready for release| F["Build and test the installer"]
    F --> G["Publish the tag and release"]
```

| Stage | What to look for |
| --- | --- |
| Automated checks | [GitHub Actions](https://github.com/valery-kirichenko/clip-chopper/actions) shows the result for each commit. The [CodeQL workflow](https://github.com/valery-kirichenko/clip-chopper/blob/master/.github/workflows/codeql-analysis.yml) defines the build and analysis. |
| Local tests | Run the [Windows suite](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Tests/ClipChopper.WinUIApp.UiTests/README.md) and review any skips. |
| Release | A maintainer tests the [installer](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Applications/ClipChopper.WinUIApp/Installer/Setup.iss) and publishes the download and notes on [Releases](https://github.com/valery-kirichenko/clip-chopper/releases). |

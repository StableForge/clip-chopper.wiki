# Installation and requirements

Use 64-bit Windows 10 version 1809 or later, or Windows 11. You need administrator rights for setup. Run the editor as a regular user.

```mermaid
flowchart TD
    A["Download the WinUI installer"] --> B{"Older copy installed?"}
    B -->|Yes| C["Follow the removal prompt"]
    B -->|No| D["Install Clip Chopper"]
    C --> D
    D --> E{"Set up FFmpeg prompt?"}
    E -->|Yes| F["Add the shared build and select Retry"]
    E -->|No| G["Open a video"]
    F --> G
```

1. On the [latest release](https://github.com/valery-kirichenko/clip-chopper/releases/latest), choose the numbered `ClipChopper-<version>.exe` installer. Skip the older `DesktopApp` download.
2. Run setup. For an upgrade, follow the prompt to remove the old version. Allow setup to install missing runtimes.
3. Start Clip Chopper as a regular user. Choose **Open Folder**, select a video and press Space.

## Do I need FFmpeg?

The [v2.0 installer](https://github.com/valery-kirichenko/clip-chopper/releases/tag/v2.0) includes FFmpeg. No extra setup is needed.

If you see **Set up FFmpeg** in a [development build](https://github.com/valery-kirichenko/clip-chopper/pull/104), follow these steps.

1. Select **Get the latest FFmpeg release**. Choose the Windows x64 shared ZIP. On Gyan's page, look for `full_build-shared`.
2. Extract the ZIP. Copy the contents of `bin` to the folder shown in the app. The player needs the DLLs as well as the tools.
3. Select **Retry**. Leave PATH and any other FFmpeg installation unchanged.

Older and newer builds can use incompatible DLLs. If Retry fails, use the tested version shown in the app.
The link, tested version and folder names come from `ffmpeg.json` next to `ClipChopper.exe`. Retry reads that file again.

[Make a clip](https://github.com/valery-kirichenko/clip-chopper/wiki/Using-the-app) · [Troubleshoot startup](https://github.com/valery-kirichenko/clip-chopper/wiki/Troubleshooting)

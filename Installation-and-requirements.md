# Installation and requirements

Use 64-bit Windows 10 version 1809 or later, or Windows 11. You need administrator rights for setup. Run the editor as a regular user.

```mermaid
flowchart TD
    A["Download the WinUI installer"] --> B{"Older copy installed?"}
    B -->|Yes| C["Follow the removal prompt"]
    B -->|No| D["Install Clip Chopper"]
    C --> D
    D --> E["Open the editor normally"]
```

1. On the [latest release](https://github.com/valery-kirichenko/clip-chopper/releases/latest), choose the numbered `ClipChopper-<version>.exe` installer. Skip the older `DesktopApp` download.
2. Run setup. For an upgrade, follow the prompt to remove the old version. Allow setup to install missing runtimes.
3. Start Clip Chopper and choose **Open Folder**. Select a video and press Space to test playback.

The installer includes FFmpeg. For exact dependencies, see the [release notes](https://github.com/valery-kirichenko/clip-chopper/releases/latest) and [installer script](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Applications/ClipChopper.WinUIApp/Installer/Setup.iss).

[Make a clip](https://github.com/valery-kirichenko/clip-chopper/wiki/Using-the-app) · [Troubleshoot startup](https://github.com/valery-kirichenko/clip-chopper/wiki/Troubleshooting)

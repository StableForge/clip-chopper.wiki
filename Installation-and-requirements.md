# Installation and requirements

Use 64-bit Windows 10 version 1809 or later, or Windows 11. You need administrator rights for setup. Run the editor as a regular user.

```mermaid
flowchart TD
    A["Download the WinUI installer"] --> B{"Older copy installed?"}
    B -->|Yes| C["Follow the removal prompt"]
    B -->|No| D["Install Clip Chopper"]
    C --> D
    D --> E{"Set up FFmpeg prompt?"}
    E -->|Yes| F["Download FFmpeg or choose a folder"]
    E -->|No| G["Open a video"]
    F --> G
```

1. On the [latest release](https://github.com/valery-kirichenko/clip-chopper/releases/latest), choose the numbered `ClipChopper-<version>.exe` installer. Skip the older `DesktopApp` download.
2. Close Clip Chopper and run setup. Review the Microsoft terms. For an upgrade, follow the prompt to remove the old version. Allow setup to install missing runtimes.
3. Start Clip Chopper as a regular user. Choose **Open Folder**, select a video and press Space.

## Do I need FFmpeg?

Yes. The [v2.1.0 installer](https://github.com/valery-kirichenko/clip-chopper/releases/tag/v2.1.0) leaves FFmpeg out.
If Clip Chopper cannot find a compatible build, choose how to install or locate it in **Set up FFmpeg**.

- **Download and install** gets Gyan's latest stable Windows x64 shared build from GitHub by default. You can cancel the download.
- **Choose folder** lets you use the `bin` folder of a shared build you trust.
- **Download manually** opens the releases page. Copy the contents of `bin` from the `full_build-shared` ZIP to the folder shown in the app. Select **Retry**.

**Do I need the exact version shown?** No. **Tested with** tells you which release we tried.
You can use a newer release, including a security update, as long as its x64 tools and shared libraries work with the player.
Changes to library interfaces can require a Clip Chopper update.

The app only downloads FFmpeg on request. Uninstalling Clip Chopper leaves your downloaded build and settings in place.
See [Settings](https://github.com/valery-kirichenko/clip-chopper/wiki/Settings) to change the FFmpeg folder or import your old preferences.

[Make a clip](https://github.com/valery-kirichenko/clip-chopper/wiki/Using-the-app) · [Troubleshoot startup](https://github.com/valery-kirichenko/clip-chopper/wiki/Troubleshooting)

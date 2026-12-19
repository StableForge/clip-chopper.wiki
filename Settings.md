# Settings

Starting with [v2.1.0](https://github.com/valery-kirichenko/clip-chopper/releases/tag/v2.1.0), Clip Chopper saves your preferences and FFmpeg settings in [`settings.json`](#where-are-my-settings).

## What does the editor remember?

| What you do | What happens next |
| --- | --- |
| Choose **Open Folder** and select a folder | The editor opens that folder on the next launch if it still exists. Opening a single clip from the command line leaves this choice alone. |
| Choose a field and direction under **Sort** | The file list keeps that order after a restart. |
| Choose a file type under **Advanced Save > Output** | Save suggests that type for each clip. **Same as source** follows the current clip. |
| Choose another type in the Save dialog | Only that clip uses your choice. |

The Video and Audio pages do not change the saved clip yet. See [Using the app](https://github.com/valery-kirichenko/clip-chopper/wiki/Using-the-app) for trimming and cropping.

## Where are my settings?

Paste `%LOCALAPPDATA%\ClipChopper` into File Explorer. The app creates `settings.json` on your first change.
If you upgrade from v1.5 or v2.0, you can import your last folder and sort order. Close the app and follow the [one-time import instructions](https://github.com/valery-kirichenko/clip-chopper/blob/v2.1.0/README.md#import-settings-from-v15-or-v20).
The optional script needs PowerShell 7.4 or later. [Download the v2.1.0 source ZIP](https://github.com/valery-kirichenko/clip-chopper/archive/refs/tags/v2.1.0.zip) and extract it first.
Run the command from the extracted folder that contains `README.md`. The script reads build settings from the source tree.
It keeps choices you already saved and leaves the registry unchanged.

## When do I edit the file?

For normal use, change your preferences in the editor. **Choose folder** in FFmpeg setup remembers a working build.
To request a specific download, close the app and set [DownloadVersion](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Libraries/ClipChopper.Configuration/README.md#change-a-setting).
This setting only affects downloads. You can keep using any compatible installation.

Restart the app or select **Retry** in [FFmpeg setup](https://github.com/valery-kirichenko/clip-chopper/wiki/Installation-and-requirements#do-i-need-ffmpeg).
When you run as administrator, the player ignores custom FFmpeg settings and skips the user folder.

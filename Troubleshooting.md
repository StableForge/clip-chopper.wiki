# Troubleshooting

| Symptom | First action |
| --- | --- |
| The app does not start | Run the [installer](https://github.com/valery-kirichenko/clip-chopper/wiki/Installation-and-requirements) and allow it to install the required runtimes. |
| Setup cannot read the settings | Check the JSON in [settings.json](https://github.com/valery-kirichenko/clip-chopper/wiki/Settings) and select **Retry**. |
| Explorer ignores a drop | [Run the editor without administrator rights](https://github.com/valery-kirichenko/clip-chopper/wiki/Known-limitations-and-FAQ). |
| The folder looks empty | Use **Refresh**. Check the [file types the player accepts](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Libraries/ClipChopper.Domain/VideoExtension.cs). |
| An encoder is unavailable | Open **Advanced Save > Video**. Choose a CPU encoder or select **Re-check encoders** after a driver change. |
| Only Crop fails | A cropped trim needs NVIDIA H.264 and OpenCL. For a cropped MP4 alone, select **Re-encode** and clear **Write the compressed file separately** under **Output**. BT.2020 conversion still needs OpenCL. |
| Save fails | Try the original file type with **Keep as is** and Crop off. If only compression failed, the finished trim is still in the output folder. |

## FFmpeg setup

- **No download button.** Start Clip Chopper as a regular user. Administrator launches use the machine folder and ignore user settings.
- **Download failed.** Check your connection. If GitHub is unavailable or the latest build is incompatible, [choose a compatible local build](https://github.com/valery-kirichenko/clip-chopper/wiki/Installation-and-requirements#do-i-need-ffmpeg).
- **Download timed out.** The [timeout](https://github.com/valery-kirichenko/clip-chopper/blob/v2.1.0/ClipChopper/Libraries/ClipChopper.Configuration/AppConstants.cs#L18) applies to each read of the FFmpeg archive. A slow transfer can continue as long as data keeps arriving.
- **Folder in use.** Setup leaves existing files alone. Choose the `bin` folder of another trusted shared build or set an empty [download folder](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Libraries/ClipChopper.Configuration/README.md).
- **Retry is unavailable after a load error.** Close the app. Check the shared build at the path shown. If you selected that folder, clear `ExistingFolder` in [settings](https://github.com/valery-kirichenko/clip-chopper/wiki/Settings). Restart the app.

## Report a problem

If the error dialog offers **View Log**, copy the relevant lines. Remove private paths and file names.
Include the app version, Windows version, video format and the shortest steps that reproduce the problem in a [bug report](https://github.com/valery-kirichenko/clip-chopper/issues/new?template=bug_report.md).

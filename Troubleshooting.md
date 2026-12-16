# Troubleshooting

| Symptom | First action |
| --- | --- |
| The app does not start | Run the [installer](https://github.com/valery-kirichenko/clip-chopper/wiki/Installation-and-requirements) and allow it to install the required runtimes. |
| Setup cannot read the settings in a v2.1 development build | Check the JSON in [settings.json](https://github.com/valery-kirichenko/clip-chopper/wiki/Settings) and select **Retry**. |
| Explorer ignores a drop | [Run the editor without administrator rights](https://github.com/valery-kirichenko/clip-chopper/wiki/Known-limitations-and-FAQ). |
| The folder looks empty | Use **Refresh**. Check the [file types the player accepts](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Applications/ClipChopper.WinUIApp/MainWindow.xaml.cs). |
| Save fails | Try a new file name, the original file type and Crop off. |
| Only Crop fails | Draw a rectangle on the video. Check that the GPU and driver support [NVIDIA NVENC for H.264](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Applications/ClipChopper.WinUIApp/MainWindow.xaml.cs). |

## Report a problem

If the error dialog offers **View Log**, copy the relevant lines. Remove private paths and file names.
Include the app version, Windows version, video format and the shortest steps that reproduce the problem in a [bug report](https://github.com/valery-kirichenko/clip-chopper/issues/new?template=bug_report.md).

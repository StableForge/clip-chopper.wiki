# Known limitations and FAQ

## Why does dragging a file from Explorer do nothing?

If Clip Chopper runs as administrator and Explorer runs with normal rights, Windows can block the drop.
[User Interface Privilege Isolation (UIPI)](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-changewindowmessagefilterex#remarks) restricts messages from a process with lower privileges.

Close the editor and start it normally. You can also use **Open Folder** inside the app.
In [v2.0](https://github.com/valery-kirichenko/clip-chopper/releases/tag/v2.0), elevated file pickers have a [known problem](https://github.com/valery-kirichenko/clip-chopper/issues/60). For that version, restart without administrator rights first.

## Why does the clip start a little early?

A fast trim copies the original streams. The nearest usable [seek point](https://ffmpeg.org/ffmpeg.html#Main-options) can come before the mark.
Check the first seconds of the saved clip.

## Does the audio selector change the saved tracks?

The selector changes playback. A standard trim keeps the audio tracks from the file.
See the [stream selection in Save](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Applications/ClipChopper.WinUIApp/MainWindow.xaml.cs).

## Does every file type accept every codec?

No. A standard trim copies the original streams. For example, WebM cannot store H.264 video.
In v2.1, **Advanced Save > Output** remembers the file type across clips. Select **Same as source** to reset it.
See [Troubleshooting](https://github.com/valery-kirichenko/clip-chopper/wiki/Troubleshooting).

# Known limitations and FAQ

## Why does dragging a file from Explorer do nothing?

If Clip Chopper runs as administrator and Explorer runs with normal rights, Windows can block the drop.
[User Interface Privilege Isolation (UIPI)](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-changewindowmessagefilterex#remarks) restricts messages from a process with lower privileges.

Close the editor and start it normally. You can also use **Open Folder** inside the app.
In [v2.0](https://github.com/valery-kirichenko/clip-chopper/releases/tag/v2.0), elevated file pickers have a [known problem](https://github.com/valery-kirichenko/clip-chopper/issues/60). For that version, restart without administrator rights first.

## Why does the clip start a little early?

A fast trim copies the original streams. The nearest usable [seek point](https://ffmpeg.org/ffmpeg.html#Main-options) can come before the mark.
Check the first seconds of the saved clip. For a precise start, make the MP4 from the original marks.

## Does the audio selector change the saved tracks?

The player selector changes playback only. A trim keeps the original audio tracks.
From v2.2, **Advanced Save > Audio** controls the MP4. The default mix includes the microphone.
If you choose **Keep only selected tracks** and select none, the MP4 has no sound.

## Does every file type accept every codec?

No. A standard trim copies the original streams. For example, WebM cannot store H.264 video.
From v2.1, **Advanced Save > Output** remembers the file type across clips. Select **Same as source** to reset it.
See [Troubleshooting](https://github.com/valery-kirichenko/clip-chopper/wiki/Troubleshooting).

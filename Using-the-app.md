# Using the app

Choose **Open Folder**, then select a video. Press Space to play. Press it again to pause where you want the clip to start.

![The editor shows the marked range between two and seven seconds on the timeline](https://github.com/user-attachments/assets/814b4774-4382-4fc5-95a7-e0a9e1adec76)

## Save a clip

1. Find the marker buttons next to **Crop**. Select the left marker to set the start.
2. Move to the end of the clip and select the right marker. Check the highlighted range on the timeline.
3. To keep only part of the picture, turn on **Crop** and drag a rectangle over the area to keep.
4. Press **Ctrl+S** and choose a new file name. Open the saved file to check the cut.

```mermaid
flowchart TD
    A["Mark the range"] --> B{"Crop the picture?"}
    B -->|No| C["Leave Crop off"]
    B -->|Yes| D["Draw a rectangle"]
    C --> E["Press Ctrl+S"]
    D --> E
    E --> F["Choose a new file name"]
```

Keep Crop off for a quick trim at the original quality. Cropping changes the picture and requires a video encoder.

Use **Advanced Save > Output** to [remember a file type](https://github.com/valery-kirichenko/clip-chopper/wiki/Settings).
In v2.1, the Video and Audio pages do not change the saved clip.

[Player controls](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Applications/ClipChopper.WinUIApp/MainWindow.xaml) · [Save behavior](https://github.com/valery-kirichenko/clip-chopper/blob/master/ClipChopper/Applications/ClipChopper.WinUIApp/MainWindow.xaml.cs) · [Cut points and audio](https://github.com/valery-kirichenko/clip-chopper/wiki/Known-limitations-and-FAQ)

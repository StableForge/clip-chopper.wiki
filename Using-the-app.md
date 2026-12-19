# Using the app

Choose **Open Folder**, then select a video. Press Space to play. Press it again to pause where you want the clip to start.

![The editor shows the marked range between two and seven seconds on the timeline](https://github.com/user-attachments/assets/814b4774-4382-4fc5-95a7-e0a9e1adec76)

## Save a clip in v2.2

[Watch the 25-second demo](https://github.com/user-attachments/assets/297adc14-78ff-47ee-bd9b-6ac96bed948f) · [Watch individual features](https://github.com/valery-kirichenko/clip-chopper/issues/24)

1. Press **I** to set the start and **O** to set the end. Check the highlighted range on the timeline.
2. For exact times, select the clock. In the End field, enter `+45` for a 45-second clip.
3. To keep only part of the picture, turn on **Crop** and drag a rectangle over the area to keep.
4. Press **Ctrl+S** to save without a dialog. By default, you get a trim and a compressed MP4 beside the recording.

To choose a name or folder for one clip, use **Save as** from the menu next to **Save** instead of pressing **Ctrl+S**.
In v2.1, **Ctrl+S** opens the file dialog.

```mermaid
flowchart TD
    A["Mark the range"] --> B{"Which files do you want?"}
    B -->|Trim only| C["Video → Keep as is"]
    B -->|Trim and MP4| D["Video → Re-encode, Output → separate file on"]
    B -->|MP4 only| E["Video → Re-encode, Output → separate file off"]
    C --> F["Save"]
    D --> F
    E --> F
```

## Choose what to share

Open **Advanced Save** from the menu next to **Save**.

- **Video** shows which encoders work. If NVIDIA HEVC is unavailable, choose a CPU encoder. For a fast trim alone, select **Keep as is** and turn off **Crop**.
- **Audio** controls the MP4. By default, it includes all tracks, including microphone audio. To keep only game audio, choose **Keep only selected tracks** and select the game track for each new file.
- **Output** sets the folder, file names and **Write the compressed file separately**. Clear that box to get only the MP4 with **Re-encode**.
- **Preview** shows the names and estimated sizes before you save.

Listen to the MP4 before sharing it. Send the video itself. The save history file can contain local paths.

## Follow an export

The status bar estimates the time left in the current step. Progress starts over for the MP4.
**Cancel** stops the export and keeps any finished trim.
If you close the editor, the export continues while you choose **Finish and close**, **Cancel and close** or **Stay**.
After **Finish and close**, select **Stay open** to continue editing after the save.

[Saving guide](https://github.com/valery-kirichenko/clip-chopper/blob/v2.2.0/Docs/Clip%20Chopper%20-%20Setup%20and%20Saving.md#saving) · [Cut points and audio](https://github.com/valery-kirichenko/clip-chopper/wiki/Known-limitations-and-FAQ)

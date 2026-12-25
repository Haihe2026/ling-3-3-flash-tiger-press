# Tiger Press

![An ink blade pulls orange down the paper and lays indigo stripes on its return. A tiger opens its eyes to follow a blue butterfly.](preview.gif)

[8-second silent film](demo.mp4) · [Teal proof](before.png) · [Sleeping tiger](example.png) · [Final print](after.png) · [中文](README.zh-CN.md)

Watch the tiny crosses in the margins. All four should read as one mark each. If the indigo screen slips, the whiskers give it away.

## Pull a print

Download the ZIP, unzip it and open **index.html** in a modern browser. Press **Play**. The page works offline. The MP4 is a fixed 24 fps rendering for slower devices.

1. Choose **Awake**, then **Art print** to keep a clean 820 × 896 crop.
2. Press **Offset ink** for a deliberately misaligned print. Inspect the nose and one of the bottom crosses. **Frame PNG** includes the margins and workbench at 1440 × 1080.
3. Export a **Six-frame sheet**, press **Align** and export another. Both 1620 × 936 sheets show the same instants. Find the first panel where the pictures differ. Ignore the header for that test.

The slider moves only the dark plate, in pixels of the original canvas. The animated butterfly belongs to the scene and stays over the paper even when the nose moves. The squeegee is a stylized reveal of pre-drawn layers.

## Bring two pictures to the studio

Load [the proof](before.png) and [the finished print](after.png) in [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=tiger_press&utm_campaign=before-after-studio&utm_content=before-after-studio). Choose **Side by side**, then fit both images. Or export a shifted frame and an aligned frame at the same instant to show a registration fix. Teruns handles the comparison. The drawing and separations live in this offline sketch.

[More motion examples and exercises](https://github.com/Haihe2026/awesome-ai-motion-examples)

## The visual coding challenge

[Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) accepts text, images and video. Use the [shot prompts and answer key](prompts.md) to compare the timing in the movie with the evidence on the proof sheet, then ask for a small Canvas change. The six pictures bound a time interval. They cannot identify the exact first changed video frame.

This is an independent hand-coded reference. No model generated the art, movie or code at runtime. Ling was not run or benchmarked. The repository contains no model files or cloud client. The [MIT license](LICENSE) covers this original study.

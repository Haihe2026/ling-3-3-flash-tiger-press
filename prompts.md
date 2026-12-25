# Find the slipped screen · 找到错开的色版

Use your own two exports from **Six-frame sheet**, the supplied **demo.mp4** and the source **index.html**. These prompts are optional exercises for an environment you have permission to use. The offline page sends nothing. [Official input formats and setup](https://huggingface.co/inclusionAI/Ling-3.3-flash)

### 1 · Read the action before reading code

Watch the clip with no source code. Give the direction and visible result of each ink pass, then describe the tiger's gaze and the butterfly's destination. Separate what the blade reveals from what moves freely. Cite one time for each observation. Mark any interval you could not see.

### 2 · Compare the evidence

Compare only the six pictures on each sheet, ignoring the header. Which frame label first shows different registration? Identify a detail on the paper margin and a separate feature inside the portrait. Give the latest matching sample and earliest differing sample. Explain why the six pictures alone cannot recover the onset to a single frame. Never infer missing motion from a filename.

### 3 · Make a small, testable edit

Read the Canvas sketch. Add a key to toggle between a chosen indigo offset and zero at the current frame. Keep the current time fixed, allow the original slider to work, and ignore keystrokes while a control has focus. The registration marks must follow the dark layer. Preserve butterfly coordinates. Show a minimal diff and a test comparing pre-ink and post-ink frames. Do not add dependencies, networking or uploaded images.

### 中文练习

先看成片，不读代码。按时间写出两次刮板运动的方向、留下的图案、虎眼视线和蝴蝶落点。区分刮板揭开的色层与独立运动的物体。再对比两张分镜的六格画面，遮住标题栏。从纸边和面部各找一处证据，写明最后一致和最早不一致的采样帧。解释为何仅凭分镜无法精确到错版的第一帧。

最后读代码，为当前帧增加一个快捷键，在选定偏移和零偏移间切换。保留滑块，控件获得焦点时不抢按键。定位标记随深色版移动，蝴蝶位置保持不变。只给最小改动和可验证步骤。

### Check your answer

| Sample | Check |
| --- | --- |
| F000 | The teal proof has no indigo ink. |
| F039 | Orange travels downward. The lower area is still the proof. |
| F072 | The orange layer is complete. Both sheets still match. |
| F103 | The return stroke has exposed the lower crosses and whiskers. Compare their horizontal positions. |
| F132 | The tiger is fully striped with its eyes shut. |
| F191 | The eyes have opened and the butterfly has settled on the nose in the aligned print. |

With **Offset ink**, the dark plate shifts 29 source pixels right. **Align** returns it to zero. The first visible discrepancy in the six samples is F103. Use the slider and individual frame exports to narrow the interval after F072. The supplied film shows the aligned run only.

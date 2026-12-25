# 虎印

![橙色刮板向下铺出虎脸，反向印上深色条纹。老虎睁眼，看着蓝蝶落上鼻尖。](preview.gif)

[8 秒无声影片](demo.mp4) · [青色底稿](before.png) · [闭眼套色稿](example.png) · [蝴蝶落鼻](after.png) · [English](README.md)

先看纸边四个十字。套色准确时，每处只看到一个定位标记。让深色版错开一点，再看胡须和鼻尖。

## 自己拉一次版

下载仓库 ZIP，解压后在现代浏览器打开 **index.html**，按 Play。页面可离线运行。较慢的设备可用每秒 24 帧的 MP4 看完整动作。

1. 按 **Awake** 跳到结尾，再按 **Art print** 保存 820 × 896 的净画面。
2. 按 **Offset ink** 故意错开深色版，检查鼻尖和下方十字。按 **Frame PNG** 保存含纸边、工具和定位标的 1440 × 1080 图。
3. 按 **Six-frame sheet** 导出一张 1620 × 936 的六格分镜。再按 **Align**，另存一张。两张的时间点相同。先遮住标题栏，找出哪一格最早出现差异。

滑块按原画布像素移动深色版。蝴蝶属于场景，错版时它与鼻尖会分离。刮板用来揭示预先绘制的色层，画面是艺术化的印刷演示。

## 做一张双图对照

在 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=tiger_press&utm_campaign=before-after-studio&utm_content=before-after-studio) 换入[青色底稿](before.png)和[完成稿](after.png)，选择 Side by side 并调整为完整显示。也可导入同一帧错版与校准后的两张图，展示套色修正。工作室负责双图对照，版画绘制和偏移操作在离线页面完成。

[继续试做其他动效](https://github.com/Haihe2026/awesome-ai-motion-examples)

## 看视频、读分镜、改代码

[Ling-3.3-flash 模型卡](https://huggingface.co/inclusionAI/Ling-3.3-flash)说明支持文字、图像和视频输入。按[提示词与检查表](prompts.md)核对视频和分镜，再要求修改一处 Canvas 逻辑。六格只能确定变化出现的时间区间，不能精确指出首次变化的视频帧。

本片和版画来自原创代码，未运行或评测 Ling。仓库不含模型文件和云端客户端。原创作品按 [MIT](LICENSE) 授权。

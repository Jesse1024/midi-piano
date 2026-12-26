# MIDI 钢琴

打开：<https://jesse1024.github.io/midi-piano/>

仓库：<https://github.com/Jesse1024/midi-piano>

本地网页钢琴：接 MIDI 键盘，或用电脑键盘、鼠标弹。带简谱跟弹、练琴、录音卷帘、乐理识别和即兴续写。

用 Chrome 或 Edge 打开上面的网址，或打开本地的 `index.html`。`midi-piano-samples` 文件夹要和页面放在一起。

手机上点「手机弹奏」后，横屏显示两个八度，竖屏显示一个八度。键会按手指宽度从左到右排开，可用「低八度」「高八度」移动音域。

## 能做什么

- 连接 MIDI 键盘，虚拟琴键同步亮起；没接设备时，白键用 `A S D F G H J K L ; '`，黑键用 `W E T Y U O P`
- 音色可选原采样钢琴，以及 Salamander、Iowa Steinway、FluidR3 的钢琴和其他乐器
- 钢琴谱：内置入门曲，可示范、跟弹；也能放入图片谱，或粘贴简谱
- 练琴教练、MIDI 录音本（卷帘和简谱）、和弦与调性识别、按录音动机做本地续写

琴键范围是 F2 到 C5，共 32 键。

## 文件

| 路径 | 作用 |
| --- | --- |
| `index.html` | 页面本体，含界面、合成和默认采样 |
| `midi-piano-samples/` | 额外采样音色。页面按需加载 `bank-*.js` |
| `scores/winter_lamp_score.txt` | 一份可粘贴进钢琴谱的简谱：《冬夜灯》 |

## 采样致谢

- Salamander Grand Piano V3（Yamaha C5），Alexander Holm，CC BY 3.0
- University of Iowa Musical Instrument Samples，Steinway piano
- FluidR3_GM，Frank Wen；音色渲染来自 midi-js-soundfonts

各音色的来源和许可写在 `midi-piano-samples/manifest.json`。

# 萤火虫电台 · Firefly FM

**全城睡着后，谁还会给电台打电话？**

![小熊猫对着黄铜话筒呼叫，月亮下飞来一个发光的小听众。](preview.gif)

[12 秒有声短片](demo.mp4) · [English](README.md) · [录音与分镜提示词](prompts.md)

## 接一次夜班

下载并解压[源码 ZIP](https://github.com/Haihe2026/pocket-avatar-firefly-fm/archive/refs/heads/main.zip)，在支持 Canvas 和 Web Audio 的浏览器中打开 **index.html**。按 **Play**。低声呼叫的是小熊猫，清脆的哨音来自萤火虫。小听众回答时，留心调音台上那排灯。

1. 先用手机录一句“小灯，你在吗？”停几秒，再轻声说“找到你了”。只用自己有权使用的录音。
2. 点 **Use my audio** 选择 WAV 或 MP3，再按 **Play**。网页在本地读取录音，无需账号、麦克风权限或上传。
3. 拖动进度条检查停顿。嘴巴会合上，电平灯熄灭。点 **Mute** 单看动作，**Replay** 重播当前版本，**Original calls** 清除替换的录音并还原双声对话。

音频需能被浏览器解码，最大 8 MB。镜头固定 12 秒，短录音结束后留白，长录音只播前 12 秒。换入文件后，背景杂音也会触发开口。侧耳听和萤火虫的飞行仍按原分镜发生。

## 声音怎样变成表情

原片是一段用合成音表演的虚构对话。小熊猫的每个音都配有独立的强弱变化和嘴形，萤火虫的回应只带动自身的光。换入录音会替换全部声音。网页按短时间窗测量音量和波形变化速度，平滑后控制开合与宽窄。它不识别台词，不能保证逐字对嘴。

点 **Before** 和 **After** 分别跳到 0 秒和 11.8 秒，各点一次 **Save frame · PNG**。也可以直接下载[等待](before.png)与[找到你了](after.png)。在 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=firefly_fm&utm_campaign=before-after-studio) 中选入双帧，选 **Side by side**，展开 **Adjust individual images** 让两张图完整入框，导出 PNG。在线工具只比较静帧。本地网页可试听和保存静帧，附带的 MP4 只包含原版声音。

## 灵感来源

Steve Darlow 在 [Pocket Avatar 模型卡](https://huggingface.co/darlow/pocket-avatar)中介绍了用于浏览器面部动画的小型网络。上游项目需要支持 16 位浮点的 WebGPU 设备，另见[源码](https://github.com/kerpopule/pocket-avatar)、[首次发布](https://github.com/kerpopule/pocket-avatar/releases/tag/v1.0.1)、[选声更新](https://github.com/kerpopule/pocket-avatar/releases/tag/v1.3.0)和[作者演示](https://darlow.me/avatar)。仅使用已获得本人同意的脸和声音。

《萤火虫电台》是 Teruns 独立绘制的听说练习，完全在本地 HTML 运行。没有调用上游模型，没有引入上游素材、代码或权重，也不处理照片或克隆声音。

[更多动态练习](https://github.com/Haihe2026/awesome-ai-motion-examples) · 原创绘画、代码、合成音效及影片采用 [MIT 许可](LICENSE)。

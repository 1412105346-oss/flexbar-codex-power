# Codex Power · 模型与推理强度

在 Flexbar 上查看最近活跃的 Codex 桌面主聊天使用的模型、推理档位和快速模式。**滑杆只显示状态。请在桌面端切换档位。**

[获取 v2.2.5](https://github.com/1412105346-oss/flexbar-codex-power/releases/download/v2.2.5/local.codex.power.flexplugin) · [FlexGate 插件页](https://flexgate.enilinx.com/home/plugin/detail/e116eec3938a4cfaa1c5c4ea97419a35) · [七键面板完整包](https://github.com/1412105346-oss/flexbar-codex-power/raw/main/GPT-Panel-Mac.zip)

![持续模式中的粒子绕行、快速模式闪电、普通档位与 Ultra 的切换](animation.gif)

## 看懂滑杆

| 档位或图标 | 小屏上的效果 |
| --- | --- |
| 持续 | 深紫色轨道中，42 颗粒子沿椭圆环绕中心，近处向左、远处向右。白色滑块内显示紫色 ∞。 |
| Ultra | 亮紫色文字、蓝紫渐变和向左流动的星点。白色滑块有蓝色描边。 |
| 低、中、高、极高、Max | 蓝色填充段有向左流动的微光。灰色段保留静止刻度。 |
| 闪电 | 快速模式已开启。持续模式下，粒子环绕速度也会加快。 |

v2.2.5 调整了闪电与模型名的间距。闪电出现或消失时，图标和文字一起居中，滑轨位置固定。预览由插件用示例数据绘制。可用档位取决于桌面端和所选模型。

## 安装或升级

1. 在 Mac 上连接 Flexbar，打开 FlexDesigner。先用「文件 → 另存为」备份现有布局。
2. 在 FlexGate 获取 Codex Power，或在插件管理中导入下载的 `local.codex.power.flexplugin`。**已有按键可直接更新**，原来的宽度和位置会保留。
3. 首次使用时，在按键库搜索「推理强度滑杆」，拖入目标页，建议宽度 660 至 740。保存并上传到 Flexbar，保持 FlexDesigner 运行。
4. 在 ChatGPT 桌面端的 Codex 对话中选择档位。待本机写入设置后，小屏会自动刷新。切换到「持续」即可查看环绕效果。轻触滑块或 ∞ 不会更改设置。

## 排查显示问题

- **只看到静态图标**　编辑器可能只显示占位图。请在设备上查看，确认插件版本为 2.2.5，再退出并重新进入该页。
- **没有显示或还停在旧档位**　确认桌面端已有本地聊天记录。必要时，在目标对话发送一条消息，等记录更新。多任务并行时，最近活跃的主聊天可能和当前窗口不同。
- **模型名不完整**　加宽按键。空间不足时会缩短模型名，过窄时隐藏滑轨。

插件适用于 macOS 12 及以上、FlexDesigner 2.0.1 及以上。它在本机只读查询 Codex 状态库、模型缓存和聊天记录里的设置事件，无需 API 密钥，不上传聊天内容。

## 七键面板

![七键面板示例，第三个按键为新版持续模式](device.png)

[安装和七键教程](GPT-Panel.txt) · [FlexGate 页面](https://flexgate.enilinx.com/home/page/detail/4c00b79eacf64d02b69d0361f56cf3d5)

新用户解压完整包，在 FlexDesigner 中先安装四个插件，再用「文件 → 导入页面」选择 GPT-Panel.flexpage，保存并上传。整套功能需要 macOS 14.2 或以上，以及支持语音聊天和 Codex 本地任务记录的 ChatGPT 桌面版。仅下载页面时，需要另外安装插件。

- [剩余额度](https://github.com/1412105346-oss/flexbar-codex-quota)显示剩余比例和重置倒计时。
- [工作状态](https://github.com/1412105346-oss/flexbar-codex-activity)显示任务进度，轻点可切换对话。
- [语音助手](https://github.com/1412105346-oss/flexbar-codex-voice)支持连续语音，也负责同页默认听写和发送键的跨窗口操作。

打开完整包中的「GPT控制面板.html」可离线体验示例动画。预览不会启用麦克风或发送消息。

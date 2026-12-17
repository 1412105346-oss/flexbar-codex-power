# Codex Power · 模型与推理强度

在 Flexbar 上查看最近活跃的 Codex 桌面主聊天的推理档位。插件只显示状态，轻触滑杆或 ∞ 不会更改档位。

![普通、Ultra 和持续的插件动画示例](animation.gif)

## 2.2.4 的显示效果

模型、档位和滑杆始终排在同一行。切换极高、Max、Ultra 和持续时滑块平滑移动，快速连续切档会从当前位置接续。

- 低、中、高、极高和 Max 在蓝色填充段显示动态粒子，灰色未填充段保留静止刻度，开启快速模式时显示闪电。
- **Ultra** 使用亮紫色档位文字和蓝紫渐变，白色滑块带蓝边。右侧不再单独显示 ∞ 圆标。
- **持续** 使用浅紫色档位文字和深紫色星点拖尾，白色滑块内显示 ∞。

各档位的粒子从右向左移动，拖尾朝右。动图由插件使用示例数据绘制。两种高档位使用不同的粒子密度，普通档位采用更稀疏的蓝白微光。

## 安装与使用

[下载安装包](https://github.com/1412105346-oss/flexbar-codex-power/releases/latest/download/local.codex.power.flexplugin)。在 Mac 上打开 FlexDesigner，从按键库导入下载的 .flexplugin 文件。

已有按键可原位升级。首次安装请搜索「推理强度滑杆」，拖到目标页面，建议宽度 660 至 740。宽度不足时会缩短模型名或隐藏滑轨。也可以配合 Codex Quota 导入整页。

插件只读查询本机 Codex 状态库中的模型和推理档位，读取模型缓存来定位刻度，并从对应的本机聊天记录读取最近一次设置事件，获取档位和快速模式。无需 API 密钥，插件不上传聊天内容。它选择最近活跃、未归档的桌面主聊天。切换窗口或修改档位后，发送一条消息，等桌面端写入记录再看。多聊天并行时可能与前台窗口不同。空白时检查桌面端是否已有聊天记录。

保存配置并上传到 Flexbar，保持 FlexDesigner 运行。编辑器预览可能只显示静态图标。

## GPT 控制面板 · 七键完整版

[下载 Mac 完整包](https://github.com/1412105346-oss/flexbar-codex-power/raw/main/GPT-Panel-Mac.zip) · [安装和七键教程](GPT-Panel.txt) · [FlexGate 页面](https://flexgate.enilinx.com/home/page/detail/4c00b79eacf64d02b69d0361f56cf3d5)

![GPT 七键面板，数值为示例](device.png)

解压后先在 FlexDesigner 中安装四个 .flexplugin，再通过「文件 → 导入页面」导入 GPT-Panel.flexpage，保存并上传。整套功能需要 macOS 14.2 或更新版本与支持语音的 Codex 桌面界面。原有五键用户请先另存布局。

- [额度](https://github.com/1412105346-oss/flexbar-codex-quota)与本仓库的模型档位按键用于查看本机状态。
- [GPT 工作状态 1.2.0](https://github.com/1412105346-oss/flexbar-codex-activity)支持轻点置前并循环切换最多五个对话。自动轮播仅刷新小屏。
- [GPT 语音助手 1.2.0](https://github.com/1412105346-oss/flexbar-codex-voice)支持连续语音，也负责同页默认麦克风和发送键的跨窗口操作。
- 已有七键面板时，更新以上两个插件即可。请先在空白文本窗口测试权限和默认快捷键。详见[完整说明](GPT-Panel.txt)。

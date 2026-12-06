# Codex Power · 模型与推理强度

抬眼查看最近活跃的 Codex 桌面聊天使用的模型和推理档位。蓝色滑杆只显示状态。

![插件绘制示例](preview.png)

上图由插件绘制，显示内容仅作示例。

## 安装与使用

[下载安装包](https://github.com/1412105346-oss/flexbar-codex-power/releases/latest/download/local.codex.power.flexplugin)。在 Mac 上打开 FlexDesigner，从按键库导入下载的 .flexplugin 文件。

搜索「蓝色滑杆」，拖到 Codex 页面，建议宽度 740。也可以配合 Codex Quota 导入整页。

插件只读查询本机 Codex 状态库中的模型和推理档位，并读取模型缓存来定位刻度。它选择最近活跃、未归档的桌面主聊天。切换窗口或修改档位后，发送一条消息，等桌面端写入记录再看。多聊天并行时可能与前台窗口不同。空白时检查桌面端是否已有聊天记录。

保存配置并上传到 Flexbar，保持 FlexDesigner 运行。编辑器预览可能只显示静态图标。

## 组合为 Codex 面板

![按实际布局绘制的运行示例，额度和模型为示例值](device.png)

先装 [Codex Power](https://github.com/1412105346-oss/flexbar-codex-power/releases/latest) 和 [Codex Quota](https://github.com/1412105346-oss/flexbar-codex-quota/releases/latest)。在 FlexDesigner 中进入目标位置，用「文件 → 导入页面」选择 Codex.flexpage，检查打开应用、语音和发送键是否符合自己的快捷键，再保存并上传。按住说话需要本机语音输入支持，发送前请检查输入焦点。只想看状态也可以单独拖入按键。

适用于 macOS 12 及以上和 FlexDesigner 2.0.1 及以上。社区作品。

[在 FlexGate 下载配套 Codex 页面](https://flexgate.enilinx.com/home/page/detail/4c00b79eacf64d02b69d0361f56cf3d5)
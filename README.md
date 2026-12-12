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

## 组合为 Codex 面板

![搭配 Codex Quota 的普通档布局示例，数值仅供演示](device.png)

先装 [Codex Power](https://github.com/1412105346-oss/flexbar-codex-power/releases/latest) 和 [Codex Quota](https://github.com/1412105346-oss/flexbar-codex-quota/releases/latest)。在 FlexDesigner 中进入目标位置，用「文件 → 导入页面」选择 Codex.flexpage，检查打开应用、语音和发送键是否符合自己的快捷键，再保存并上传。按住说话需要本机语音输入支持，发送前请检查输入焦点。只想看状态也可以单独拖入按键。

适用于 macOS 12 及以上和 FlexDesigner 2.0.1 及以上。社区作品。

[在 FlexGate 下载配套 Codex 页面](https://flexgate.enilinx.com/home/page/detail/4c00b79eacf64d02b69d0361f56cf3d5)
# Asoul 录播工作台

Windows 10 / 11 · 64 位 · 通用版

**[下载 5.0.18 安装程序（约 284 MiB）](https://github.com/Wuhuaroubot/asoul-studio-downloads/releases/download/v5.0.18/AsoulStudio-5.0.18-Windows-x64-Setup.exe)**　[查看本版公告](https://github.com/Wuhuaroubot/asoul-studio-downloads/releases/tag/v5.0.18)　[所有版本](https://github.com/Wuhuaroubot/asoul-studio-downloads/releases)

**新装、升级、回退都用这一个 EXE。** 可从 5.0.12、5.0.13、5.0.14、5.0.16 或 5.0.17 通用版原位升级。

5.0.18 支持本机语音识别，字幕逐句放进时间线。可导入 TTF 或 OTF 字体，直接在预览画面拖动素材或拖四角缩放。录制中编码、分辨率变化时，可核对原卷后分段归档。

安装程序尚未使用 Windows 发布者证书签名，系统可能显示“未知发布者”。请从本页进入正式发布，安装前[核对 SHA-256](https://github.com/Wuhuaroubot/asoul-studio-downloads/releases/download/v5.0.18/SHA256SUMS.txt)。若校验不一致，请停止安装。

## 首次安装

运行安装程序，选择新的本机目录，预留至少 2 GB 空间。安装器会从 GyanD 的 GitHub 发布页获取 FFmpeg 8.1.1 并核对文件。离线安装可预先下载[完整的 FFmpeg ZIP](https://github.com/GyanD/codexffmpeg/releases/download/8.1.1/ffmpeg-8.1.1-full_build.zip)，放在安装程序旁边，安装时选择「离线导入」。

安装完成后，从开始菜单打开「Asoul 录播工作台 5.0.18」，或在安装目录双击 `Asoul录播工作台.exe`。建议先运行「部署自检」。

## 升级与回退

1. 先备份个人数据。等录制、导出和上传结束，从托盘完全退出工作台。
2. 将安装程序放在原工作台目录之外。打开它，点右上角「升级或回退」。选择原来的安装目录，里面应当能直接看到 `app` 和 `SHA256.json`。
3. 选择「开始升级」。原来的设置、素材、剪辑工程、草稿和组件状态会保留。升级后请保留本机备份及标记，不要将备份发给他人。
4. 如遇中断，在同一界面选择「恢复中断」。如需还原程序，选择「回退至原版本」。如需退回 5.0.12，请先卸载升级后新增的 OCR 或训练组件。回退会保留最新个人数据，旧程序可能无法识别新版新增的内容。

原位升级需要完整、与版本匹配的安装目录。其他版本请保留原目录，先核对各版迁移说明。回退前另存一份新版工程和字体文件，避免旧程序回存时丢失新信息。

## 按需获取模型

打开「设置 → 组件与模型」。录制和手动剪辑可以直接使用。要使用自动切片，请先下载歌舞识别模型。已经合卷的录播可以在模型就绪后继续分析。报幕与歌词识别、本机训练和 NVIDIA 超分可分别下载。识别模型下载后立即生效。其他组件需完全退出并重开工作台。超分还需兼容的硬件和驱动，经确认后从 [NVEnc 官方发布页](https://github.com/rigaya/NVEnc/releases/tag/9.44) 获取工具。

工作台会核对资源完整性。网络不便时可以从 [5.0.14 组件附件](https://github.com/Wuhuaroubot/asoul-studio-downloads/releases/tag/v5.0.14) 下载原版 ZIP，使用「导入 ZIP」。离线安装超分时，还需将官方 `NVEncC_9.44_x64.7z` 放在 VSR ZIP 旁。

**识别字幕**需要安装了 `faster-whisper` 的本机 Python 环境和完整的 Whisper 模型目录。首次使用时，在剪辑工作区点「关联模型」，在「本机语音模型」中点「关联本机模型」，依次选择 Python 和含 `model.bin` 的模型目录。选好有声范围，点击「识别字幕」。未关联时仍可手写或导入字幕。

**分离音频**可在专业模式中使用。在时间线上单选带声视频，打开「片段属性 → 时间」，在音量下方点「分离音频」。分离后原视频静音，声音可在独立音轨上调整。

## 更新与校验

升级后首次打开会显示本版说明。可在「设置 → 常规 → 版本更新」手动检查或关闭自动提醒。工作台会验证更新清单签名，安装时间由你决定。

在下载目录打开 PowerShell，可运行 `Get-FileHash .\AsoulStudio-5.0.18-Windows-x64-Setup.exe -Algorithm SHA256`。本版安装程序的校验值为 `d77d3ae0368e9d805671281c2857128b8ab4e4d68a106d64929e1bb0fa55f2be`。

<details>
<summary>如何区分本版附件、5.0.14 兼容组件和安装目录中的文件？</summary>

| 文件 | 用途 |
| --- | --- |
| `…-Setup.exe` | 运行它新装、升级、恢复中断或回退。 |
| 5.0.14 组件 `…-Models.zip` | 歌舞识别模型，自动切片时使用。 |
| 5.0.14 组件 `…-OCR.zip` | 报幕和歌词文字识别。 |
| 5.0.14 组件 `…-Training.zip` | 使用本机样本训练模型。日常识别不需要。 |
| 5.0.14 组件 `…-VSR.zip` | NVIDIA 超分安装说明和工具校验信息，工具另从上游获取。 |
| `asoul-studio-update-v1.json` | 客户端自动读取的签名更新清单。 |
| `SHA256SUMS.txt` | 下载文件校验值。 |
| GitHub 自动生成的 Source code | 下载页说明的压缩包，无需安装。 |

安装后，`Asoul录播工作台.exe` 用来启动工作台，`部署自检.exe` 用来检查环境，`卸载工作台.exe` 用来卸载程序。`快速开始.txt` 和 `第三方说明.txt` 分别介绍使用方法和依赖来源。请保留安装目录中的 `app` 和 `SHA256.json`，不要只把启动文件移到桌面。可以创建快捷方式。

</details>

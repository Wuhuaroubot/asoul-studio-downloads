# Asoul 录播工作台

Windows 10 / 11 · 64 位 · 通用版

**[下载 5.0.14 安装程序（约 301 MiB）](https://github.com/Wuhuaroubot/asoul-studio-downloads/releases/download/v5.0.14/AsoulStudio-5.0.14-Windows-x64-Setup.exe)**　[查看本版公告](https://github.com/Wuhuaroubot/asoul-studio-downloads/releases/tag/v5.0.14)　[所有版本](https://github.com/Wuhuaroubot/asoul-studio-downloads/releases)

新装和从 5.0.12 或 5.0.13 通用版升级使用同一个 EXE。只需下载上方的安装程序，模型与可选组件可在工作台内获取。

5.0.14 恢复了原来的橙色唱片图标。升级后，已有设置、工程和草稿继续保留，已安装的模型和组件无需重下。

安装程序尚未使用 Windows 发布者证书签名，系统可能显示“未知发布者”。请从本页进入正式发布，安装前[核对 SHA-256](https://github.com/Wuhuaroubot/asoul-studio-downloads/releases/download/v5.0.14/SHA256SUMS.txt)。若校验不一致，请停止安装。

## 首次安装

运行安装程序，选择新的本机目录，预留至少 2 GB 空间。安装器会从 GyanD 的 GitHub 发布页获取 FFmpeg 8.1.1 并核对文件。离线安装可预先下载[完整的 FFmpeg ZIP](https://github.com/GyanD/codexffmpeg/releases/download/8.1.1/ffmpeg-8.1.1-full_build.zip)，放在安装程序旁边，安装时选择「离线导入」。

安装完成后，从开始菜单打开「Asoul 录播工作台 5.0.14」，或在安装目录双击 `Asoul录播工作台.exe`。建议先运行「部署自检」。

## 从 5.0.12 或 5.0.13 通用版升级

1. 先备份个人数据。等录制、导出和上传结束，从托盘完全退出工作台。
2. 将安装程序放在原工作台目录之外。打开它，点右上角「升级或回退」。选择原来的安装目录，里面应当能直接看到 `app` 和 `SHA256.json`。
3. 选择「开始升级」。原来的设置、素材、剪辑工程、草稿和组件状态会保留。升级后请保留本机备份及标记，不要将备份发给他人。
4. 如遇中断，在同一界面选择「恢复中断」。如需还原程序，选择「回退至原版本」。如需退回 5.0.12，请先卸载升级后新增的 OCR 或训练组件。回退会保留最新个人数据，旧程序可能无法识别新版新增的内容。

仅支持完整、匹配的 5.0.12 或 5.0.13 通用版原位升级。其他版本请保留原目录，先核对各版迁移说明。

## 按需获取模型

打开「设置 → 组件与模型」。录制和手动剪辑可以直接使用。要使用自动切片，请先下载歌舞识别模型。已经合卷的录播可以在模型就绪后继续分析。报幕与歌词识别、本机训练和 NVIDIA 超分可分别下载。识别模型下载后立即生效。其他组件需完全退出并重开工作台。超分还需兼容的硬件和驱动，经确认后从 [NVEnc 官方发布页](https://github.com/rigaya/NVEnc/releases/tag/9.44) 获取工具。

工作台会核对资源完整性。网络不便时可以从本版附件下载对应 ZIP，使用「导入 ZIP」。离线安装超分时，还需将官方 `NVEncC_9.44_x64.7z` 放在 VSR ZIP 旁。

## 更新与校验

升级后首次打开会显示本版说明。可在「设置 → 常规 → 版本更新」手动检查或关闭自动提醒。工作台会验证更新清单签名，安装时间由你决定。

在下载目录打开 PowerShell，可运行 `Get-FileHash .\AsoulStudio-5.0.14-Windows-x64-Setup.exe -Algorithm SHA256`。本版安装程序的校验值为 `cfe4d7beb07425cf9fb895ab956080ef3b67b177cc1f17c73a0931530219ae3c`。

<details>
<summary>发布页的其他附件和安装目录中的文件有什么用？</summary>

| 文件 | 用途 |
| --- | --- |
| `…-Setup.exe` | 唯一需要运行的安装程序，包含从 5.0.12 或 5.0.13 升级和回退的入口。 |
| `…-Models.zip` | 歌舞识别模型，自动切片时使用。 |
| `…-OCR.zip` | 报幕和歌词文字识别。 |
| `…-Training.zip` | 使用本机样本训练模型。日常识别不需要。 |
| `…-VSR.zip` | NVIDIA 超分安装说明和工具校验信息，工具另从上游获取。 |
| `asoul-studio-update-v1.json` | 客户端自动读取的签名更新清单。 |
| `SHA256SUMS.txt` | 下载文件校验值。 |
| GitHub 自动生成的 Source code | 下载页说明的压缩包，无需安装。 |

安装后，`Asoul录播工作台.exe` 用来启动工作台，`部署自检.exe` 用来检查环境，`卸载工作台.exe` 用来卸载程序。`快速开始.txt` 和 `第三方说明.txt` 分别介绍使用方法和依赖来源。请保留安装目录中的 `app` 和 `SHA256.json`，不要只把启动文件移到桌面。可以创建快捷方式。

</details>

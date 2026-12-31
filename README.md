<div align="center">

# 叙衍工作室

**Narrative-Studio 5.2.0**　·　Dreama 自动调度与运行保护版　·　Windows x64

在 Codex 中完成剧本拆解、资产设计、视频分镜与剪映草稿制作。

### [⬇ 下载 Windows 用户安装包](https://github.com/farsedr/Narrative-Studio-Download/releases/latest/download/Narrative-Studio_Windows.zip)　 · 　[下载中文安装说明](https://github.com/farsedr/Narrative-Studio-Download/releases/latest/download/Narrative-Studio_Install.html)

ZIP · 82.28 MiB　　　　　HTML · 24.37 KiB

无需登录 GitHub 即可下载　｜　制作功能需离线激活

</div>

---

新版适配 Dreama CLI 3.0.3。只需在 Codex 中调用叙衍工作室，工作室就会按当前制作步骤提供剧梦操作指引，无需单独安装或调用 dreama-standalone。

## 本次更新

- **任务指引**　建项、资产设计、分镜、引用与交付会分别提供当前步骤的建议。只读检查、预演、平台写入和付费生成分别核对权限。
- **运行保护**　核心资料和业务脚本按需在内存中读取，减少临时文件中的明文。加强异常中断后的清理。
- **离线授权**　授权到期会停止本地制作任务。已提交到平台的任务可能继续执行，请先核对平台回执和费用，避免重复提交。
- **兼容修正**　修复从项目目录启动分镜预演时的路径处理问题，更新剪映草稿的依赖校验。

版本号仍为 **5.2.0**。如已下载过同名文件，请核对下方的 SHA-256。

## 首次安装

1. 在 Windows x64 上安装支持本地插件的 Codex，确认 Codex 命令行可用。首次安装时请保持联网。
2. 将用户安装包**全部解压**，双击 `Narrative-Studio_5.2.0_Setup.exe`，选择**安装并验收**。助手会检查 Python、FFmpeg、FFprobe 和 Dreama CLI，按需补齐。解压目录中的备用 ZIP 无需重复安装。
3. 在助手中选择**导出申请**，私下交给授权方。收到授权文件后选择**导入授权**，核对激活状态。请勿公开上传申请文件或授权文件。
4. 按提示在本机完成剧梦登录。打开 Codex 新对话，选择「叙衍工作室 · Narrative-Studio」。如果插件列表尚未刷新，请重新打开 Codex。

## 下载与使用提示

- **已有 5.2.0**　请先备份项目和配置。遇到同名版本冲突时，按安装说明中的「迁移说明」操作。
- **查看使用手册**　单独下载的安装说明可直接在浏览器里阅读。要使用其中的手册链接，请从完整解压后的目录打开安装说明，保留随包文件的相对位置。
- **选择正确的文件**　GitHub 自动生成的 Source code 压缩包只含下载页的历史快照。安装工作室请用上方的 Windows 用户安装包。

<details>
<summary><strong>核对本版文件的 SHA-256</strong></summary>

| 文件 | SHA-256 |
| --- | --- |
| Windows 安装包 | `DFB5FFFCA1A885A1032F03C98F1A8F64E594CD7CB3B900AA7573D29CEF171BEE` |
| 中文安装说明 | `BB0D458F7D4001D90176C637BADECEE098ADA2AC9768AF5546462FB1582B058E` |

</details>

---

开发者 **farsedr**　 · 　[查看 5.2.0 发布记录](https://github.com/farsedr/Narrative-Studio-Download/releases/tag/v5.2.0)　 · 　[最新正式版](https://github.com/farsedr/Narrative-Studio-Download/releases/latest)

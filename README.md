# TrioRings

用三个小圆环查看 Codex、Gemini 和 DeepSeek 的使用情况。可以贴靠任务栏，也可以像桌面歌词一样悬浮、缩放和锁定。适用于 **Windows 10 / 11 x64**。

**[下载最新版 EXE](https://github.com/Duming23/TrioRings/releases/latest/download/TrioRings.exe)**　·　[便携压缩包与说明](https://github.com/Duming23/TrioRings/releases/latest/download/TrioRings-windows-x64.zip)　·　[版本记录](https://github.com/Duming23/TrioRings/releases)　·　[SHA-256 校验值](https://github.com/Duming23/TrioRings/releases/latest/download/SHA256SUMS.txt)

![任务栏紧凑条与自由浮窗的动效演示，使用模拟数据](preview.gif)

上方是任务栏紧凑条，下方是自由浮窗。演示使用模拟数据。

## 第一次使用

1. 下载 `TrioRings.exe`，放入你有写入权限的独立文件夹。选择压缩包时，请先完整解压。无需安装 Python、Node.js 或 Git。
2. 确认系统有 .NET Framework 4.8，并在本机登录你使用的 AI 客户端。双击 EXE 启动。缺少数据的项目会显示“—”，可在对应客户端完成一次对话后再查看。
3. 右键系统托盘的三色图标，选择 **显示位置 → 贴靠任务栏** 或 **自由浮窗**。图标可能在右下角的隐藏图标区域。

单击图标展开或收起浮窗，双击查看统计。解锁后可拖动、滚轮缩放，按住 Ctrl 加滚轮调节透明度。锁定时鼠标会穿透浮窗，仍可从托盘解锁。

## 怎么读

| 圆环 | 含义 |
| --- | --- |
| Codex | 外环为周剩余额度。客户端报告 5 小时额度时，内环显示对应余量。 |
| Gemini | 已登录的 agy 客户端提供的周剩余额度。 |
| DeepSeek | 最近会话的上下文剩余估算。可在设置中单独启用官方 API 余额查询。 |

单光点表示等待，双光点表示工具调用，流光表示正在输出，呼吸光表示推理或其他会话活动。**≈** 表示从可见回复或增量片段估算的实时速度，**均** 表示最近一段有计时依据的生成均速。两者均排除首字前的等待，单位为 token/秒。缺少连续片段或时间依据时，速度可能暂时不显示。客户端升级也可能改变可读取的数据。

## 更新

从 **6.2.0** 起，默认在启动约 30 秒后检查本仓库的正式版，之后每 6 小时检查一次。检测到更高版本时，程序会验证发布签名、文件大小、SHA-256 和版本号，再等到空闲时重启。更新保留窗口设置和本地统计。下载失败时继续使用原版。新版启动后立即退出时，程序会尝试恢复旧版。

右键托盘图标，打开 **软件更新**，可选择 **立即检查更新**，也可以取消 **自动检查并安装**。旧版用户首次升级请从本页下载，退出旧程序后覆盖原 EXE，保留旁边的 `TrioRings-data` 文件夹。

本仓库提供下载、版本记录和使用说明。请下载发布附件中的 EXE 或便携包。GitHub 自动生成的 “Source code” 压缩包只包含本页面等公开资料。更新签名由应用内部验证，Windows 首次运行时可能仍会提示发布者未知。请从本仓库下载，必要时使用 `Get-FileHash .\TrioRings.exe -Algorithm SHA256` 对照本次发布的校验值。

## 隐私和反馈

程序在本机读取受支持的客户端会话与额度记录。默认启用可见回复采样，使用 Windows 辅助功能读取受支持的回复区域，在内存中估算速度。可从 **输出速度与数据源** 关闭。程序不向本仓库发送对话、凭据或统计数据。

- 自动更新会访问 GitHub 及其发布附件域名。无需 GitHub 账号。
- 从 6.2.1 起，Gemini 使用本地额度缓存，空闲时不会定时启动 agy。新回复后会合并刷新，每分钟最多自动查询一次。需要立即更新时右键托盘选择「重新读取」。可选的 DeepSeek API 余额查询使用你自己配置的 `DEEPSEEK_API_KEY`，仅在启用后请求官方接口。
- 本地设置和额度记录放在程序旁的 `TrioRings-data`。分享时请转发本页或发布附件，不要发送自己的数据文件夹。

详细操作见[使用说明](使用说明.md)。若要[反馈问题](https://github.com/Duming23/TrioRings/issues)，请附版本号、系统版本和复现步骤，提前遮住账号、对话和密钥。

第三方组件许可见 [LobeHub 图标](icons-license.txt)、[tiktoken](tiktoken-LICENSE.txt) 和 [Zstandard](zstd-license.txt)。TrioRings 是独立工具，产品名称和标识归各自权利人所有。

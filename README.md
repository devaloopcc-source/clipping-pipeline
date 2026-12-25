# Clipping Pipeline · 长视频切片

[下载 Skill ZIP](https://github.com/devaloopcc-source/clipping-pipeline/releases/latest/download/clipping-pipeline.zip) · [English](README.en.md)

给 Claude Code 或 Codex 一段访谈、播客或教程，让它从本地视频或链接中挑出能独立成篇的片段，剪成带字幕的竖屏短视频。

Turn long videos into captioned vertical clips with Claude Code or Codex. [Read the English guide →](README.en.md)

> 把这个视频里讲「聊天和工作模式怎么选」的部分剪成一条短视频。保留右下角的人像和完整操作界面，加上中文字幕，导出到桌面。

## 安装

下载 ZIP 并解压，把含有 `SKILL.md` 的文件夹命名为 `clipping-pipeline`，放到你使用的工具对应的目录。也可以直接把解压后的文件夹交给 Agent，请它帮你安装。

| 工具 | 安装后的文件位置 |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/clipping-pipeline/SKILL.md` |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/clipping-pipeline/SKILL.md` |

打开新对话，用 Claude Code 的 `/clipping-pipeline` 或 Codex 的 `$clipping-pipeline`，接上视频路径或链接和你的要求。

## 可以这样用

- **访谈**　「从这期播客里挑两段观点不同的回答，各剪一条 30 秒左右的竖屏视频。」
- **教程**　「用这份 SRT，保留演示步骤和最终结果，导出适合小红书的短片。」
- **直播回放**　「从这个链接里找到观众问定价的部分，把问题和回答剪在一起。」

第一次使用时，Agent 会检查 FFmpeg、准备独立的 Python 3.11 环境并安装依赖。没有现成字幕时，首次转写还会下载 Whisper 语音模型。当前 Agent 负责读字幕和选段，AutoClip 在本地渲染，无需另配大语言模型密钥。工作目录默认在 `~/clipping-pipeline-work/`，完成后 Agent 会给出成片位置。

默认只导出本地文件。已有 Postiz 账号并连接目标平台后，可以再让 Agent 把选好的成片存为草稿，或指定账号和时间排期。

## 用到的项目

[yt-dlp](https://github.com/yt-dlp/yt-dlp) 读取支持的视频链接，[AutoClip](https://github.com/zhouxiaoka/autoclip) 负责转写、剪辑和渲染，[Postiz](https://github.com/gitroomhq/postiz-app) 提供可选的发布服务。

本仓库的 Skill 与文档采用 [MIT 许可证](LICENSE)。各工具和模型沿用各自的许可证。

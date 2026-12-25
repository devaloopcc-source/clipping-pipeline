# Clipping Pipeline

[Download the Skill ZIP](https://github.com/devaloopcc-source/clipping-pipeline/releases/latest/download/clipping-pipeline.zip) · [中文说明](README.md)

Give Claude Code or Codex a video file or a supported link. The agent reads the transcript, selects moments that make sense on their own, and uses AutoClip to turn them into vertical videos with captions.

> Clip the part where I explain when to use chat mode and when to use work mode. Keep the full screen recording and the webcam in the corner visible. Add captions and save the MP4 to my desktop.

## Installation

Unzip the download. Place the folder containing `SKILL.md` in the skills directory for your agent, keeping the folder name `clipping-pipeline`. You can also ask your agent to install the extracted folder for you.

| Agent | Installed file |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/clipping-pipeline/SKILL.md` |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/clipping-pipeline/SKILL.md` |

Start a new conversation. Type `/clipping-pipeline` in Claude Code or `$clipping-pipeline` in Codex, followed by a file path or link and your request.

## Try it

- **Interview** — “Pick two contrasting answers from this podcast and make two vertical clips of about 30 seconds each.”
- **Tutorial** — “Use this SRT file. Keep the steps and the final result visible in a clip for Xiaohongshu.”
- **Livestream replay** — “Find the question about pricing and cut it together with the answer.”

On the first run, the agent checks FFmpeg and installs dependencies in a separate Python 3.11 environment. If you have no subtitles, the first transcription downloads a Whisper model. The agent selects the clips and AutoClip renders them locally, so AutoClip needs no separate LLM API key. The default working directory is `~/clipping-pipeline-work/`. The agent returns the paths to the finished videos.

By default, the videos stay on your computer. If you have a Postiz account with a connected channel, you can ask the agent to save a draft or schedule a clip for a specific account and time.

## Projects and license

[yt-dlp](https://github.com/yt-dlp/yt-dlp) downloads supported links. [AutoClip](https://github.com/zhouxiaoka/autoclip) handles transcription, cutting and rendering. [Postiz](https://github.com/gitroomhq/postiz-app) provides optional scheduling.

The Skill and documentation use the [MIT License](LICENSE). Third-party tools and models retain their own licenses.

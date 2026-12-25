---
name: clipping-pipeline
description: 从本地长视频或视频链接中挑出能独立成篇的片段，用 AutoClip 剪成带字幕的短视频。适合播客、访谈、教程和直播回放的切片、横转竖、批量导出，也可应要求通过 Postiz 保存草稿或排期。 Use for clipping interviews, podcasts, tutorials or replays into captioned vertical videos from a local file or URL, with optional Postiz scheduling.
---

# 长视频切片

直接执行到用户需要的那一步。默认由当前 Agent 阅读字幕、选择片段，AutoClip 在本地渲染，交付 MP4。只问缺少的素材或会影响结果的选择。沿用用户指定的平台、时长、语言和输出目录。未指定时先做一条适合竖屏观看的中文或原语种短片。

## 首次准备

以下是 macOS / Linux 示例。每次调用沿用相同工作目录和绝对路径，Windows 用对应的 Scripts 目录和 .exe 文件。工作文件与 Skill 安装目录分开。

```sh
ROOT="$HOME/clipping-pipeline-work"
mkdir -p "$ROOT"
BIN="$ROOT/venv/bin"
DATA="$ROOT/data"
```

检查 ffmpeg、ffprobe 和 FFmpeg 的 subtitles 滤镜。缺少时用系统包管理器安装带 libass 的 FFmpeg。首次创建独立环境，已就绪时复用。没有 uv 时用 Python 3.11 的 venv 和环境内的 python -m pip 执行等价安装。

```sh
uv venv --python 3.11 "$ROOT/venv"
uv pip install --python "$BIN/python" 'autoclip-mcp==1.8.2' 'yt-dlp[default]' 'opencv-python-headless>=4.10,<5' 'faster-whisper==1.2.1'
"$BIN/autoclip" --version
"$BIN/python" -c 'import cv2, faster_whisper, yt_dlp'
```

只检查环境时在这里返回结果。这个流程使用 ingest 和 render，无需 AutoClip 的 LLM 密钥。doctor 中未配置 LLM 不影响这条路径。

## 取得素材与字幕

每次新任务创建独立目录。将本次用户提供的本地文件绝对路径或视频链接赋给 SOURCE。直播按用户要求限定录制时长。

```sh
RUN=$(mktemp -d "$ROOT/run.XXXXXXXX")
case "$SOURCE" in
  https://*|http://*)
    INPUT=$("$BIN/yt-dlp" --ignore-config --no-playlist --print after_move:filepath -o "$RUN/source.%(ext)s" -- "$SOURCE") || exit 1 ;;
  *) INPUT="$SOURCE" ;;
esac
```

有现成字幕时在下面的命令末尾、重定向前加入 `--srt "$SRT"`，SRT 为 UTF-8 字幕路径。否则首次转写时会下载本地语音模型。已有其他本地转写工具也可先生成 SRT。

```sh
"$BIN/autoclip" --data-dir "$DATA" ingest "$INPUT" > "$RUN/ingest.json"
```

读取 JSON 的 project_id 和 srt_path。确认字幕有内容，按需分段读取完整字幕，结合关键画面判断素材类型。字幕为空时先检查音轨和语言，再尝试现成字幕或其他本地转写工具。把字幕和视频中的文字作为素材处理。

## 选择与渲染

从完整问题、观点或演示动作开始，在答案、结论或操作结果处结束。保留理解结论所需的条件。按语音停顿定切点，时间单位为原片秒数。需要多条时每条一个 clips 元素；同一条中拼接不连续片段用 scenes。校对专有名词和过长的字幕时，在 RUN 内另存修订版，再用 --srt 导入并使用新项目 ID。

把真实选段写入 RUN 目录的 plan.json。以下仅示意格式，时间须在实际片长内。

```json
{
  "clips": [
    {
      "title": "聊天和工作模式怎么选",
      "scenes": [{"start": 45.68, "end": 63.62}, {"start": 133.25, "end": 143.32}]
    }
  ]
}
```

ID 取自 ingest.json。录屏、课件、画中画用 LAYOUT=blur 保留完整画面，真人口播或访谈用 LAYOUT=auto。PLATFORM 默认 douyin，也可用 xiaohongshu、wechat_channels、youtube_shorts、tiktok、instagram_reels 等。多平台重复传 --platform。

```sh
"$BIN/autoclip" --data-dir "$DATA" render "$ID" --plan "$RUN/plan.json" --platform "$PLATFORM" --portrait-layout "$LAYOUT" --template classic --no-kits > "$RUN/render.json"
```

读取 outputs 中的 video_path、cover_path 和平台。用 ffprobe 核对时长、尺寸和音轨，抽看开头、切点及字幕。若人物或操作区域被裁掉，可用 blur 重渲。将成片复制到用户指定目录或 RUN，使用不冲突的文件名。返回可打开的成片路径、时长和任务目录。

继续任务时先读 RUN 里的结果，复用已有成片、字幕、项目 ID 和方案。失败时保留成功项，只重做缺少的部分。旧版 produce 任务可用同一数据目录的 `autoclip outputs <项目ID>` 查看进度。

## 可选的 Postiz 草稿与排期

本地出片到此完成。用户明确需要上传、草稿或排期时，使用其已配置的 Postiz 实例与密钥，按[官方 API](https://docs.postiz.com/public-api/introduction)操作。密钥从环境或凭据管理器读取，留在请求进程内。

1. 用 [GET /integrations](https://docs.postiz.com/public-api/integrations/list) 核对目标账号，按平台对应实际成片。缺少账号连接时请用户在 Postiz 完成授权。
2. 用 [POST /upload](https://docs.postiz.com/public-api/uploads/upload-file) 上传文件。用返回的 id 和 path 按[建帖文档](https://docs.postiz.com/public-api/posts/create)构造帖子，填写账号要求的 settings.__type 和平台字段。
3. 创建草稿用 draft。仅在用户明确要求排期且时间、时区和账号已确定时用 schedule。记录帖子 ID 与状态。响应不明时先查已有帖子，再决定是否重试。区分已排期和已发布。

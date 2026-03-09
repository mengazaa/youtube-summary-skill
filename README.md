# YouTube Summary Skill

A Claude Code skill that summarizes YouTube videos using **Gemini browser automation** — completely FREE, no API costs.

It produces ultra-detailed summaries in Thai (or English) by asking Gemini twice: first for an overview, then for deep expansion. The output is detailed enough to create multiple Facebook posts from a single video.

## Prerequisites

Before using this skill, make sure you have:

| Requirement | Required? | Notes |
|-------------|-----------|-------|
| **Claude Code** | Yes | [Install Claude Code](https://docs.anthropic.com/en/docs/claude-code) |
| **Browser MCP server** or **OpenClaw** | Yes | Skill uses `browser()` commands for automation. You need either a [Browser MCP server](https://github.com/anthropics/anthropic-quickstarts/tree/main/computer-use-demo) or [OpenClaw](https://github.com/coollabsio/openclaw) which has browser built-in |
| **Google account** | Yes | Must be logged in to Gemini via your browser profile |
| pandoc | Optional | Only needed if you want to convert summary to .docx |
| rclone | Optional | Only needed if you want to auto-upload to Google Drive |

## Installation

1. Download and unzip this repo

2. Copy the `youtube-summary` folder to your Claude Code skills directory:

```bash
# Copy to your skills folder
cp -r youtube-summary ~/.claude/skills/youtube-summary
```

3. Done! The skill will auto-activate when you share a YouTube URL and ask for a summary.

## Usage

In Claude Code, just say:

```
สรุปวิดีโอนี้ให้หน่อย https://www.youtube.com/watch?v=XXXXX
```

Or in English:

```
Summarize this YouTube video https://www.youtube.com/watch?v=XXXXX
```

## Configuration

### Browser Profile

The skill uses `profile="default"` by default. If you have a custom browser profile, edit `youtube-summary/SKILL.md` and change:

```
profile="default"
```

to your profile name.

### Google Drive Upload (Optional)

If you use `rclone`, edit the upload path in `youtube-summary/SKILL.md`:

```bash
rclone copy ... "gdrive:YourFolder/Research/"
```

## What You Get

- Ultra-detailed summary with 8-12 sections
- All technical terms explained for non-programmers
- Key quotes, statistics, and actionable insights
- Thai language by default (English available on request)
- Saved as markdown file in `drafts/`

## License

MIT

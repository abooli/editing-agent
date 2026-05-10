# Editing Agent

> AI-powered video editing skills for vlog and talking-head video production

## What is this?

A collection of AI agent skills that automate common video editing tasks:
- Rough-cut editing (silence removal, stumble detection, repeat detection)
- Vlog asset management (rename and sort clips by timestamp)
- Story beat analysis and chapter structure for vlogs

## Skills

| Skill | Description | Input | Output |
|-------|-------------|-------|--------|
| `install` | Environment setup (Node.js, FFmpeg, Deepgram, Notion) | None | Ready environment |
| `vlog-asset-manager` | Rename clips by timestamp, sort into day folders | Folder path | Organized clips |
| `podcast-rough-cut` | Transcription + AI stumble detection + rough cut | Video file | Cut video |
| `vlog-rough-cut` | Batch rough-cut per chapter, tabbed review dashboard | Storyboard transcripts | Cut videos per chapter |
| `vlog-storyboard` | Batch transcribe A-rolls, story beats + Notion upload | Clip list | Storyboard analysis |

## Quick Start

### 1. Clone

```bash
git clone https://github.com/abooli/editing-agent.git
```

### 2. Configure API Keys

```bash
cp .env.example .env
# Edit .env and set:
#   DEEPGRAM_API_KEY=your_key_here
#   NOTION_API_KEY=your_notion_integration_secret_here
```

**Getting your Notion API key:** go to [notion.so/profile/integrations](https://www.notion.so/profile/integrations), create a new internal integration, copy the secret. Then open each Notion video page → `...` menu → **Connect to** → select your integration.

### 3. Install Dependencies

See `install/SKILL.md` for the full setup flow. You'll need Node.js, FFmpeg, Python 3.8+, the Deepgram SDK, and the Notion client.

## Directory Structure

```
editing-agent/
├── README.md
├── .env.example         # API key template
├── install/             # Environment setup skill
│   ├── SKILL.md
│   └── README.md
├── vlog-asset-manager/  # Clip renaming and sorting
│   ├── SKILL.md
│   └── scripts/
│       ├── rename-video-assets.py
│       ├── sort-video-into-folders.py
│       └── reset.py
├── podcast-rough-cut/   # Rough cut (transcription + AI analysis)
│   ├── SKILL.md
│   ├── detection-rules/ # Stumble detection rules
│   └── scripts/
├── vlog-rough-cut/      # Batch rough-cut per chapter
│   ├── SKILL.md
│   └── scripts/
└── vlog-storyboard/     # Story beats + chapter analysis + Notion upload
    ├── SKILL.md
    ├── prompt-template.md
    ├── hot-takes.md
    ├── identities.md
    └── scripts/
```

## Dependencies

| Dependency | Purpose | Install |
|------------|---------|---------|
| Node.js 18+ | Run scripts | `brew install node` |
| FFmpeg | Audio/video processing | `brew install ffmpeg` |
| Python 3.8+ | Transcription scripts | System default |
| Deepgram API | Cloud transcription | [deepgram.com](https://deepgram.com/) |
| Notion API | Storyboard upload | [notion.so/profile/integrations](https://www.notion.so/profile/integrations) |

## License

MIT
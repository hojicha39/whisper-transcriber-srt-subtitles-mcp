# Whisper Transcriber & Subtitle Generator MCP (SRT, VTT, Burn-In)

[![Apify Store](https://img.shields.io/badge/Apify%20Store-Listed-00C853?logo=apify)](https://apify.com/alpery/whisper-transcriber-srt-subtitles-mcp)
[![MCP Remote](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://alpery-mcp-gateway.hojicha39.workers.dev/mcp/transcriber)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.hojicha39-6E56CF)](https://registry.modelcontextprotocol.io/v0/servers?search=whisper-transcriber-srt-subtitles-mcp)
[![License: MIT](https://img.shields.io/badge/Docs%20License-MIT-yellow.svg)](LICENSE)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hojicha39-whisper-transcriber-srt-subtitles-mcp-886408e8/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hojicha39-whisper-transcriber-srt-subtitles-mcp-886408e8)


A hosted remote **Model Context Protocol (MCP)** server that gives an AI agent one tool, `transcribe_media_subtitles`. Hand it a link to an audio or video file, or a podcast RSS feed, and it returns the transcript, timed segments and download links for SRT, WebVTT and TXT files. It can also add an English translation and an MP4 with the subtitles burned in.

Speech recognition runs on open-source [faster-whisper](https://github.com/SYSTRAN/faster-whisper) inside an Apify Actor. You don't need an OpenAI key, and no third-party speech API sees your audio.

- **Docs page:** https://hojicha39.github.io/whisper-transcriber-srt-subtitles-mcp/
- **Apify Store:** https://apify.com/alpery/whisper-transcriber-srt-subtitles-mcp
- **Remote MCP endpoint (Streamable HTTP):** `https://alpery-mcp-gateway.hojicha39.workers.dev/mcp/transcriber`
- **Alternative endpoint (Apify hosted MCP):** `https://mcp.apify.com/?tools=alpery/whisper-transcriber-srt-subtitles-mcp`
- **Official MCP Registry name:** `io.github.hojicha39/whisper-transcriber-srt-subtitles-mcp`

This repository holds documentation and MCP client configuration only. The Actor itself runs on Apify.

---

## Connect it to your MCP client

`initialize` and `tools/list` work without a key. Running the tool (`tools/call`) needs your own Apify API token, sent as `Authorization: Bearer <token>`. The Apify free plan includes monthly credits, which cover a few hours of audio with the `base` model.

### Claude Desktop

Claude Desktop connects to remote servers through **Settings → Connectors → Add custom connector**: paste the endpoint URL above. If your version only reads `claude_desktop_config.json`, bridge the remote server with `mcp-remote`:

```json
{
  "mcpServers": {
    "whisper-transcriber": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://alpery-mcp-gateway.hojicha39.workers.dev/mcp/transcriber",
        "--header", "Authorization:Bearer ${APIFY_TOKEN}"
      ],
      "env": { "APIFY_TOKEN": "<YOUR_APIFY_TOKEN>" }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http whisper-transcriber \
  https://alpery-mcp-gateway.hojicha39.workers.dev/mcp/transcriber \
  --header "Authorization: Bearer <YOUR_APIFY_TOKEN>"
```

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "whisper-transcriber": {
      "url": "https://alpery-mcp-gateway.hojicha39.workers.dev/mcp/transcriber",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "inputs": [
    { "type": "promptString", "id": "apify-token", "description": "Apify API token", "password": true }
  ],
  "servers": {
    "whisper-transcriber": {
      "type": "http",
      "url": "https://alpery-mcp-gateway.hojicha39.workers.dev/mcp/transcriber",
      "headers": { "Authorization": "Bearer ${input:apify-token}" }
    }
  }
}
```

You can also install it from the VS Code MCP gallery, which reads the Official MCP Registry.

Never commit a real token to a repository. Use your client's secret or input mechanism.

---

## What the tool does

| You give it | You get back |
|---|---|
| Direct links to audio or video files (MP3, M4A, WAV, OGG, OPUS, FLAC, MP4, MOV, WEBM, MKV and most other formats FFmpeg reads) | Full transcript, detected language, timed segments (`start`, `end`, `text`) |
| Public Google Drive, Dropbox, OneDrive, S3 or Google Cloud Storage links | Public download links for `.srt`, `.vtt`, `.txt` and optionally `.json` |
| Podcast RSS or Atom feeds (the newest N episodes) | Optional word-level timestamps with confidence |
| Apify key-value store record URLs | Optional English translation as text, SRT and VTT |
| | Optional MP4 with subtitles burned in (H.264/AAC) |

Subtitle cues are cut for reading: at most 42 characters per line (you can change it), 2 lines per cue and 6 seconds per cue, split at sentence and phrase boundaries, with no overlaps.

### Main inputs

| Field | Default | Notes |
|---|---|---|
| `mediaUrls` | – | List of direct file links |
| `rssFeedUrls` | – | Podcast feeds; `maxEpisodesPerFeed` (default 1) sets how many recent episodes |
| `model` | `base` | `tiny` (fastest), `base` (balanced), `small` (most accurate, best for non-English audio and translation) |
| `language` | `auto` | Auto-detects 99 languages, or set a code such as `en`, `id`, `es` |
| `outputFormats` | `txt`, `srt`, `vtt` | Add `json` for a full JSON file |
| `translateToEnglish` | `false` | Uses Whisper's built-in translate task |
| `burnSubtitles` | `false` | Video inputs only; `burnInLanguage` is `original` or `english` |
| `wordTimestamps` | `false` | Per-word timing and confidence |
| `maxDurationMinutes` | `60` | Longer files are skipped, and not charged, unless `trimLongFiles` is on. Maximum 240 |
| `initialPrompt` | – | Names and jargon spelled the way you want them |
| `maxCharsPerLine` | `42` | Use about 30 for vertical 9:16 video |

### Limits

- **No platform page links.** YouTube, TikTok, Instagram, Facebook, X/Twitter, Vimeo, Twitch, SoundCloud and Spotify links are refused, because those platforms' terms forbid downloading their media. Use a direct link to a file you have the rights to. For Apple Podcasts, use the show's RSS feed.
- Burn-in covers the first 10 minutes of a video, and the output is at most 1080p.
- Files longer than `maxDurationMinutes` (default 60, up to 240) are skipped unless trimming is on.
- Downloads larger than `maxFileSizeMb` (default 1024) are refused.
- Only public `http(s)` addresses are fetched. Private network addresses are blocked.
- There are no speaker labels (diarization). Whisper translates into English only.
- With `base`, an hour of audio takes about 7 to 12 minutes. Short files fit within a normal MCP call. For long files, call the Actor through the Apify API asynchronously.

---

## Pricing

Pay-per-event on Apify, billed to your own Apify account. Prices are for the Free plan; paid Apify plans pay slightly less.

| Event | Price |
|---|---|
| Actor start | $0.001 per GB of memory ($0.004 at the default 4 GB) |
| Transcription minute, `tiny` or `base` model | $0.006 |
| Transcription minute, `small` model | $0.016 |
| Subtitle burn-in minute | $0.03 |

- Minutes are counted per file and rounded up: a 53-second clip is 1 minute.
- English translation counts as one more transcription minute. It is free when the audio is already English.
- Failed downloads, refused links, skipped long files and files with no speech are not charged.

Example: a 30-minute podcast episode with `base` costs about $0.004 + 30 × $0.006 = **$0.18**.

---

## Other ways to call it

- **Apify API:** `POST https://api.apify.com/v2/acts/alpery~whisper-transcriber-srt-subtitles-mcp/run-sync-get-dataset-items` with your token, or start an asynchronous run for long files.
- **REST through the gateway:** `POST https://alpery-mcp-gateway.hojicha39.workers.dev/api/v1/transcribe` (OpenAPI at [`/openapi.json`](https://alpery-mcp-gateway.hojicha39.workers.dev/openapi.json)).
- **All seven tools on one endpoint:** `https://alpery-mcp-gateway.hojicha39.workers.dev/mcp`.

## Companion MCP servers

- [Subtitle QC, SRT/VTT Repair & Burn-In](https://hojicha39.github.io/subtitle-qc-burnin-mcp/): check reading speed and timing of the subtitles this tool produces
- [Video QC, EBU R128 Loudness & Contact Sheet](https://hojicha39.github.io/video-qc-loudness-mcp/)
- [Audio Loudness Normalizer & Silence Trimmer](https://hojicha39.github.io/audio-loudness-master-mcp/)
- [Image Safe-Zone, DPI Pre-Flight & WebP/AVIF Optimizer](https://hojicha39.github.io/image-preflight-webp-avif-mcp/)
- [HTML/Markdown to Print-Ready PDF & Invoice](https://hojicha39.github.io/html-markdown-pdf-invoice-mcp/)
- [IDX Disclosures & OJK Legal Entity Checker](https://hojicha39.github.io/idx-ojk-disclosures-mcp/)

## License

The documentation and configuration in this repository are MIT licensed. The hosted Apify Actor is proprietary. Whisper and faster-whisper are MIT licensed by their authors.

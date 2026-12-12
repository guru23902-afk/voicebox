# Voicebox

> Local-first, open-source voice studio — TTS, voice cloning, dictation, dubbing, and agent speech, all running on your own machine.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GPL-3.0 Binaries](https://img.shields.io/badge/Binaries-GPL--3.0-orange.svg)](legal/GPL-3.0.txt)
[![GitHub Stars](https://img.shields.io/github/stars/guru23902-afk/voicebox?style=social)](https://github.com/guru23902-afk/voicebox)

---

## What is Voicebox?

Voicebox is a desktop application for generating, cloning, and managing voices entirely on-device. No subscriptions, no cloud dependency, no data leaves your machine by default.

**Current version: v0.5.0** · 1.3M downloads · 34.8k stars (upstream)

---

## Features

| Area | Highlights |
|------|-----------|
| **TTS Engines** | Qwen3-TTS (1.7B / 0.6B), Qwen CustomVoice, LuxTTS, Chatterbox Multilingual (23 languages), Chatterbox Turbo, HumeAI TADA, Kokoro 82M |
| **Voice Cloning** | Zero-shot cloning from a few seconds of reference audio |
| **Dictation** | Global hotkey capture (push-to-talk / toggle), live on-screen pill, auto-paste |
| **Dubbing** *(preview)* | Import a video, translate its lines with an on-device LLM, generate each line in a cloned voice, export MP4/WAV/SRT/VTT |
| **MCP Server** | `voicebox_speak`, `voicebox_transcribe`, `voicebox_dub_*` tools — agents can generate speech or dub a video over MCP |
| **Command Palette** | Ctrl/Cmd+K — search voices, navigate, trigger actions, see recent takes |
| **Stories** | Multi-track DAW-style timeline editor |
| **GPU Acceleration** | CUDA (including Blackwell sm_120), ROCm, Apple Silicon MLX, Intel Arc XPU |

---

## Architecture

```
Tauri shell (Rust)
  └─ React frontend  (app/)  ──HTTP──▶  FastAPI backend  (backend/)
                                           │
                             ┌─────────────┴─────────────┐
                         TTSBackend Protocol          STTBackend (Whisper)
                     (7 engine implementations)
```

The backend runs on `localhost:17493`. All voice profiles, generations and history are stored locally in SQLite under your app data folder.

---

## Getting Started

### Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| [Bun](https://bun.sh) | latest | JS runtime & package manager |
| [Python](https://python.org) | 3.12.x | Backend. Pin to 3.12 — some deps have no 3.13 wheel yet. |
| [Rust](https://rustup.rs) | stable | Tauri desktop shell (installed automatically by Tauri CLI) |

### Install & run (development)

```bash
# 1. Install JS dependencies
bun install

# 2. Create and activate the Python virtual environment
python3.12 -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows
.venv\Scripts\Activate.ps1

# 3. Install Python dependencies
pip install -r requirements.txt

# 4. Start everything (frontend + backend + Tauri)
bun run tauri dev
```

The app opens automatically. The backend API is available at `http://localhost:17493`.

### Docker

```bash
# CPU / CUDA
docker compose up

# ROCm (AMD)
docker compose -f docker-compose.rocm.yml up
```

---

## MCP Integration

Voicebox exposes an MCP server at `http://127.0.0.1:17493/mcp`. Point any MCP-compatible agent (Claude Desktop, Kiro, etc.) at that URL to let it generate speech, transcribe audio, or dub a video.

```json
{
  "mcpServers": {
    "voicebox": {
      "type": "http",
      "url": "http://127.0.0.1:17493/mcp"
    }
  }
}
```

Available tools: `voicebox_speak`, `voicebox_transcribe`, `voicebox_list_captures`, `voicebox_list_profiles`, `voicebox_dub_start`, `voicebox_dub_status`, `voicebox_dub_get_lines`, `voicebox_dub_export`.

---

## TTS Engine Reference

| Engine | Model key | Languages | Size | Notes |
|--------|-----------|-----------|------|-------|
| Qwen3-TTS 1.7B | `qwen-tts-1.7B` | 10 | ~3.5 GB | Highest quality, voice cloning |
| Qwen3-TTS 0.6B | `qwen-tts-0.6B` | 10 | ~1.2 GB | Lighter, faster |
| Qwen CustomVoice 1.7B | `qwen-custom-voice-1.7B` | 10 | ~3.5 GB | Preset speakers, instruct support |
| Qwen CustomVoice 0.6B | `qwen-custom-voice-0.6B` | 10 | ~1.2 GB | Preset speakers, instruct support |
| LuxTTS | `luxtts` | English | ~300 MB | CPU-friendly, 48 kHz |
| Chatterbox | `chatterbox-tts` | 23 | ~3.2 GB | Zero-shot cloning, multilingual |
| Chatterbox Turbo | `chatterbox-turbo` | English | ~1.5 GB | Paralinguistic tags `[laugh]` `[cough]` |
| TADA 1B | `tada-1b` | English | ~4 GB | HumeAI, 700s+ coherent audio |
| TADA 3B Multilingual | `tada-3b-ml` | 10 | ~8 GB | Multilingual, text-acoustic alignment |
| Kokoro 82M | `kokoro` | 8 | ~350 MB | CPU realtime, pre-built voices, Apache 2.0 |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide. Quick summary:

- Fork → feature branch → PR against `main`.
- Run `bun run check` (Biome) before pushing.
- Keep PRs focused — one feature or fix per PR.

---

## License

### Source code

Voicebox's own source code is released under the **MIT License** — see the [LICENSE](LICENSE) file.

### Distributed binaries

The installers and server archives bundle several **GPL-3.0** components (pedalboard, espeak-ng, phonemizer-fork, pykakasi, piper_phonemize). Those binaries are therefore distributed under the **GNU General Public License v3**. The full GPL-3.0 text is in [`legal/GPL-3.0.txt`](legal/GPL-3.0.txt).

The desktop app also ships `ffmpeg` and `ffprobe` as separate **LGPL** sidecar executables, built from source by `scripts/fetch_ffmpeg.py`.

A complete list of every bundled third-party package, its version, and its licence is in `THIRD_PARTY_NOTICES.md` (generated at release time and included inside each installer). The exact source archives for all GPL-3.0 components are attached to each GitHub release as `gpl-sources-<version>.tar.gz`.

For the full source offer see [`legal/SOURCE_OFFER.md`](legal/SOURCE_OFFER.md).

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

---

## Acknowledgements

Built on the shoulders of Qwen, Chatterbox, Kokoro, Whisper, Tauri, and the many open-source contributors who have sent PRs, translations, and bug reports.

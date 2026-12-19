<div align="center">

# Personal Assistant

**A native Mac menu bar app that records your meetings and turns every call into a searchable Markdown note.**

Auto-records **Google Meet**, **Zoom**, and **Microsoft Teams** with zero virtual audio drivers — transcribes live & diarized via ElevenLabs Scribe v2, summarizes with `claude -p` on your existing Claude subscription (no API key), and writes straight into your Obsidian / **[claude-note](https://github.com/crimeacs/claude-note)** vault.

[![macOS 15+](https://img.shields.io/badge/macOS-15%2B-000000?logo=apple)](Package.swift)
[![Swift](https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white)](Package.swift)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Companion to claude-note](https://img.shields.io/badge/companion-claude--note-2ea44f)](https://github.com/crimeacs/claude-note)

[Watch Demo](#demo) · [Install](#install) · [How It Works](#how-it-works) · [Pairs with claude-note](#pairs-with-claude-note) · [CLI](#cli)

</div>

---

<a id="demo"></a>

[![Personal Assistant: macOS meeting recorder and note-taker demo](docs/assets/demo.gif)](https://crimeacs.github.io/personal-assistant/)

**[▶ Watch the 60-second narrated demo with audio & captions](https://crimeacs.github.io/personal-assistant/)** · [Download MP4](https://github.com/crimeacs/personal-assistant/raw/main/docs/assets/demo.mp4) · [Captions (WebVTT)](docs/assets/demo.vtt)

---

## How it works

1. **Auto-record (zero virtual audio driver).** Captures your microphone and the meeting's system audio into two clean WAV tracks via native `ScreenCaptureKit`. Starts when you press Record (`⇧⌘R`) or automatically when a **Google Meet**, **Zoom**, or **Microsoft Teams** call goes live (10 s start confirmation, 5 min post-call grace; auto-record only stops recordings it started).
2. **Live dual-channel transcript.** Two ElevenLabs Scribe v2 Realtime sockets show **You** and **Them** live in the popover — strictly best-effort so recording never depends on network connectivity.
3. **Diarized final transcript.** After Stop, each channel runs through Scribe v2 with speaker diarization. Silent stretches are dropped, and speaker echo leaking into your mic (no headphones) is stripped automatically.
4. **Zero-API-key summary.** Runs `claude -p` on your existing Claude subscription to write the title, summary, decisions, action items, open questions, topics, and participants.
5. **Obsidian / `claude-note` Markdown note.** Writes one `type: meeting` note per call to `~/Documents/claude-notes/meetings/` (auto-named from your Google Calendar via `gws`; a typed title always wins). Notes you edit are never overwritten.

Each stage checkpoints its output in the recording folder and is never repeated. Failed stages retry with backoff up to 1 hour, crashed recordings recover from their WAVs on next launch, and raw audio is never deleted.

---

## Pairs with [`claude-note`](https://github.com/crimeacs/claude-note)

Personal Assistant is the free companion app to **[claude-note](https://github.com/crimeacs/claude-note)** — the local-first AI agent memory loop for **Claude Code**, **Codex**, **Google Antigravity**, and **OpenCode**.

Because every meeting lands as a clean `type: meeting` Markdown file inside `~/Documents/claude-notes/meetings/`, QMD indexes it automatically so your coding agents recall meeting decisions, specs, and action items **before** they write code.

---

## Install

**Requirements:** macOS 15+ (Sequoia), Xcode Command Line Tools (`xcode-select --install`), [ElevenLabs](https://elevenlabs.io) API key for transcription, and the [Claude CLI](https://code.claude.com/docs/en/overview) (`claude -p`) for summaries.

```bash
git clone https://github.com/crimeacs/personal-assistant.git ~/src/personal-assistant
cd ~/src/personal-assistant

bash Install.sh                           # build, sign, install to /Applications, open
personal-assistant configure-elevenlabs   # or Settings › Transcription
personal-assistant check
```

On the first recording, macOS asks for **Screen & System Audio Recording** and **Microphone** permissions. `Install.sh` signs the app with a stable local identity (`Personal Assistant Local Signing`), so macOS permissions survive rebuilds. It opens at login in the menu bar (toggleable in Settings).

## Where things are

| What | Where |
|---|---|
| Recordings (audio, transcripts, `summary.json`) | `~/Documents/Personal Assistant/recordings/<date>-<name>-<uuid>/` |
| Meeting notes | `~/Documents/claude-notes/meetings/` (Settings › Notes folder) |
| App log | `~/Library/Logs/Personal Assistant/app.log` (per recording: `capture.log`) |
| ElevenLabs key | macOS Keychain (`personal.assistant.elevenlabs`) |

## CLI

```bash
personal-assistant list
personal-assistant process [<folder>]                  # finish pending recordings now
personal-assistant redo <folder> summary|transcript
personal-assistant check
```

`PERSONAL_ASSISTANT_RECORDINGS` and `PERSONAL_ASSISTANT_NOTES` override the two folders (useful for isolated tests).

## Develop

```bash
swift build
swift test        # Swift Testing (13 tests; Command Line Tools are enough)
bash Install.sh
```

`Sources/PersonalAssistant/Core` holds capture, transcription, meeting detection, calendar lookup, summarization, and pipeline orchestration; `Sources/PersonalAssistant/App` holds the SwiftUI menu bar app. `swift scripts/make-icon.swift Resources` redraws the icon.

---

MIT licensed.

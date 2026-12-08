<div align="center">

# Stickerly — Telegram Sticker Maker

**Native Rust + GPUI desktop studio for converting videos & images into Telegram stickers and publishing packs directly via MTProto.**

![Rust](https://img.shields.io/badge/Rust-1.80+-0a0a0a?style=flat&logo=rust&logoColor=fafafa)
![GPUI](https://img.shields.io/badge/UI-GPUI%20(120Hz)-0a0a0a?style=flat)
![MTProto](https://img.shields.io/badge/Telegram-MTProto%20(grammers)-0a0a0a?style=flat&logo=telegram&logoColor=fafafa)
![Security](https://img.shields.io/badge/Vault-DPAPI%20%2B%20AES--256--GCM-0a0a0a?style=flat)
![Platform](https://img.shields.io/badge/Platform-Windows-0a0a0a?style=flat)

</div>

---

Stickerly is a ground-up native Rust desktop application built for high-volume Telegram sticker creation. It replaces Electron, Python, ImageMagick, and local HTTP bridges with a single **~25 MB GPU-accelerated executable** that handles 1,000+ file queues smoothly at 60Hz–120Hz+ with zero telemetry.

## Features

### Video Studio
- **Adaptive Two-Pass VP9 WEBM Encoder**: Automatically converges video stickers to `512px` max side and strictly `< 256 KB` using two-pass `libvpx-vp9` (preserving transparency via `yuva420p` when present), with CRF stepping, oscillation midpoint detection, plateau handling, and bitrate fine-tuning.
- **Built-in WEBM Hex-Editor**: Optional automatic or standalone binary duration patching for `> 3s` video stickers so `@stickers` accepts them without trimming.
- **Built-in GPU Player & Inspector**: Click any video thumbnail to play smoothly in-app or open **Details** for full `ffprobe` codec, resolution, duration, bitrate, pixel format, and Telegram compliance checks.

### Image Studio
- **Pure-Rust Image Pipeline**: Native `image` + `webp` conversion to `512px` PNG or WebP strictly `<= 512 KB` with automatic quality fallback (no ImageMagick required).
- **Live GPU Preview & Zoom Lightbox**: Instant preview canvas with image dimensions, alpha detection, and file size readouts plus `50 / 70 / 85 / 95` quality presets.

### Sticker Bot (`@stickers` Automation)
- **Direct MTProto Client (`grammers`)**: Connects directly as your Telegram user account to create new video/static packs (`/newvideo`, `/newpack`) or append to existing packs (`/addsticker`).
- **Reliable Bot Conversation Engine**: Never-cancelled background update pump paired with message-ID history fallback so `@stickers` replies are never missed.
- **Categorized + Custom Paste Emoji Picker**: 8 built-in emoji categories, bulk assignment (`Set emoji`, `Apply all`, `Random`, `Sequential`), plus direct custom emoji paste/input (`Paste` button, `Ctrl+V`, or Windows `Win + .`) supporting ZWJ sequences and multi-emoji strings.
- **Strict Pack Validation**: Enforces Telegram's 120-sticker pack limit, prevents mixing video and static stickers in the same pack, and validates pack short URL names live.

### Performance & Control
- **120Hz Virtualized Queues**: Built on GPUI `uniform_list` with zero-syscall imports (`< 1 ms` for 1,000+ files) and a real-time GPU `canvas` scrollbar supporting smooth drag scrubbing.
- **Bounded LIFO GPU Thumbnails**: Visible-row lazy thumbnail extraction (`112×112` cover-cropped BGRA) on a 4-worker LIFO queue with a 256-entry LRU cache (~12.8 MB max VRAM) and automatic GPU texture reclamation.
- **Unified Pause / Resume / Cancel**: Every background worker (video encoding, hex-editing, image conversion, and Telegram pack publishing) obeys real-time cooperative **Pause**, **Resume**, and **Cancel**—immediately stopping child `ffmpeg` PIDs or cleanly sending `/cancel` / `/done` to `@stickers` with zero runaway background work.

### Security & Privacy
- **Windows DPAPI + AES-256-GCM Vault**: Both your Telegram credentials and saved account presets are encrypted at rest with AES-256-GCM using `BCryptGenRandom` nonces, with the 256-bit master key protected by Windows DPAPI (`CryptProtectData`) bound to your Windows user account.
- **Privacy-First Credential UI**: API ID, API Hash, Phone Number, and 2FA fields start masked by default with per-field **Show / Hide**, **Copy**, and **Show all / Hide all** controls, and automatically re-mask whenever the modal closes.
- **Persistent Session Reuse & Clean Disconnect**: Per-phone SQLite sessions are reused across restarts to avoid repeated SMS codes and Telegram rate limits, and active MTProto connections cleanly flush and disconnect whenever the app closes.
- **Zero Telemetry**: 100% local processing and local stats—no analytics, tracking, or background phone-home requests.

---

## Architecture

```text
.
├── Cargo.toml                  # Rust workspace definition
└── crates/
    ├── core/                   # Headless engine (`sticker-core`)
    │   └── src/
    │       ├── video.rs        # Two-pass VP9 converter, ffprobe metadata, WEBM hex-editor
    │       ├── image.rs        # Pure-Rust 512px PNG/WebP converter (<= 512 KB)
    │       ├── telegram.rs     # MTProto client, never-cancelled update pump, session manager
    │       ├── bot.rs          # @stickers state machine with Pause/Resume/Cancel
    │       ├── credentials.rs  # Windows DPAPI + AES-256-GCM vault & FileLock
    │       ├── presets.rs      # Encrypted multi-account preset store
    │       ├── tasks.rs        # Cooperative JobControl & child-PID termination
    │       ├── stats.rs        # Local counters
    │       ├── logging.rs      # Rotating local log channels
    │       └── paths.rs        # Native OS data/temp paths & validation
    ├── app/                    # Native GPUI desktop application (`sticker-app`)
    │   └── src/
    │       ├── main.rs         # Shell, frameless titlebar, sidebar, worker bridge
    │       ├── theme.rs        # Smoked-mono design tokens
    │       ├── ui.rs           # Spring-animated controls, 120Hz scrollbar, TextInput
    │       ├── thumbnails.rs   # Bounded LIFO GPU thumbnail decoder
    │       ├── media_player.rs # GPU video playback stream & file details inspector
    │       ├── assets.rs       # Embedded monochrome thin-stroke SVG icons
    │       └── views/          # Video Studio, Image Studio, Sticker Bot & modals
    └── cli/                    # Headless CLI test harness (`sticker-cli`)
```

---

## Getting Started

### Prerequisites
1. **Rust toolchain** (stable, `x86_64-pc-windows-msvc` on Windows): [rustup.rs](https://rustup.rs)
2. **FFmpeg & FFprobe** available on your system `PATH` (required for Video Studio and video thumbnails):
   ```powershell
   winget install Gyan.FFmpeg
   ```
3. **Telegram API credentials** (for Sticker Bot): obtain your `API ID` and `API Hash` from [my.telegram.org](https://my.telegram.org).

### Build & Run (Release)
Always run the `--release` build for full 60Hz/120Hz+ UI smoothness and video thumbnail speed:

```powershell
git clone https://github.com/RohitPoul/Stickerly-Telegram-Sticker-Maker.git
cd Stickerly-Telegram-Sticker-Maker
cargo build --release -p sticker-app
.\target\release\sticker-app.exe
```

### Run Core Unit Tests
```powershell
cargo test -p sticker-core
```

---

## Keyboard Shortcuts

| Context | Shortcut | Action |
|---|---|---|
| Any open modal | `Esc` | Close the topmost modal (or click dimmed backdrop) |
| Emoji Selection modal | `Ctrl + V` | Paste emoji(s) directly from clipboard |
| Emoji Selection modal | `Win + .` | Open Windows emoji picker while input is focused |
| Emoji Selection modal | `Enter` | Apply selected emoji and close modal |
| Any text input | `Ctrl + V` / `Ctrl + C` / `Ctrl + Backspace` | Paste, copy (when unmasked), or clear field |

---

## Local Data Locations (Windows)

All persistent state is stored cleanly inside your user profile:

- **Encrypted Credentials & DPAPI Key**: `%APPDATA%\StickerMaker\credentials\`
- **Encrypted Account Presets**: `%APPDATA%\StickerMaker\config\telegram_presets.json`
- **Telegram Sessions (SQLite)**: `%APPDATA%\StickerMaker\sessions\`
- **Local Stats & Logs**: `%APPDATA%\StickerMaker\database\` and `%APPDATA%\StickerMaker\logs\`
- **Default Converted Outputs**: `%TEMP%\StickerMaker\output\` (source media folders are never modified)

---

## Notes
- **Telegram Rate Limits**: Logging in repeatedly with fresh sessions can trigger Telegram FloodWait limits. Use **Disconnect** (which preserves your saved session file) instead of **Reset session** unless you intentionally want to sign out and re-authenticate.
- **Video Sticker Duration**: Telegram enforces a 3-second limit on video stickers. Keep **Auto hex-edit** enabled in Video Studio (or run **Hex-edit only** on existing `.webm` files) for clips longer than 3 seconds.

<div align="center">

<img src="assets/stickerly.png" width="112" height="112" alt="Stickerly Logo" />

# Stickerly

**Native Rust + GPUI desktop studio for converting videos & images into Telegram stickers and publishing packs directly via MTProto.**

[![Release](https://img.shields.io/github/v/release/RohitPoul/Stickerly-Telegram-Sticker-Maker?style=flat&color=0a0a0a&label=Release)](https://github.com/RohitPoul/Stickerly-Telegram-Sticker-Maker/releases/latest)
[![Rust](https://img.shields.io/badge/Rust-Native-0a0a0a?style=flat&logo=rust&logoColor=fafafa)](https://github.com/RohitPoul/Stickerly-Telegram-Sticker-Maker/releases/latest)
[![GPUI](https://img.shields.io/badge/UI-GPUI%20(120Hz)-0a0a0a?style=flat)](https://github.com/RohitPoul/Stickerly-Telegram-Sticker-Maker/releases/latest)
[![MTProto](https://img.shields.io/badge/Telegram-MTProto-0a0a0a?style=flat&logo=telegram&logoColor=fafafa)](https://github.com/RohitPoul/Stickerly-Telegram-Sticker-Maker/releases/latest)
[![Vault](https://img.shields.io/badge/Vault-DPAPI%20%2B%20AES--256--GCM-0a0a0a?style=flat)](#security--privacy)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0a0a0a?style=flat)](https://github.com/RohitPoul/Stickerly-Telegram-Sticker-Maker/releases/latest)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-0a0a0a?style=flat)](LICENSE)

[Download](#download--install) · [Features](#features) · [Updater](#installer--differential-auto-updater) · [Security](#security--privacy) · [Shortcuts](#keyboard-shortcuts) · [FAQ](#troubleshooting--faq)

</div>

---

**Stickerly** is the ground-up native Rust successor to [Telegram-Sticker-Maker-And-Auto-Uploader](https://github.com/RohitPoul/Telegram-Sticker-Maker-And-Auto-Uploader). Built directly on GPUI and MTProto, it replaces Electron, Node.js, Python, ImageMagick, and local HTTP bridges with a single **GPU-accelerated Windows application** that processes 1,000+ file queues smoothly at 60Hz–120Hz+ with **zero telemetry**.

## Download & Install

Grab the latest Windows x64 release from **[GitHub Releases](https://github.com/RohitPoul/Stickerly-Telegram-Sticker-Maker/releases/latest)**:

| Package | Description | Size | Download |
|---|---|---|---|
| **Windows Installer** *(Recommended)* | Custom smoked-mono GPUI setup (`Stickerly-Setup-v1.0.0.exe`). Per-user install (no admin prompt), Desktop & Start Menu shortcuts, FFmpeg check, and built-in uninstaller. | ~24 MB | [**Download Installer**](https://github.com/RohitPoul/Stickerly-Telegram-Sticker-Maker/releases/download/v1.0.0/Stickerly-Setup-v1.0.0.exe) |
| **Portable Archive** | Standalone ZIP (`Stickerly-v1.0.0-windows-x86_64.zip`) — extract anywhere and launch `Stickerly.exe`. | ~11 MB | [**Download Portable ZIP**](https://github.com/RohitPoul/Stickerly-Telegram-Sticker-Maker/releases/download/v1.0.0/Stickerly-v1.0.0-windows-x86_64.zip) |
| **Checksums & Manifest** | SHA-256 verification sums and differential update manifest. | — | [**View Release Assets**](https://github.com/RohitPoul/Stickerly-Telegram-Sticker-Maker/releases/latest) |

> [!TIP]
> **Incremental in-app updates:** Once installed, click **Update** in the top bar anytime—Stickerly checks `release-manifest.json`, skips unchanged files, and downloads only compact binary `.delta` patches (typically ~85–95% smaller than re-downloading the full app).
>
> **FFmpeg:** Required only for **Video Studio** & video thumbnails. If not already installed, click **Install FFmpeg** inside Stickerly Setup or run `winget install Gyan.FFmpeg`.

---

## Why Stickerly?

| Capability | Legacy App (Electron + Python) | **Stickerly (Native Rust + GPUI)** |
|---|---|---|
| **Distribution** | Bundled Chromium + Node + Python + ImageMagick (~250+ MB) | Single native binary **`Stickerly.exe`** + system `ffmpeg` |
| **Queue Performance** | DOM list rendering slows down on large batches | 120Hz virtualized queues (`< 1 ms` import for 1,000+ files) |
| **Thumbnails & Media** | External preview bridges & heavy RAM growth | Bounded 4-worker LIFO GPU thumbnail cache (`~12.8 MB` max VRAM) + built-in GPU player |
| **Image Conversion** | Requires ImageMagick installation | 100% pure-Rust PNG & WebP pipeline (zero external image tools) |
| **Telegram Automation** | Python/Telethon over local HTTP server | Direct in-process MTProto with reliable push + history fallback |
| **Job Control** | Limited stop handling | Unified cooperative **Pause / Resume / Cancel** with immediate PID & `/cancel` cleanup |
| **Updates** | Re-download entire installer | In-app **differential & binary delta updater** with SHA-256 verification |
| **Credential Storage** | Base64 key file + plaintext presets | **Windows DPAPI + `BCryptGenRandom` + AES-256-GCM** for credentials & presets |
| **Privacy** | Background analytics sync | **100% local — zero telemetry** |

---

## Features

### Video Studio
- **Adaptive Two-Pass VP9 WEBM Encoder**: Automatically converges video stickers to `512px` max dimension, `<= 30 fps`, no audio, and strictly `< 256 KB` (`254 KB` target) using two-pass `libvpx-vp9`. Preserves alpha transparency (`yuva420p`) automatically with CRF stepping, oscillation midpoint detection, plateau recovery, and bitrate fine-tuning.
- **Built-in WEBM Duration Hex-Editor**: Optional automatic post-conversion patching or standalone batch hex-editing for video clips longer than 3 seconds so `@stickers` accepts them without trimming.
- **In-App GPU Player & Metadata Inspector**: Click any video thumbnail to play directly inside Stickerly, or open **Details** for full `ffprobe` codec, resolution, duration, FPS, bitrate, pixel format, and Telegram compliance checks.

### Image Studio
- **Pure-Rust Sticker Pipeline**: Converts `PNG`, `JPG`, `WebP`, `GIF`, `BMP`, `TIFF`, and `AVIF` directly to `512px` PNG or WebP strictly `<= 512 KB` with automatic quality stepping—no ImageMagick required.
- **Live GPU Preview & Lightbox**: Instant preview panel displaying dimensions, transparency detection, and output file size alongside `50 / 70 / 85 / 95` quality presets.

### Sticker Bot (`@stickers` Automation)
- **Direct MTProto Client**: Authenticates as your Telegram user account (phone code + 2FA cloud password support) to create new video packs (`/newvideo`), static packs (`/newpack`), or append stickers to existing packs (`/addsticker`).
- **Reliable Conversation Engine**: Never-cancelled background update pump anchored to `@stickers` DM message IDs with throttled history fallback so replies are never missed.
- **Categorized + Custom Paste Emoji Picker**: 8 built-in categories with bulk actions (`Set emoji`, `Apply all`, `Random`, `Sequential`) plus editable emoji input supporting `Paste`, `Ctrl+V`, and Windows `Win + .` for ZWJ sequences and multi-emoji Telegram strings.
- **Strict Telegram Pack Guards**: Enforces Telegram's 120-sticker pack limit, prevents mixing `.webm` video stickers with static images in one pack, and validates pack short URL names live.

### Real-Time Worker Control
- **Unified Pause / Resume / Cancel**: Every background job (video encoding, hex-editing, image conversion, and Telegram pack publishing) obeys real-time cooperative pause, resume, and cancel.
- **Zero Runaway Background Work**: Pausing holds immediately before the next pass/file/sticker; cancelling terminates active `ffmpeg` child processes immediately or cleanly sends `/cancel` (or `/done` when appending to an existing pack after stickers were added) to `@stickers`.

### Installer & Differential Auto-Updater
- **Custom Smoked-Mono GPUI Installer (`Stickerly-Setup.exe`)**: Per-user installation under `%LOCALAPPDATA%\Programs\Stickerly` (zero admin prompt), Desktop & Start Menu shortcuts, FFmpeg readiness check, Windows Installed Apps registration, and matching built-in uninstaller that preserves your saved Telegram session by default.
- **Partial & Binary Delta In-App Updater**: Click **Update** in the top bar to compare local file SHA-256 hashes against the latest GitHub Release `release-manifest.json`. Unchanged files are skipped (`0 B`), changed binaries download only a compact binary `.delta` patch, every reconstructed file is SHA-256 verified before swap, and version/file history is tracked locally.

### Security & Privacy
- **Windows DPAPI + AES-256-GCM Vault**: Both credentials and multi-account presets are encrypted at rest using AES-256-GCM with fresh 96-bit OS CSPRNG nonces (`BCryptGenRandom`), while the 256-bit master key is sealed via Windows DPAPI (`CryptProtectData`) tied to your Windows user account.
- **Masked-by-Default Credential UI**: API ID, API Hash, Phone Number, and 2FA password fields open masked by default with per-field **Show / Hide**, **Copy**, and **Show all / Hide all**, and automatically re-mask whenever the modal closes.
- **Persistent Session Reuse & Graceful Disconnect**: Per-phone SQLite sessions are reused across launches to avoid repeated SMS codes and FloodWait limits, and active MTProto connections flush and disconnect cleanly on app exit.
- **Zero Telemetry**: 100% local processing and local stats—no analytics, tracking, or background phone-home requests.

---

## Keyboard Shortcuts

| Context | Shortcut | Action |
|---|---|---|
| Any open modal | `Esc` | Close the topmost modal (or click the dimmed backdrop) |
| Emoji picker modal | `Ctrl + V` | Paste emoji(s) directly from clipboard |
| Emoji picker modal | `Win + .` | Open the native Windows emoji picker while input is focused |
| Emoji picker modal | `Enter` | Apply selected emoji and close modal |
| Any text input | `Ctrl + V` / `Ctrl + C` / `Ctrl + Backspace` | Paste, copy (when unmasked), or clear field |

---

## Local Data Locations (Windows)

All persistent state is stored inside your local user profile—source media folders are never modified:

| Data | Path |
|---|---|
| Installed Application | `%LOCALAPPDATA%\Programs\Stickerly\` |
| Encrypted Credentials & DPAPI Master Key | `%APPDATA%\Stickerly\credentials\` |
| Encrypted Multi-Account Presets | `%APPDATA%\Stickerly\config\telegram_presets.json` |
| Persistent Telegram Sessions (SQLite) | `%APPDATA%\Stickerly\sessions\` |
| Local Statistics & Rotating Logs | `%APPDATA%\Stickerly\database\` & `%APPDATA%\Stickerly\logs\` |
| Default Converted Media Outputs | `%TEMP%\Stickerly\output\` |

> [!NOTE]
> **Upgrading from the legacy app?** On first launch, Stickerly automatically and non-destructively migrates any existing sessions, DPAPI credentials, presets, and stats from `%APPDATA%\StickerMaker\` into `%APPDATA%\Stickerly\` so you don't need to log in again.

---

## Troubleshooting & FAQ

<details>
<summary><strong>Telegram FloodWait / Avoiding repeated login codes</strong></summary>

Requesting fresh login codes repeatedly can trigger Telegram `FloodWait` cooldowns. Once connected, Stickerly saves a persistent per-phone SQLite session and reuses it automatically on reconnect. Use **Disconnect** (which closes the socket while keeping your session file intact) rather than **Reset session** unless you intentionally want to sign out and re-authenticate.

</details>

<details>
<summary><strong>Video stickers longer than 3 seconds</strong></summary>

Telegram enforces a 3-second maximum duration on video stickers. Leave **Auto hex-edit** enabled in Video Studio (or run **Hex-edit only** on existing `.webm` files) to patch container duration metadata so `@stickers` accepts the clip without trimming.

</details>

<details>
<summary><strong>FFmpeg / FFprobe not detected</strong></summary>

Install FFmpeg (`winget install Gyan.FFmpeg` or via the **Install FFmpeg** button inside Stickerly Setup) and restart Stickerly so the updated `PATH` takes effect.

</details>

---

## License

Stickerly is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](LICENSE) for full terms.

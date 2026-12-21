# DeepAI_Bloody_Bridge

> **[TODO: One-line description — e.g., A local bridge/proxy connecting DeepAI to OpenAI-compatible clients.]**

## Overview

`DeepAI_Bloody_Bridge` (`DeepAIBridge`) is a Windows desktop utility that **[TODO: briefly describe what problem it solves, which apps/clients it connects to, and how requests are routed]**.

## Features

- **No Python Setup Required:** Pre-packaged Windows x64 executables (both standalone one-file and portable builds).
- **Desktop GUI:** Built-in graphical interface for managing the bridge.
- **Persistent JSON Configuration:** Configurable via `DeepAIBridge-data/config.json`.
- **Model Name Fallback (`v0.4.2`):** **[TODO: briefly describe how model name fallback behaves]**.
- **[TODO: Add core features — e.g., local HTTP/HTTPS endpoint, streaming support, auth/token handling, logging]**

## Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **Dependencies:** None required for pre-built releases (Python 3.12 runtime, OpenSSL, and libraries are bundled).

## Installation & Quick Start

Download the latest release archive (`DeepAIBridge_v0.4.2_2026-12-19T212915Z_model-name-fallback.zip`) from the **[Releases](../../releases)** page and extract it.

Two Windows builds are included—pick the one that fits your workflow:

### Option 1: Portable Build (Recommended)
Faster startup and keeps all runtime files and config in one directory.

1. Open the `DeepAIBridge_v0.4.2_portable/` folder.
2. Review or edit `DeepAIBridge-data/config.json` if needed.
3. Run `DeepAIBridge.exe`.

```text
DeepAIBridge_v0.4.2_portable/
├── DeepAIBridge.exe
├── DeepAIBridge-data/
│   └── config.json
└── _internal/              # Bundled runtime & dependencies (do not delete)
```

### Option 2: Standalone One-File Build
Single executable with no extra folders to move around (takes a few extra seconds to unpack on launch).

1. Move `DeepAIBridge_v0.4.2_onefile.exe` to your preferred folder.
2. Run `DeepAIBridge_v0.4.2_onefile.exe`.

> **Note on Windows SmartScreen / Antivirus:** Because these executables are unsigned PyInstaller builds, Windows Defender SmartScreen may show a warning on first launch. Click **More info → Run anyway** if you trust the build, or build from source.

## Configuration

Settings are stored in `DeepAIBridge-data/config.json`.

```json
{
  "TODO": "Paste your sanitized config.json structure here"
}
```

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `TODO` | `string` | `""` | **[TODO: Describe each config option]** |

## Usage

1. Launch `DeepAIBridge.exe` (or `DeepAIBridge_v0.4.2_onefile.exe`).
2. **[TODO: Enter credentials / API key / session settings, if applicable.]**
3. **[TODO: Start the bridge and point your client to `http://127.0.0.1:<PORT>/v1` or the relevant local address.]**
4. **[TODO: Specify which model name(s) to select in the client.]**

## Changelog

### `v0.4.2` (2026-12-19)
- Added `model-name-fallback` handling (**[TODO: add specifics]**).

## Disclaimer

This project is an independent third-party tool and is not affiliated with, endorsed by, or officially connected to DeepAI. Use at your own risk and in accordance with DeepAI's Terms of Service.

## License

**[TODO: Add license — e.g., MIT, GPL-3.0, or Unlicense.]**

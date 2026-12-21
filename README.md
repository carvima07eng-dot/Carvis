# Carvis

**English** | [Español](README.es.md)

[![CI](https://github.com/carvima07eng-dot/Carvis/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/carvima07eng-dot/Carvis/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/carvima07eng-dot/Carvis)](https://github.com/carvima07eng-dot/Carvis/releases/latest)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)

Carvis is a Windows desktop assistant. Press **Alt+Space** to ask about a document or request an action. Inference runs on your PC when you select a local [Ollama](https://ollama.com) model. Downloads and optional integrations can use the network. Review permissions before connecting MCP servers or plugins.

![Carvis on Windows 11](docs/screenshot.png)

## What it does

- **Talks with you** — streaming answers with formatting and code. History is stored encrypted, and you can use your voice (Whisper and Piper, also local).
- **Searches your notes** — reads your PDF, Word, Excel and PowerPoint files and answers citing the file and the page each fact comes from.
- **Organises your day** — reminders, timers and routines ("study mode" opens VS Code and your notes folder, then lowers the volume).
- **Looks at your screen** — capture a region and ask what the error says, or copy its text with OCR. It also handles files, programs, windows, volume and music, and almost everything can be undone.

## Requirements

- 64-bit Windows 10 or 11. Windows 11 uses the Mica backdrop.
- An NVIDIA GPU with 8 GB of VRAM or more (12 GB recommended). It runs without a GPU, but much slower.
- About 7 GB of disk for the models. Voice adds 0.5–2 GB; vision adds 6 GB.

## Install

1. Install [Ollama](https://ollama.com/download). The Carvis setup can also install it for you with winget.
2. Download `CarvisApp-win-Setup.exe` from the [latest release](https://github.com/carvima07eng-dot/Carvis/releases/latest) and verify it before opening. No administrator rights required.
3. Follow the first-run wizard: it checks Ollama, downloads the models, asks which folders it may read and lets you try the shortcut.

> The 1.1.0 installer is unsigned. Run `Get-FileHash .\CarvisApp-win-Setup.exe -Algorithm SHA256` in PowerShell and compare the result with the SHA-256 for the same asset on GitHub Releases. If you cannot verify it, the values differ or Windows warns you, stop. You can review and build the source using the development instructions below.

Everything else — shortcuts, commands such as `/liberar`, voice, screenshots, settings and privacy — is in the **[user manual](docs/MANUAL.md)** (currently in Spanish). If something fails, see [troubleshooting](docs/TROUBLESHOOTING.md).

## Security and privacy

- Anything that changes something is confirmed first. Deleting, shutting down and running scripts always ask.
- Text that comes from websites or documents is marked as **external origin** to distinguish it from your instructions.
- The less mature features (PowerShell, MCP servers, plugins, always-on listening) live in **Settings → Experimental** and ship switched off.

Details are in [SECURITY.md](SECURITY.md).

## Development

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```powershell
git clone https://github.com/carvima07eng-dot/Carvis.git
cd Carvis
dotnet run --project src/Carvis.App
dotnet test
```

- [CONTRIBUTING.md](CONTRIBUTING.md): how to propose changes, style and the design system.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): how it is built and how to add a tool.
- [docs/PERFORMANCE.md](docs/PERFORMANCE.md): metrics, GPU usage and the multimodal model.
- Evaluation against the real model (80 sentences, per-category report): `dotnet run --project tests/Carvis.Evals -- --report report.md`
- [CHANGELOG.md](CHANGELOG.md) · [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)

## License

[MIT](LICENSE) © 2026 Carlos Vidal Marín. Library, model and voice licenses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Note: some Piper voices are licensed for non-commercial use only.

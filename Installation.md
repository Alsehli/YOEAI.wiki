# Installation

## Choose your edition

- **Lite:** compatible NVIDIA GPU with 8GB VRAM; use the Lite installer and matching source archive.
- **Normal:** 16GB GPU development target; use the Normal installer and matching source archive.

[Download the Windows preview](https://github.com/Alsehli/YOEAI/releases/tag/v2.0.20261028-windows-preview). Read the release notes and compare SHA-256 against SHA256SUMS-WINDOWS.txt before running a download.

```powershell
Get-FileHash .\YOEAI-Lite-Setup-2.0.2.exe -Algorithm SHA256
```

Installers are unsigned. Do not disable Windows security protections. Matching model weights are not embedded: first setup requires the matching offline kit files or internet access for downloads. Keep the application folder intact. Back up your existing profile before replacing an older installation.

## Prerequisites and optional components

Use the official Microsoft Visual C++ x64 runtime if a missing MSVCP140.dll error occurs. This is the redistributable, not the full Visual Studio development environment. See [[Troubleshooting]].

Voice, Image Turbo, Design, video, Ghidra/JDK and Unity are separate optional runtimes, with their own hardware, storage and license requirements. Installing the shell does not qualify them all. Do not download duplicate weights or copy another machine's process-ownership records.

[Detailed Windows installation guide](https://github.com/Alsehli/YOEAI/blob/main/docs/WINDOWS-DOWNLOADS.md) · [Source setup](https://github.com/Alsehli/YOEAI/blob/main/docs/SETUP.md) · [[Home]]

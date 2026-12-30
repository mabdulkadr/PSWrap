<div align="center">

# 📦 PSWrap

**PowerShell script to EXE compiler**

A WPF tool that wraps `.ps1` scripts into native Windows executables — with Authenticode signing, icon embedding, and companion bundling built in.

[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=flat-square&logo=powershell&logoColor=white)](https://learn.microsoft.com/en-us/powershell/)
[![Platform](https://img.shields.io/badge/Windows-10%2F11-0F172A?style=flat-square)](#️-requirements)
[![UI](https://img.shields.io/badge/UI-WPF-3B82F6?style=flat-square)](#-usage)
[![CI](https://github.com/mabdulkadr/PSWrap/actions/workflows/ci.yml/badge.svg)](https://github.com/mabdulkadr/PSWrap/actions)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](#-license)

</div>

---

## 📋 Overview

**PSWrap** is a desktop application that compiles PowerShell scripts into standalone Windows executables using in-process C# CodeDOM compilation, with no external packers, Base64 blobs, or temp files. Your script is embedded as a managed resource and relaunched by native .NET hosting when the EXE runs.

You can also generate your own code-signing certificate chain, sign the output with Authenticode (optional RFC 3161 timestamping), bundle companion files as embedded resources, and embed a custom icon. All of it happens in one window.

> **Repo:** [github.com/mabdulkadr/PSWrap](https://github.com/mabdulkadr/PSWrap)

## ✨ Features

### Compilation Engine

- In-process CodeDOM compilation with automatic `csc.exe` fallback on PowerShell Core 7.x
- Script embedded as a managed resource, which keeps decompilation clean and avoids temp extraction
- Async, non-blocking builds with progress feedback
- Full assembly metadata: version, description, product, copyright, company, trademark
- Options: GUI vs Console output, suppress output/error streams, UAC manifest, config file, platform target, apartment state

### Certificate Signing

- Generates a self-signed Root CA + Code Signing certificate chain using pure .NET cryptography
- Signs executables with Authenticode, with optional RFC 3161 timestamping
- Ships with ready-to-use sample certificates in `cert\`

### Bundling & Icons

- Embed entire companion folders as resources, with selective inclusion checkboxes
- Custom `.ico` embedding, or automatic conversion from PNG/JPG/BMP/GIF
- Built-in default icon when none supplied

### Smart Detection & UI

- Selecting a project folder auto-detects the `.ps1` source and `.ico` icon
- Dark/Light theme using Tailwind Slate tokens with instant switching
- Toast notifications, KPI stat cards (Last Compile, Source Size, OS Target, Output Type, PS Version)
- Drag & drop `.ps1` files straight onto the window
- Live log viewer inside the app
- Persistent settings: theme, paths, and build config saved to `%APPDATA%\PSWrap\settings.json`

## 📸 Screenshots

![PSWrap main window — Script to EXE Compiler with the four-step wizard, source files, and bundled files grid](images/Screenshot.png)

*Main window (light theme): the four-step wizard, source files form, bundled files grid, and the CertSign page in the sidebar.*

## ⚙️ Requirements

| Requirement | Details |
|---|---|
| **Operating System** | Windows 10 / Windows 11 |
| **PowerShell** | Windows PowerShell 5.1, or PowerShell 7.x (`csc.exe` fallback) |
| **.NET Framework** | 4.7.2+ (included with Windows 10/11) |
| **Admin rights** | Only for the TrustRoot option (installs the CA into Trusted Root) |

## 🚀 Installation

This repository ships source scripts only — no prebuilt executables are committed. Download or clone the repository:

```powershell
git clone https://github.com/mabdulkadr/PSWrap.git
cd PSWrap
```

To build a standalone executable of PSWrap itself, compile `PSWrap.ps1` with PSWrap and re-sign the result on your own machine.

## 💻 Usage

Run `Run-GUI.bat` from File Explorer, or launch from PowerShell:

```powershell
powershell.exe -STA `
  -File ".\PSWrap.ps1"
```

Or double-click `PSWrap.ps1`.

### Compile a script

1. Select Project Folder (optional): auto-detects your `.ps1` and `.ico`
2. Select Source Script: browse or drag-and-drop
3. Set Output Path: where the `.exe` will be written
4. Choose Icon (optional): `.ico`, or any image for auto-conversion
5. Configure (optional): metadata, output type, platform, bundling
6. Compile to EXE: runs async; watch progress in the live log
7. Sign (optional): generate a code-signing chain and sign with timestamp

## 🗂️ Project Structure

```text
PSWrap/
├── PSWrap.ps1                  # Entry point (console-hide P/Invoke + module loader)
├── Run-GUI.bat                 # Double-click launcher
├── config/
│   └── AppConstants.ps1        # Paths, version, metadata constants
├── src/                        # Core modules
│   ├── Environment.ps1         # Runtime checks (STA, .NET, assemblies)
│   ├── Logging.ps1             # Daily-rolling file logger
│   ├── WpfHelpers.ps1          # Brush/token/theme helpers
│   ├── Settings.ps1            # %APPDATA% settings load/save
│   ├── UiLoader.ps1            # XamlReader loader + theme engine
│   ├── EventHandlers.ps1       # All control event wiring
│   ├── Startup.ps1             # Restore settings, show window
│   └── Features/
│       ├── Compiler.ps1        # CodeDOM/csc.exe compile pipeline
│       ├── CertSign.ps1        # Root CA + code-signing generation
│       ├── LogViewer.ps1       # In-app log console
│       ├── SettingsDialog.ps1  # Build configuration dialog
│       └── AboutInfo.ps1       # About window
├── xaml/                       # PSWrap.xaml — external XAML fallback (see note below)
├── cert/                       # Certificate output folder (see below)
├── docs/                       # ABOUT.md, USER-GUIDE.md (shown in the About dialog)
├── images/                     # Screenshot.png, app-icon.png
└── logs/                       # Daily logs: PSWrap_yyyyMMdd.log (auto-created)
```

### How the pieces fit together

- **Entry point:** `PSWrap.ps1` is a thin launcher. It dot-sources `config/AppConstants.ps1` first, then the modules under `src/`.
- **UI loading:** at runtime the window XAML comes from a compressed copy embedded in `src/UiLoader.ps1` (preferred). `xaml/PSWrap.xaml` is the external fallback file, loaded only if the embedded copy is unavailable. Edit the XAML in `xaml/PSWrap.xaml`, then regenerate the embedded copy so both stay in sync.
- **Constants vs settings:** `config/AppConstants.ps1` holds fixed application constants (paths, version, metadata) and is read-only at runtime. `src/Settings.ps1` holds user preferences (theme, last-used paths, build configuration) and saves them as JSON to `%APPDATA%\PSWrap\settings.json`.
- **Certificates:** `src/Features/CertSign.ps1` generates the Root CA and code-signing certificates and writes them to the `cert\` folder (`PsWrapCert.ca.crt`, `PsWrapCert.sign.pfx`). The `.crt` committed in this repository is a sample generated earlier; generate your own chain before real use (see [Safety](#️-safety)).
- **Docs:** `docs/ABOUT.md` and `docs/USER-GUIDE.md` are the single source for the in-app documentation — `src/Features/AboutInfo.ps1` loads and renders them in the About dialog.

| Folder | Contents |
|---|---|
| `cert/` | `PsWrapCert.ca.crt` (sample CA certificate; the folder is also the output location for newly generated certificates) |
| `config/` | `AppConstants.ps1` (application constants) |
| `docs/` | `ABOUT.md` (About tab), `USER-GUIDE.md` (user guide tab) |
| `images/` | `Screenshot.png` (README screenshot), `app-icon.png` (application icon) |
| `src/` | Core modules and `src/Features/` feature modules |
| `xaml/` | `PSWrap.xaml` (external fallback for the embedded UI) |

## 🛡️ Safety

- Signing trust model: generated certificates are self-signed; distribute `PsWrapCert.ca.crt` to machines that must trust your signed EXEs, or use the TrustRoot option (admin) during generation
- The certificates in `cert\` are **samples** for testing. Generate your own chain before signing anything you distribute, and never trust a sample CA on production machines
- Antivirus false positives: unsigned or uncommon EXEs may be flagged; Authenticode signing reduces this
- Source of truth: always keep the original `.ps1`; treat compiled EXEs as build artifacts
- Execution policy: the compiled EXE hosts PowerShell itself, so target machines do not need script execution policy changes
- Compiled output inherits your script's behavior, so test in staging before distributing

## 📊 Logging & Exit Codes

```text
Logs:     <app root>\logs\PSWrap_yyyyMMdd.log   (daily rolling, auto-created)
Settings: %APPDATA%\PSWrap\settings.json
```

PSWrap is an interactive GUI tool; it does not define command-line exit codes.

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose changes.

## 👤 Author

**Mohammad Abdelkader Omar**
GitHub: [@mabdulkadr](https://github.com/mabdulkadr)
Website: [momar.tech](https://momar.tech)

Tool page: [PSWrap on momar.tech](https://www.momar.tech/p/ps-wrap-tool.html)

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## ⚠️ Disclaimer

This tool is provided as-is with no warranty of any kind. Test in a staging environment before deploying to production. The authors assume no liability for any damage or data loss resulting from its use.

---

<div align="center">

⭐ **If this tool saves you time, star the repo — it helps others find it.**

[Report an Issue](https://github.com/mabdulkadr/PSWrap/issues) · [momar.tech](https://momar.tech)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/mabdulkadrx)

</div>

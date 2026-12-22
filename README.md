# SuperOutlook Releases

Public release artifacts and auto-updater feed for **SuperOutlook** (**Linux x86_64** and **Windows 10/11 x86_64**).

Latest release: **[SuperOutlook v0.8.6](https://github.com/marcus-friction/SuperOutlook-releases/releases/tag/v0.8.6)** ([all releases](https://github.com/marcus-friction/SuperOutlook-releases/releases))

## Windows 10/11 (x86_64)

Download and run the latest installer:

- **[`SuperOutlook-0.8.6-windows-x86_64-setup.exe`](https://github.com/marcus-friction/SuperOutlook-releases/releases/download/v0.8.6/SuperOutlook-0.8.6-windows-x86_64-setup.exe)**

What it does:

- Installs per-user under `%LOCALAPPDATA%\SuperOutlook` (no admin/UAC prompt required)
- Native Rust (GPUI) desktop client with zero bundled browser overhead (uses system Edge WebView2 on demand for optional web-agent tabs; pre-installed on Windows 11)
- Registers SuperOutlook as an optional `mailto:` client under Windows **Settings → Default Apps**
- Enables silent background SHA-256-verified auto-updates (applied cleanly on restart)

> **Note (unsigned installer):** Verify the download against [`SHA256SUMS.txt`](https://github.com/marcus-friction/SuperOutlook-releases/releases/latest/download/SHA256SUMS.txt) if desired. On first launch, Windows Defender SmartScreen may show a warning — click **More info → Run anyway**.

To uninstall on Windows, use **Settings → Apps → Installed apps → SuperOutlook → Uninstall**.

## Fedora & Linux (x86_64)

### Install / Update (enables silent background auto-updates)

```sh
curl -fsSL https://github.com/marcus-friction/SuperOutlook-releases/releases/latest/download/install.sh | bash
```

Installs to `~/.local/lib/superoutlook`, creates `~/.local/bin/superoutlook`, `~/.local/share/applications/dev.superoutlook.desktop.desktop`, and hicolor app icons, and enables silent background updates without root privileges.

### Alternative Linux Bundles

Each [GitHub Release](https://github.com/marcus-friction/SuperOutlook-releases/releases/latest) also publishes:

- [`.AppImage`](https://github.com/marcus-friction/SuperOutlook-releases/releases/download/v0.8.6/SuperOutlook-0.8.6-linux-x86_64.AppImage) (portable; supports silent background in-place replacement)
- [`.rpm`](https://github.com/marcus-friction/SuperOutlook-releases/releases/download/v0.8.6/SuperOutlook-0.8.6-linux-x86_64.rpm) (Fedora system package; background downloads + SHA-256 verification, applies via `pkexec dnf`)
- [`.tar.gz`](https://github.com/marcus-friction/SuperOutlook-releases/releases/download/v0.8.6/SuperOutlook-0.8.6-linux-x86_64.tar.gz) (user-space binary archive used by `install.sh` and the background updater)

### Uninstall (Linux)

```sh
curl -fsSL https://github.com/marcus-friction/SuperOutlook-releases/releases/latest/download/uninstall.sh | bash
```

Pass `--purge` (`bash -s -- --purge`) to also remove local cache and config.

## Auto-Updater Feed & Checksums

- [`latest.json`](https://github.com/marcus-friction/SuperOutlook-releases/releases/latest/download/latest.json) — unified auto-updater manifest (Linux + Windows)
- [`SHA256SUMS.txt`](https://github.com/marcus-friction/SuperOutlook-releases/releases/latest/download/SHA256SUMS.txt) — SHA-256 checksums for all release assets

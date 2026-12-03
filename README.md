# SuperOutlook Releases

Public release artifacts and auto-updater feed for **SuperOutlook** (Linux x86_64).

## Install / Update on Fedora & Linux (enables silent background auto-updates)

```sh
curl -fsSL https://github.com/marcus-friction/SuperOutlook-releases/releases/latest/download/install.sh | bash
```

Installs to `~/.local/lib/superoutlook`, creates `~/.local/bin/superoutlook` and `~/.local/share/applications/superoutlook.desktop`, and enables silent background updates without root privileges.

## Alternative Bundles

Each [GitHub Release](https://github.com/marcus-friction/SuperOutlook-releases/releases/latest) also publishes:

- `.AppImage` (portable; supports silent background in-place replacement)
- `.rpm` (Fedora system package; background downloads + SHA-256 verification, applies via `pkexec dnf`)
- `latest.json` and `SHA256SUMS.txt`

## Uninstall

```sh
curl -fsSL https://github.com/marcus-friction/SuperOutlook-releases/releases/latest/download/uninstall.sh | bash
```

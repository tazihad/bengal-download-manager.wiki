# Installation

Bengal Download Manager works on Linux. Supported computer types:

- `x86_64` - 64-bit Intel or AMD
- `aarch64` / `arm64` - 64-bit ARM

## Install from Snap Store (easiest)

Open a terminal and run:

```bash
sudo snap install bengal-download-manager
```

## Install from Flathub

```bash
flatpak install flathub bd.com.zihad.BengalDownloadManager
```

Or install from our online repository:

```bash
flatpak install --user https://zihad.com.bd/bengal-download-manager/bengal-download-manager.flatpakref
```

## Install AppImage

1. Download the AppImage file from the [Latest Release](https://github.com/tazihad/bengal-download-manager/releases/latest).
2. Make it runnable:

```bash
chmod +x bengal-download-manager-*-x86_64.AppImage
```

3. Open it:

```bash
./bengal-download-manager-*-x86_64.AppImage
```

## Run from source (for developers)

You need Python 3.10 or newer and the Qt6 libraries.

```bash
git clone https://github.com/tazihad/bengal-download-manager.git
cd bengal-download-manager
uv venv
uv pip install -e ".[dev]"
uv run python src/main.py
```

Command-line options:

| Option | What it does |
|--------|--------------|
| (none) | Normal mode |
| `--debug` | Extra logging for troubleshooting |
| `--verbose` | Full detailed logging |
| `--debug --verbose` | Everything logged |
| `--minimized` | Start hidden in the system tray |

# Building from Source

You can build Bengal Download Manager yourself if you want to try the latest code.

## What you need

- Python 3.10 or newer
- Qt6 libraries
- Aria2 (optional but recommended)
- CMake 3.12 or newer
- PyInstaller

## Install on Ubuntu or Debian

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv aria2 libqt6gui6 cmake
```

## Build steps

```bash
git clone https://github.com/tazihad/bengal-download-manager.git
cd bengal-download-manager
uv venv
uv pip install -e ".[dev]"
cmake -B build -S .
cmake --build build
```

The finished file is at `build/dist/bengal-download-manager`.

## Build a Flatpak package

```bash
bash scripts/build_flatpak.sh
```

## Build a Snap package

```bash
sudo snap install snapcraft --classic
bash scripts/build_snap.sh
```

# Getting Started

Get VN Video Editor running on Linux in under a minute.

## 1. Download

Grab the latest `vn.appimage` from the **[Releases page](https://github.com/Pratyay360/vn-appimage/releases)**.

## 2. Make it executable

```bash
chmod +x vn.appimage
```

## 3. Launch

```bash
./vn.appimage
```

No root, no package manager, no install step — the AppImage contains everything it needs.

### Optional: add it to your app menu

```bash
mkdir -p ~/.local/bin ~/.local/share/applications
cp vn.appimage ~/.local/bin/
```

Then create `~/.local/share/applications/vn-appimage.desktop`:

```ini
[Desktop Entry]
Name=VN Video Editor
Exec=%h/.local/bin/vn.appimage
Type=Application
Categories=AudioVideo;Video;Editor;
Terminal=false
```

## 4. It won't start?

Try the extract-and-run mode — this solves most launch problems:

```bash
APPIMAGE_EXTRACT_AND_RUN=1 NO_CLEANUP=1 ./vn.appimage
```

or:

```bash
./vn.appimage --appimage-extract-and-run
```

More fixes on the [Troubleshooting](Troubleshooting) page.

## Tips for your first edit

- Set your project to **4K** up front if you plan to export in 4K — it's easier than upscaling later.
- Use **keyframes** on position/scale for smooth pan-and-zoom instead of cutting.
- For Shorts/Reels, start a vertical (9:16) timeline so every export is platform-ready.

## Next steps

- ❓ [FAQ](FAQ)
- 🔧 [Troubleshooting](Troubleshooting)
- ⬇️ [Download](https://github.com/Pratyay360/vn-appimage/releases)

---

*Unofficial community project. Not affiliated with Ubiquiti Labs or VlogNow.*

# Troubleshooting

## The AppImage won't open

The most common fix — run it in extract-and-run mode:

```bash
APPIMAGE_EXTRACT_AND_RUN=1 NO_CLEANUP=1 ./vn.appimage
```

or pass the flag directly:

```bash
./vn.appimage --appimage-extract-and-run
```

This bypasses FUSE, which is unavailable or restricted on many systems (some NixOS, SteamOS, and containers/CI environments).

## "Permission denied"

The file lost its executable bit (common after downloading through some browsers):

```bash
chmod +x vn.appimage
```

## FUSE errors (`fuse: device not found`, `libfuse` missing)

Either install FUSE 2 (`libfuse2` on Ubuntu/Debian, `fuse2` on Arch), or use the extract-and-run workaround above:

```bash
APPIMAGE_EXTRACT_AND_RUN=1 NO_CLEANUP=1 ./vn.appimage
```

## Running in a sandbox / on a server without a display

AppImages expect a desktop session. Headless machines and strict sandboxes (Snap-confined browsers, some Flatpak sandboxes) are not supported — run it from a normal terminal in your desktop session.

## Still stuck?

- Check existing issues and open a new one: [github.com/Pratyay360/vn-appimage/issues](https://github.com/Pratyay360/vn-appimage/issues)
- Email: <pratyaymustafi@outlook.com>

---

*Unofficial community project. Not affiliated with Ubiquiti Labs or VlogNow.*

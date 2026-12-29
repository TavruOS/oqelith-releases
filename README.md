# Oqelith — local desktop AI assistant

Oqelith provides on-device answers, optional desktop context, reviewed desktop actions and local voice input/output. Ask opens from the application menu or with Meta+Shift+A on Plasma.

This repository distributes compiled desktop packages, checksums and release notes.

## Downloads

Get the [v0.3.0 desktop preview](https://github.com/TavruOS/oqelith-releases/releases/tag/v0.3.0). Follow the [tested clean-install guide](INSTALL.md) for package verification, model downloads, Whisper and Piper setup, and X11/Wayland checks. The voice instructions include Piper's required `pathvalidate` dependency.

Verify `SHA256SUMS` before installing the Debian package with APT.

The tested platform is Debian 13 amd64 with Plasma X11 and native Wayland. The package requires glibc 2.39+ and CPython 3.12 or 3.13. It includes the client, CPU inference runtime, desktop integration and compiled voice helper. Supply local chat/Whisper weights and separately configure Whisper and Piper/voice prerequisites.

```sh
sudo apt install ./oqelith-desktop_0.3.0+git20261229.c28a912-4public1_amd64.deb
systemctl --user enable --now sharedai.service
```

After upgrading, close Ask and restart `sharedai.service` before reopening it. A fresh desktop login may be needed to register the shortcut. Review transcripts and exact action cards before approval.

Packages are unsigned. Checksums detect accidental corruption but do not authenticate the publisher. Obtain downloads from this release page. Installation is manual; signing and automatic updates are not provided.

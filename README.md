# Oqelith — local desktop AI assistant

Oqelith provides on-device answers, optional desktop context, reviewed desktop actions and local voice input/output. Open Ask from the application menu or with Meta+Shift+A on Plasma.

## Install

Download the [complete v0.3.0 Debian package](https://github.com/TavruOS/oqelith-releases/releases/download/v0.3.0/oqelith-desktop_0.3.0%2Bgit20261229.c28a912-5bundle2_amd64.deb) and [its checksum](https://github.com/TavruOS/oqelith-releases/releases/download/v0.3.0/SHA256SUMS-bundle2). The bundled package is about **1.34 GB** and targets **Debian 13 amd64 with Plasma X11 or native Wayland**.

It includes the default chat and transcription models, llama.cpp CPU runtime, Whisper, Piper and an English voice. APT installs the system libraries and complete audio stack automatically. **No separate model downloads, pip environment, engine installation or voice configuration is required.** Chat and voice work offline after installation.

Follow the [installation guide](INSTALL.md) to verify the checksum, then install:

```sh
sudo apt install ./oqelith-desktop_0.3.0+git20261229.c28a912-5bundle2_amd64.deb
```

Log out and back in to activate the installed audio services and register the shortcut. The ordinary-user model service starts when needed. Review transcripts and exact action cards before approval.

The [release page](https://github.com/TavruOS/oqelith-releases/releases/tag/v0.3.0) includes checksums, notes and the earlier lightweight package. Choose **-5bundle2** for the complete installation.

This repository distributes packages, models, checksums and public instructions. Component licenses, model cards and required third-party source accompany the package. Oqelith's implementation repository remains private.

Packages are unsigned. Checksums detect corruption but do not authenticate the publisher. Installation is manual; automatic updates are not provided.

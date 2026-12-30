# Oqelith — local desktop AI assistant

Oqelith provides on-device answers, Debian and Tavru help, optional desktop context,
reviewed desktop actions and local voice input/output. Open Ask from the application
menu or with Meta+Shift+A on Plasma. The rounded glass window has translucent surfaces;
native backdrop blur is available on Plasma Wayland when its blur effect is enabled.

## Install

Download the [v0.4.0 Debian package](https://github.com/TavruOS/oqelith-releases/releases/download/v0.4.0/oqelith-desktop_0.4.0-1_amd64.deb)
and [checksums](https://github.com/TavruOS/oqelith-releases/releases/download/v0.4.0/SHA256SUMS).
The bundled package is about **1.34 GB** and targets **Debian 13 amd64 with Plasma X11 or Wayland**.

It includes default chat and transcription models, the CPU inference runtime, Whisper,
Piper and an English voice. APT installs system libraries and the audio stack.
**No separate model downloads, pip environment, engine installation or voice configuration
is required for Ask.** Chat and voice work locally after installation.

Follow the [installation guide](INSTALL.md) to verify checksums and install. Log out
and back in after first installation for audio services and shortcut registration.
The ordinary-user runtime starts when Ask needs it. Review transcripts and exact
cards before approving a desktop action. Help skills give advice only.

## Developer SDK

Use the same installed runtime from Python or Rust:

- [Complete SDK bundle with source, examples and Python wheel](https://github.com/TavruOS/oqelith-releases/releases/download/v0.4.0/oqelith-sdk-0.4.0.tar.gz)
- [Python wheel](https://github.com/TavruOS/oqelith-releases/releases/download/v0.4.0/oqelith_sdk-0.4.0-py3-none-any.whl)
- [Rust client crate](https://github.com/TavruOS/oqelith-releases/releases/download/v0.4.0/oqelith-sdk-0.4.0.crate)

See the [SDK guide](SDK.md) for installation, model discovery, chat, streaming,
embeddings and cancellation. The initial public SDK targets Linux Unix sockets.
SDK client source is MIT licensed; the daemon and desktop implementation remain private.

The [release page](https://github.com/TavruOS/oqelith-releases/releases/tag/v0.4.0)
contains release notes and checksums. Component licenses, model cards and required
third-party source accompany the Debian package. Packages are unsigned; obtain
both packages and checksums from this official release channel. Automatic desktop
updates are not provided.

# Install Oqelith v0.4.0 on Debian 13

The **bundled desktop package** includes the default chat model, Whisper
transcription model, llama.cpp runtime, Whisper engine, Piper and an English
voice. APT installs the remaining system libraries automatically. No compiler,
pip environment, engine downloads, model downloads or voice configuration is
needed. Chat and voice work locally after installation.

The package targets Debian 13 amd64 with Plasma X11 or Wayland. It is about
1.34 GB to download; allow at least 2 GB of disk space plus APT dependencies.

## Install

Download these two assets from the
[v0.4.0 release](https://github.com/TavruOS/oqelith-releases/releases/tag/v0.4.0):

- `oqelith-desktop_0.4.0-1_amd64.deb`
- `SHA256SUMS`

Open a terminal in the download folder and run:

```sh
sha256sum --ignore-missing -c SHA256SUMS && \
  sudo apt install ./oqelith-desktop_0.4.0-1_amd64.deb
```

Continue only if verification reports **OK**. The package SHA-256 is
`573a80303f30bf544a17bba9a8cdb6a28ebb55ca06ba35cf8575ee4d83f63720`.
Packages are unsigned: checksums detect corruption but do not authenticate the
publisher. Obtain both assets from the official release page.

## Open Ask

Log out and back in after installation to activate the installed audio services
and register the shortcut. Launch **Ask** from the application menu, or press
**Meta+Shift+A** to open or restore it on Plasma. The ordinary-user model service
starts automatically when needed. The first request can take longer while local
models are discovered and loaded.

Choose **Talk**, speak, then **Finish**. Review the transcript before sending it.
Enable **Read replies aloud** for spoken answers. Plasma's selected default
microphone and speakers are used.

Choose a **Skill** for Debian software help, Debian troubleshooting or Tavru app
guidance. Expand its guide for bundled references and example questions. Help
skills give advice; **General assistance** retains approved desktop controls.

Enable **Include desktop context** to share OS identity and the supported desktop state. Review
the exact action card and choose **Approve and run** to apply a proposed action.
Voice cannot approve actions. Leaving the window stops recording and discards
pending approvals.

After upgrading, close Ask and restart a running `sharedai.service`, or log out
and back in, before reopening Ask. Existing user-supplied models and voice
settings are preserved. Bundled models are installed once in the system data
folder, rather than copied into each account.

This package includes Qwen2.5-Coder 1.5B Instruct Q4_K_M, Whisper base,
whisper.cpp v1.8.2, Piper 1.4.1 and the LJ Speech English US medium voice.
Component licenses, model cards and Piper/eSpeak corresponding source accompany
the installed package. Oqelith's private implementation source is not included.

The release also includes a Python wheel, Rust client crate and complete SDK
bundle with setup instructions and examples. SDK clients use the same per-user
runtime and local models. The public SDK client source is MIT licensed; the
daemon and desktop implementation remain private.

Testing covers CPU inference and virtual audio under Plasma on Debian 13;
physical audio and other desktop compositors need separate testing.

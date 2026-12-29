# Install Oqelith v0.3.0 on Debian 13

Oqelith provides local chat, optional desktop context, approved desktop actions
and voice input/output. These steps were tested from a fresh Debian 13 amd64
installation with Plasma X11 and native Wayland, CPython 3.13 and CPU inference.
Allow about 2 GB for model downloads, plus build tools and the Whisper build.
The package requires glibc 2.39+ and CPython 3.12 or 3.13.

Run user commands as your normal desktop account. Only APT needs administrator
access. Use your existing working Plasma desktop, microphone and speakers.

## 1. Install the public package

Download the package and checksum from the
[v0.3.0 release](https://github.com/TavruOS/oqelith-releases/releases/tag/v0.3.0).
In a terminal:

```sh
set -eu
sudo apt update
sudo apt install curl ca-certificates
mkdir -p "$HOME/Downloads/oqelith-v0.3.0"
cd "$HOME/Downloads/oqelith-v0.3.0"
release=https://github.com/TavruOS/oqelith-releases/releases/download/v0.3.0
curl -q -fL "$release/oqelith-desktop_0.3.0%2Bgit20261229.c28a912-4public1_amd64.deb" -o oqelith-desktop_0.3.0+git20261229.c28a912-4public1_amd64.deb
curl -q -fL "$release/SHA256SUMS" -o SHA256SUMS
sha256sum -c SHA256SUMS
sudo apt install ./oqelith-desktop_0.3.0+git20261229.c28a912-4public1_amd64.deb
systemctl --user enable --now sharedai.service
```

Continue only if the checksum passes. The package SHA-256 is
`cdd844e2747a7e9054f734563efabe03402c38e5740cce371559c9694833cf71`.
Packages are unsigned: this checksum detects corruption, but does not authenticate
the publisher. Obtain the package and checksum from the official release page.

## 2. Download local models

This example uses [Qwen2.5-Coder 1.5B Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct-GGUF),
[Whisper base](https://huggingface.co/ggerganov/whisper.cpp) and the English US
[Lessac medium Piper voice](https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_US/lessac/medium).
Review their model cards and licenses before using or redistributing them.
No model account or sign-in is required for these downloads.

```sh
set -eu
mkdir -p "$HOME/Downloads/oqelith-models"
cd "$HOME/Downloads/oqelith-models"
curl -q -fL --retry 2 https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct-GGUF/resolve/f86cb2c1fa58255f8052cc32aeede1b7482d4361/qwen2.5-coder-1.5b-instruct-q4_k_m.gguf -o qwen2.5-coder-1.5b-instruct-q4_k_m.gguf
curl -q -fL --retry 2 https://huggingface.co/ggerganov/whisper.cpp/resolve/5359861c739e955e79d9a303bcbc70fb988958b1/ggml-base.bin -o ggml-base.bin
voice=https://huggingface.co/rhasspy/piper-voices/resolve/b35e8d70c72a6e090b48d2886a80bce91d8a9593/en/en_US/lessac/medium
curl -q -fL "$voice/en_US-lessac-medium.onnx" -o en_US-lessac-medium.onnx
curl -q -fL "$voice/en_US-lessac-medium.onnx.json" -o en_US-lessac-medium.onnx.json
curl -q -fL "$voice/MODEL_CARD" -o PIPER_MODEL_CARD
cat > SHA256SUMS <<'SUMS'
cc324af070c2ecbfd324a30884d2f951a7ff756aba85cb811a6ec436933bb046  qwen2.5-coder-1.5b-instruct-q4_k_m.gguf
60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe  ggml-base.bin
5efe09e69902187827af646e1a6e9d269dee769f9877d17b16b1b46eeaaf019f  en_US-lessac-medium.onnx
SUMS
sha256sum -c SHA256SUMS
mkdir -p "$HOME/.local/share/SharedAI/models" "$HOME/.local/share/oqelith/voices"
install -m644 qwen2.5-coder-1.5b-instruct-q4_k_m.gguf ggml-base.bin "$HOME/.local/share/SharedAI/models/"
install -m644 en_US-lessac-medium.onnx en_US-lessac-medium.onnx.json PIPER_MODEL_CARD "$HOME/.local/share/oqelith/voices/"
```

The daemon discovers the model directory automatically. Manual registry editing
is unnecessary. Ask reports that no local chat model is registered until chat
weights are installed and discovered.

## 3. Install the speech engines

Whisper weights alone do not provide a transcription executable. Build the tested
[whisper.cpp v1.8.2](https://github.com/ggml-org/whisper.cpp/tree/v1.8.2) CLI:

```sh
set -eu
sudo apt install git cmake build-essential python3-venv ffmpeg pulseaudio-utils pipewire-alsa
mkdir -p "$HOME/Downloads" "$HOME/.local/lib/oqelith"
git clone --depth 1 --branch v1.8.2 https://github.com/ggml-org/whisper.cpp.git "$HOME/Downloads/whisper.cpp"
test "$(git -C "$HOME/Downloads/whisper.cpp" rev-parse HEAD)" = 4979e04f5dcaccb36057e059bbaed8a2f5288315
cmake -S "$HOME/Downloads/whisper.cpp" -B "$HOME/Downloads/whisper-build" \
  -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF \
  -DGGML_NATIVE=OFF -DGGML_OPENMP=OFF \
  -DWHISPER_BUILD_TESTS=OFF -DWHISPER_BUILD_EXAMPLES=ON
cmake --build "$HOME/Downloads/whisper-build" --target whisper-cli -j4
install -m755 "$HOME/Downloads/whisper-build/bin/whisper-cli" "$HOME/.local/lib/oqelith/whisper-cli"
install -m644 "$HOME/Downloads/whisper.cpp/LICENSE" "$HOME/.local/lib/oqelith/WHISPER-LICENSE.txt"
```

Install the tested [Piper 1.4.1](https://github.com/OHF-Voice/piper1-gpl/tree/v1.4.1)
in a user virtual environment. Its CLI needs `pathvalidate`, which must be
installed explicitly. Use these versions; newer Piper releases have changed the
CLI name and have not been qualified with this package.

```sh
python3 -m venv "$HOME/.local/share/oqelith/tts-venv"
"$HOME/.local/share/oqelith/tts-venv/bin/python" -m pip install piper-tts==1.4.1 pathvalidate==3.3.1
"$HOME/.local/share/oqelith/tts-venv/bin/piper" --help
"$HOME/.local/lib/oqelith/whisper-cli" --help
```

## 4. Configure the desktop account

Configure Whisper for the per-user daemon, and Piper/voice for the desktop app.
These are separate processes with separate environments.

```sh
mkdir -p "$HOME/.config/systemd/user/sharedai.service.d" "$HOME/.config/plasma-workspace/env"
printf '[Service]\nEnvironment=OQELITH_WHISPER_CLI=%s/.local/lib/oqelith/whisper-cli\n' "$HOME" > "$HOME/.config/systemd/user/sharedai.service.d/speech.conf"
cat > "$HOME/.config/plasma-workspace/env/oqelith-voice.sh" <<'ENV'
#!/bin/sh
export OQELITH_PIPER="$HOME/.local/share/oqelith/tts-venv/bin/piper"
export OQELITH_TTS_MODEL="$HOME/.local/share/oqelith/voices/en_US-lessac-medium.onnx"
ENV
chmod 700 "$HOME/.config/plasma-workspace/env/oqelith-voice.sh"
systemctl --user daemon-reload
systemctl --user restart sharedai.service
```

**Log out of Plasma and log back in.** This loads the voice environment and
registers the global shortcut. Choose either Plasma X11 or Plasma Wayland at the
login screen. On an upgrade, close Ask before restarting the service.

## 5. Check the installation

- Press **Meta+Shift+A**, or launch **Ask** from the application menu. Test the
  shortcut again with Ask minimized; it should restore the same window.
- Ask a simple question. CPU model loading and the first reply can take time.
- Enable **Include desktop context**, then ask “Set the speaker volume to 25
  percent.” Check the proposed action and current speaker level. Nothing should
  change until you choose **Approve and run**. Check the verified result. Repeat
  with another level and choose **Dismiss**; the level should remain unchanged.
- Choose **Talk**, speak a request, then **Finish**. Review and correct the
  transcript before sending it. Voice requests still require action approval.
  Moving focus away stops recording and dismisses pending approvals.
- Enable **Read replies aloud** and ask a question. Confirm speech comes from
  your selected output. Select the desired microphone and speakers in Plasma's
  audio settings; the app uses the default devices.
- Log into the other session type and repeat the shortcut, voice and approval
  checks. An X11 pass does not establish native Wayland behavior.

If the shortcut conflicts, check Plasma System Settings → Keyboard → Shortcuts
for Ask. For voice issues, first confirm the two CLI help commands above succeed,
the ONNX sidecar is beside its voice, and the desktop has been logged out/in since
configuration. Check the runtime with `systemctl --user status sharedai.service`
and `journalctl --user -u sharedai.service`.

This preview has been tested with virtual audio and Plasma on Debian 13. Physical
microphones/speakers, other compositors and GPU inference need separate testing.

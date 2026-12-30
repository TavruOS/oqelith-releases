# Oqelith SDK 0.4.0

Build Linux applications that use Oqelith's local, per-user inference service.
Python and Rust clients provide health checks, model discovery and metadata,
streaming or collected chat, and embeddings. Both use the same installed runtime
and local models. They never send requests to a remote provider.

Install the Oqelith desktop Debian package first. It supplies the default chat
model, transcription engine and model, speech engine and voice. APT installs
system dependencies. The SDK does not bundle a second runtime or download models.
Start the service as your ordinary desktop user:

```sh
systemctl --user enable --now sharedai.service
```

The socket is `$XDG_RUNTIME_DIR/sharedai/ipc.sock`. `SHAREDAI_SOCKET` or an explicit
absolute endpoint overrides it. Clients verify the daemon's Linux peer UID and
negotiate the required protocol before submitting an operation. There is no TCP
listener, API key or administrator requirement. The application label identifies
your integration; it is not an authentication credential or an isolation boundary
between programs running as the same user.

## Python

Requires Python 3.10+ on Linux, with no runtime Python package dependencies.
From the extracted SDK bundle:

```sh
python3 -m venv .venv
.venv/bin/pip install ./oqelith_sdk-0.4.0-py3-none-any.whl
.venv/bin/python python/examples/chat.py YOUR_CHAT_MODEL_ID
```

```python
from oqelith import Client

client = Client(app="my-desktop-app")
print(client.health())
print(client.list_models())
reply = client.chat("YOUR_CHAT_MODEL_ID", [
    {"role": "user", "content": "Explain Debian packages in one sentence."}
], max_tokens=128)
print(reply["text"])
print(reply["reason"])
```

Use `client.get_model(id)` to inspect registered metadata. Model registration can
take a few seconds after service startup. Choose an installed chat model, not a
speech or image model. `embed(model, inputs)` requires a separately installed
embedding model; the desktop bundle supplies a chat model, not an embedding model.

`stream_chat` returns a context manager and iterator. Exiting its `with` block or
calling `close()` disconnects and cancels unfinished work. Inspect `summary` after
iteration; a `length`, `time_limit` or `cancelled` reason is not a complete answer.

## Rust

Add the extracted client as a path dependency:

```toml
[dependencies]
oqelith-sdk = { path = "path/to/oqelith-sdk-0.4.0/rust" }
serde_json = "1"
```

```rust,no_run
use oqelith_sdk::{Client, Result};
use serde_json::json;

fn main() -> Result<()> {
    let client = Client::new("my-desktop-app")?;
    println!("{:?}", client.list_models()?);
    let reply = client.chat("YOUR_CHAT_MODEL_ID", &[
        json!({"role":"user", "content":"Explain Debian packages in one sentence."})
    ], 128)?;
    println!("{} ({})", reply.text, reply.summary["reason"]);
    Ok(())
}
```

Run the streaming example with
`cargo run --manifest-path rust/Cargo.toml --example chat -- YOUR_CHAT_MODEL_ID`.
Drop a `Generation` or call `close()` to disconnect. Calls are blocking; use a
worker thread in desktop applications. The Rust client depends on `serde_json`
and `libc`; Cargo obtains these normally. `Cargo.lock` pins this SDK's test build.

## API and limits

Python: `Client(app, endpoint=None, timeout=360)`, `health()`, `list_models()`,
`get_model(id)`, `chat(model, messages, max_tokens=512)`, `stream_chat(...)`,
`embed(model, inputs)`.

Rust: `Client::new(app)`, `Client::with_endpoint(app, path, timeout)`, `health()`,
`list_models()`, `get_model(id)`, `chat(model, messages, max_tokens)`,
`stream_chat(...)`, `embed(model, inputs)`.

Each operation owns a fresh connection. Neither client retries submitted work.
Handshake I/O has a five-second timeout (or the configured shorter timeout);
subsequent socket I/O uses the configured per-I/O timeout, with no total wall-time
guarantee. Frames are bounded to 64 KiB for metadata and 4 MiB for inference;
collected/streamed chat text is capped at 16 MiB. Invalid JSON, sequence gaps,
missing terminal frames and mismatched responses fail explicitly. Cancellation
does not roll back completed work. Model output remains untrusted application data.

This SDK release supports Linux Unix sockets. It does not expose desktop action
execution, install software, capture microphones or extend Ask's skill catalog.
Ask retains its own explicit approval boundary. Windows pipes, macOS, images,
transcription and live-caption SDK methods are outside this initial public API.
The runtime can provide more features than this small public SDK surface.

The SDK client source is MIT licensed; see LICENSE. The installed Oqelith runtime
retains its own distribution terms. This bundle contains no daemon or desktop
implementation source. Public downloads:
https://github.com/TavruOS/oqelith-releases/releases/tag/v0.4.0

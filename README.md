# atlas-054-rverse

**Backwards swell** · Reverse a beat into a swelling room tail.

![Atlas 054 Backwards swell CLAP editor with Rise, Focus, Impact and Blend controls](docs/screenshot.png)

[More in Reverb and space](https://github.com/offlineartisan/gedk-atlas#reverb-and-space) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [SamuFL/rverse](https://github.com/SamuFL/rverse) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Auto reverse-reverb riser + beat-synced hit generator

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-054-rverse/releases) page:

- **Linux (`x86_64`)**: `atlas-054-rverse-linux-x86_64.clap.tar.gz` — extract `atlas-054-rverse.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-054-rverse-macos-arm64.clap.tar.gz` — extract `atlas-054-rverse.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=54 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_054_rverse.so` to `atlas-054-rverse.clap`.
On macOS, package `target/release/libatlas_054_rverse.dylib` into `atlas-054-rverse.clap/Contents/MacOS/atlas-054-rverse`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

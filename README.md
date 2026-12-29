# atlas-128-astralay

**Sixteen ghosts** · Scatter and drop individual echoes.

![Atlas 128 Sixteen ghosts CLAP editor with Jitter, Skip, Regen and Blend controls](docs/screenshot.png)

[More in Delay and echo](https://github.com/offlineartisan/gedk-atlas#delay-and-echo) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [ironcross32/astralay](https://github.com/ironcross32/astralay) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Screen-reader-first 16-tap delay and rhythmic glitch generator

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-128-astralay/releases) page:

- **Linux (`x86_64`)**: `atlas-128-astralay-linux-x86_64.clap.tar.gz` — extract `atlas-128-astralay.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-128-astralay-macos-arm64.clap.tar.gz` — extract `atlas-128-astralay.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=128 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_128_astralay.so` to `atlas-128-astralay.clap`.
On macOS, package `target/release/libatlas_128_astralay.dylib` into `atlas-128-astralay.clap/Contents/MacOS/atlas-128-astralay`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

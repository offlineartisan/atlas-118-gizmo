# atlas-118-gizmo

**Traveling frames** · Scan keyframes through a modeled 20-bit converter.

![Atlas 118 Traveling frames CLAP editor with Travel, Rate, Offset and Echo controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [zerosize-audio/gizmo](https://github.com/zerosize-audio/gizmo) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Ensoniq Fizmo real-time transwave synthesizer emulation in Rust

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-118-gizmo/releases) page:

- **Linux (`x86_64`)**: `atlas-118-gizmo-linux-x86_64.clap.tar.gz` — extract `atlas-118-gizmo.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-118-gizmo-macos-arm64.clap.tar.gz` — extract `atlas-118-gizmo.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=118 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_118_gizmo.so` to `atlas-118-gizmo.clap`.
On macOS, package `target/release/libatlas_118_gizmo.dylib` into `atlas-118-gizmo.clap/Contents/MacOS/atlas-118-gizmo`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

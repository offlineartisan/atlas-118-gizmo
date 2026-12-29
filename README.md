# atlas-118-gizmo

**Traveling frames** · Scan keyframes through a modeled 20-bit converter.

![Atlas 118 Traveling frames Studio Digital CLAP editor with Travel, Rate, Offset and Echo controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [zerosize-audio/gizmo](https://github.com/zerosize-audio/gizmo) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Studio Digital UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Ensoniq Fizmo real-time transwave synthesizer emulation in Rust

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-118-gizmo/releases) page:

- **Linux (`x86_64`)**: `atlas-118-gizmo-linux-x86_64.clap.tar.gz` — extract `atlas-118-gizmo.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-118-gizmo-macos-arm64.clap.tar.gz` — extract `atlas-118-gizmo.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Studio Digital** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

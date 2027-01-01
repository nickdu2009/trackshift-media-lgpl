# trackshift-media-lgpl

Public build scripts and prebuilt **LGPL-only** shared media libraries (`ffmpeg`, `ffprobe`, and `libmpv` sharing a single dynamic `libav*` set) used by TrackShift.

> This repository contains **only open-source build scripts and license texts** — zero proprietary TrackShift application code.

## Targets

| Asset | Platform | Runner |
| :--- | :--- | :--- |
| `media-lgpl-darwin-arm64.tar.gz` | macOS Apple Silicon (`arm64`) | `macos-15` |
| `media-lgpl-darwin-x64.tar.gz` | macOS Intel (`x86_64`) | `macos-15-intel` |
| `media-lgpl-win32-x64.zip` | Windows `x64` | `windows-latest` (MSYS2 `MINGW64`) |
| `SHA256SUMS.txt` | Checksums | `ubuntu-latest` |

## Licensing & Compliance

- Built under **LGPL-2.1+** (see [`LICENSE`](./LICENSE)).
- FFmpeg is configured with `--enable-shared --disable-static --disable-gpl --disable-nonfree`, explicitly excluding `libx264`, `libx265`, `librubberband`, `libdvdcss`, and self-compiled `libopenh264`.
- `libmpv` is configured with Meson `-Dgpl=false -Dlibmpv=true -Dcplayer=false`, linking dynamically against the shared `libav*` libraries built in the same job.
- Windows uses OS-provided Media Foundation (`h264_mf`) and hardware encoders (`h264_nvenc`, `h264_qsv`, `h264_amf`); macOS uses `h264_videotoolbox`.
- Each release archive contains `bin/`, `lib/`, and `include/mpv/` so end users can inspect or replace the dynamically linked LGPL libraries.

## Upstream Source Code

Exact upstream source archives downloaded by `.github/workflows/build-media-lgpl.yml`:

- **FFmpeg**: `https://ffmpeg.org/releases/ffmpeg-<version>.tar.xz` (default `7.1.1`)
- **mpv**: `https://github.com/mpv-player/mpv/archive/refs/tags/v<version>.tar.gz` (default `0.40.0`)

## Reproducing a Build

Trigger **Actions → Build Shared LGPL Media Assets (FFmpeg + libmpv) → Run workflow** with desired `release_tag`, `ffmpeg_version`, and `mpv_version`.

Every build job runs automated gates before publishing:
1. Forbidden token check (`--enable-gpl`, `--enable-nonfree`, `libx264`, `libx265`, `librubberband`, `libdvdcss`, `libopenh264`)
2. Architecture check (`arm64`, `x86_64`, `PE32+`) and macOS rpath relocation check (zero `/opt/homebrew/` or `/usr/local/` leaks)
3. Required filter & encoder check (`adelay`, `amix`, `atempo`, `sidechaincompress`, `loudnorm`, `silencedetect`, `ebur128`, `highpass`, `lowpass`, `acompressor`, `zscale`, `tonemap`, `aac`, `flac`, `libmp3lame`, platform H.264 encoder)
4. C dynamic-load (`dlopen` / `LoadLibraryA`) smoke test verifying `mpv_create()` and `mpv_initialize()` with `audio-pitch-correction=yes` and `af=lavfi=[atempo=1.5]`.

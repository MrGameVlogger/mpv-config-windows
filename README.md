# mpv-config-windows

[![mpv](https://img.shields.io/badge/mpv-v0.42.0-green.svg)](https://mpv.io/)
[![Platform](https://img.shields.io/badge/platform-Windows%2011-blue.svg)](<>)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/MrGameVlogger/mpv-config-windows)](https://github.com/MrGameVlogger/mpv-config-windows/commits/main)

My personal [mpv](https://mpv.io/) configuration for Windows 11, optimized for anime and Japanese media playback. This is the Windows port of [mpv-config](https://github.com/MrGameVlogger/mpv-config), which runs on macOS. The two repos hold the same file layout and the same settings where the platform does not force a change, so you can diff one against the other to see exactly what the port altered.

## Hardware

- **CPU.** Intel Core i5-10400
- **RAM.** 32 GB
- **GPU.** NVIDIA GeForce GTX 1660 SUPER. Turing: hardware decode for H.264, HEVC 8/10-bit and VP9, but no AV1 decoder (the `ytdl-format` line already avoids AV1 for that reason)
- **Display.** Hisense MiniLED panel, 3840x2160 at 60 Hz, 8-bit+FRC, HDR10
- **OS.** Windows 11 with Direct3D 11

Verified on this machine: HDR10 passthrough works — mpv requests a 10-bit PQ/BT.2020 swapchain through `target-colorspace-hint` and Windows 11 hands it over. The panel runs at 60 Hz, so 24 fps content plays at a 2.5:1 cadence with some judder (see `video-sync` below).

## Why this setup

This configuration is built around three priorities.

### 1. Anime-first

Most anime is in Japanese with English subtitles, but many releases include dub tracks that mpv might select by default. This setup fixes that.

- **`trackselect.lua`** automatically selects Japanese audio and English subtitles based on track titles, even when language tags are missing
- **Language priority** in `mpv.conf` puts Japanese first (`alang=ja,jp,jpn`) and Middle English before English for subtitles (`slang=enm,eng,en`). The `enm` catches honorifics in fansubs
- **`subs-with-matching-audio=no`** prevents mpv from auto-selecting subtitles that match the audio language, which would show Japanese subs on Japanese audio

### 2. Jellyfin integration

I watch everything through Jellyfin, so the setup is optimized for streaming.

- **[Jellyfin MPV Play](https://github.com/MrGameVlogger/jellyfin-mpv-play)** launches mpv from the Jellyfin web UI. You do not need to copy URLs or use a browser
- **[thumbfast-jellyfin](https://github.com/MrGameVlogger/thumbfast-jellyfin)** fetches pre-generated Trickplay thumbnails from the server instead of decoding video locally. Seekbar previews need no local decoding
- **[jf-mpv-osc](https://github.com/MrGameVlogger/jf-mpv-osc)** (fork of [iwalton3/jf-mpv-osc](https://github.com/iwalton3/jf-mpv-osc)) provides a Jellyfin-styled OSC with skip intro button, action sheets for subtitle and audio selection, and queue navigation
- **Large cache** (`demuxer-max-bytes=8192M`) keeps 8GB of video buffered so playback does not stall on a slow network

### 3. High-quality rendering

The GTX 1660 SUPER keeps up with these shaders for 24 fps content at 4K output, so I run stacks that fix specific artifacts. For high-frame-rate sources, `Ctrl+g` cycles the manual stacks and its third state turns all manual shaders off.

- **RAVU upscaling** for arbitrary ratios (720p to 4K), with less ringing than NNEDI3
- **ArtCNN** for 2x upscaling (1080p to 4K), a neural network that superseded FSRCNNX
- **CfL Prediction** for chroma, which reconstructs chroma from luma more sharply than bilinear
- **SSimSuperRes** for anti-ringing, which sharpens without over-sharpening flat areas
- **Conditional profiles** apply the right shader stack based on content resolution

The shaders are applied via conditional profiles, so 4K content does not get unnecessary upscaling, and sub-1080p content gets the full shader stack.

## Differences from the macOS config

Only what the platform forces, or what Windows 11 does better. Everything else is identical.

| Area                 | macOS config                                            | Windows config                                       | Why                                                                                                                                                                                                                 |
| -------------------- | ------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GPU API              | `gpu-api=vulkan`, `gpu-context=macvk`                   | `gpu-api=d3d11`, `gpu-context=d3d11`                 | MoltenVK is the only Vulkan path on macOS. Windows has native Direct3D 11, which gives better hardware-decode interop and full HDR swapchain hints. A commented `winvk` block in `mpv.conf` switches back to Vulkan |
| Vulkan async         | `vulkan-async-transfer=yes`, `vulkan-async-compute=yes` | Commented out                                        | Those two options only apply to a Vulkan context. They ship commented in the Vulkan block                                                                                                                           |
| Audio                | `ao=coreaudio`                                          | `ao=wasapi`                                          | CoreAudio is macOS only. WASAPI is the Windows audio output, and supports exclusive mode                                                                                                                            |
| HDR peak             | `target-peak=1600`                                      | `target-peak=auto`                                   | 1600 nits is the measured peak of the M2 Max XDR panel. The MiniLED panel has not been measured, so `auto` reads the peak the Windows compositor reports. See [Tuning target-peak](#tuning-target-peak)             |
| Fullscreen animation | `macos-fs-animation-duration=0`                         | Removed                                              | macOS only option. Windows 11 has no equivalent to disable                                                                                                                                                          |
| Fonts                | Gandhi Sans assumed installed                           | Gandhi Sans must be installed or dropped in `fonts\` | Same font, but the macOS config relied on it being present. See [Fonts](#fonts)                                                                                                                                     |
| `yt-dlp` path        | Hardcoded `ytdl_path=/opt/homebrew/bin/yt-dlp`          | Left unset                                           | Unset, mpv searches PATH. `winget install yt-dlp.yt-dlp` puts it there                                                                                                                                              |
| Cookie auth          | `cookies-from-browser=safari`                           | `cookies-from-browser=edge`                          | Different default browser. Both are commented out                                                                                                                                                                   |
| Screenshot path      | `~/Pictures/mpv`                                        | `~/Pictures/mpv`                                     | Identical. mpv expands `~/` to your user profile on both platforms. See the OneDrive note in [Installation](#installation)                                                                                          |

Every file except `mpv.conf`, `README.md`, `AGENTS.md`, `.gitignore`, `script-opts/ytdl_hook.conf` and `script-opts/jellyfin.conf.example` is byte-identical to the macOS repo.

## Features

### Video rendering

- **gpu-next** with Direct3D 11. It has better color management than the legacy `gpu` VO
- **d3d11va hardware decoding** in `auto-copy` mode (not zero-copy), because thumbfast Trickplay needs CPU-side frame access
- **HDR passthrough** to the Windows 11 compositor via `target-colorspace-hint=yes`, which works on the `d3d11` and `winvk` contexts
- **Conditional shader profiles** pick different shader stacks for 4K, 1080p-1440p, and sub-1080p content

### Jellyfin integration

- **Direct streaming** from the Jellyfin server via [Jellyfin MPV Play](https://github.com/MrGameVlogger/jellyfin-mpv-play). No browser needed
- **Trickplay thumbnails** show instant seekbar previews from Jellyfin's pre-generated tiles via [thumbfast-jellyfin](https://github.com/MrGameVlogger/thumbfast-jellyfin)
- **Custom OSC** is a Jellyfin-styled interface with Material icons via [jf-mpv-osc](https://github.com/MrGameVlogger/jf-mpv-osc)

### Playback

- **SponsorBlock** skips sponsors, outros, self-promos and interaction reminders via [zydezu's fork](https://github.com/zydezu/mpvconfig/blob/main/scripts/sponsorblock.lua). `skip_categories` in script-opts/sponsorblock.conf decides what is skipped (currently sponsor, outro, selfpromo, interaction). Intros are detected but not auto-skipped. The Jellyfin shim handles those. Works with any OSC (core skipping is independent of ModernX)
- **Auto-play** loads adjacent files in the directory for binge-watching (`autocreate-playlist=same`)
- **Episode navigation.** The `>` and `<` keys move to the next or previous episode
- **Deband toggle.** The `n` key toggles deband on and off (off by default)
- **WASAPI exclusive mode** is available but commented out, for bit-perfect output when nothing else needs the audio device

## Scripts

| Script                 | Purpose                       | Why                                                                                                                                                                                                                                                                             | Source                                                                                                                                      |
| ---------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `trickplay-jf-osc.lua` | Jellyfin-styled OSC           | Replaces mpv's built-in OSC with a Jellyfin-themed interface. Has skip intro button, action sheets for subtitle and audio selection, and integrates with [thumbfast-jellyfin](https://github.com/MrGameVlogger/thumbfast-jellyfin) (thumbfast protocol) for seekbar thumbnails. | [MrGameVlogger/jf-mpv-osc](https://github.com/MrGameVlogger/jf-mpv-osc)                                                                     |
| `thumbfast.lua`        | Thumbnail generation          | [Modified](https://github.com/MrGameVlogger/thumbfast-jellyfin) to fetch pre-generated Trickplay tiles from Jellyfin server instead of spawning a subprocess. Falls back to normal thumbfast for local files.                                                                   | [po5/thumbfast](https://github.com/po5/thumbfast) + [MrGameVlogger/thumbfast-jellyfin](https://github.com/MrGameVlogger/thumbfast-jellyfin) |
| `sponsorblock.lua`     | SponsorBlock segment skipping | [zydezu's fork](https://github.com/zydezu/mpvconfig/blob/main/scripts/sponsorblock.lua). Core skipping works with any OSC, not just ModernX. Calls `python` on Windows and `python3` elsewhere.                                                                                 | [zydezu/mpvconfig](https://github.com/zydezu/mpvconfig/blob/main/scripts/sponsorblock.lua)                                                  |
| `trackselect.lua`      | Auto-select non-dub tracks    | Automatically selects Japanese audio and English subtitles for anime. Uses track titles to identify non-dub tracks, so it works even when language tags are missing.                                                                                                            | [po5/trackselect](https://github.com/po5/trackselect)                                                                                       |

### Disabled and backup scripts

All parked outside `scripts/`, because mpv attempts to load every file there and anything that is not a script logs a load error on every startup. To re-enable, move the file back into `scripts/` and drop the `.disabled` suffix.

| File                            | Status   | Reason                                                                                                                                                                                                         | Source                                                                            |
| ------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `backup/jellyfin.lua.disabled`  | Disabled | Was the original Jellyfin client script. Now redundant with [Jellyfin MPV Play](https://github.com/MrGameVlogger/jellyfin-mpv-play) which handles everything via IPC. Kept for standalone use without the app. | [EmperorPenguin18/mpv-jellyfin](https://github.com/EmperorPenguin18/mpv-jellyfin) |
| `backup/autocrop.lua.disabled`  | Disabled | Stock mpv script for automatic black bar detection. Kept trying to crop when I didn't want it to, and caused `p010` and `yuv420p10` pixel format toggling with `hwdec=auto-copy`.                              | mpv built-in                                                                      |
| `backup/modernx.lua.disabled`   | Disabled | Was the previous OSC. Replaced by `trickplay-jf-osc.lua` which has native Jellyfin integration. Kept in case you want to switch back to the modern mpv style.                                                  | [zydezu/ModernX](https://github.com/zydezu/ModernX)                               |
| `backup/thumbfast-upstream.lua` | Backup   | Original upstream [thumbfast](https://github.com/po5/thumbfast) before [Jellyfin Trickplay modifications](https://github.com/MrGameVlogger/thumbfast-jellyfin). Used to sync updates from upstream.            | [po5/thumbfast](https://github.com/po5/thumbfast)                                 |

## Shaders

### Auto-profiles (always active)

These shaders are applied automatically based on content resolution via conditional profiles in `mpv.conf`.

| Profile     | Condition             | Shaders                   | Why                                                                                         |
| ----------- | --------------------- | ------------------------- | ------------------------------------------------------------------------------------------- |
| 4K          | height >= 2160        | CfL + SSimSuperRes        | No upscaling needed, just chroma improvement and anti-ringing                               |
| 1080p-1440p | 1080 <= height < 2160 | RAVU + CfL + SSimSuperRes | Full upscaling pipeline for most anime BDRips                                               |
| Sub-1080p   | height < 1080         | RAVU + CfL + SSimSuperRes | Same pipeline, RAVU handles larger upscale factor                                           |
| HDR         | PQ/HLG gamma          | None                      | bt.2446a tone mapping (fallback), target-peak=auto (display-reported peak), HDR passthrough |

### Keybind stacks (toggle manually)

These shaders are not in auto-profiles but can be toggled via keybinds.

| Keybind  | Cycles between                | What's in each stack                                                                                                                                                                                                            | Purpose                                                                                                                                                                                                 |
| -------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Ctrl+g` | RAVU stack, ArtCNN stack, off | **RAVU stack:** `ravu-zoom-ar-r3.hook` + `CfL_Prediction.glsl` + `SSimSuperRes.glsl` + `adaptive-sharpen.glsl`<br>**ArtCNN stack:** `ArtCNN_C4F16.glsl` + `CfL_Prediction.glsl` + `SSimSuperRes.glsl` + `adaptive-sharpen.glsl` | Switch upscaling strategy. RAVU for arbitrary ratios (720p to 4K), ArtCNN for 2x (1080p to 4K). Third press turns off all manual shaders (auto-profile shaders stay cleared until the next file loads). |
| `Ctrl+h` | SSimDownscaler stack, off     | **SSimDownscaler stack:** `SSimDownscaler.glsl` + `CfL_Prediction.glsl` + `SSimSuperRes.glsl` + `adaptive-sharpen.glsl`                                                                                                         | Toggle downscaling for 4K content on 1080p display. Hit again to turn off all manual shaders (auto-profile shaders stay cleared until the next file loads).                                             |

**How it works:**

- Auto-profiles apply shaders automatically based on content resolution
- `Ctrl+g` and `Ctrl+h` override the auto-profiles with manual shader stacks
- Both manual stacks include `adaptive-sharpen` which is NOT in auto-profiles (too much sharpening for always-on)
- Both stacks include `CfL_Prediction` (chroma) and `SSimSuperRes` (anti-ringing) as base layers

### Shader details

| Shader                  | Purpose                       | Why                                                                                                                                                                          | Source                                                                                                    |
| ----------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `ravu-zoom-ar-r3.hook`  | Arbitrary ratio upscaling     | Best for non-integer scales (720p to 4K). Unlike fixed-ratio shaders, handles any resolution. Part of the RAVU family which produces less ringing than NNEDI3.               | [bjin/mpv-prescalers](https://github.com/bjin/mpv-prescalers)                                             |
| `CfL_Prediction.glsl`   | Chroma from luma prediction   | Reconstructs chroma signal from luma information. Produces sharper chroma upsampling than bilinear or bicubic, especially visible on anime color gradients.                  | [Artoriuz/glsl-chroma-from-luma-prediction](https://github.com/Artoriuz/glsl-chroma-from-luma-prediction) |
| `SSimSuperRes.glsl`     | Super-resolution              | Anti-ringing shader that sharpens while preserving detail. Uses SSIM (structural similarity) to avoid over-sharpening. 4 render passes (2 downscale + variance + 3x3 final). | Original [igv/SSimSuperRes](https://github.com/igv) repo gone, distributed through mpv community          |
| `ArtCNN_C4F16.glsl`     | Neural network upscaling (2x) | Best for 1080p to 4K. Superseded [FSRCNNX](https://github.com/igv/FSRCNNX) with less ringing and better detail. Uses a lightweight CNN (4 layers, 16 filters).               | [Artoriuz/ArtCNN](https://github.com/Artoriuz/ArtCNN)                                                     |
| `SSimDownscaler.glsl`   | High-quality downscaling      | For watching 4K content on 1080p displays. Uses SSIM-based approach for sharper downscaling than bilinear.                                                                   | Original [igv/SSimDownscaler](https://github.com/igv) repo gone, distributed through mpv community        |
| `adaptive-sharpen.glsl` | Adaptive sharpening           | Post-resize sharpening that adapts to local content. Avoids over-sharpening flat areas while keeping edges sharp. Applied after upscaling.                                   | [bacondither/Adaptive-sharpen](https://github.com/bacondither/Adaptive-sharpen)                           |

## Configuration reference

### Video output

| Option                 | Value                     | Why                                                                                                                        |
| ---------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `vo=gpu-next`          | libplacebo-based renderer | Better color management than the legacy `gpu` VO (default since mpv 0.41)                                                  |
| `gpu-api=d3d11`        | Direct3D 11               | Native Windows backend. Best hardware-decode interop and HDR swapchain hints                                               |
| `gpu-context=d3d11`    | Win32 D3D11 context       | Windows rendering context for Direct3D 11                                                                                  |
| `hwdec=auto-copy`      | Hardware decoding         | Auto-select best HW decoder, copy frames to CPU for script compatibility. Resolves to `d3d11va-copy` on the GTX 1660 SUPER |
| `hwdec-codecs=all`     | All codecs                | Enable hardware decoding for all codecs                                                                                    |
| `hwdec-threads=4`      | 4 threads                 | Frame and slice threading in libavcodec's hardware decoder. mpv's default is already 4                                     |
| `vd-lavc-threads=0`    | Auto                      | Auto-detect decoder thread count                                                                                           |
| `profile=high-quality` | High quality              | Sets ewa_lanczossharp scaling, sigmoid upscaling, and more                                                                 |

### Audio

| Option                             | Value               | Why                                                                                           |
| ---------------------------------- | ------------------- | --------------------------------------------------------------------------------------------- |
| `ao=wasapi`                        | WASAPI              | Windows Audio Session API                                                                     |
| `volume-max=200`                   | 200%                | Allow volume above 100%                                                                       |
| `#audio-exclusive=yes`             | Off (commented out) | Exclusive WASAPI mode gives bit-perfect output but locks the device away from every other app |
| `#wasapi-exclusive-buffer=default` | Off (commented out) | Buffer duration in exclusive mode. `default`, `min`, or microseconds                          |

### Deband

| Option                | Value          | Why                                         |
| --------------------- | -------------- | ------------------------------------------- |
| `deband=no`           | Off by default | Toggle with `n` key at runtime              |
| `deband-iterations=4` | 4 passes       | Higher is stronger but costs more GPU       |
| `deband-range=24`     | 24 pixels      | How far the filter samples                  |
| `deband-grain=16`     | 16             | Adds dynamic noise to mask residual banding |

### Dithering

| Option                | Value   | Why                                       |
| --------------------- | ------- | ----------------------------------------- |
| `dither-depth=auto`   | Auto    | Match display bit depth                   |
| `temporal-dither=yes` | Enabled | Temporal dithering for smoother gradients |
| `dither=fruit`        | Fruit   | Higher quality dithering algorithm        |

### Colorspace

| Option                     | Value      | Why                                   |
| -------------------------- | ---------- | ------------------------------------- |
| `target-prim=auto`         | Auto       | Auto-detect display color primaries   |
| `target-trc=auto`          | Auto       | Auto-detect display transfer function |
| `video-output-levels=full` | Full range | Full range output for accurate colors |

### Colorspace profiles

Applied automatically based on content type.

| Profile         | Condition              | Settings                                                 |
| --------------- | ---------------------- | -------------------------------------------------------- |
| SD NTSC         | bt.601-525 primaries   | target-prim=bt.601-525, target-trc=bt.1886               |
| SD PAL          | bt.601-625 primaries   | target-prim=bt.601-625, target-trc=bt.1886               |
| HD BT.709       | bt.709 primaries       | target-prim=bt.709, target-trc=bt.1886                   |
| SDR UHD BT.2020 | bt.2020 primaries, SDR | target-prim=bt.709, gamut-mapping-mode=absolute          |
| HDR             | PQ/HLG gamma           | bt.2446a tone mapping, target-peak=auto, HDR passthrough |

### Other auto-profiles

| Profile           | Condition               | Settings                                                           |
| ----------------- | ----------------------- | ------------------------------------------------------------------ |
| Interlaced        | interlaced video frames | `deinterlace=yes` (BWDIF motion-adaptive) for older anime and DVDs |
| HTTP/HTTPS/yt-dlp | protocol profiles       | `hls-bitrate=max` (best HLS variant), `cache=yes`                  |

### Fallback scalers

These are active when no GLSL shader handles the scaling step (unusual resolutions, non-4K displays, final RGB output pass).

| Option                    | Value            | Why                                                             |
| ------------------------- | ---------------- | --------------------------------------------------------------- |
| `scale=ewa_lanczos`       | EWA Lanczos      | High quality polar luma upscale fallback                        |
| `cscale=ewa_lanczossharp` | EWA Lanczossharp | Chroma scaling                                                  |
| `dscale=catmull_rom`      | Catmull-Rom      | Good quality luma downscale                                     |
| `correct-downscaling=yes` | Enabled          | Proper windowed filter for large ratio downscaling              |
| `linear-downscaling=yes`  | Enabled          | Downscale in linear light (more correct for luminance blending) |
| `sigmoid-upscaling=yes`   | Enabled          | Sigmoid curve during upscaling to reduce ringing                |
| `scale-antiring=0.6`      | 0.6              | Anti-ringing on fallback scaler                                 |

### Subtitles

| Option                               | Value                  | Why                                                                                                      |
| ------------------------------------ | ---------------------- | -------------------------------------------------------------------------------------------------------- |
| `embeddedfonts=yes`                  | Enabled                | Use fonts embedded in video files                                                                        |
| `sub-fix-timing=no`                  | Disabled               | Don't fix subtitle timing (default)                                                                      |
| `blend-subtitles=yes`                | Enabled                | Blend subs onto the video frame before scaling (=video would do it on the GPU instead)                   |
| `demuxer-mkv-subtitle-preroll=index` | Index                  | Improved subtitle preroll for MKV files                                                                  |
| `subs-with-matching-audio=no`        | Disabled               | Don't auto-select subs matching audio language                                                           |
| `sub-gauss=1.0`                      | 1.0                    | Slight subtitle blur for readability                                                                     |
| `sub-ass-override=no`                | Disabled               | Don't override ASS subtitle styling                                                                      |
| `sub-ass-style-overrides=...`        | Custom                 | Affects non-ASS subs only (SRT and similar): PlayRes mapping and kerning. Never applied to ASS subtitles |
| `sub-filter-sdh=yes`                 | Enabled                | Filter SDH subtitles (deaf/hard-of-hearing)                                                              |
| `#sub-filter-sdh-harder=yes`         | Off (commented out)    | Stricter SDH filtering, not enabled because it can remove actual dialogue                                |
| `sub-font="Gandhi Sans"`             | Gandhi Sans            | Custom subtitle font. See [Fonts](#fonts)                                                                |
| `sub-font-size=50`                   | 50                     | Subtitle font size                                                                                       |
| `sub-color="#FFFFFF"`                | White                  | Subtitle color                                                                                           |
| `sub-margin-y=40`                    | 40px                   | Subtitle vertical margin                                                                                 |
| `sub-border-size=2.4`                | 2.4                    | Subtitle border size                                                                                     |
| `sub-border-color="#FF000000"`       | Black                  | Subtitle border color                                                                                    |
| `sub-shadow-color="#A0000000"`       | Semi-transparent black | Subtitle shadow color                                                                                    |
| `sub-shadow-offset=0.75`             | 0.75                   | Subtitle shadow offset                                                                                   |
| `sub-bold=yes`                       | Enabled                | Bold subtitles                                                                                           |

### Languages

| Option             | Value                   | Why                                                   |
| ------------------ | ----------------------- | ----------------------------------------------------- |
| `slang=enm,eng,en` | Middle English, English | Subtitle priority (enm catches honorifics in fansubs) |
| `alang=ja,jp,jpn`  | Japanese                | Audio priority (Japanese first for anime)             |

### yt-dlp

| Option                                               | Value  | Why                                                    |
| ---------------------------------------------------- | ------ | ------------------------------------------------------ |
| `ytdl-format=...`                                    | Custom | Prefer HEVC 4K, then VP9 4K, then AV1 1080p, then best |
| `ytdl-raw-options-append=external-downloader=aria2c` | aria2c | Faster downloads with aria2c                           |
| `ytdl_path` in script-opts/ytdl_hook.conf            | Unset  | mpv finds `yt-dlp` on PATH                             |

### Window

| Option                   | Value     | Why                                                                   |
| ------------------------ | --------- | --------------------------------------------------------------------- |
| `fullscreen=yes`         | Enabled   | Start in fullscreen                                                   |
| `geometry=50%:50%`       | Center    | Center window (unused when fullscreen)                                |
| `autofit=100%`           | 100%      | Fill screen (unused when fullscreen)                                  |
| `window-maximized=no`    | Disabled  | Not maximized (unused when fullscreen)                                |
| `osc=no`                 | Disabled  | Disabled because jf-mpv-osc handles the OSC                           |
| `border=no`              | Disabled  | Borderless window                                                     |
| `no-hidpi-window-scale`  | Enabled   | Do not multiply window geometry by the Windows display-scaling factor |
| `cursor-autohide=1000`   | 1 second  | Hide cursor after 1 second                                            |
| `force-window=immediate` | Immediate | Open window immediately on launch                                     |

### Cache

| Option                         | Value      | Why                                                                    |
| ------------------------------ | ---------- | ---------------------------------------------------------------------- |
| `cache=yes`                    | Enabled    | Enable demuxer cache                                                   |
| `cache-on-disk=no`             | Disabled   | Don't cache to disk                                                    |
| `demuxer-max-bytes=8192M`      | 8GB        | Large cache for Jellyfin streaming over network                        |
| `demuxer-max-back-bytes=2048M` | 2GB        | Large rewinding buffer                                                 |
| `demuxer-readahead-secs=90`    | 90 seconds | Buffers 90 seconds ahead for streaming                                 |
| `demuxer-hysteresis-secs=10`   | 10 seconds | Cache hysteresis threshold                                             |
| `cache-pause=yes`              | Enabled    | Pause when buffer is empty (prevents playback issues during streaming) |

### Playback

| Option                      | Value          | Why                                                                                                                                                      |
| --------------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `keep-open=yes`             | Enabled        | Don't close window after playback ends                                                                                                                   |
| `save-position-on-quit=yes` | Enabled        | Resume from last position                                                                                                                                |
| `save-watch-history=yes`    | Enabled        | Track watch history                                                                                                                                      |
| `autocreate-playlist=same`  | Same directory | Auto-add files from same directory                                                                                                                       |
| `video-sync=audio`          | Audio          | Audio-driven sync. The panel runs at 60 Hz, so 24 fps content plays at a 2.5:1 cadence with some judder; interpolation stays off to keep the 24 fps look |
| `interpolation=no`          | Disabled       | Anime is intentionally 24fps. Interpolation creates artifacts and loses the aesthetic                                                                    |
| `swapchain-depth=4`         | 4              | Extra presentation buffers                                                                                                                               |
| `hr-seek=absolute`          | Absolute       | Precise seeking                                                                                                                                          |
| `reset-on-next-file=...`    | Custom         | Reset audio-delay, mute, pause, speed, sub-delay between files                                                                                           |

### Screenshots

| Option                            | Value          | Why                                                           |
| --------------------------------- | -------------- | ------------------------------------------------------------- |
| `screenshot-format=png`           | PNG            | PNG format for lossless screenshots                           |
| `screenshot-dir="~/Pictures/mpv"` | ~/Pictures/mpv | Save location. mpv creates the folder on the first screenshot |
| `screenshot-template="%F-%p-%n"`  | Custom         | Filename format                                               |
| `screenshot-high-bit-depth=yes`   | Enabled        | Preserve HDR color depth                                      |
| `screenshot-tag-colorspace=yes`   | Enabled        | Tag colorspace in screenshots                                 |

### Logging

| Option                | Value   | Why                                                                               |
| --------------------- | ------- | --------------------------------------------------------------------------------- |
| `log-file=~~/mpv.log` | mpv.log | Log file location (overwritten each session). Resolves to `%APPDATA%\mpv\mpv.log` |

### File map

| File           | Description                                                          |
| -------------- | -------------------------------------------------------------------- |
| `mpv.conf`     | Main configuration: video output, decoding, cache, subtitles         |
| `input.conf`   | Keybindings: custom keys for shader toggle, deband, and more         |
| `scripts/`     | Lua scripts: OSC, thumbnails, SponsorBlock, track selection          |
| `shaders/`     | GLSL shaders: upscaling, chroma, anti-ringing, sharpening            |
| `script-opts/` | Script configuration: per-script settings                            |
| `fonts/`       | Custom fonts: Gandhi Sans for subtitles, Fluent System Icons for OSC |

## Keybindings

`input.conf` is byte-identical to the macOS repo. The four custom bindings and the stock mpv defaults carry over unchanged.

| Key       | Action                                  | Why                                                                                        |
| --------- | --------------------------------------- | ------------------------------------------------------------------------------------------ |
| `Ctrl+g`  | Cycle RAVU stack, ArtCNN stack, and off | Switch upscaling strategy (see [Keybind stacks](#keybind-stacks-toggle-manually))          |
| `Ctrl+h`  | Cycle SSimDownscaler and off            | Toggle downscaling for 4K on 1080p (see [Keybind stacks](#keybind-stacks-toggle-manually)) |
| `n`       | Toggle deband                           | Off by default, toggle when banding is visible                                             |
| `k`       | Toggle sub-ass-override                 | Switch between styled and plain subtitles                                                  |
| `>` / `<` | Next or previous episode (mpv default)  | Quick navigation during binge sessions                                                     |

## Installation

Open PowerShell and run the installs first.

```powershell
# mpv. Either of these works
winget install --id=mpv.mpv --source=winget
winget install shinchiro.mpv

# ffmpeg, for thumbfast Trickplay tile conversion
winget install --id=Gyan.FFmpeg -e

# yt-dlp, for URL playback. Unset ytdl_path finds it on PATH
winget install --id=yt-dlp.yt-dlp -e

# aria2c, the external downloader mpv.conf points at
winget install aria2

# Python 3, for the SponsorBlock script
winget install --id=Python.Python.3.13 -e
```

The Python winget ID carries a version number, so it retires when 3.13 does. If that ID is gone, find the current one with `winget search Python.Python`. Installing Python from python.org works the same way.

`ffmpeg` and `curl` do not have to be on PATH. thumbfast probes the common install locations first, so a winget, Scoop or Chocolatey install is found even when mpv is launched from a GUI. `curl.exe` ships with Windows in `C:\Windows\System32`. For anything else, set `ffmpeg_path` or `curl_path` in `script-opts/thumbfast.conf`.

Then put this repo where mpv reads its config. The standard location is `%APPDATA%\mpv\`, which is `C:\Users\<you>\AppData\Roaming\mpv\`. If you run a portable build, use `portable_config\` next to `mpv.exe` instead.

```powershell
git clone https://github.com/MrGameVlogger/mpv-config-windows.git "$env:APPDATA\mpv"

# Or copy individual files
Copy-Item mpv.conf, input.conf "$env:APPDATA\mpv\"
Copy-Item -Recurse scripts, shaders, script-opts, fonts "$env:APPDATA\mpv\"
```

Two things to check after cloning.

- If OneDrive manages your Pictures folder, `screenshot-dir="~/Pictures/mpv"` will land inside OneDrive. Change the path in `mpv.conf` if you would rather keep screenshots local
- Windows 11 needs HDR switched on in Settings, then System, then Display, before the HDR profile can pass HDR through. With HDR off, mpv tone-maps HDR to SDR instead

**Note:** If you want to use `jellyfin.lua` (disabled by default, since Jellyfin MPV Play handles this via IPC), create `script-opts/jellyfin.conf` with your server details. See `script-opts/jellyfin.conf.example` for the format. Its `image_path` must be a literal Windows path, because the script does not expand `~` or `~~`.

## Fonts

Both fonts the config needs ship in `fonts\`, so nothing has to be installed system-wide.

| Files                                                                   | Family              | Used for                                                | License                                          |
| ----------------------------------------------------------------------- | ------------------- | ------------------------------------------------------- | ------------------------------------------------ |
| `GandhiSans-Regular.otf`, `-Bold.otf`, `-Italic.otf`, `-BoldItalic.otf` | Gandhi Sans         | Subtitles. `sub-font="Gandhi Sans"` with `sub-bold=yes` | [LICENSE-GandhiSans.txt](LICENSE-GandhiSans.txt) |
| `fluent-system-icons.ttf`                                               | fluent-system-icons | Icons in the OSC                                        | MIT, (c) 2020 Microsoft                          |

mpv reads `fonts\` and loads every file there into memory before rendering. libass then prefers that copy over an installed one, so the repo copy is what renders even when Gandhi Sans is also installed on the machine.

There is one gotcha. mpv attempts to load every file in `fonts\` and logs an error for each non-font, so keep non-font files out of that directory. That is why `LICENSE-GandhiSans.txt` sits at the repo root rather than beside the fonts.

## Tuning target-peak

`target-peak` in the HDR profile caps HDR highlights at the level the panel can actually reach. Source brighter than that gets tone-mapped down. Source dimmer passes through untouched.

The shipped value is `auto`, which is mpv's own default. mpv then uses the peak the display reports, and on Windows 11 that number reaches it through `target-colorspace-hint=yes` and the `d3d11` swapchain. That is the right setting while the panel is unmeasured, and it tracks the panel across driver and Windows updates.

Pin an explicit number once you have measured the panel. Two ways to get one.

- Windows 11's HDR Calibration app (Settings, then System, then Display, then HDR, then Display calibration) reports the panel's measured peak
- Open mpv's stats page with `I` during HDR playback and read the `Display:` line, which reports the output display's max luminance in cd/m²

Then set `target-peak=<nits>` in the `[HDR]` profile and drop `auto`.

One failure mode to know about. If the display reports no peak at all, `auto` falls back to a value derived from the transfer function rather than from the panel, which can let highlights through that the panel then clips. The `Display:` line in the stats page tells you which case you are in. A plausible nit figure for your panel means `auto` is reading the display.

Set it too low and HDR highlights look dimmer than they should. The low error is the safer one.

## Related projects

- [mpv-config](https://github.com/MrGameVlogger/mpv-config), the macOS original this port is derived from
- [Jellyfin MPV Play](https://github.com/MrGameVlogger/jellyfin-mpv-play), a Jellyfin client that launches mpv from the web UI
- [thumbfast-jellyfin](https://github.com/MrGameVlogger/thumbfast-jellyfin), modified thumbfast with Jellyfin Trickplay support

## Credits and inspiration

- [mpv-config](https://github.com/MrGameVlogger/mpv-config), the macOS configuration this port follows. Shader choices, conditional profiles and the file layout come from there
- [classicjazz/mpv-config](https://github.com/classicjazz/mpv-config), a macOS mpv configuration guide with shader recommendations. Detailed write-up: [Configuring MPV for Best Video Quality](https://freetime.mikeconnelly.com/archives/5371). The original shader choices and conditional profiles are based on this guide
- [SoM-MPV-Config](https://github.com/JySzE/SoM-MPV-Config), an anime-focused mpv config. Colorspace profiles and SDH filtering are based on this config

## License

Configuration files are MIT licensed (see [LICENSE](LICENSE)). Bundled scripts and shaders carry their own licenses (MPL-2.0, GPL-3.0, MIT, Apache-2.0, see individual files). The Gandhi Sans subtitle font is not MIT. Its terms allow redistribution but forbid modifying or selling the fonts. See [LICENSE-GandhiSans.txt](LICENSE-GandhiSans.txt).

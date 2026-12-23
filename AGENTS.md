# MPV configuration notes (Windows 11)

## System

- Windows 11, NVIDIA GeForce GTX 1660 SUPER
- MiniLED display with HDR
- Rendering through Direct3D 11 (`gpu-api=d3d11`, `gpu-context=d3d11`)
- mpv v0.42.0, libplacebo v7.387.0, FFmpeg 9.0.2
- Primary media source: Jellyfin server via Jellyfin MPV Play (the shim spawns
  mpv and talks to jf-mpv-osc over script messages). jellyfin.lua is disabled.

This repo is the Windows port of
https://github.com/MrGameVlogger/mpv-config (macOS). The two hold the same file
layout and the same settings wherever the platform does not force a change.

## Backup

- Public GitHub repository: https://github.com/MrGameVlogger/mpv-config-windows
- Excludes (see .gitignore): `.DS_Store`, `Thumbs.db`, `desktop.ini`, `mpv.log`,
  `watch_later/`, `watch_history.jsonl`, `script-opts/jellyfin.conf`,
  `sponsorblock.txt`, `sponsorblock.db`

## Releases and vendored-script sync

- This repo has no release cycle: the live artifact is the git clone at
  `%APPDATA%\mpv`. Deploying means running `git -C %APPDATA%\mpv pull origin main`
  after a PR merges. Never edit the live tree without a PR. It must stay
  a clean clone.
- Two scripts are vendored from their source repos and must stay byte-identical
  with them (verify with `fc /b` or `git diff --no-index` after every sync):
  - `scripts/thumbfast.lua`, synced from
    https://github.com/MrGameVlogger/thumbfast-jellyfin releases (track the
    version pin in the Scripts section below)
  - `scripts/trickplay-jf-osc.lua`, synced from
    https://github.com/MrGameVlogger/jf-mpv-osc `main`
- Sync procedure for either: copy the file, verify it is identical to the
  source repo, open a PR here, merge, then run `git -C %APPDATA%\mpv pull`.
  Update the version pin and notes in this file in the same PR.
- Every file except `mpv.conf`, `README.md`, `AGENTS.md`, `.gitignore`,
  `script-opts/ytdl_hook.conf` and `script-opts/jellyfin.conf.example` also
  lives in the macOS repo and must match it byte for byte. A change to any of
  them belongs in both repos as a matched pair of PRs. Those six are
  Windows-specific and diverge on purpose.
- All changes go through PRs, even docs.

## Configuration philosophy

- Do NOT remove or change settings without asking, even if they appear unused.
- Keep config clean but don't sacrifice functionality for minimalism.
- When making changes, explain what and why before editing.
- Prefer commenting out over deleting when disabling features.
- Configure from the docs, not from memory: before touching a setting, read
  what the mpv manual (or the relevant upstream doc) actually says, quote it
  in the PR, and verify behavior with a test when the claim matters.

## Known issues and quirks

### thumbfast finds ffmpeg and curl without PATH

- `find_binary()` in `scripts/thumbfast.lua` probes the common install
  locations before falling back to PATH: Homebrew (Apple Silicon and Intel),
  MacPorts, Nix (NixOS, nix-darwin and the user profile), Snap, NetBSD pkgsrc,
  `/opt/ffmpeg/bin` and `/usr/bin`; on Windows, winget, Scoop, Chocolatey in
  both machine and user scope, the ffmpeg build installers, `C:\ffmpeg\bin`
  and `System32\curl.exe`.
- On Windows this resolves winget, Scoop and choco installs that never reach
  PATH in a GUI-launched mpv. `ffmpeg_path` and `curl_path` in
  `script-opts/thumbfast.conf` cover installs the probe does not know about.
- This came to this repo as a one-off patch in
  `fix/windows-accuracy-and-ffmpeg-discovery`, then landed upstream in
  thumbfast-jellyfin v1.3.0 and the patch was dropped on the next sync. Do not
  reintroduce a local patch: fix it upstream and sync down.
- `curl` is not a dependency to install. Windows 10 1803 and later ship
  `curl.exe` in `C:\Windows\System32`, and the probe finds it there.

### SponsorBlock needs Python

- `sponsorblock.lua` calls `python` on Windows and `python3` elsewhere. Install
  Python 3 and confirm `python --version` resolves in a fresh terminal. A
  GUI-launched mpv inherits the user PATH, so no extra config is needed.
- The script writes `sponsorblock.txt` and `sponsorblock.db` into
  `~~/scripts/sponsorblock_shared/`. Both are gitignored.

### Gandhi Sans ships in fonts/

- `sub-font="Gandhi Sans"` resolves from `fonts/GandhiSans-*.otf` in this repo.
  Nothing needs installing system-wide. mpv loads every file in `fonts/` into
  memory and libass prefers that copy over an installed one, so the repo copy
  renders even when the family is also installed.
- `sub-bold=yes` needs `GandhiSans-Bold.otf`. Keep all four styles (Regular,
  Bold, Italic, Bold Italic). All four are byte-identical to the originals,
  unmodified, which is what the license requires.
- `fonts/fluent-system-icons.ttf` is the OSC icon font. Keep it.
- Keep non-font files out of `fonts/`. mpv attempts to load every file there
  and logs "Error opening memory font" for each one. That is why
  `LICENSE-GandhiSans.txt` sits at the repo root.

### HDR needs Windows HDR enabled

- The `[HDR]` profile sets `target-colorspace-hint=yes`, which hands HDR metadata
  to the Windows compositor on the `d3d11` and `winvk` contexts. Windows HDR
  being off means mpv tone-maps HDR to SDR instead of passing it through.
- `target-peak=auto` reads the panel's real peak from the Windows compositor.
  The MiniLED panel has not been measured, so there is no pinned value. Pin an
  explicit nit value once it is. See "Tuning target-peak" in the README.

### OneDrive may redirect Pictures

- `screenshot-dir="~/Pictures/mpv"` resolves under OneDrive if OneDrive manages
  the Pictures folder. mpv creates the folder on the first screenshot either
  way.

### Hardware decoding

- `hwdec=auto-copy` is required (not zero-copy) because scripts need CPU-side
  frame access. thumbfast Trickplay and the local thumbnail fallback both read
  CPU-side frames.
- On the GTX 1660 SUPER this resolves to `d3d11va-copy`. `nvdec-copy` is the explicit
  alternative if the D3D11 decoder misbehaves. Both are documented as
  commented options in mpv.conf.
- `hwdec-codecs=all` enables hardware decoding for all codecs.
- `hwdec-threads=4` is mpv's own default, stated explicitly.

### Direct3D 11 over Vulkan

- The macOS config needs Vulkan through MoltenVK because macOS has no other
  path. Windows has native Direct3D 11, which gives better hardware-decode
  interop and full HDR swapchain hints.
- A commented `winvk` block sits in the General section of mpv.conf. Switching
  means commenting the `gpu-api`/`gpu-context` pair in SELF-SERVICE and
  uncommenting that block. Nothing else in the file changes.
- `vulkan-async-transfer` and `vulkan-async-compute` only apply to a Vulkan
  context. They ship commented out with the block.

### Stream blips used to pause playback (2026-12-23)

- A network blip mid-film surfaces in mpv as a momentary EOF. `--keep-open` is
  documented to "act like `set pause yes` on EOF, unless the
  `--keep-open-pause=no` option is set" (mpv manual), so the player paused and
  never resumed on its own.
- `[protocol.http]` now sets `keep-open-pause=no` and FFmpeg's http reconnect
  options through `stream-lavf-o` (the stream layer, where libavformat stream
  AVOptions belong). The per-option citations are in mpv.conf.
- Verified with a drop proxy that severs the stream mid-playback: with these
  options the reconnect resumes at the exact byte offset and playback
  continues in the same window.
- `cache-pause=yes` is unrelated and stays: that is mpv's "buffering" mode and
  it unpauses by itself when data is available again.
- Sources: the mpv manual, the FFmpeg protocols doc (http), and
  `ffmpeg -h protocol=http` for the build's own option summary. The build's
  summary for `reconnect_delay_max` reads "max reconnect delay in seconds
  after which to give up" but the observed behavior (90 reconnects over two
  minutes with the value at 5) shows it caps the per-retry backoff;
  `reconnect_delay_total_max` is the give-up budget.

## mpv.conf structure

### Audio

- `ao=wasapi` is the Windows audio output (Windows Audio Session API).
- `volume-max=200` allows volume above 100%.
- `audio-exclusive=yes` and `wasapi-exclusive-buffer` are commented out.
  Exclusive WASAPI is bit-perfect but locks the device away from every other app.

### Video output

- `vo=gpu-next` is the libplacebo-based renderer (default in mpv 0.41)
- `gpu-api=d3d11` selects the Direct3D 11 backend
- `gpu-context=d3d11` selects the Win32 D3D11 context
- `profile=high-quality` sets ewa_lanczossharp scaling, sigmoid upscaling, and more

### Deband

- `deband=no` is the default. The `n` key toggles deband at runtime.
- `deband-iterations=4`, `deband-range=24`, `deband-grain=16` are configured for when the toggle is active. Do NOT remove these.

### Cache

- `demuxer-max-bytes=8192M` is intentionally high for Jellyfin streaming over the network.
- `demuxer-max-back-bytes=2048M` allows a large rewinding buffer.
- `demuxer-readahead-secs=90` buffers 90 seconds ahead for streaming.
- `demuxer-hysteresis-secs=10` is the cache hysteresis threshold.
- `cache-pause=yes` pauses playback when the buffer is empty (prevents playback issues during streaming). mpv calls this "buffering" and unpauses automatically once data is available again (`--cache-pause` in the manual).

### Playback

- `video-sync=audio` is audio-driven sync.
- `interpolation=no` is disabled. Anime is intentionally 24fps, interpolation creates artifacts and loses the aesthetic.
- `hr-seek=absolute` gives precise seeking.
- `keep-open=yes` keeps the window open after playback ends.
- `keep-open-pause=no` is set for HTTP streams only (see `[protocol.http]`).
  The manual documents that `--keep-open` "will act like `set pause yes` on
  EOF, unless the `--keep-open-pause=no` option is set", and a network blip
  surfaces as a momentary EOF.
- `save-position-on-quit=yes` resumes from the last position.
- `save-watch-history=yes` tracks watch history.
- `autocreate-playlist=same` adds files from the same directory automatically.
- `swapchain-depth=4` adds extra presentation buffers.
- `reset-on-next-file=audio-delay,mute,pause,speed,sub-delay` resets those between files.

### Screenshots

- `screenshot-format=png` saves PNG for lossless screenshots.
- `screenshot-dir="~/Pictures/mpv"` is the save location. mpv expands `~/` to your user profile and creates the folder on first use.
- `screenshot-template="%F-%p-%n"` is the filename format.
- `screenshot-high-bit-depth=yes` preserves HDR color depth.
- `screenshot-tag-colorspace=yes` tags colorspace in screenshots.

### Logging

- `log-file=~~/mpv.log` is the log file location (overwritten each session). It resolves to `%APPDATA%\mpv\mpv.log`.

### Window

- `fullscreen=yes` starts in fullscreen.
- `osc=no` disables the built-in OSC because trickplay-jf-osc.lua replaces it.
- `border=no` gives a borderless window.
- `no-hidpi-window-scale` stops mpv multiplying window geometry by the Windows display-scaling factor.
- `cursor-autohide=1000` hides the cursor after 1 second.
- `geometry=50%:50%` centers the window (unused when fullscreen).
- `autofit=100%` fills the screen (unused when fullscreen).
- `window-maximized=no` leaves the window unmaximized (unused when fullscreen).
- `force-window=immediate` opens the window immediately on launch.

### Subtitles

- `blend-subtitles=yes` composites subtitles on the CPU (`=video` would move it to the GPU).
- `sub-gauss=1.0` blurs subtitles slightly for readability.
- `sub-ass-override=no` keeps ASS subtitle styling intact.
- `sub-ass-style-overrides=playresx=1920,playresy=1080,Kerning=yes` affects non-ASS subs only (SRT and similar). It is never applied to ASS subtitles.
- `subs-with-matching-audio=no` skips subtitles that match the audio language.
- `demuxer-mkv-subtitle-preroll=index` improves subtitle preroll for MKV files.
- Custom subtitle styling uses the Gandhi Sans font, black border and shadow.
  - `sub-font="Gandhi Sans"`, `sub-font-size=50`, `sub-color="#FFFFFF"`
  - `sub-margin-y=40`, `sub-border-size=2.4`, `sub-border-color="#FF000000"`
  - `sub-shadow-color="#A0000000"`, `sub-shadow-offset=0.75`, `sub-bold=yes`
- Gandhi Sans ships in `fonts/GandhiSans-*.otf`, so the subtitle font works
  without being installed system-wide. `sub-bold=yes` needs
  `GandhiSans-Bold.otf`, so keep all four styles. Keep non-font files out of
  `fonts/`: mpv attempts to load every file there and logs an error for each
  one. That is why `LICENSE-GandhiSans.txt` sits at the repo root.

### Languages

- Subtitle priority: enm (Middle English), eng, en (honorifics before English).
- Audio priority: ja, jp, jpn (Japanese first).
- Dub config is commented out. Switch manually when needed.

### yt-dlp

- Format preference: HEVC 4K, then VP9 4K, then AV1 1080p, then best.
- Uses aria2c as external downloader.
- `ytdl_path` in `script-opts/ytdl_hook.conf` is left unset so mpv finds
  `yt-dlp` on PATH. Set it only for an install off PATH, and use a full Windows
  path. The file does not accept comments after a value.

### Profiles (conditional auto-profiles)

#### [HDR]

- Triggers when content has PQ or HLG gamma (HDR content).
- Uses bt.2446a tone mapping (fallback if display can't handle HDR natively).
- `target-peak=auto` reads the panel's real peak from the Windows compositor.
  Pin an explicit nit value once the panel is measured.
- `target-colorspace-hint=yes` signals HDR passthrough to the Windows compositor.

#### [4K]

- Triggers when height >= 2160.
- Applies CfL_Prediction and SSimSuperRes shaders.
- Does NOT use ravu-zoom (native resolution doesn't need upscaling).

#### [1080p-1440p]

- Triggers when height >= 1080 and < 2160.
- Applies the full shader chain: ravu-zoom, CfL_Prediction, and SSimSuperRes.
- This is the most common profile for anime BDRips.

#### [Sub-1080p]

- Triggers when height < 1080.
- Uses the same full shader chain as 1080p-1440p.
- ravu-zoom handles the larger upscale factor.

## Scripts

Vendored scripts and fonts keep their upstream licenses; the repo's MIT
`LICENSE` covers the configuration itself, not the files in `scripts/` or
`fonts/`. Known terms:
`trickplay-jf-osc.lua` is GPL-3.0-or-later for the jellyfin-mpv-shim-derived
parts (Material icon data Apache-2.0, mpv `osc.lua` base terms, see its repo
`LICENSE.md`); `thumbfast.lua` and
`backup/thumbfast-upstream.lua` are MPL-2.0 (in-file headers);
`fonts/fluent-system-icons.ttf` is MIT (c) 2020 Microsoft Corporation;
`fonts/GandhiSans-*.otf` carries Librerias Gandhi S.A. de C.V.'s own terms,
which permit redistribution but forbid modifying the fonts and forbid selling
or renting them. See `LICENSE-GandhiSans.txt`, generated from the license
record embedded in the font files themselves.

### trickplay-jf-osc.lua

- Jellyfin-styled OSC with built-in Trickplay support.
- Maintained at https://github.com/MrGameVlogger/jf-mpv-osc (originally from
  https://github.com/iwalton3/jf-mpv-osc). Vendored here byte-identical.
  Keep the two copies in sync.
- Replaces ModernX as the active OSC.
- Works with thumbfast for seekbar thumbnails.
- `osc=no` in mpv.conf disables the built-in OSC (this script replaces it).
- With the shim it provides action sheets (subtitles, audio, settings), queue
  prev/next, favorite, skip-intro and SyncPlay. Every control also works on
  plain-mpv playback (local files) via its hostless fallbacks: back and close
  quit mpv, Screenshot and "Quit Without Saving Position" act locally, and
  the subtitle style rows edit mpv's sub-scale, sub-pos and sub-color.

### modernx.lua (v0.4.7) (disabled)

- On-screen controller replacement by zydezu.
- Repo: https://github.com/zydezu/ModernX
- Parked at `backup/modernx.lua.disabled` (out of `scripts/`, because mpv attempts to load every file there).
- Config: script-opts/modernx.conf
- Re-enable by moving it back to `scripts/modernx.lua` and disabling trickplay-jf-osc.lua.

### jellyfin.lua (disabled)

- Jellyfin playback integration by EmperorPenguin18.
- Repo: https://github.com/EmperorPenguin18/mpv-jellyfin
- Parked at `backup/jellyfin.lua.disabled` (out of `scripts/`). Jellyfin MPV Play handles
  playback via IPC now. Kept for standalone use without the app.
- Config: script-opts/jellyfin.conf.example (copy to jellyfin.conf to use).
  `image_path` must be a literal Windows path. The script does not expand `~`
  or `~~`, and it creates the folder itself. Its `mkdir` is already
  Windows-aware.

### sponsorblock.lua

- SponsorBlock segment skipping, zydezu's fork for modernx integration.
- Repo: https://github.com/zydezu/mpvconfig/blob/main/scripts/sponsorblock.lua
- Companion files: sponsorblock_shared/main.lua, sponsorblock_shared/sponsorblock.py
- Config: script-opts/sponsorblock.conf
- Calls `python` on Windows. Needs Python 3 on PATH.

### thumbfast.lua

- Video thumbnail generation on seekbar hover.
- Fork of https://github.com/po5/thumbfast with Jellyfin Trickplay support.
  It fetches server-side thumbnails for Jellyfin streams instead of spawning
  a subprocess, and falls back to the normal thumbfast subprocess otherwise.
- Requires `curl` and `ffmpeg` for Trickplay. Both are resolved at startup by
  probing the common install locations per OS, then PATH. `ffmpeg_path` and
  `curl_path` in `script-opts/thumbfast.conf` override the probe. See
  "thumbfast finds ffmpeg and curl without PATH" above.
- Config: script-opts/thumbfast.conf
- Upstream backup: `backup/thumbfast-upstream.lua` (verified exact copy from GitHub; kept out of `scripts/` because mpv attempts to load every file there).
- Synced from https://github.com/MrGameVlogger/thumbfast-jellyfin (v1.3.2),
  kept byte-identical with its `thumbfast-jellyfin.lua`. v1.3.1 fixed
  Trickplay on Windows: mpv's `stdin_data` never reaches the child process,
  so the old curl stdin config (`-K -`) sent no auth header and every Jellyfin
  API request returned 401. The header now rides a temp config file with
  `-K`. v1.3.2 only drops the dead `stdin_data` plumbing from the script.
- Standalone release: https://github.com/MrGameVlogger/thumbfast-jellyfin

### trackselect.lua

- Track selection helper. Selects non-dub audio and subtitle tracks automatically.
- Repo: https://github.com/po5/trackselect
- Config: script-opts/trackselect.conf

### autocrop.lua (disabled)

- Stock mpv script for automatic black bar detection and cropping.
- Currently parked at `backup/autocrop.lua.disabled` (out of `scripts/`).
- Disabled because it caused pixel format toggling between p010 and yuv420p10 with hwdec=auto-copy.
- If re-enabled, it may cause constant GPU pipeline switching with 10-bit content.

## Shaders

All shaders are in the `shaders/` directory and applied via conditional profiles.

### ravu-zoom-ar-r3.hook

- High-quality upscaling shader from the RAVU family.
- Handles both luma and chroma upscaling.
- Applied for content below native display resolution.
- Source: https://github.com/bjin/mpv-prescalers (file: ravu-zoom-ar-r3.hook in repo root)

### CfL_Prediction.glsl

- Chroma from luma prediction by João Chrisóstomo.
- Reconstructs chroma signal from luma information for better chroma upsampling.
- Applied to all content.
- Source: https://github.com/Artoriuz/glsl-chroma-from-luma-prediction

### SSimSuperRes.glsl

- Super-resolution shader by Shiandow.
- Sharpens detail based on structural similarity (SSIM).
- 4 render passes (2 downscale, variance, and a 3x3 final).
- Has a `#define oversharp 0.5` parameter (line 151) but changing it doesn't reduce GPU load.
- Source: Originally from igv/SSimSuperRes (repo no longer available on GitHub). Commonly distributed through mpv community shader collections.

### Other available shaders (not in auto-profiles, toggled via keybinds)

- ArtCNN_C4F16.glsl. Neural network upscaling by João Chrisóstomo and Kacper Michajłow. Source: https://github.com/Artoriuz/ArtCNN
- SSimDownscaler.glsl. High-quality downscaling by Shiandow. Source: Originally from igv/SSimDownscaler (repo no longer available). Commonly distributed through mpv community.
- adaptive-sharpen.glsl. Adaptive sharpening filter by bacondither. Source: https://github.com/bacondither/Adaptive-sharpen

## Troubleshooting

### Frame drops

1. Check `DS:` or `Dropped:` in the status line.
2. Verify `video-sync=audio` is active.
3. Check GPU usage in Task Manager or `nvidia-smi`. If it is low, the bottleneck is elsewhere (decode, disk, or network).
4. If drops happen only on HDR content, check that Windows HDR is on and that `target-colorspace-hint=yes` is reaching the compositor.
5. If drops happen only in windowed playback, try `hwdec=d3d11va-copy` instead of `auto-copy`.

### No seekbar thumbnails

1. Confirm `ffmpeg` resolves in a fresh terminal. `where.exe ffmpeg`.
2. Confirm `curl.exe` resolves. It ships with Windows, so a failure means PATH is broken.
3. Check `script-opts/thumbfast.conf` for `tls_verify` if the Jellyfin server uses a self-signed certificate.

### SponsorBlock does nothing

1. Confirm `python --version` resolves in a fresh terminal.
2. Check the log for `sponsorblock` errors.

### Subtitles use the wrong font

1. `fonts\GandhiSans-*.otf` are missing, so mpv falls back to its default font. They ship in this repo, so a fresh clone has them.

### Log locations

- mpv log: `%APPDATA%\mpv\mpv.log` (overwritten each session)
- Jellyfin logs: `%LOCALAPPDATA%\jellyfin-mpv-play\` (or the folder shown in Jellyfin MPV Play)

### Key commands for debugging

- `i` shows the stats overlay once, `I` toggles it. Shows dropped frames, sync, codec info, and the `Display:` line with output luminance in cd/m²
- `?` shows the Active Key Bindings page (stats page 4)
- `n` toggles deband
- `j` or `J` cycles subtitles
- `#` cycles audio tracks

Note that `scripts/stats` registers its bindings by name only and passes `nil`
for the key. Every key above comes from mpv's compiled-in default `input.conf`,
not from the copy in this repo, which only adds the four custom bindings.

### Custom keybinds (input.conf)

- `Ctrl+g` cycles the RAVU stack, the ArtCNN stack, and off
- `Ctrl+h` toggles SSimDownscaler on and off
- `n` toggles deband (changed from `b` to avoid a ModernX conflict)
- `k` toggles sub-ass-override (force or no)

## Version history

- 2026-12-18: thumbfast-jellyfin synced to v1.3.1. Restores Trickplay on Windows: every Jellyfin API request returned 401 because mpv never delivered the curl stdin config to the child process. The user-ID lookup now also retries before giving up.
- 2026-12-16: initial Windows 11 port of the macOS config at mpv 0.42.0. Direct3D 11 replaces MoltenVK Vulkan, WASAPI replaces CoreAudio, target-peak left at auto to read the unmeasured MiniLED panel's peak from the compositor.

- 2026-12-23: stream resilience for HTTP: `[protocol.http]` gains
  `keep-open-pause=no` and FFmpeg's http reconnect options via
  `stream-lavf-o`. A network blip used to leave playback paused forever.

## Credits and inspiration

- https://github.com/MrGameVlogger/mpv-config, the macOS configuration this port follows
- classicjazz/mpv-config, a macOS mpv configuration guide with shader recommendations
- SoM-MPV-Config, an anime-focused mpv config with colorspace profiles and SDH filtering

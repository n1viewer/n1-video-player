# N1 Video Player — Free Windows Video Player with RTX VSR & RTX HDR

**Give old movies new life.** Rediscover a favorite DVD rip on a larger screen, watch a film in HDR, or pick up an episode where you left off. N1 Video Player plays local video on Windows x64. It’s free, with no ads, subscriptions, paid features, or account requirement.

**[Download for Windows (EXE)](https://n1viewer.com/downloads/N1VideoPlayer_Setup.exe)** · [Official website](https://n1viewer.com/video-player/) · [Releases](https://github.com/n1viewer/n1-video-player/releases) · [Report an issue](https://github.com/n1viewer/n1-video-player/issues)

## Download

**N1 Video Player 2.20.30** — Windows x64 standalone installer.

What's new: Optimized HEVC (H.265) video decoding for improved playback stability.

- [Download the installer](https://n1viewer.com/downloads/N1VideoPlayer_Setup.exe)
- [Official product page](https://n1viewer.com/video-player/)
- [Microsoft Store](https://apps.microsoft.com/detail/9N77R2HXPL0Q)

The installer is hosted on the official website. The Microsoft Store edition is available separately; its current version can differ from the standalone release. Third-party source bundles in Releases are not application installers.

## Picture quality

- **NVIDIA RTX Video Super Resolution (VSR)** sharpens upscaled video and reduces visible compression artifacts. It’s especially useful when a lower-resolution movie fills a larger screen.
- **NVIDIA RTX Video HDR** converts SDR video to HDR for richer highlights, contrast, and color on an HDR display. VSR and RTX HDR have separate switches, so you can use either enhancement on its own or enable both.
- **10-bit HDR playback** supports HDR10 (PQ) and HLG video. The player uses hardware-accelerated Direct3D 11 rendering and DirectComposition.
- **GPU selection** lets you choose your discrete or integrated GPU and see which device is active.

RTX Video enhancements require a compatible NVIDIA RTX GPU and supported drivers.

## Your video library

Open **Library** to continue an unfinished movie from its saved position, revisit your watch history, or browse recently added and previously discovered videos. Mark favorite films, episodes, and clips for quick access. To browse by location, use the integrated folder explorer and thumbnail **Gallery**.

## Playback controls

- Choose a borderless **Modern** window or a **Classic** window with a standard frame. Fullscreen controls hide automatically.
- Use **Fit** to see the whole frame or **Fill** to crop the edges and fill the screen.
- Switch audio and subtitle tracks or open an external subtitle file. Audio details include codec, channel count, sample rate, and bitrate when the file provides them.
- Press **Space** to play or pause, **F** for fullscreen, or **← / →** to seek back or forward 30 seconds. Standard media keys are also supported.

## Media compatibility

**25 recognized video file extensions**

MP4, MKV, MOV, AVI, WEBM, M4V, WMV, TS, MTS, M2TS, M2T, MXF, 3GP, 3G2, MPG, MPEG, MPE, MPV, M2V, VOB, ASF, DIVX, FLV, F4V, OGV.

**Audio tracks in video files**

AAC, MP3, MPEG Audio, Vorbis, Opus, WMA, Dolby Digital (AC-3), Dolby Digital Plus (E-AC-3), DTS, Dolby TrueHD, FLAC, ALAC, and PCM. Playback depends on the codecs inside each file.

## Bug reports and feature requests

For support or privacy inquiries, use [GitHub Issues](https://github.com/n1viewer/n1-video-player/issues). Please do not post personal information, private media or unredacted diagnostic logs publicly.

For playback issues, include the player version, Windows version, GPU, and steps to reproduce. For RTX or HDR issues, also mention your display and which enhancements were enabled. [Open a GitHub issue](https://github.com/n1viewer/n1-video-player/issues)

## Third-party sources and licenses

N1 Video Player is proprietary. The open-source components used by the player retain their respective licenses. This repository is the public home for their release-specific corresponding source archives, notices and build information; it does not contain the proprietary N1 application source code.

- [Third-party software and licensing terms](THIRD_PARTY.md)
- [How to identify and download the matching source archive](SOURCE_DOWNLOADS.md)
- [Official license information](https://n1viewer.com/video-player/licenses/)
- [Privacy policy](https://n1viewer.com/video-player/privacy/)

**Source availability:** [Third-party source release for runtime `0dd4e795fb79db7ed4b0d087`](https://github.com/n1viewer/n1-video-player/releases/tag/runtime-0dd4e795fb79db7ed4b0d087) includes the main archive and two MSYS2 supplements. See the [matching source index and SHA-256 files](SOURCE_DOWNLOADS.md); match the Runtime ID from your installed package reference.

The historical [N1 Video Player 2.14.79 third-party source release](https://github.com/n1viewer/n1-video-player/releases/tag/runtime-1a33f61934fb074e6903ad36) remains available (runtime ID `1a33f61934fb074e6903ad36`). [Download its source bundle](https://github.com/n1viewer/n1-video-player/releases/download/runtime-1a33f61934fb074e6903ad36/N1VP-third-party-source-1a33f61934fb074e6903ad36.zip) · [SHA-256 file](https://github.com/n1viewer/n1-video-player/releases/download/runtime-1a33f61934fb074e6903ad36/N1VP-third-party-source-1a33f61934fb074e6903ad36.zip.sha256).

The website and in-app links remain on n1viewer.com. Large source archives and their checksums are hosted in [GitHub Releases](https://github.com/n1viewer/n1-video-player/releases), not on the website.

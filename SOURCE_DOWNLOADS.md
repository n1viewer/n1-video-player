# Corresponding source downloads

This repository hosts release-specific source materials for the third-party runtime of N1 Video Player. The application itself is distributed separately from these source materials.

**Current status:** the [third-party source release for runtime `0dd4e795fb79db7ed4b0d087`](https://github.com/n1viewer/n1-video-player/releases/tag/runtime-0dd4e795fb79db7ed4b0d087) is published, including the main archive and two MSYS2 supplements. The earlier [2.14.79 third-party source bundle](https://github.com/n1viewer/n1-video-player/releases/tag/runtime-1a33f61934fb074e6903ad36) remains available. Match the Runtime ID from your installed package reference.

## Find the correct archive

1. Locate `licenses/N1_SOURCE_REFERENCE.txt` in the installed application package. It identifies the VLC revision, Runtime ID, archive name, SHA-256 and official download page.
2. Find the matching Runtime ID in [GitHub Releases](https://github.com/n1viewer/n1-video-player/releases). The application version alone may not uniquely identify a runtime.
3. Download the named asset `N1VP-third-party-source-<Runtime ID>.zip` and its companion `.zip.sha256` file, plus any required source supplements listed for that Runtime ID. GitHub's automatically generated **Source code (zip)** and **Source code (tar.gz)** archives of this repository are not the corresponding library source bundle.
4. Verify the SHA-256 before extracting the archive. In PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\N1VP-third-party-source-<Runtime ID>.zip'
```

Compare the result with the digest in the companion checksum file and the installed source reference. Replace the placeholder with the actual runtime ID.

## What to look for in the archive

The source bundle is intended to include the exact modified VLC source, corresponding dependency sources, applicable license and copyright notices, build recipes and configuration, a runtime inventory, and release-specific build and library-replacement instructions. Read `SOURCE_EXPORT_REPORT.json` and the included build and replacement instructions inside the archive. The proprietary N1 application source is not part of these materials.

If an archive needs to be split to fit hosting limits, the release must provide every part, a reconstruction procedure, and the checksum of the reconstructed original archive.

## Release index

### Runtime `0dd4e795fb79db7ed4b0d087`

VLC upstream revision: `623d7b909226a79d09cb57cf9cec1026d75e6df5`.

Download all three archives and their companion SHA-256 files from the [runtime release](https://github.com/n1viewer/n1-video-player/releases/tag/runtime-0dd4e795fb79db7ed4b0d087).

| Archive | Bytes | SHA-256 |
| --- | ---: | --- |
| [Main ZIP](https://github.com/n1viewer/n1-video-player/releases/download/runtime-0dd4e795fb79db7ed4b0d087/N1VP-third-party-source-0dd4e795fb79db7ed4b0d087.zip) · [SHA-256 file](https://github.com/n1viewer/n1-video-player/releases/download/runtime-0dd4e795fb79db7ed4b0d087/N1VP-third-party-source-0dd4e795fb79db7ed4b0d087.zip.sha256) | 604,313,123 | `2d015b3c7f5a52ddae5f69cbacc323aecbf1939d008f3fbfd875f53010d2c7d7` |
| [MSYS2 dynamic runtime ZIP](https://github.com/n1viewer/n1-video-player/releases/download/runtime-0dd4e795fb79db7ed4b0d087/N1VP-third-party-source-0dd4e795fb79db7ed4b0d087-MSYS2-dynamic-runtime.zip) · [SHA-256 file](https://github.com/n1viewer/n1-video-player/releases/download/runtime-0dd4e795fb79db7ed4b0d087/N1VP-third-party-source-0dd4e795fb79db7ed4b0d087-MSYS2-dynamic-runtime.zip.sha256) | 167,143,136 | `125042cf61995a83355b6dcf30e159f756f94b16b0bf47d407e5481c02b25768` |
| [MSYS2 conservative candidates ZIP](https://github.com/n1viewer/n1-video-player/releases/download/runtime-0dd4e795fb79db7ed4b0d087/N1VP-third-party-source-0dd4e795fb79db7ed4b0d087-MSYS2-conservative-candidates.zip) · [SHA-256 file](https://github.com/n1viewer/n1-video-player/releases/download/runtime-0dd4e795fb79db7ed4b0d087/N1VP-third-party-source-0dd4e795fb79db7ed4b0d087-MSYS2-conservative-candidates.zip.sha256) | 109,748,157 | `17456a3a957b1f03e574937d4f82c3707af930a6a2b7d65e559f70f49aa7f280` |

The original source export report identifies 17 missing conservative MSYS2 source-package archives. The supplements contain those 17 exact archives with original signed package build recipes, source materials, SHA-256 and detached signatures. Two (GCC and winpthreads) correspond to actual dynamic runtime dependencies; the remaining 15 are conservatively possible static candidates, not proven linked components. Retain the original report, all notices and the matching build-and-replace instructions. No proprietary N1 application source is included. This publication does not independently establish complete license compliance.

### Historical runtime `1a33f61934fb074e6903ad36` (2.14.79)

| Application version | Runtime ID | Source archive | Status |
| --- | --- | --- | --- |
| 2.14.79 | `1a33f61934fb074e6903ad36` | [ZIP](https://github.com/n1viewer/n1-video-player/releases/download/runtime-1a33f61934fb074e6903ad36/N1VP-third-party-source-1a33f61934fb074e6903ad36.zip) · [SHA-256](https://github.com/n1viewer/n1-video-player/releases/download/runtime-1a33f61934fb074e6903ad36/N1VP-third-party-source-1a33f61934fb074e6903ad36.zip.sha256) | Published |

Archive size: 990,915,558 bytes.

SHA-256: `7d7bd15d73afc085f50b2e6410837c3773b02061391bc0987bb377b48c49633d`.

The source export report describes its scope and limitations. Publication and binary hash matching do not by themselves establish complete license compliance.

Official license page: https://n1viewer.com/video-player/licenses/

[Third-party software and licensing terms](THIRD_PARTY.md)

## Additional release-specific notices and instructions

- [Supplemental license and attribution texts for 2.14.79](licenses/1a33f61934fb074e6903ad36/SUPPLEMENTAL_NOTICES.txt)
- [Using compatible modified LGPL libraries with 2.14.79](licenses/1a33f61934fb074e6903ad36/LIBRARY_REPLACEMENT.md)

The supplemental notices identify upstream versions and include full license texts and additional attribution. Consult the published source bundle for exact MSYS2 packages, file-level notices and patches. The standalone replacement method is based on source inspection; the local MSIX replacement procedure has not been executed on Windows.

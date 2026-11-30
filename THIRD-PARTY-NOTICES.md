# Third-party software

The original BingOne components in version 0.4.11 and later are copyright © 2026 Adil Moumen, under the BingOne end-user license included with the distribution. The components below retain their own licenses. The media engines are launched as separate local programs.

## mpv

Copyright mpv, MPlayer and mplayer2 contributors; GPL-2.0-or-later by default with mixed-license components. See `docs/licenses/mpv-Copyright.txt`, GPL/LGPL texts and upstream source notices.

Windows build: shinchiro `20261104`, mpv commit `46787be250`, unmodified. Binary URL and SHA-256 in `build/engines.lock.json` (also included in the portable archive).

- mpv source: https://github.com/mpv-player/mpv/tree/46787be250
- Build recipes/dependency sources: https://github.com/shinchiro/mpv-winbuild-cmake/releases/tag/20261104 and https://github.com/shinchiro/mpv-winbuild-cmake
- mpv licensing: https://github.com/mpv-player/mpv/blob/46787be250/Copyright
- Bundled D3D compiler DLL and fonts configuration are from this same upstream Windows package; see its build recipes and notices.

## FFmpeg / ffprobe

Copyright FFmpeg contributors. Gyan `9.0.2-essentials_build`, GPL v3, source commit `946fcce07b`, unmodified executables. The Windows installer includes the upstream LICENSE and README in `engines/ffmpeg/`. See `docs/licenses/GPL-3.0.txt`.

- Distribution: https://www.gyan.dev/ffmpeg/builds/
- Source: https://github.com/FFmpeg/FFmpeg/tree/946fcce07b
- License/build guidance: https://ffmpeg.org/legal.html

The embedded codecs/filters retain their own notices. These engines are not authored by Adil.

## Application frameworks

- Avalonia 12.1.4, copyright AvaloniaUI OÜ and contributors, MIT. https://github.com/AvaloniaUI/Avalonia/tree/12.1.4 ; license in `docs/licenses/`.
- CommunityToolkit.Mvvm 8.4.0, .NET Foundation and contributors, MIT. https://github.com/CommunityToolkit/dotnet ; license in `docs/licenses/`.
- .NET 10 runtime, copyright .NET Foundation and contributors, The .NET source and Windows runtime distribution have distinct licensing terms. See the license and notices shipped with the exact Windows runtime distribution. https://github.com/dotnet/runtime
- SkiaSharp, HarfBuzzSharp, ANGLE and other transitive native dependencies retain their upstream licenses. Avalonia's package manifests enumerate those dependencies; restore uses the exact direct versions in the project files. https://github.com/mono/SkiaSharp and https://github.com/harfbuzz/harfbuzz

The Cormorant Garamond Italic signature font is supplied under the SIL Open Font License 1.1. Its full license and copyright notice are included as `docs/licenses/Cormorant-Garamond-OFL.txt`.

Test-only xUnit, Avalonia.Headless and Microsoft.NET.Test.Sdk packages are not included as application functionality.

## Chromaprint / fpcalc 1.6.2

Official, unmodified x86-64 Windows fpcalc binary from the Chromaprint release by Lukas Lalinsky and contributors. Used as a separate local process to fingerprint bounded WAV excerpts. Chromaprint's own code is MIT; the upstream license describes the combined project as LGPL 2.1 because it includes FFmpeg code. The executable also incorporates FFmpeg; its build provenance and dependency sources are available upstream. The Windows installer includes the original license and LGPL text in `engines/chromaprint/` and `docs/licenses/`.

- Release and executable: https://github.com/acoustid/chromaprint/releases/tag/v1.6.2
- Source: https://github.com/acoustid/chromaprint/tree/v1.6.2
- License: https://github.com/acoustid/chromaprint/blob/v1.6.2/LICENSE.md
- Build recipes: https://github.com/acoustid/chromaprint/tree/v1.6.2/.github/workflows
- Exact archive SHA-256 is pinned in build/engines.lock.json (also engines.lock.json in the portable package).

No AcoustID service call or fingerprint upload is made. Generated fingerprints stay on the user's PC.

# Windows Native Builds

Previous Page [Installation](Installation) | [Home](Home)

Next Page [MacOS Build](MacOS-Build) | [Linux Build](Linux-Build)

<img src="assets/tbc-tools/v3.x.x/analyse-vhs-decode-svhs-&-scopes.png" width="600" alt="ld-analyse">

> TBC Tools (`ld-analyse`) — the GUI analysis & export hub of the tbc-tools suite.

These instructions cover installing and building **tbc-tools** only — the post-decode TBC processing toolchain. It consumes `.tbc` files produced by the RF decode projects; the decoders themselves are separate repositories and are not covered here.

- [VHS Decode](https://github.com/oyvindln/vhs-decode/releases) (Python)
- [Tape Decode](https://github.com/harrypm/tape-decode-rust-gui/releases/) (Real-Time Rust Version)


## Downloads

tbc-tools ships self-contained portable `zip` releases for Windows, in both **x86_64** and **ARM64**:

- [TBC-Tools Windows releases](https://github.com/harrypm/tbc-tools/releases/)

Each release zip bundles the full GUI + CLI tool suite, the Qt6 runtime, MSVC 2022 (VC143) CRT DLLs, FFmpeg + FFprobe, FLAC, ONNX Runtime, the self-contained `tbc-video-export`, and (x86_64 only) the CUDA 11.8 + cuDNN 8.9 runtime DLLs for ONNX GPU acceleration. A `qt.conf` and the Qt platform plugin are included so the GUI starts on a clean machine.

## Dependencies

- [Microsoft Visual C++ 2022 Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) — usually already installed by other apps. The VC143 CRT DLLs (`vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`) are also bundled in the release.

No other system dependencies are required for the portable release.

# Setup & CLI Use

1. Download the `tbc-tools_windows_x86_64` (or `arm64`) `.zip` package and extract all files into a folder (e.g. `tbc-tools`).

2. Place it on your desktop or a drive you are working from. All tools and scripts inside are self-contained, so they can be run from any location as long as they stay together in one folder.

3. Use `CMD`, PowerShell, or [Windows Terminal](https://apps.microsoft.com/detail/windows-terminal/9N0DX20HK701). For AI/LLM assistance, [Warp Terminal](https://app.warp.dev/referral/WDW45K) works too.

4. With a terminal open inside the `tbc-tools` folder, run the GUI:

       ld-analyse.exe

   The CLI tools are invoked the same way, for example:

       ld-chroma-decoder.exe --help
       tbc-video-export.exe input.tbc output

> [!TIP]
> To make ld-analyse the default app for `.tbc` files: right-click a `.tbc` → *Open with* → *Look for another app on this PC* → browse to `ld-analyse.exe` → *Always use this app to open .tbc files*.

> [!TIP]
> Dark mode for ld-analyse can be enabled with `ld-analyse.exe -style fusion` via CMD, or by editing a shortcut to add that flag.

## Exporting video

From inside ld-analyse, use the Export page to chroma-decode and encode to a video file via FFmpeg. You can also drive the same export from the command line with the bundled `tbc-video-export.exe`:

    tbc-video-export.exe input.tbc output

See the [Analyse & Export](Analyse-&-Export) page for full usage on export profiles, framing options, codecs and audio muxing.

# Manually Building on Windows

This is the workflow to manually build the tbc-tools suite from source on Windows. It mirrors the official Windows CI (`.github/workflows/build_windows_tools.yml`).

## Prerequisites

- [Git](https://gitforwindows.org/)
- [Microsoft Visual Studio 2022](https://visualstudio.microsoft.com/) with the C++ workload (the build uses the MSVC VC143 toolchain)
- [CMake](https://cmake.org/) 3.31.x — pin to CMake 3.x; `fftw3` does not yet support CMake 4.x
- [vcpkg](https://vcpkg.io/en/) — the build uses a pinned vcpkg commit and the `vcpkg.json` manifest
- [Python 3.11](https://www.python.org/downloads/windows/) — only needed to build the self-contained `tbc-video-export` via PyInstaller

## Get the source

    git clone https://github.com/harrypm/tbc-tools.git
    cd tbc-tools
    git submodule update --init --recursive

## Set up vcpkg

Clone vcpkg and check out the pinned commit, then bootstrap it:

    git clone https://github.com/microsoft/vcpkg.git vcpkg
    cd vcpkg
    git checkout d30fdf55cfca16e12bc3ad99cbc615997014b61b
    .\bootstrap-vcpkg.bat -disableMetrics
    cd ..

    $env:VCPKG_ROOT = "$PWD\vcpkg"

The manifest (`vcpkg.json`) pulls: `qtbase` (with `concurrent`), `qtsvg`, `fftw3`, `libflac`, `ffmpeg`, `sqlite3`.

## Configure and build (x64)

Open the *x64 Native Tools Command Prompt for VS 2022* (or a PowerShell with the MSVC environment loaded) and run:

    cmake --preset vcpkg `
      -DCMAKE_BUILD_TYPE=Release `
      -DUSE_QT_VERSION=6 `
      -DBUILD_PYTHON=false `
      -DVCPKG_TARGET_TRIPLET=x64-windows `
      -DVCPKG_APPLOCAL_DEPS=ON `
      -DBUILD_TESTING=OFF

    cmake --build --preset vcpkg --config Release

For **ARM64**, use the `vcpkg-arm64` preset and the `arm64-windows` triplet (from an ARM64 VS prompt on Windows 11 ARM):

    cmake --preset vcpkg-arm64 `
      -DCMAKE_BUILD_TYPE=Release `
      -DUSE_QT_VERSION=6 `
      -DBUILD_PYTHON=false `
      -DVCPKG_TARGET_TRIPLET=arm64-windows `
      -DVCPKG_APPLOCAL_DEPS=ON `
      -DBUILD_TESTING=OFF

    cmake --build --preset vcpkg-arm64 --config Release

The built binaries land in `build\bin\`.

> [!NOTE]
> The first vcpkg build downloads and compiles Qt6 and FFmpeg from source, which takes a long time (many hours on a slow machine). Subsequent builds reuse the vcpkg binary cache.

> [!NOTE]
> Out-of-source builds are enforced by `CMakeLists.txt` — always build in `build\` (or another separate directory), never in the source tree.

## ONNX Runtime (GPU acceleration)

The `nnTransform3DCUDA` chroma model uses ONNX Runtime. For x64, download [ONNX Runtime 1.18.1](https://github.com/microsoft/onnxruntime/releases/tag/v1.18.1) (`onnxruntime-win-x64-gpu-1.18.1.zip`), extract it, and point CMake at it:

    $env:ONNXRUNTIME_ROOT = "C:\path\to\onnxruntime-win-x64-gpu-1.18.1"

For ARM64 use the CPU-only `onnxruntime-win-arm64-1.18.1.zip` package (no CUDA on ARM64).

> [!NOTE]
> On x64, `onnxruntime_providers_cuda.dll` imports the CUDA 11.8 + cuDNN 8.9 runtime DLLs (`cudart64_110.dll`, `cublas64_11.dll`, `cublasLt64_11.dll`, `cufft64_10.dll`, `cudnn64_8.dll` and the `cudnn_*_infer64_8.dll` sub-libraries). Without these next to the exe, ONNX Runtime silently falls back to the CPU EP — no GPU acceleration. The official release bundles them; a manual build must stage them into the output directory by hand.

## Bundling a self-contained release

To assemble a portable folder equivalent to the official release, copy from `build\bin\` and the vcpkg install tree:
- all `*.exe` and `*.dll` from `build\bin\`
- the `vendor\` tree (Auto Audio Align + vhs-teletext) from `build\bin\vendor\`
- Qt6 plugins from `build\vcpkg_installed\<triplet>\Qt6\plugins\`
- a `qt.conf` with `Prefix = .` and `Plugins = .`
- the MSVC VC143 runtime DLLs (`vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`)
- `sqlite3.dll` from `build\vcpkg_installed\<triplet>\bin\`
- FFmpeg + FLAC binaries
- the PyInstaller-built `tbc-video-export.exe` (built from `src\tbc-video-export` via `pyinstaller\build_windows.py`)

# Page End

Previous Page [Installation](Installation) | [Home](Home)

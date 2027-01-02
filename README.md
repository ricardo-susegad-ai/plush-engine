# Plush engine: sources

Plush for Android plays video with libmpv. This is the complete source of that engine: libmpv and
every library it is built from, as shipped in the app, so that anyone who has Plush can study, change,
rebuild and replace it, as their licences allow.

Plush's own app code is not part of the engine and is not published here. The app uses the engine
only as separate shared libraries (`lib*.so` in the APK), loaded at run time.

## Where to get it

Each [release](https://github.com/ricardo-susegad-ai/plush-engine/releases) is named after the engine version Plush ships (`engine-vX.Y.Z`) and has
one archive, `plush-engine-sources.tar.xz` (with its SHA-256). It holds:

| Path | What it is |
|---|---|
| `buildscripts/` | mpv-android's build scripts (MIT) as used, with the edits below, and `buildscripts/deps/`: the source of every component, at the exact commit or release that was built, with Plush's patches applied |
| `plush/patches/` | Plush's changes to the sources, one patch per change, each with a note of what it does |
| `plush/native-engine.yml` | the GitHub Actions workflow that built the engine, step by step |
| `plush/check-16kb.sh`, `plush/check-needed.sh` | the checks the build runs on the finished libraries |
| `versions.txt` | every component's commit or version, the NDK, and the licence configuration |
| `README.md` | this file |

## Components and licences

| Component | Licence |
|---|---|
| mpv (libmpv), built with `-Dgpl=false` | LGPL 2.1 or later |
| FFmpeg, built without `--enable-gpl`, with `--enable-version3`, modified (see below) | LGPL 3.0 |
| libplacebo | LGPL 2.1 or later |
| FriBidi | LGPL 2.1 or later |
| libass | ISC |
| dav1d | BSD 2-Clause |
| shaderc, glslang, SPIRV-Tools, SPIRV-Headers | Apache 2.0, BSD 3-Clause, MIT (glslang's Bison parser: GPL 3 with the Bison exception) |
| Mbed TLS | Apache 2.0 |
| FreeType | FreeType Licence |
| HarfBuzz, fontconfig, libxml2, Lua | MIT |
| libcurl | curl licence |
| libunibreak | zlib |
| LLVM libc++ (`libc++_shared.so`, from the Android NDK) | Apache 2.0 with LLVM exceptions |

Each component's own licence text is in its folder under `buildscripts/deps/`.

## Changes made for Plush

- **mpv** (`plush/patches/mpv/0001-option-to-leave-out-dolby-vision-el.patch`): the option
  `--demuxer-dolby-vision-el` (default yes); with "no" only the base layer of a Dolby Vision profile 7
  file is decoded.
- **mpv** (`plush/patches/mpv/0002-hdr-to-sdr-table.patch`): the option `--tone-mapping-table` (default
  no); with "yes" `--vo=gpu-next` converts HDR to SDR once for a table of colours, made for the video's
  own HDR metadata, and looks every pixel up in it.
- **mpv** (`plush/patches/mpv/0003-dolby-vision-5-from-raw-mediacodec-frames.patch`): the option
  `--mediacodec-dolby-vision-raw` (default no); with "yes" `--hwdec=mediacodec` reads the decoder's own
  samples of a Dolby Vision profile 5 video, and `--vo=gpu-next` converts them with the video's metadata.
- **libplacebo** (`plush/patches/libplacebo/0001-sample-external-textures-as-raw-yuv.patch`): external OpenGL
  textures can be sampled as raw YCbCr (`GL_EXT_YUV_target`), which the mpv change above needs.
- **FFmpeg** (`plush/patches/ffmpeg/0001-mediacodec-pass-hdr-metadata.patch`): the MediaCodec decoder
  reads the Dolby Vision RPU, HDR10 mastering display and light level data, and HDR10+ metadata from
  HEVC packets and attaches them to the decoded hardware frames.
- **mpv-android's build scripts**, edited by the workflow before building: mpv with `-Dgpl=false`;
  FFmpeg with `--enable-version3` and without `--enable-gpl`; libplacebo and mpv with Vulkan enabled
  (libplacebo through a static shaderc).

## Rebuilding

The build runs on Ubuntu 24.04 (mpv-android's scripts do not run on Windows). Follow
`plush/native-engine.yml` from the step "Install build packages" on, with `buildscripts/` from this
archive in place of the mpv-android checkout: the sources are already downloaded, pinned and patched,
so skip the download, pin and patch steps. `./buildall.sh --arch arm64 mpv` then builds the libraries
into `buildscripts/prefix/arm64/lib/`.

## Replacing a library in Plush

The engine's libraries sit in the APK as separate files under `lib/arm64-v8a/` (`libmpv.so`,
`libavcodec.so` and the other FFmpeg libraries, and so on). Build a changed library with the same
name and interface, put it in place of the original in the APK, then sign and install the APK as your
own build.

## Contact

support@plush.watch

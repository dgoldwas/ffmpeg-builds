# FFmpeg builds

Unchanged copies of two Windows builds of [FFmpeg](https://ffmpeg.org), each with its complete source code. They are kept here because the original downloads were removed.

| Release | License | FFmpeg commit |
|---|---|---|
| [ffmpeg-n9.0.2-36-g6882969ce9-win64-gpl-shared-9.0](https://github.com/dgoldwas/ffmpeg-builds/releases/tag/ffmpeg-n9.0.2-36-g6882969ce9-win64-gpl-shared-9.0) | GPL v3 | [6882969ce9](https://github.com/FFmpeg/FFmpeg/tree/6882969ce9fd2aa6aa1d0008b2bfe1c838aac11d) |
| [ffmpeg-N-128121-g86444dd368-win64-lgpl-shared](https://github.com/dgoldwas/ffmpeg-builds/releases/tag/ffmpeg-N-128121-g86444dd368-win64-lgpl-shared) | LGPL v3 | [86444dd368](https://github.com/FFmpeg/FFmpeg/tree/86444dd36834875f274f57705762c5448379d644) |

## Where they came from

Both were built by [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) and published in its release `autobuild-2026-10-27-18-38`, which no longer exists. The zip files here are the original files, byte for byte. The build scripts are those of commit [b4a2b1d](https://github.com/BtbN/FFmpeg-Builds/commit/b4a2b1d7cc241786eb8e2b588a7ade40cad48bbd).

This is not an official FFmpeg or BtbN page. Neither project is responsible for it.

## What each release holds

- `<build>.zip`: the build, with its license in `LICENSE.txt`.
- `<build>-source-1.tar` and `<build>-source-2.tar`: the source code, in two parts because of GitHub's size limit. Unpack both in the same place: FFmpeg at the exact commit, BtbN's build scripts, and every library built into the DLLs at its exact version. The `README.txt` inside explains the layout and how to build.
- `<build>-licenses.zip`: the license texts of FFmpeg and those libraries.
- `SHA256SUMS.txt`: the hashes of the files above.

## Licenses

The builds are free software under the license in the table. Each library keeps its own license. They come without any warranty; see the license texts.

# fluviu open-source components

Source code of the open-source parts of the fluviu Android app that their licenses ask to be
published.

## FFmpeg audio decoders (LGPL-2.1)

fluviu plays a few audio formats that phones lack with its own build of
[FFmpeg](https://ffmpeg.org) (LGPL-2.1-or-later, configured without GPL, nonfree or version-3
parts), linked into `libffmpegJNI.so` with Media3's `decoder_ffmpeg` glue (Apache-2.0).

Each release here is the complete corresponding source of one such build:
`fluviu-ffmpeg-src-<FFmpeg commit>-<build hash>.tar.xz` holds FFmpeg (unmodified), the Media3
glue, the build scripts, `BUILD-INFO.txt` (exact commits, NDK, configure lines, library hashes)
and `REBUILD.txt` (how to rebuild the library and replace it in the app). The app's
open-source licenses screen names the release that matches it.

Releases are never replaced or deleted: each stays online for as long as any app build that
names it is distributed (LGPL-2.1 section 6).

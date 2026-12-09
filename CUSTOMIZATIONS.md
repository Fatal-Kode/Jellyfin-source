# Fatal-Kode Jellyfin build

The `master` branch starts at upstream Jellyfin `v12.4`. It includes VAAPI
and QSV BOB deinterlacing, interlaced refresh-rate hints, PCM S16LE copy in
fMP4 HLS, and the server and web changes for hiding trailers and recommendations.

FFmpeg source from Jellyfin FFmpeg `v8.1.3-2` is included in
`ffmpeg-source/`. The TrueHD seek fix lives in
`ffmpeg-source/libavformat/movenc.c`.

One GitHub Actions workflow builds the Debian Trixie amd64 FFmpeg package,
checks that the custom muxer matches the official package ABI, and uses the
official package's Intel libraries and drivers. It then builds the customized
Jellyfin server image and checks the FFmpeg capabilities and server health.

The workflow runs on relevant pushes to `master` and can also be run manually.
It reuses the verified FFmpeg package until the bundled source or workflow
changes, or the cache expires. It publishes a commit-specific image and
updates `ghcr.io/fatal-kode/jellyfin:latest` after the checks pass.

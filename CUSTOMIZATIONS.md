# Fatal-Kode Jellyfin build

The `custom/v12.4` branch starts at upstream Jellyfin `v12.4`. It includes VAAPI
and QSV BOB deinterlacing, interlaced refresh-rate hints, PCM S16LE copy in
fMP4 HLS, and the server and web changes for hiding trailers and recommendations.

The TrueHD seek fix targets Jellyfin FFmpeg 8.1.3-2. Its source patch is in
`patches/jellyfin-ffmpeg-truehd-seek.patch`. The FFmpeg package workflow builds
the patched Debian Trixie amd64 package with the matching upstream Intel
runtime and driver libraries.

`Dockerfile.custom` builds the server assemblies and layers them on a compatible
Jellyfin 12.4 base image. For the full custom build, pass a base containing the
patched FFmpeg package `8.1.3-2-trixie+truehd1` as `BASE_IMAGE`. The publishing workflow uses the matching
`ghcr.io/fatal-kode/jellyfin-source:12.4-truehd-base` image and publishes the verified
server build under `ghcr.io/fatal-kode/jellyfin-source:latest`. Use that repository
in the Unraid Docker template.

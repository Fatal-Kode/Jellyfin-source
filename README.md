# Jellyfin-source

A Jellyfin 12.4 server fork for Unraid with custom playback handling and a bundled Jellyfin FFmpeg 8.1.3-2 source tree. Both are maintained on `master`.

## Playback changes

| Feature | What changes |
| --- | --- |
| VAAPI and Intel QSV BOB deinterlacing | Automatically enables hardware deinterlacing for eligible interlaced video transcodes. Enable double-rate deinterlacing in Jellyfin for 50 fps from 25 fps sources or 59.94 fps from 29.97 fps sources. |
| Interlaced refresh-rate hints | Reports the doubled frame rate to compatible clients for eligible direct play and double-rate hardware transcodes. The client chooses the HDMI refresh rate. |
| MP2 audio copy | Preserves compatible MPEG Layer II audio in MPEG-TS HLS during a video transcode. |
| PCM audio copy | Preserves compatible signed 16-bit PCM in fragmented MP4 HLS during a video transcode. |
| DTS and TrueHD audio copy | Supports copying compatible DTS, including DTS-HD, and TrueHD through fragmented MP4 HLS when the client requests it. This can preserve the original audio on a video-only transcode, including VC-1 on devices that require video transcoding. |
| TrueHD seek and resume | The bundled FFmpeg muxer uses a TrueHD major sync frame to initialize fragmented MP4 output correctly when the server starts transcoding partway through a file. |
| Library and web changes | Hides trailers and selected recommendation sections, including “More from this artist” in the bundled web client. |

Audio copy depends on the selected track, the client’s playback profile, and the HLS container. The interlaced playback rules apply to eligible interlaced sources while progressive sources follow normal playback negotiation.

## Unraid

Use this image in the existing Jellyfin container’s **Repository** field. The image is built for **Linux amd64**.

```text
ghcr.io/fatal-kode/jellyfin:latest
```

Keep the existing `/config`, `/cache`, and media mappings when updating. Keep the `/dev/dri` device mapping if you use Intel hardware acceleration. The image is private in GitHub Container Registry, so Unraid needs registry credentials with access to the package.

## Builds

The [build and publish workflow](.github/workflows/build-custom-ffmpeg.yml) runs on relevant pushes to `master` and can be started manually. It reuses a verified FFmpeg package when the build inputs match and rebuilds it on a cache miss. After checking FFmpeg capabilities and server health, it publishes `:latest` and a commit-specific tag for pinning a build.

The server changes are committed in Jellyfin’s C# source. The TrueHD muxer change lives in [`ffmpeg-source/libavformat/movenc.c`](ffmpeg-source/libavformat/movenc.c).

## Licences

See the [Jellyfin licence](LICENSE) and the [bundled FFmpeg licence information](ffmpeg-source/LICENSE.md).

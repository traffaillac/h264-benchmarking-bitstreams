# H.264 benchmarking bitstreams

This repository holds a small corpus of H.264 bitstreams for measuring the decoding speed of H.264 decoders on realistic content. It was built for [edge264](https://github.com/traffaillac/edge264), but the streams are plain Annex B files usable with any decoder.

Each stream reproduces a common real-world use of H.264, by encoding a lossless source with the settings of that use (the profile, entropy coder, GOP structure, number of references, slices, bitrate, and encoder of streaming services, live streaming, cameras, video calls, Blu-ray, ...). Streams are short, about 1 s of single-threaded decoding each, so that a benchmark can repeat them many times in a few minutes and measure differences of a fraction of a percent.

## Streams

The **representative** set covers the H.264 video decoded today, with a weight estimating the share of each use; a weighted geometric mean of their decoding times gives one headline figure.

| Stream | Weight | Size | Mb/s | Source | Encoding |
|---|---|---|---|---|---|
| vod-1080p-natural | 12 | 1920x1080 25p | 6.5 | tractor (TUM) | VOD and web video: x264 slow, High, 3 B-frames with pyramid, weighted P, 2 s GOP, capped CRF |
| vod-1080p-film | 6 | 1920x800 24p | 3.5 | Tears of Steel | same, on a film at its scope size |
| vod-1080p-action | 7 | 1920x1080 50p | 7.6 | crowd_run (SVT) | same, on high motion and detail |
| vod-1080p-animation | 10 | 1920x1080 24p | 2.6 | Big Buck Bunny | same, on animation |
| vod-720p | 10 | 1280x720 50p | 3.3 | in_to_tree (SVT) | 720p rung of streaming ladders |
| mobile-360p | 5 | 640x360 50p | 0.9 | ducks_take_off (SVT) | low rungs and mobile: Main profile, under 1 Mb/s |
| vod-2160p | 8 | 3840x2160 50p | 29.9 | old_town_cross (SVT) | 4K streaming and downloads, High level 5.1 |
| live-1080p60-game | 10 | 1920x1080 60p | 6.6 | GTAV (Twitch) | game live streaming: x264 veryfast, CBR 6 Mb/s, 2 B-frames, 1 reference |
| camera-1080p30 | 10 | 1920x1080 30p | 17.2 | pedestrian_area (TUM) | phone and camera recordings: Apple hardware encoder, no B-frames |
| camera-2160p30 | 5 | 3840x2160 30p | 46.8 | park_joy (SVT) | same at 4K |
| videoconf-720p | 7 | 1280x720 30p | 1.4 | FourPeople (Vidyo) | video calls: Constrained Baseline (CAVLC, no B-frames, 1 reference) |
| surveillance-1080p | 5 | 1920x1080 25p | 2.0 | rush_hour (TUM) | security cameras: fixed camera, no B-frames, 1 reference |
| bluray-1080p24 | 5 | 1920x1080 23.976p | 22.4 | Tears of Steel | Blu-ray: letterboxed film, 4 slices, strict B-pyramid, open GOP |

The **stress** set covers major code paths and features that the representative set barely takes (weight 0), to explain a change in speed rather than to judge it.

| Stream | Size | Mb/s | Source | Encoding |
|---|---|---|---|---|
| intra-cavlc-1080p | 1920x1080 50p | 96.8 | crowd_run (SVT) | intra-only with CAVLC, to see intra prediction and residuals without inter prediction and CABAC around them |
| cavlc-1080p | 1920x1080 25p | 17.5 | tractor (TUM) | CAVLC with B slices and the 8x8 transform (videoconf-720p is Baseline) |
| refs16-temporal | 1920x1080 24p | 1.9 | Big Buck Bunny | temporal direct prediction (barely used by x264 elsewhere), 16 references, 8 B-frames |
| mvc-bluray | 1920x1080 23.976p | 32.3 | Big Buck Bunny 3D (NTM-3D Blu-ray) | stereo 3D Blu-ray (MVC, 2 views, FRIMEncoder), access units of both views interleaved and trimmed, unchanged |
| slices8-1080p | 1920x1080 25p | 7.9 | tractor (TUM) | 8 slices per picture, as hardware and broadcast encoders produce (good threading test, best case within a picture) |
| intra-refresh-1080p60 | 1920x1080 60p | 6.2 | GTAV (Twitch) | low-latency game streaming with periodic intra refresh: a single IDR then a single chain of P pictures with 1 slice (good threading test, worst case) |
| broadcast-1080i-mbaff | 1920x1080 25i | 12.6 | crowd_run (SVT) | broadcast TV and AVCHD camcorders: x264 interlaced (MBAFF), 12-frame GOP |
| hi10-1080p | 1920x1080 24p | 4.2 | Big Buck Bunny | High 10 (10-bit anime encodes, some broadcast and HDR) |
| longgop-1080p-422-10 | 1920x1080 25p | 49.7 | pedestrian_area (TUM) | professional cameras and broadcast contribution (XAVC-L): 4:2:2 10-bit long GOP |
| screen-1080p-444 | 1920x1080 24p | 3.8 | Big Buck Bunny | screen sharing and RGB content: 4:4:4 8-bit |
| lossless-1080p-444 | 1920x1080 24p | 184 | Big Buck Bunny | lossless recording (OBS): 4:4:4 with transform bypass, CAVLC |
| mono-1080p-400 | 1920x1080 25p | 1.5 | rush_hour (TUM) | monochrome (infrared surveillance, medical) |
| hi444-14bit | 1920x800 24p | 141 | Tears of Steel | 14-bit 4:4:4, the deepest samples of H.264 (JM reference encoder) |

`manifest.json` records, for each stream, its set and weight, its source frames and their terms, the exact encoder command, its profile, level, frame count and bitrate, and its SHA-256, along with the versions of the tools used. The streams were encoded with x264 0.165.3222 (single-threaded, so that the same version produces identical bitstreams on any machine), FFmpeg 9.0.2 with the Apple VideoToolbox encoder (for the camera streams), and the JM 19.1 reference encoder (for 14 bits), on an Apple M5.

## Copyright and license

**This repository does not grant any license on the bitstreams beyond the terms of their sources.** The streams are derived works of video sequences that remain the property of their respective copyright holders, listed with their terms for each stream in `manifest.json`:

- Tears of Steel and Big Buck Bunny are © Blender Foundation (mango.blender.org, www.bigbuckbunny.org) and licensed under the [Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/) license. The streams made from them were cropped, scaled, retimed and re-encoded, and are distributed under the same license.
- The MVC stream is cut from the [Big Buck Bunny 3D Subtitle Demo](https://archive.org/details/big_buck_bunny-3d_subtitle_demo_ntm-3d) Blu-ray by NTM-3D, licensed under the [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) license, itself made from the stereoscopic render of Big Buck Bunny (© Blender Foundation, Creative Commons Attribution 3.0). Its access units were extracted from the disc, interleaved and trimmed, without modification.
- The Technische Universität München sequences (tractor, rush_hour, pedestrian_area, riverbed) state no restrictions of use and no copyright.
- The SVT sequences (crowd_run, in_to_tree, ducks_take_off, old_town_cross, park_joy) are published by VQEG and may be redistributed non-commercially.
- FourPeople is labeled public domain, and the Twitch game recordings (GTAV) are placed in the public domain, though they may contain copyrighted work usable only in compliance with fair use.

All other sources were obtained from the [Xiph.org Test Media](https://media.xiph.org/) collection. The streams are shared in good faith, solely to support the development and comparison of H.264 decoders.

If you are a copyright holder and want a file removed, please open an issue and it will be taken down promptly.

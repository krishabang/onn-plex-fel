# onn 4K Pro Plex DV FEL

**Dolby Vision profile 7 FEL in the Plex for Android TV app on the onn 4K Pro (2nd gen).** This is a Magisk module
with a Zygisk library. It loads only into `com.plexapp.android` and makes Plex's built-in ExoPlayer feed the Dolby
Vision enhancement layer to the box, the same way Kodi FEL does, so UHD Blu-ray FEL remuxes play with the base layer
and enhancement layer composed.

No LSPosed is needed, and nothing in Plex's APK is changed. Turn the module off or remove it and Plex is stock again.

> Personal project, no support. Tested on one box (onn 4K Pro, 2nd gen "jarvis2", Magisk) with Plex for Android TV
> **10.26.0.2578** (the version before Plex's redesign; newer versions have not been tried).

## Credit

This is built on [kushmint](https://github.com/kushmint)'s work, and would not exist without it:

- the Zygisk module is kushmint's [ONN4k-SynclerPatchModule](https://github.com/kushmint/ONN4k-SynclerPatchModule),
  retargeted at Plex through his [ONN4k-NuvioPatchModule](https://github.com/kushmint/ONN4k-NuvioPatchModule) (this
  repository started as a clone of the latter; the original history is kept);
- the box needs kushmint's `onn_dvfel` kernel module from [ONN4k-Dolby-Vision-FEL](https://github.com/kushmint/ONN4k-Dolby-Vision-FEL);
- `lib/libdvfelplay.so` is the release build from [ONN4k-FEL-Players](https://github.com/kushmint/ONN4k-FEL-Players).

`jni/zygisk.hpp` is the Magisk Zygisk API header by John Wu, under its own permissive license.
Licensed **GPL-2.0-or-later** (see [LICENSE](LICENSE)), since it drives libdvfelplay.

A sibling module for the Silo client, with its server-side changes, is in
[onn-silo-fel](https://github.com/krishabang/onn-silo-fel).

## What you need

| | |
|---|---|
| **Box** | onn 4K Pro, 2nd generation (`jarvis2`), rooted with Magisk, **Zygisk on** |
| **Kernel module** | `onn_dvfel` from [ONN4k-Dolby-Vision-FEL](https://github.com/kushmint/ONN4k-Dolby-Vision-FEL) |
| **App** | Plex for Android TV (`com.plexapp.android`), using its built-in player |
| **Playback** | The FEL file has to reach the app unchanged (direct play or direct stream). A server-side video transcode removes the enhancement layer, and so does a server that converts Dolby Vision. |

It can be installed next to the other app modules (Syncler, Nuvio, Silo): each one loads only into its own app.

## Install

1. **Root and Zygisk.** The box must be rooted with Magisk. In the Magisk app open Settings, turn on **Zygisk**, and
   reboot. The Magisk home screen should then show *Zygisk: Yes*.
2. **Kernel module.** Install `onn_dvfel` from
   [ONN4k-Dolby-Vision-FEL](https://github.com/kushmint/ONN4k-Dolby-Vision-FEL). Without it, FEL files fall back to
   the 8.1 conversion (base layer only).
3. **This module.** Build it (see below) or download `onn-plex-fel-<version>.zip`, then either:
   - **Magisk app:** copy the zip to the box, open Magisk → Modules → *Install from storage*, pick the zip, reboot; or
   - **adb:**
     ```sh
     adb push onn-plex-fel-<version>.zip /data/local/tmp/
     adb shell su -c "magisk --install-module /data/local/tmp/onn-plex-fel-<version>.zip"
     adb reboot
     ```
4. Play a FEL title in Plex.

### Check it is working

```sh
adb shell su -c "logcat -s PlexFEL dvfelplay"
adb shell su -c "/data/adb/modules/onn_dvfel/dvfelctl status"
```

When a FEL title starts, the log shows the decoder swap (`... swapped to the dvhe decoder`) and then
`FEL on: 3840x2160 ...`, and `dvfelctl status` shows `fel=1`. MEL and P7 without an enhancement layer log the 8.1
conversion instead. The module logs a few lines per play to logcat only (kept in RAM, nothing is written to storage).

### Turn it off / uninstall

- Off: toggle it in Magisk → Modules, or `adb shell su -c "touch /data/adb/modules/onn_plex_fel/disable"`, then reboot.
- Uninstall: remove it in Magisk → Modules, or `adb shell su -c "touch /data/adb/modules/onn_plex_fel/remove"`, then reboot.

Plex is stock again after either; nothing in the app is changed.

## What it does with each format

| Source | What happens |
|---|---|
| **P7 FEL** | Full FEL. The enhancement layer is split out of the stream and decoded by libdvfelplay on its own decoder, then composed with the base layer and the original P7 metadata on the GPU, every frame (the `onn_dvfel` kernel module puts the composed frame on screen). Plex's decoder only sees the base layer, labelled 8.1. |
| **P7 MEL** | Converted to 8.1 (`DVFP_MODE_CONVERT`): MEL carries no useful picture data, so nothing is lost. Kodi FEL does the same. |
| **P7 FEL, kernel module missing** | Falls back to the 8.1 conversion (base layer only). |
| **P8.1** | Played on the Dolby Vision HEVC decoder (swapped to it if ExoPlayer picked another one), so the DV core runs. |
| **P5, HDR10, SDR** | Untouched. |

## Why the decoder swap

The onn's Amlogic Dolby Vision decoders (`c2.amlogic.dolby-vision.dav1`, `.dvav` and `.dvhe`) advertise **no**
profile/level list. ExoPlayer can't tell which one handles HEVC Dolby Vision, so it takes the first one, `dav1` (the AV1
one). P7 still plays as base layer on it, but nothing feeds the enhancement layer to `/dev/dvfel`.

At `configure`, for a `video/dolby-vision` stream with an HEVC profile (dvhe: P4, P5, P7, P8 and so on) on any Amlogic
DV decoder other than `dvhe` (and not a `.secure` one), the module releases that codec and creates
`c2.amlogic.dolby-vision.dvhe.decoder` in its place, the same decoder Kodi FEL uses.

## How it works

Zygisk `hookJniNativeMethods` replaces these JNI natives of `android.media.MediaCodec`: `native_setup`,
`native_setCallback`, `native_configure`, `native_queueInputBuffer`, `native_flush`, `native_stop`, `native_reset`,
`native_release` (and `getBuffer`, passed through).

Two decoders run for a FEL title:

- **Base layer, Plex's decoder.** At configure, `video/dolby-vision` profile `0x80` (DvheDtb, P7) becomes `0x100`
  (DvheSt, 8.1). For every access unit, `dvfp_filter` rewrites the RPU to 8.1 with a no-op mapping and removes the EL NAL
  units (type 63). The filtered unit is written back into the codec input buffer (it is always smaller), then
  `dvfp_commit(pts)` (or `dvfp_drop` if the queue fails).
- **Enhancement layer, libdvfelplay's decoder.** `dvfp_open(w, h, DVFP_MODE_FEL)` starts a second MediaCodec for the EL
  and a GPU compositor. Each base-layer frame is paired with its EL picture (matched by pts) and composed with the
  **original** P7 RPU mapping. The `onn_dvfel` kernel module sits between the video composer and the renderer and shows
  the composed frame.

On the first access unit, `dvfp_probe` decides: FEL with the kernel module available → FEL mode; MEL (or no kernel
module) → `DVFP_MODE_CONVERT`. `dvfp_flush` runs with each seek/flush, and `dvfp_close` runs on stop / reset / release.

`libdvfelplay.so` ships in the module. It is read from the module directory before app specialization and loaded from a
memfd. It is 32-bit only, so in a 64-bit process the hook stays off (the arm64 library is a no-op). The onn's apps run
32-bit.

## Tested (onn 4K Pro, LLDV output)

Plex for Android TV 10.26.0.2578 (`versionCode 966828321`).

- P7 FEL UHD Blu-ray remux: `FEL on: 3840x2160` was logged, `dvfelctl status` showed `fel=1`, and FEL played in real
  playback.
- P7 MEL title: plays as profile 8 (converted to 8.1).
- P8.1 title: plays normally.
- HDR10 and SDR titles: play normally.
- Seeking: works. See the green frame below.

Not tested yet: P5, long plays across hours, Dolby Vision TVs (display-led). The checks above were informal playback
checks on one box, not a systematic test run.

## Known issues

- Only Plex's built-in ExoPlayer is covered.
- Newer Plex versions have not been tried. The module hooks the media codec and the ExoPlayer that Plex ships, so a
  redesigned app or a different player could need changes. Pin the app version if you want to stay on a working one.
- When you seek, the frozen frame can show a green tint for a moment; playback then resumes normally without it.
- If the server transcodes the video, or converts Dolby Vision, there is no enhancement layer left for the module.

## Building from source

Needs Android NDK r28c (`NDK=/path/to/android-ndk-r28c`, default `~/android-ndk/android-ndk-r28c`). Works on Linux, macOS
and Windows (Git Bash).

```sh
./build.sh   # -> dist/onn-plex-fel-<version>.zip
```

The version comes from `module/module.prop`. The zip holds `zygisk/armeabi-v7a.so`, `zygisk/arm64-v8a.so` (no-op),
`libdvfelplay.so` and `module.prop`.

## License

GPL-2.0-or-later, see [LICENSE](LICENSE).

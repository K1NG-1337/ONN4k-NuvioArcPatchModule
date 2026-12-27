# onn 4K Pro Nuvio Arc DV FEL

**Dolby Vision profile 7 FEL in Nuvio Arc's built-in player on the onn 4K Pro (2nd gen).** This is a Magisk
module with a Zygisk library. It loads only into `com.nuvio.app` (Play Store), `com.nuvio.tv` (GitHub build) and their debug variants and makes Nuvio's
built-in ExoPlayer feed the Dolby Vision enhancement layer to the box, the same way Kodi FEL does, so UHD Blu-ray FEL
remuxes play with the base layer and enhancement layer composed.

No LSPosed is needed, and nothing in Nuvio's APK is changed. Turn the module off or remove it and Nuvio is stock again.

It is the [Syncler module](https://github.com/kushmint/ONN4k-SynclerPatchModule) retargeted to Nuvio, plus one fix
Nuvio needs: a **decoder swap** (see [Why the decoder swap](#why-the-decoder-swap)).

> Personal project, no support. Tested on one box with Nuvio 1.1.1 (Play Store, `com.nuvio.app`).

## What you need

| | |
|---|---|
| **Box** | onn 4K Pro, 2nd generation (`jarvis2`), rooted with Magisk, **Zygisk on** |
| **Kernel module** | `onn_dvfel` from [ONN4k-Dolby-Vision-FEL](https://github.com/kushmint/ONN4k-Dolby-Vision-FEL) (2026.12.01.2 or later) |
| **App** | Nuvio (Play Store or GitHub build), using its built-in player |

It can be installed next to the Syncler module (and the other app module): each one loads only into its own app.

## Install

1. **Root and Zygisk.** The box must be rooted with Magisk. In the Magisk app open Settings, turn on
   **Zygisk**, and reboot. The Magisk home screen should then show *Zygisk: Yes*.
2. **Kernel module.** Install `onn_dvfel` from
   [ONN4k-Dolby-Vision-FEL](https://github.com/kushmint/ONN4k-Dolby-Vision-FEL). Without it, FEL files fall back to
   the 8.1 conversion (base layer only).
3. **This module.** Download `onn-nuvio-fel-<version>.zip` from [Releases](../../releases), then either:
   - **Magisk app:** copy the zip to the box, open Magisk → Modules → *Install from storage*, pick the zip, reboot; or
   - **adb:**
     ```sh
     adb connect <box-ip>:5555        # if you use network adb
     adb push onn-nuvio-fel-<version>.zip /data/local/tmp/
     adb shell su -c "magisk --install-module /data/local/tmp/onn-nuvio-fel-<version>.zip"
     adb reboot
     ```
4. **Nuvio.** In Nuvio's player settings set **Dolby Vision Handling** (DV7 handling) to **Off (native)**. The other
   choices (HDR10 base layer, DV 8.1 via libdovi, strip DV) rewrite or remove the Dolby Vision stream inside Nuvio before
   it reaches the decoder, so there is no enhancement layer left for the module. Then play a FEL title.

### Check it is working

```sh
adb shell su -c "logcat -s NuvioFEL dvfelplay"
adb shell su -c "/data/adb/modules/onn_dvfel/dvfelctl status"
```

When a FEL title starts, the log shows the decoder swap (`... swapped to the dvhe decoder`) and then
`FEL on: 3840x2160 ...`, and `dvfelctl status` shows `fel=1`. MEL and P7 without an enhancement layer log the 8.1
conversion instead. The module logs a few lines per play to logcat only (kept in RAM, nothing is written to storage).

### Turn it off / uninstall

- Off: toggle it in Magisk → Modules, or `adb shell su -c "touch /data/adb/modules/onn_nuvio_fel/disable"`, then reboot.
- Uninstall: remove it in Magisk → Modules, or `adb shell su -c "touch /data/adb/modules/onn_nuvio_fel/remove"`, then reboot.

Nuvio is stock again after either; nothing in the app is changed.

## What it does with each format

| Source | What happens |
|---|---|
| **P7 FEL** | Full FEL. The enhancement layer is split out of the stream and decoded by libdvfelplay on its own decoder, then composed with the base layer and the original P7 metadata on the GPU, every frame (the `onn_dvfel` kernel module puts the composed frame on screen). Nuvio's decoder only sees the base layer, labelled 8.1. |
| **P7 MEL** | Converted to 8.1 (`DVFP_MODE_CONVERT`): MEL carries no useful picture data, so nothing is lost. Kodi FEL does the same. |
| **P7 FEL, kernel module missing** | Falls back to the 8.1 conversion (base layer only). |
| **P8.1** | Played on the Dolby Vision HEVC decoder (swapped to it if ExoPlayer picked another one), so the DV core runs. |
| **P5, HDR10, SDR** | Untouched. |

## Why the decoder swap

The onn's Amlogic Dolby Vision decoders (`c2.amlogic.dolby-vision.dav1`, `.dvav` and `.dvhe`) advertise **no**
profile/level list. ExoPlayer can't tell which one handles HEVC Dolby Vision, so Nuvio takes the first one,
`dav1` (the AV1 one). P7 still plays as base layer on it, but nothing feeds the enhancement layer to `/dev/dvfel`.

At `configure`, for a `video/dolby-vision` stream with an HEVC profile (dvhe: P4, P5, P7, P8 and so on) on any
Amlogic DV decoder other than `dvhe` (and not a `.secure` one), the module releases that codec and creates
`c2.amlogic.dolby-vision.dvhe.decoder` in its place, the same decoder Kodi FEL uses. Then it carries on exactly like
the Syncler module.

## How it works

Zygisk `hookJniNativeMethods` replaces these JNI natives of `android.media.MediaCodec`:
`native_setup`, `native_setCallback`, `native_configure`, `native_queueInputBuffer`,
`native_flush`, `native_stop`, `native_reset`, `native_release` (and `getBuffer`, passed through).

Two decoders run for a FEL title:

- **Base layer, Nuvio's decoder.** At configure, `video/dolby-vision` profile `0x80` (DvheDtb, P7) becomes
  `0x100` (DvheSt, 8.1). For every access unit, `dvfp_filter` rewrites the RPU to 8.1 with a no-op mapping and
  removes the EL NAL units (type 63). The filtered unit is written back into the codec input buffer (it is always
  smaller), then `dvfp_commit(pts)` (or `dvfp_drop` if the queue fails).
- **Enhancement layer, libdvfelplay's decoder.** `dvfp_open(w, h, DVFP_MODE_FEL)` starts a second MediaCodec
  for the EL and a GPU compositor. Each base-layer frame is paired with its EL picture (matched by pts) and
  composed with the **original** P7 RPU mapping. The `onn_dvfel` kernel module sits between the video composer and
  the renderer and shows the composed frame.

On the first access unit, `dvfp_probe` decides: FEL with the kernel module available → FEL mode; MEL (or no
kernel module) → `DVFP_MODE_CONVERT` (the 8.1 conversion only). `dvfp_flush` runs with each seek/flush, and
`dvfp_close` runs on stop / reset / release.

`libdvfelplay.so` (the release build from [ONN4k-FEL-Players](https://github.com/kushmint/ONN4k-FEL-Players))
ships in the module. It is read from the module directory before app specialization and loaded from a memfd.
It is 32-bit only, so in a 64-bit process the hook stays off (the arm64 library is a no-op). The onn's apps
run 32-bit.

## Tested (onn 4K Pro, LLDV output, 24 Hz)

- P7 FEL UHD Blu-ray remux: Nuvio picked the AV1 DV decoder, the module swapped it to `dvhe`, FEL on, EL decoder 1920x1080, `dvfelctl` showed `dv=IPT_TUNNEL fel=1`, output 2160p24 4:2:2 12-bit, kernel `paired=1 dual=1`.
- P7 MEL: played as 8.1 through the Dolby Vision core (the same as Kodi FEL).

Not tested yet: long plays, Dolby Vision TVs (display-led), P5.

## Known issues

- With Dolby Vision Handling set to anything but **Off (native)**, Nuvio changes the stream itself and FEL can't work.
- Only Nuvio's built-in ExoPlayer is covered. External players need their own FEL support (see
  [ONN4k-FEL-Players](https://github.com/kushmint/ONN4k-FEL-Players)).

## Building from source

Needs Android NDK r28c (`NDK=/path/to/android-ndk-r28c`, default `~/android-ndk/android-ndk-r28c`). Works on
Linux, macOS and Windows (Git Bash).

```sh
./build.sh   # -> dist/onn-nuvio-fel-<version>.zip
```

The version comes from `module/module.prop`. The zip holds `zygisk/armeabi-v7a.so`, `zygisk/arm64-v8a.so`
(no-op), `libdvfelplay.so` and `module.prop`.

## License

GPL-2.0-or-later (see [LICENSE](LICENSE)), since it drives libdvfelplay (GPL-2.0-or-later).
`jni/zygisk.hpp` is the Magisk Zygisk API header by John Wu, under its own permissive license.

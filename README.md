# onn 4K Pro 2026 2nd Generation Nuvio & Nuvio Arc DV FEL

**Dolby Vision profile 7 FEL in Nuvio and Nuvio Arc's built-in player on the onn 4K Pro (2nd gen).** This is a Magisk
module with a Zygisk library, forked from [kushmint/ONN4k-NuvioPatchModule](https://github.com/kushmint/ONN4k-NuvioPatchModule)
to **add support for [Nuvio Arc](https://github.com/ysosrs123/NuvioTV-Fork) (`com.nuvio.tv.test`) while retaining full
compatibility with official Nuvio**.

It loads only into `com.nuvio.app` (Play Store), `com.nuvio.tv` (GitHub build), `com.nuvio.tv.test` (Nuvio Arc), and
their debug variants, and makes the built-in ExoPlayer feed the Dolby Vision enhancement layer to the box, the same way
Kodi FEL does, so UHD Blu-ray FEL remuxes play with the base layer and enhancement layer composed.

No LSPosed is needed, and nothing in Nuvio or Nuvio Arc's APK is changed. Turn the module off or remove it and the app
is stock again.

It is the [Syncler module](https://github.com/kushmint/ONN4k-SynclerPatchModule) retargeted to Nuvio/Nuvio Arc, plus
one fix they need: a **decoder swap** (see [Why the decoder swap](#why-the-decoder-swap)).

> [!IMPORTANT]
> - **Not available in the Onn Updater App:** This fork is maintained separately and is **not** listed in the Onn
>   Updater App. You must download the zip from [Releases](../../releases) and install it manually.
> - **Overwrites the original module:** Because this build keeps the original `module.prop` ID (`onn_nuvio_fel`),
>   installing it manually in Magisk will automatically overwrite and replace the original `ONN4k-NuvioPatchModule`.
>   You do not need to uninstall the original first or run both side-by-side—this single module covers both official
>   Nuvio and Nuvio Arc.

> Personal fork, no support. Only being tested on the latest version of Nuvio Arc (`com.nuvio.tv.test`).

## What you need

| | |
|---|---|
| **Box** | onn 4K Pro, 2nd generation (`jarvis2`), rooted with Magisk, **Zygisk on** ([Windows root guide](https://github.com/kushmint/onn-4k-pro-2026-unlock-root-windows) / [Linux root guide](https://github.com/kushmint/onn-4k-pro-2026-unlock-root)) |
| **Kernel module** | `onn_dvfel` from [ONN4k-Dolby-Vision-FEL](https://github.com/kushmint/ONN4k-Dolby-Vision-FEL) (2026.12.01.2 or later) |
| **App** | Official Nuvio (Play Store or GitHub build) and/or [Nuvio Arc](https://github.com/ysosrs123/NuvioTV-Fork), using the built-in player |

It can be installed next to the Syncler module (and the other app modules): each one loads only into its own app.

## Install

1. **Root and Zygisk.** The box must be rooted with Magisk (follow the [Windows](https://github.com/kushmint/onn-4k-pro-2026-unlock-root-windows)
   or [Linux](https://github.com/kushmint/onn-4k-pro-2026-unlock-root) unlock & root guide if needed). In the Magisk
   app open Settings, turn on **Zygisk**, and reboot. The Magisk home screen should then show *Zygisk: Yes*.
2. **Kernel module.** Install `onn_dvfel` from
   [ONN4k-Dolby-Vision-FEL](https://github.com/kushmint/ONN4k-Dolby-Vision-FEL). Without it, FEL files fall back to
   the 8.1 conversion (base layer only).
3. **This module.** Download `onn-nuvio-arc-fel-<version>.zip` from [Releases](../../releases) (not available in the Onn
   Updater App), then either:
   - **Magisk app:** copy the zip to the box, open Magisk → Modules → *Install from storage*, pick the zip, reboot; or
   - **adb:**
     ```sh
     adb connect <box-ip>:5555        # if you use network adb
     adb push onn-nuvio-arc-fel-<version>.zip /data/local/tmp/
     adb shell su -c "magisk --install-module /data/local/tmp/onn-nuvio-arc-fel-<version>.zip"
     adb reboot
     ```
   *(If you already have the original `ONN4k-NuvioPatchModule` installed, flashing this zip will overwrite it in place.)*
4. **Nuvio / Nuvio Arc.** In the app's player settings set **Dolby Vision Handling** (DV7 handling) to **Off (native)**.
   The other choices (HDR10 base layer, DV 8.1 via libdovi, strip DV) rewrite or remove the Dolby Vision stream inside
   the app before it reaches the decoder, so there is no enhancement layer left for the module. Then play a FEL title.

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

Nuvio and Nuvio Arc are stock again after either; nothing in the apps is changed.

## What it does with each format

| Source | What happens |
|---|---|
| **P7 FEL** | Full FEL. The enhancement layer is split out of the stream and decoded by libdvfelplay on its own decoder, then composed with the base layer and the original P7 metadata on the GPU, every frame (the `onn_dvfel` kernel module puts the composed frame on screen). The app's decoder only sees the base layer, labelled 8.1. |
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

## Known issues

- With Dolby Vision Handling set to anything but **Off (native)**, Nuvio / Nuvio Arc changes the stream itself and FEL can't work.
- Only the built-in ExoPlayer is covered. External players need their own FEL support (see
  [ONN4k-FEL-Players](https://github.com/kushmint/ONN4k-FEL-Players)).

## Building from source

Fork the repo and run the **Build Magisk Module** workflow under the **Actions** tab. Download the artifact zip and
extract it once to get the flashable Magisk module `.zip` inside.

## Credits

All credit for the original module, Dolby Vision FEL implementation, and onn 4K Pro root tooling goes to
**[kushmint](https://github.com/kushmint)**:

- [ONN4k-NuvioPatchModule](https://github.com/kushmint/ONN4k-NuvioPatchModule) (original module this fork is based on)
- [ONN4k-Dolby-Vision-FEL](https://github.com/kushmint/ONN4k-Dolby-Vision-FEL) (`onn_dvfel` kernel module)
- [ONN4k-FEL-Players](https://github.com/kushmint/ONN4k-FEL-Players) (`libdvfelplay`)
- [onn-4k-pro-2026-unlock-root-windows](https://github.com/kushmint/onn-4k-pro-2026-unlock-root-windows) & [onn-4k-pro-2026-unlock-root](https://github.com/kushmint/onn-4k-pro-2026-unlock-root) (unlock & root guides)

Additional credits:

- **[ysosrs123](https://github.com/ysosrs123)** for [Nuvio Arc (NuvioTV-Fork)](https://github.com/ysosrs123/NuvioTV-Fork)
- **John Wu** for Magisk and the Zygisk API (`jni/zygisk.hpp`)

## License

GPL-2.0-or-later (see [LICENSE](LICENSE)), since it drives libdvfelplay (GPL-2.0-or-later).
`jni/zygisk.hpp` is the Magisk Zygisk API header by John Wu, under its own permissive license.

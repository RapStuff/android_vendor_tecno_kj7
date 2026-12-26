# android_vendor_tecno_kj7 (`lineage-24.0-6.12`)

64-bit-only (`arm64-v8a`) proprietary vendor tree for the **TECNO Spark 20 Pro+
(`kj7` / `MT6789`)**, targeting Linux **6.12** Android 16+ ROM builds.

Check out this repository at `vendor/tecno/kj7` in the Android source tree
using the `lineage-24.0-6.12` branch.

## Layout

- `Android.bp`, `Android.mk`, `BoardConfigVendor.mk`, `kj7-vendor.mk` — Soong/Make
  build rules and product copy definitions (auto-generated from the device tree
  proprietary file lists).
- `proprietary/` — Prebuilt 64-bit vendor HALs, libraries, firmware, and
  configuration files, including `-v35` API 35 compatibility libraries.

## Companion Repositories (Linux 6.12)

Path | Repository | Branch
----:|:-----------|:------
`device/tecno/kj7` | `RapStuff/android_device_tecno_kj7` | `Shinkai-6.12`
`device/tecno/kj7-kernel` | `RapStuff/android_device_tecno_kj7-kernel` | `lineage-24.0-6.12`
`vendor/tecno/kj7` | `RapStuff/android_vendor_tecno_kj7` | `lineage-24.0-6.12`
`kernel/tecno/mt6789` | `RapStuff/android_kernel_tecno_mt6789` | `lineage-24.0-6.12`
`kernel/tecno/kj7-modules` | `RapStuff/device_tecno_kj7-kernel-modules-6.12` | `lineage-24.0-6.12`

## Licensing

Build files (`Android.bp`, `Android.mk`, `BoardConfigVendor.mk`,
`kj7-vendor.mk`) are licensed under the Apache License, Version 2.0 (see
[`LICENSE`](LICENSE)).

Prebuilt proprietary binaries, firmware, and libraries under `proprietary/`
remain the proprietary property of TECNO / Transsion, MediaTek, and their
respective copyright holders.

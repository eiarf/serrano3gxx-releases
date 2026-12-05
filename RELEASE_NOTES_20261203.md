## DumbOS 21.0 (`lineage-21.0` / Android 14) — Samsung Galaxy S4 Mini 3G (`serrano3gxx`)

> **Note:** This bring-up and porting effort is **LLM-assisted** (evidence-first BSP workflow).

### Build Highlights
- **Build Variant:** `user` (`TARGET_BUILD_VARIANT=user`)
- **SELinux Status:** **`Enforcing`** (verified live on device via `getenforce`)
- **Kernel:** Linux `3.4.113` (`eiarf/android_kernel_samsung_msm8930-common@lineage-21`)
- **ROM Base:** `DumbOS-ROM/android@lineage-21.0` (`AP2A.240905.003`)

### Key Fixes & Improvements
- **SELinux Enforcing Support:** Added missing `rild` (`radio_core_data_file`) and `hal_wifi_default` (`vendor_tombstone_data_file`) sepolicy rules; cleaned redundant `vendor_init` ADB property writes.
- **Display & SystemUI:** Fixed `com.android.systemui` crash loop (`NullPointerException` in `WallpaperManager.lockScreenWallpaperExists()` when `config_enableWallpaperService=false`).
- **DumbOS Updates:** Includes latest `DumbLauncher` (`recents_hint` string fix, OLED text-only Recents, density lock), `DumbQuickStepService`, `Settings` (`HighlightablePreferenceGroupAdapter` fix), and `IntentResolver` / `ContactsProvider` compatibility fixes.
- **USB & Wireless ADB:** Disabled `sys.usb.ffs.aio_compat` (`0`) for kernel 3.4 `f_ffs` compatibility; Wireless Debugging verified working (`0` crashes in `logcat -b crash`).

### Partition Audit
- `boot.img`: `5,695,488` bytes (54.32% of 10 MiB limit)
- `recovery.img`: `11,782,144` bytes (70.23% of 16 MiB limit)
- `system.img`: `1,323,098,548` bytes (84.12% of 1500 MiB limit)

### SHA-256 Checksums
- `DumbOS-21.0-20261203-UNOFFICIAL-serrano3gxx.zip`: `3f3acccfe2f40085a32ec13a8cd982933704044e3ba6e6c8f6244cb33f9dae26`
- `boot.img`: `9bceb991ee1908e1730fbf320931c689586d9353c091da25ecae131c2edcc490`
- `recovery.img`: `c8bd1b9f591f90d645c20bde90caf6c739e165cf7feb99f8013b729522f88bd4`

## DumbOS 21.0 (`lineage-21.0` / Android 14) — Samsung Galaxy S4 Mini 3G (`serrano3gxx`)

> **Note:** This bring-up and porting effort is **LLM-assisted** (evidence-first BSP workflow).

### Build Highlights
- **Build Variant:** `user` (`TARGET_BUILD_VARIANT=user`)
- **SELinux Status:** **`Enforcing`** (verified live on device)
- **Kernel:** Linux `3.4.113` (`eiarf/android_kernel_samsung_msm8930-common@lineage-21`)
- **ROM Base:** `DumbOS-ROM/android@lineage-21.0` (`AP2A.240905.003`)

### Key Fixes & Improvements
- **Bluetooth Audio (A2DP / AVRCP / HFP):** Enabled Android 14 sysprop-based Bluetooth profiles (`a2dp.source`, `avrcp.target`, `hfp.ag`, `hid.host`, `opp`, `pan.nap`, `pan.panu`) and switched Audio HAL to **HIDL `android.hardware.bluetooth.audio@2.1-impl` + `audio.bluetooth.default`** with `bluetooth_audio_policy_configuration.xml` (verified working with Mi Portable Speaker).
- **SELinux Enforcing Support:** Added `mm-qcamerad` (`camera_prop`) read rule, `rild` (`radio_core_data_file`) and `hal_wifi_default` (`vendor_tombstone_data_file`) rules, and silenced benign `rild`/`mediacodec` property probe denials.
- **Display & SystemUI:** Fixed `com.android.systemui` crash loop (`NullPointerException` in `WallpaperManager.lockScreenWallpaperExists()` when `config_enableWallpaperService=false`).
- **DumbOS Updates:** Includes latest `DumbLauncher` (`recents_hint` fix, OLED text-only Recents, density lock), `DumbQuickStepService`, `Settings`, `IntentResolver`, and `ContactsProvider` compatibility fixes.

### Partition Audit
- `boot.img`: `5,693,440` bytes (54.30% of 10 MiB limit)
- `recovery.img`: `11,778,048` bytes (70.20% of 16 MiB limit)
- `system.img`: `1,324,093,900` bytes (84.18% of 1500 MiB limit)

### SHA-256 Checksums
- `DumbOS-21.0-20261205-UNOFFICIAL-serrano3gxx.zip`: `bf8e4dbaf4a1ad8901bddd1302496c8d62915bd49abdc1e8aab355ba15b2ab0e`
- `boot.img`: `dd6bcebcbf0c76daaa0599a4db0a2f509eee476c8d47efd60011b1f97bf0d6d1`
- `recovery.img`: `32c5dbaa18dacafcc01125fe46f4d9306c33d89cd7640c635841e3929c48d17e`

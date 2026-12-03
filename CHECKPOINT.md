# CHECKPOINT — serrano3gxx (DumbOS / lineage-21.0 Android 14)

- **Tanggal/Waktu:** 2026-12-04 01:57 WIB (Build `user` **SELinux Enforcing** + fix LCD SystemUI WallpaperManager + sepolicy + USB ADB)
- **Server:** `waffle.serverhive.in`
- **Working Tree:** `/serverhive5/eiarf/dumbos-14`
- **Target Device:** Samsung Galaxy S4 Mini 3G (`serrano3gxx`, `msm8930`)
- **Platform Base:** `DumbOS-ROM/android@lineage-21.0` (`-m lineage-ul.xml`, `vendor/dumbos@1693220`, `frameworks/base@13d649d5`, `packages/apps/Settings@2fbab80d`)
- **Build Variant:** `user` (`TARGET_BUILD_VARIANT=user`)
- **Kernel:** Linux `3.4.113` (`eiarf/android_kernel_samsung_msm8930-common@lineage-21`, GCC 4.9, variant: `msm8930_serrano_eur_3g_defconfig`) | **SELinux:** **`Enforcing`** (`ALLOW_PERMISSIVE_SELINUX=0`)
- **ROM Version:** DumbOS 21.0 (`lineage-21.0` Android 14 / `AP2A.240905.003`)

---

## 1. Verifikasi Partisi & Deliverables (Full Build `user` Enforcing)

| Partition / Deliverable | Ukuran Aktual | Batas Budget Fisik | Penggunaan | Status | SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`boot.img`** | `5,695,488` bytes (~5.43 MiB) | `10,485,760` bytes (10.0 MiB) | `54.32%` | **PASS** (+4.57 MiB free) | `9bceb991ee1908e1730fbf320931c689586d9353c091da25ecae131c2edcc490` |
| **`system.img`** | `1,323,098,548` bytes (~1.23 GiB) | `1,572,864,000` bytes (1500 MiB) | `84.12%` | **PASS** (+238.19 MiB free) | `1f237304115cf529e3149acfb034faa320edfff9018afdf37bb317e1a2ffc328` |
| **`recovery.img`** | `11,782,144` bytes (~11.24 MiB) | `16,777,216` bytes (16.0 MiB) | `70.23%` | **PASS** (+4.76 MiB free) | `c8bd1b9f591f90d645c20bde90caf6c739e165cf7feb99f8013b729522f88bd4` |
| **ROM Flashable ZIP** | `580,830,160` bytes (~553.9 MiB) | N/A (OTA package) | N/A | **PASS** | `3f3acccfe2f40085a32ec13a8cd982933704044e3ba6e6c8f6244cb33f9dae26` |

### Lokasi Output Lokal & Web Server
- **Folder Lokal:** `D:\Custom Rom's Stuff\Project Custom Rom Samsung Galaxy S4 Mini\`
- **Web Server:** `https://ferrari.serverhive.in/eiarf/serrano3gxx/`

---

## 2. Daftar Patch Aktif (Synced & Idempotent)
- **Local Manifest (`local_manifests/serrano3gxx.xml`):**
  - `eiarf/android_device_samsung_{serrano-common,serrano3gxx,msm8930-common}@lineage-21`, `eiarf/android_kernel_samsung_msm8930-common@lineage-21`, `sileshn/proprietary_vendor_samsung`, `LineageOS/android_{device_samsung_qcom-common,hardware_samsung}@lineage-21`, `DumbOS-ROM/android_hardware_qcom_wlan@lineage-20.0-caf`.
- **Platform (`SherifMoShalaby/android_patches_samsung_melius@lineage-21`):**
  - 28 patch diterapkan bersih via `git am --3way` (skipping `build/release` dan `packages/services/Mms`).
- **Patch Idempotent Lokal (`patches/`):**
  1. `patches/device_samsung_msm8930-common/0001-sepolicy-allow-rild-radio-core-and-wifi-tombstone.patch` — Menambahkan aturan `rild` (`radio_core_data_file`) dan `hal_wifi_default` (`vendor_tombstone_data_file`) dari audit `avc: denied` aktual untuk **SELinux Enforcing**.
  2. `patches/device_samsung_serrano-common/0001-serrano-common-Drop-deprecated-ILineagePower-from-Po.patch`
  3. `patches/device_samsung_serrano-common/0003-init.qcom.power.rc-disable-usb-ffs-aio-compat.patch` — Set `sys.usb.ffs.aio_compat 0` dan hapus `setprop ro.adb.nonblocking_ffs` / `persist.adb.nonblocking_ffs` yang memicu penolakan SELinux di `vendor_init` (karena sudah ada di `system_prop.mk`).
  4. `patches/device_samsung_serrano3gxx/0001-serrano3gxx-ignore-neverallows-for-user-build.patch` — Menambahkan `SELINUX_IGNORE_NEVERALLOWS := true` di `BoardConfig.mk`.
  5. `patches/system_sepolicy/0001-su-wrap-su-te-in-userdebug_or_eng-for-user-build.patch` — Membungkus `system/sepolicy/private/su.te` dengan `userdebug_or_eng(...)`.
  6. `patches/frameworks_base/0001-WallpaperManager-guard-null-sGlobals-in-lockScreenWa.patch` — Guard `sGlobals == null` pada `WallpaperManager.lockScreenWallpaperExists()` untuk menghentikan crash loop `com.android.systemui` saat `config_enableWallpaperService=false`.
  7. `patches/vendor_dumbos/0001-DumbLauncher-add-missing-recents_hint-string.patch` — Menambahkan `@string/recents_hint` di `DumbLauncher/res/values/strings.xml`.
  8. `patches/packages_providers_ContactsProvider/0001-SelectionBuilder-avoid-null-consumer-NPE-and-bracket.patch` — Fix `SQLiteTokenizer.OPTION_NONE, token -> {}` (cegah NPE `android.process.acore`).
  9. `patches/packages_modules_IntentResolver/0001-IntentForwarderActivity-fix-resolveActivityAsUser-si.patch` — Penyelarasan `resolveActivityAsUser(intent, flags, userId)`.
  10. `patches/packages_apps_Settings/0001-HighlightablePreferenceGroupAdapter-add-missing-Pref.patch` — Menambahkan `import androidx.preference.Preference;`.
  11. `patches/hardware_libhardware_legacy/0001-wifi_hal-Define-WIFI_VOIP_MODE_ON-alias-for-legacy-Q.patch`
  12. `patches/vendor_partner_gms/0001-GmsCore-Fix-zip2zip-glob-pattern-for-AOSP-zip2zip.patch`
  13. `patches/vendor_samsung/0001-serrano-common-Use-libqti-perfd-client.so-from-meliu.patch`

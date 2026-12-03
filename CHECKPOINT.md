# CHECKPOINT — serrano3gxx (DumbOS / lineage-21.0 Android 14)

- **Tanggal/Waktu:** 2026-12-04 01:25 WIB (Rebuild `user` build + fix LCD SELinux permissive & SystemUI WallpaperManager + USB ADB `aio_compat 0`)
- **Server:** `waffle.serverhive.in`
- **Working Tree:** `/serverhive5/eiarf/dumbos-14`
- **Target Device:** Samsung Galaxy S4 Mini 3G (`serrano3gxx`, `msm8930`)
- **Platform Base:** `DumbOS-ROM/android@lineage-21.0` (`-m lineage-ul.xml`, `vendor/dumbos@1693220`, `frameworks/base@13d649d5`, `packages/apps/Settings@2fbab80d`)
- **Build Variant:** `user` (`TARGET_BUILD_VARIANT=user`)
- **Kernel:** Linux `3.4.113` (`eiarf/android_kernel_samsung_msm8930-common@lineage-21`, GCC 4.9, variant: `msm8930_serrano_eur_3g_defconfig`) | **SELinux:** `permissive` (`ALLOW_PERMISSIVE_SELINUX=1` di `init`)
- **ROM Version:** DumbOS 21.0 (`lineage-21.0` Android 14 / `AP2A.240905.003`)

---

## 1. Verifikasi Partisi & Deliverables (Full Build `user` Terbaru)

| Partition / Deliverable | Ukuran Aktual | Batas Budget Fisik | Penggunaan | Status | SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`boot.img`** | `5,695,488` bytes (~5.43 MiB) | `10,485,760` bytes (10.0 MiB) | `54.32%` | **PASS** (+4.57 MiB free) | `9bceb991ee1908e1730fbf320931c689586d9353c091da25ecae131c2edcc490` |
| **`system.img`** | `1,323,098,548` bytes (~1.23 GiB) | `1,572,864,000` bytes (1500 MiB) | `84.12%` | **PASS** (+238.19 MiB free) | `a9f1a639cfcfc230891b1cb974a7653c68411ac80bd4f0149586714ade6c7d8b` |
| **`recovery.img`** | `11,782,144` bytes (~11.24 MiB) | `16,777,216` bytes (16.0 MiB) | `70.23%` | **PASS** (+4.76 MiB free) | `64c0e0f943b4527e03c0a39a319e7f763910886d71523c4354df422ba78927ae` |
| **ROM Flashable ZIP** | `580,781,939` bytes (~553.9 MiB) | N/A (OTA package) | N/A | **PASS** | `f3772d59b7600ae0c12bfae2dae67c63799d32edd2420589c2297aefbaf7ba3b` |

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
  1. `patches/device_samsung_serrano-common/0001-serrano-common-Drop-deprecated-ILineagePower-from-Po.patch`
  2. `patches/device_samsung_serrano-common/0003-init.qcom.power.rc-disable-usb-ffs-aio-compat.patch` — Set `sys.usb.ffs.aio_compat 0` agar USB ADB tidak macet `offline` di kernel 3.4 `f_ffs` (tanpa hardcode RSA `adbkey.pub`, tetap pakai popup RSA standar).
  3. `patches/device_samsung_serrano3gxx/0001-serrano3gxx-ignore-neverallows-for-user-build.patch` — Menambahkan `SELINUX_IGNORE_NEVERALLOWS := true` di `BoardConfig.mk`.
  4. `patches/system_core/0002-init-allow-permissive-selinux-on-user-build.patch` — Mengaktifkan `-DALLOW_PERMISSIVE_SELINUX=1` di `system/core/init/Android.bp` agar `androidboot.selinux=permissive` tidak diabaikan pada varian `user` (perbaikan akar masalah LCD mati & penolakan properti `init`).
  5. `patches/system_sepolicy/0001-su-wrap-su-te-in-userdebug_or_eng-for-user-build.patch` — Membungkus `system/sepolicy/private/su.te` dengan `userdebug_or_eng(...)`.
  6. `patches/frameworks_base/0001-WallpaperManager-guard-null-sGlobals-in-lockScreenWa.patch` — Guard `sGlobals == null` pada `WallpaperManager.lockScreenWallpaperExists()` untuk menghentikan crash loop `com.android.systemui` saat `config_enableWallpaperService=false`.
  7. `patches/vendor_dumbos/0001-DumbLauncher-add-missing-recents_hint-string.patch` — Menambahkan `@string/recents_hint` di `DumbLauncher/res/values/strings.xml`.
  8. `patches/packages_providers_ContactsProvider/0001-SelectionBuilder-avoid-null-consumer-NPE-and-bracket.patch` — Fix `SQLiteTokenizer.OPTION_NONE, token -> {}` (cegah NPE `android.process.acore`).
  9. `patches/packages_modules_IntentResolver/0001-IntentForwarderActivity-fix-resolveActivityAsUser-si.patch` — Penyelarasan `resolveActivityAsUser(intent, flags, userId)`.
  10. `patches/packages_apps_Settings/0001-HighlightablePreferenceGroupAdapter-add-missing-Pref.patch` — Menambahkan `import androidx.preference.Preference;`.
  11. `patches/hardware_libhardware_legacy/0001-wifi_hal-Define-WIFI_VOIP_MODE_ON-alias-for-legacy-Q.patch`
  12. `patches/vendor_partner_gms/0001-GmsCore-Fix-zip2zip-glob-pattern-for-AOSP-zip2zip.patch`
  13. `patches/vendor_samsung/0001-serrano-common-Use-libqti-perfd-client.so-from-meliu.patch`

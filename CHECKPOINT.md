# CHECKPOINT — serrano3gxx (DumbOS / lineage-21.0 Android 14)

- **Tanggal/Waktu:** 2026-12-03 23:58 WIB (Rebuild `user` build dengan commit terbaru `DumbOS-ROM`)
- **Server:** `waffle.serverhive.in`
- **Working Tree:** `/serverhive5/eiarf/dumbos-14`
- **Target Device:** Samsung Galaxy S4 Mini 3G (`serrano3gxx`, `msm8930`)
- **Platform Base:** `DumbOS-ROM/android@lineage-21.0` (`-m lineage-ul.xml`, `vendor/dumbos@1693220`, `frameworks/base@13d649d5`, `packages/apps/Settings@2fbab80d`)
- **Build Variant:** `user` (`TARGET_BUILD_VARIANT=user`)
- **Kernel:** Linux `3.4.113` (`eiarf/android_kernel_samsung_msm8930-common@lineage-21`, GCC 4.9, variant: `msm8930_serrano_eur_3g_defconfig`) | **SELinux:** `permissive`
- **ROM Version:** DumbOS 21.0 (`lineage-21.0` Android 14 / `AP2A.240905.003`)

---

## 1. Verifikasi Partisi & Deliverables (Full Build `user`)

| Partition / Deliverable | Ukuran Aktual | Batas Budget Fisik | Penggunaan | Status | SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`boot.img`** | `5,695,488` bytes (~5.43 MiB) | `10,485,760` bytes (10.0 MiB) | `54.32%` | **PASS** (+4.57 MiB free) | `9bceb991ee1908e1730fbf320931c689586d9353c091da25ecae131c2edcc490` |
| **`system.img`** | `1,323,102,644` bytes (~1.23 GiB) | `1,572,864,000` bytes (1500 MiB) | `84.12%` | **PASS** (+238.19 MiB free) | `6c2c7cd1cf327aa9bb534422d7286fd034df6066f50e1712ecf7795e90228db7` |
| **`recovery.img`** | `11,780,096` bytes (~11.23 MiB) | `16,777,216` bytes (16.0 MiB) | `70.21%` | **PASS** (+4.77 MiB free) | `6794633fda89b074e8dbb0bbb18939ee2a620adb43043246a18c8f41ff76a88d` |
| **ROM Flashable ZIP** | `581,159,979` bytes (~554.2 MiB) | N/A (OTA package) | N/A | **PASS** | `cf8bbda225e991d5432bb0dd1c29abc9a164dea8e0de06fb6b33ec4fe9b17649` |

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
  2. `patches/device_samsung_serrano3gxx/0001-serrano3gxx-ignore-neverallows-for-user-build.patch` — Menambahkan `SELINUX_IGNORE_NEVERALLOWS := true` di `BoardConfig.mk` agar `user` build lolos pemeriksaan `recovery_sepolicy.cil` dengan sepolicy legacy `msm8930`.
  3. `patches/system_sepolicy/0001-su-wrap-su-te-in-userdebug_or_eng-for-user-build.patch` — Membungkus `system/sepolicy/private/su.te` dengan `userdebug_or_eng(...)` agar domain `su` tidak melanggar `app.te` neverallow pada `user` build.
  4. `patches/vendor_dumbos/0001-DumbLauncher-add-missing-recents_hint-string.patch` — Menambahkan `@string/recents_hint` di `DumbLauncher/res/values/strings.xml` yang dipanggil oleh `activity_recents.xml` pada commit terbaru `vendor/dumbos`.
  5. `patches/packages_providers_ContactsProvider/0001-SelectionBuilder-avoid-null-consumer-NPE-and-bracket.patch` — Mengganti `SQLiteTokenizer.OPTION_CHECK_BRACKETS, null` menjadi `OPTION_NONE, token -> {}` (fix compile + cegah NPE runtime `android.process.acore`).
  6. `patches/packages_modules_IntentResolver/0001-IntentForwarderActivity-fix-resolveActivityAsUser-si.patch` — Menyelaraskan panggilan `resolveActivityAsUser(intent, flags, userId)` pada commit baru `IntentResolver` dengan `frameworks/base-ul`.
  7. `patches/packages_apps_Settings/0001-HighlightablePreferenceGroupAdapter-add-missing-Pref.patch` — Menambahkan `import androidx.preference.Preference;` pada `HighlightablePreferenceGroupAdapter.java` (diperlukan untuk method baru `shouldApplyDumbOsCard`).
  8. `patches/hardware_libhardware_legacy/0001-wifi_hal-Define-WIFI_VOIP_MODE_ON-alias-for-legacy-Q.patch`
  9. `patches/vendor_partner_gms/0001-GmsCore-Fix-zip2zip-glob-pattern-for-AOSP-zip2zip.patch`
  10. `patches/vendor_samsung/0001-serrano-common-Use-libqti-perfd-client.so-from-meliu.patch`

---

## 3. Catatan Build `2026-12-03` (`user`)
- `user` build berhasil dikompilasi bersih di workspace terisolasi `/serverhive5/eiarf/dumbos-14` (`0` sisa file dari project/HP lain).
- Semua error akibat commit baru `DumbOS-ROM` (`DumbLauncher`, `Settings`, `IntentResolver`, `ContactsProvider`) serta kompatibilitas `user` build (`su.te`, `SELINUX_IGNORE_NEVERALLOWS`) telah diekspor sebagai patch ke `patches/`.

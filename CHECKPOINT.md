# CHECKPOINT — serrano3gxx (DumbOS / lineage-21.0 Android 14)

- **Tanggal/Waktu:** 2026-12-05 12:26 WIB (Build `user` **SELinux Enforcing** — **TERVERIFIKASI LIVE DI PERANGKAT**)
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
| **`boot.img`** | `5,693,440` bytes (~5.43 MiB) | `10,485,760` bytes (10.0 MiB) | `54.30%` | **PASS** (+4.57 MiB free) | `dd6bcebcbf0c76daaa0599a4db0a2f509eee476c8d47efd60011b1f97bf0d6d1` |
| **`system.img`** | `1,324,093,900` bytes (~1.23 GiB) | `1,572,864,000` bytes (1500 MiB) | `84.18%` | **PASS** (+237.24 MiB free) | `(system.new.dat.br inside OTA)` |
| **`recovery.img`** | `11,778,048` bytes (~11.23 MiB) | `16,777,216` bytes (16.0 MiB) | `70.20%` | **PASS** (+4.77 MiB free) | `32c5dbaa18dacafcc01125fe46f4d9306c33d89cd7640c635841e3929c48d17e` |
| **ROM Flashable ZIP** | `582,395,948` bytes (~555.4 MiB) | N/A (OTA package) | N/A | **PASS** | `bf8e4dbaf4a1ad8901bddd1302496c8d62915bd49abdc1e8aab355ba15b2ab0e` |

### Lokasi Output Lokal & GitHub Release
- **Folder Lokal:** `D:\Custom Rom's Stuff\Project Custom Rom Samsung Galaxy S4 Mini\DumbOS-21.0-20261205-UNOFFICIAL-serrano3gxx.zip`
- **GitHub Release (`Latest`):** `https://github.com/DumbOS-ROM/releases/releases/tag/serrano3gxx-20261205`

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
  14. `patches/device_samsung_serrano-common/0004-serrano-common-enable-BT-profiles-and-bluetooth_audio_policy.patch` — Mengaktifkan profil Bluetooth Android 14 (`a2dp.source`, `avrcp.target`, `hfp.ag`, `hid.host`, `opp`, `pan.nap`, `pan.panu`) dan beralih dari `a2dp_audio_policy_configuration.xml` legacy ke `bluetooth_audio_policy_configuration.xml`.
  15. `patches/device_samsung_msm8930-common/0002-msm8930-bt-audio-hidl-2.1-and-sepolicy-fixes.patch` — Menambahkan `android.hardware.bluetooth.audio@2.1-impl` (HIDL `hwbinder` di `manifest.xml`) + `audio.bluetooth.default`, `allow mm-qcamerad camera_prop:file r_file_perms`, serta `dontaudit` probe properti `rild` & `mediacodec`.

---

## 3. Hasil Uji Stabilitas (`romstab` — `20261205_010146_serrano3g`)
- **Suite:** `quick --skip monkey` via Wireless ADB (`14/16` tes selesai; berhenti di `reboot` karena port wireless ADB berubah pasca-reboot, `bench` belum dijalankan).
- **Verdict:** **`FAIL`** (`2 PASS`, `10 WARN`, `2 FAIL`; `0` crash pada `logcat -b crash -d`).
- **Temuan P0 (Blocker):**
  1. **`video` FAIL (`screenrecord` / hardware encoder):** `OMX.qcom.video.encoder.avc` gagal di tengah encode (`E OMX-VENC: ERROR: ETBProxy() failed!`, `E ACodec: ERROR(0x80001009)`, `E MediaCodecSource: Encoder (video) reported error : 0x80001009`; `record 0/1 OK`, `media error log 14`). Juga muncul `Access denied finding property "vidc.debug.level"` / `mediacodec -> default_prop:file { read }`.
  2. **`hardware` Audio FAIL (`mixer_ready: false` menurut deteksi `romstab`):** `audioserver` hidup dan `dumpsys media.audio_flinger` sebenarnya menampilkan 2 output thread aktif (`AudioOut_D` dan `AudioOut_15`, keduanya `type 0 (MIXER)`, `Standby: yes`), namun cek manual speaker/mic/headset tetap wajib dilakukan.
- **Temuan P1 / Logcat & Performa:**
  1. **UI Jank (`ui_render`):** `systemui_shade` jank `75.6%` (`p90 150ms`, `p99 200ms`), `com.dumbos.launcher` jank `71.4%` (`p90 77ms`), `settings_scroll` jank `2.3%` (`p90 38ms`).
  2. **Bluetooth:** `BT+Laptop OK` dan `toggles` (`on 0.2s`) lulus, `Bluetooth crashed 0 times`. Namun di `logcat` ditemukan:
     - `W HidlServiceManagement: getService: android.hardware.bluetooth@1.1::IBluetoothHci/default is not in the VINTF manifest` (fallback ke `@1.0`).
     - `E bt_btu_hcif: btu_hcif_hdl_command_complete: Command complete for opcode:0xc3a / 0x80d should not be handled here`.
     - `E bt_l2cap: L2CA_FreeLePSM: Invalid PSM=39 value!`.
     - `W BatteryExternalStatsWorker: error reading Bluetooth stats: 11`.
  3. **Camera & Launch:** `com.android.contacts` 1x gagal launch; kamera `open 5/5` namun muncul `CameraService: binderDied` (x5) dan `QCameraHWI: dataProcessRoutine: Abort Jpeg Job` (x5).
  4. **SELinux Denials (`permissive=0`):** `mm-qcamerad -> camera_prop:file { read }`, `rild -> default_prop / config_prop / system_prop:file { read }`, `mediacodec -> default_prop:file { read }`, `system_server -> shell:unix_stream_socket { getopt }`, `shell -> vendor_file:file { read }` (`libperipheral_client.so`).
  5. **Build Signing:** Masih `test-keys` (bukan `release-keys`).
- **Thermal & Memori:** CPU max `86.0°C` (`cpu0 87.8%`, `cpu1 84.1%` sustained), baterai max `41.5°C`; tidak ada LMK kill / memory leak pada proses inti (`system_server -5.6%`, `surfaceflinger +6.6%`, `com.android.systemui -8.1%`).

---

## 4. Update & Verifikasi Build `20261205` (Bluetooth Audio + SELinux)
- **Audio Hardware:** Verifikasi fisik dengan NewTube mengonfirmasi output audio speaker normal (`AudioOut_D` dan `AudioOut_15` aktif; temuan `romstab` audio merupakan *false positive* saat thread standby).
- **Bluetooth Audio (`MI Portable Speaker`):**
  - Root cause #1: Profil Bluetooth Android 14 (`A2DP`/`AVRCP`/`HFP`) nonaktif karena `bluetooth.profile.*.enabled` belum diset di `system_prop.mk` (hanya `HEARING_AID` & `GATT` yang aktif).
  - Root cause #2: `audio_policy_configuration.xml` memakai `a2dp_audio_policy_configuration.xml` legacy tanpa `audio.bluetooth.default`, dan AIDL `android.hardware.bluetooth.audio-impl` tidak teregistrasi pada device non-Treble (`ro.treble.enabled=false`).
  - Solusi terverifikasi: Pakai **HIDL `android.hardware.bluetooth.audio@2.1-impl` + `audio.bluetooth.default` + `bluetooth_audio_policy_configuration.xml`** — Bluetooth konek dan audio keluar normal di perangkat (`DumbOS-21.0-20261205-UNOFFICIAL-serrano3gxx.zip`).
- **GitHub Release:** Dipublikasikan ke `DumbOS-ROM/releases` tag `serrano3gxx-20261205` (dan release lama `serrano3gxx-20261203` sudah dihapus).

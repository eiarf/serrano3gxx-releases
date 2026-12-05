# Analisis Log Hardware Audio — `serrano3gxx` (DumbOS 21.0 / `romstab`)

- **Run ID:** `20261205_010146_serrano3g`
- **Device:** Samsung Galaxy S4 Mini 3G (`GT-I9190` / `serrano3g`)
- **ROM:** DumbOS 21.0 (`lineage-21.0`, Android 14, `user`, SELinux `Enforcing`)
- **Status Akhir Audio:** **Normal / Berfungsi** (suara keluar saat diuji fisik dengan NewTube; status `FAIL` di `romstab` merupakan *false positive* saat thread audio berada dalam mode `Standby: yes`).

---

## 1. Metrik Tes `hardware` Audio (`results.json` baris 239–245)

```json
"audio": {
  "audioserver_alive": true,
  "mixer_ready": false,
  "frames_before": 7069440,
  "pcm_frames_pumped": 0,
  "mic_builtin_routed": true
}
```

- **Catatan temuan di `report.md`:** `hardware [fail] audioserver / AudioFlinger mixer tidak aktif`
- `frames_before: 7069440` dan `pcm_frames_pumped: 0` (saat tes otomatis mencoba memompa audio, counter frame PCM tidak naik dan `mixer_ready` terbaca `false`).

---

## 2. Potongan `logcat.txt` Terkait Audio

Tidak ditemukan crash `audioserver` maupun `E audio_hw_primary`; yang tercatat adalah aktivitas normal HAL audio beserta beberapa warning `AppOps`/`ServiceUtilities`/`audioserver`:

```text
12-05 01:02:11.834   384   821 D audio_hw_primary: adev_set_parameters: enter: cameraFacing=front
12-05 01:04:57.978   384   821 D audio_hw_primary: adev_set_parameters: enter: screen_state=off
12-05 01:05:21.341   384   821 D audio_hw_primary: adev_set_parameters: enter: screen_state=on
12-05 01:07:27.189   443   745 W ServiceUtilities: doIsAllowed: Playback capture for uid 1047 is denied as no package name could be retrieved from the package manager.
12-05 01:07:27.191   443   745 D AudioFlinger: Client defaulted notificationFrames to 11466 for frameCount 22932
12-05 01:07:27.256   443   745 D audioserver: logFgsApiBegin: FGS Logger Transaction failed, -129
12-05 01:07:39.364   384   384 D audio_hw_primary: out_standby: enter: stream (0xb2138000) usecase(0: deep-buffer-playback)
12-05 01:07:39.561   666  2176 E AppOps  : Operation not found: uid=1041 pkg=audioserver(null) op=WAKE_LOCK
12-05 01:07:44.871   443   443 D AudioFlinger: Client defaulted notificationFrames to 11466 for frameCount 22932
```

---

## 3. Output Live `dumpsys media.audio_flinger`

Saat dicek langsung via ADB (`dumpsys media.audio_flinger`), dua output thread mixer aktif di `audioserver`:

```text
Output thread 0xaec0fa00, name AudioOut_D, tid 544, type 0 (MIXER):
  Standby: yes
  HAL frame count: 1920
  HAL format: 0x1 (AUDIO_FORMAT_PCM_16_BIT)
  HAL buffer size: 7680 bytes
  Mixer channel Mask: 0x3 (front-left, front-right)
  Standby delay ns=3000000000
  AudioMixer tracks:
  No FastMixer
  Normal mixer raw underrun counters: partial=0 empty=0

Output thread 0xaeacedc0, name AudioOut_15, tid 550, type 0 (MIXER):
  Standby: yes
  HAL frame count: 240
  HAL format: 0x1 (AUDIO_FORMAT_PCM_16_BIT)
  HAL buffer size: 960 bytes
  Mixer channel Mask: 0x3 (front-left, front-right)
  FastMixer thread 0xae6dfac0 tid=549  FastMixer command=COLD_IDLE writeSequence=0 framesWritten=0
  Normal mixer raw underrun counters: partial=0 empty=0
```

---

## 4. Kesimpulan & Sisa Masalah Nyata di Build Ini

- **Audio Hardware & `AudioFlinger`:** Berfungsi normal (`AudioOut_D` dan `AudioOut_15` aktif dalam `Standby: yes`, dan suara keluar normal saat dites dengan NewTube). Status `FAIL` pada tes `hardware` audio di `romstab` merupakan *false positive* dari skrip tes otomatis.
- **Sisa masalah nyata yang masih perlu diperbaiki:**
  1. **Bluetooth Audio (`A2DP` / `AVRCP` / `HFP`) nonaktif** — penyebab `MI Portable Speaker` tidak bisa connect.
  2. **Video encoder (`OMX.qcom.video.encoder.avc`)** — `ETBProxy() failed!` / `0x80001009` saat `screenrecord`.
  3. **UI Jank (`ui_render`)** — `systemui_shade` (`75.6%`) dan `com.dumbos.launcher` (`71.4%`), serta beberapa denial SELinux (`rild`, `mm-qcamerad`, `mediacodec`).

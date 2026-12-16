# PanVK kbase untuk Mali-G615 MC2

Repo ini build driver Vulkan PanVK untuk Android dengan kernel driver `mali_kbase` (file `/dev/mali0` di HP). Build berjalan di GitHub Actions.

## Penting: Mesa upstream murni belum bisa dipakai di HP ini

Mesa upstream hanya bicara dengan kernel driver `panthor` (kernel mainline). HP Android-mu memakai driver kernel `mali_kbase` milik vendor. Jadi build ini memakai sumber **JimVulkan/mali-panvk**: Mesa 27.0.0-devel + backend `kbase` di dalam source-nya. Hasilnya satu file `libvulkan_panfrost.so` dalam zip.

Tanpa root, driver sistem tidak bisa diganti. Zip ini hanya bisa dipakai di aplikasi yang bisa memuat driver Vulkan custom dari zip, seperti Winlator / launcher game / emulator.

## Dua workflow build

### 1. Build PanVK (kbase) - tanpa Kraid

1. Buka tab **Actions**.
2. Pilih workflow **Build PanVK (kbase)**.
3. Klik **Run workflow**. Biarkan `mesa_ref` default (commit rilis v1.6.0) atau ganti dengan commit/tag lain dari `JimVulkan/mali-panvk`.
4. Tunggu selesai (sekitar 10-25 menit).
5. Unduh artifact `panvk-kbase-<commit>` di bagian bawah halaman run. File zip driver ada di dalamnya.

Untuk membuat GitHub Release, push tag seperti `v1.6.0`: workflow akan build lalu membuat release dan melampirkan zip.

### 2. Build PanVK (kbase + Kraid) - dengan compiler Rust Kraid

Workflow **Build PanVK (kbase + Kraid)** build dari sumber **zenithblue-oss/panvk-kbase-android** tag `panvk-kbase-v26.3.1`. Sumber ini memakai Mesa 26.3.0-devel commit `5a07217f` yang sudah berisi crate Rust Kraid (`src/panfrost/compiler/kraid`).

Langkah workflow:
- Pasang toolchain Rust (stable) + target `aarch64-linux-android` + `bindgen-cli` 0.71.1.
- Siapkan Android NDK r29 dan sisa dependensi build.
- Ambil source PanVK kbase dan Mesa yang di-pin.
- Terapkan semua patch (tree universal: `csf-v11`, `jm-v9`, `jm-v7`, `jm-v7-wip`) dengan `prepare-rc5-tree.sh`.
- Build host codegen tools dan dependensi Android (libdrm static, header X11).
- Aktifkan `-Dpanfrost-rust=true` dan isi `rust` + `bindgen_clang_arguments` untuk cross-compile Android.
- Build driver, cek string `PAN_USE_KRAID` ada di `.so`, lalu bungkus zip.

Cara pakai:
1. Buka tab **Actions**, pilih **Build PanVK (kbase + Kraid)**, klik **Run workflow**.
2. Tunggu sekitar 8-10 menit.
3. Unduh artifact `panvk-kraid-kbase` atau zip dari release tag `kraid-v26.3.1`.

Penting: Kraid hanya aktif bila kamu set env `PAN_USE_KRAID=all` di launcher. Tanpa env itu, driver memakai compiler C lama. Untuk mematikan lagi, hapus env tersebut atau set `PAN_USE_KRAID=none`.

Untuk membuat release baru, push tag dengan awalan `kraid-`, misalnya `kraid-v26.3.2`.

## Isi zip driver

- `libvulkan_panfrost.so` - driver Vulkan (arm64, Android API 29 atau lebih baru untuk build Kraid; API 31 atau lebih baru untuk build kbase biasa)
- `meta.json` - info driver untuk launcher
- `NOTICE.txt` - lisensi

## Dukungan GPU

Mali-G615 (termasuk G615 MC2) masuk daftar GPU yang didukung lewat CSF, arsitektur v11. Build ini belum diuji di HP-mu; uji dulu di launcher lalu lihat log bila ada masalah.

## Alternatif yang sudah jadi

Kalau hanya perlu driver siap pakai, rilis prebuilt ada di:
- https://github.com/JimVulkan/mali-panvk/releases
- https://github.com/zenithblue-oss/panvk-kbase-android/releases

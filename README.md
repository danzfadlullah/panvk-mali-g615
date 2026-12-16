# PanVK kbase untuk Mali-G615 MC2

Repo ini build driver Vulkan PanVK untuk Android dengan kernel driver `mali_kbase` (file `/dev/mali0` di HP). Build berjalan di GitHub Actions.

## Penting: Mesa upstream murni belum bisa dipakai di HP ini

Mesa upstream hanya bicara dengan kernel driver `panthor` (kernel mainline). HP Android-mu memakai driver kernel `mali_kbase` milik vendor. Jadi build ini memakai sumber **JimVulkan/mali-panvk**: Mesa 27.0.0-devel + backend `kbase` di dalam source-nya. Hasilnya satu file `libvulkan_panfrost.so` dalam zip.

Tanpa root, driver sistem tidak bisa diganti. Zip ini hanya bisa dipakai di aplikasi yang bisa memuat driver Vulkan custom dari zip, seperti Winlator / launcher game / emulator.

## Cara build

1. Buka tab **Actions**.
2. Pilih workflow **Build PanVK (kbase)**.
3. Klik **Run workflow**. Biarkan `mesa_ref` default (commit rilis v1.6.0) atau ganti dengan commit/tag lain dari `JimVulkan/mali-panvk`.
4. Tunggu selesai (sekitar 10-25 menit).
5. Unduh artifact `panvk-kbase-<commit>` di bagian bawah halaman run. File zip driver ada di dalamnya.

Untuk membuat GitHub Release, push tag seperti `v1.6.0`: workflow akan build lalu membuat release dan melampirkan zip.

## Isi zip driver

- `libvulkan_panfrost.so` - driver Vulkan (arm64, Android API 31 atau lebih baru)
- `meta.json` - info driver untuk launcher
- `NOTICE.txt` - lisensi

## Dukungan GPU

Mali-G615 (termasuk G615 MC2) masuk daftar GPU yang didukung lewat CSF, arsitektur v11. Build ini belum diuji di HP-mu; uji dulu di launcher lalu lihat log bila ada masalah.

## Alternatif yang sudah jadi

Kalau hanya perlu driver siap pakai, rilis prebuilt ada di:
- https://github.com/JimVulkan/mali-panvk/releases
- https://github.com/zenithblue-oss/panvk-kbase-android/releases

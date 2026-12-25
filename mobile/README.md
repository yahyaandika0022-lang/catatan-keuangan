# Catatan Keuangan Mobile

Proyek React Native dengan Expo untuk Android dan iOS. Data tersimpan lokal di perangkat.

## Menjalankan

1. Pasang Node.js versi yang didukung Expo SDK pada package.json.
2. Jalankan `npm ci`.
3. Jalankan `npx expo start` dan ikuti petunjuk emulator atau perangkat yang kompatibel.

## Build

Gunakan EAS Build dengan akun Expo. Profil `preview` menghasilkan APK Android melalui `eas build --platform android --profile preview`. Untuk iOS gunakan `eas build --platform ios` dan ikuti proses akun serta distribusi Apple. Build iOS juga dapat dilakukan pada macOS dengan Xcode.

## Fitur

Kelompok Pribadi, Keluarga, Bisnis, transaksi manual, kategori sendiri, format rupiah, impor CSV/Excel, template, rekap diagram, ekspor PDF, cadangan JSON, bahasa Indonesia/Inggris, dan tema AMOLED.

## Status

Bundle JavaScript Android dan iOS berhasil dibuat. APK dan IPA belum dibuat atau diuji pada perangkat fisik. PIN belum diimplementasikan.

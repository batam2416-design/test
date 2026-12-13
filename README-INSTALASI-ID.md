# REAL LIFE ODYSSEY Android — v0.3.1

Ini adalah project Android Studio untuk membungkus project game web asli ke aplikasi Android offline menggunakan Android WebView + AndroidX WebKit. Seluruh file game v0.3.1 disimpan lokal di `app/src/main/assets/game/`.

## Membuat APK di Android Studio

1. Install Android Studio versi terbaru di PC/laptop.
2. Pastikan Android SDK Platform 35 dan JDK 17 tersedia (Android Studio biasanya mengelolanya).
3. Buka folder `RealLifeOdyssey-Android` sebagai project di Android Studio.
4. Tunggu Gradle Sync selesai. Koneksi internet diperlukan pertama kali untuk mengunduh dependency Gradle.
5. Pilih **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
6. APK debug akan muncul di `app/build/outputs/apk/debug/app-debug.apk`.
7. Pindahkan APK ke Android, izinkan pemasangan aplikasi dari sumber yang dipilih jika diminta, lalu install.

## Catatan

- Application ID: `com.reallifeodyssey.offline`
- Version: `0.3.1` (versionCode 31)
- Minimum Android: 6.0 (API 23)
- Game dan dataset dibundel di APK; tidak membutuhkan server/hosting untuk berjalan.
- Save tetap memakai localStorage WebView di perangkat. Jangan hapus data aplikasi jika ingin mempertahankan save. Gunakan ekspor JSON di dalam game untuk backup.
- Project ini belum menyertakan APK hasil kompilasi. APK perlu dibangun melalui Android Studio dengan Android SDK terpasang.
- Untuk rilis bertanda tangan sendiri: Build → Generate Signed Bundle / APK → APK, lalu buat keystore pribadi dan simpan aman.

## Build APK otomatis lewat GitHub

Lihat `README-GITHUB-APK-ID.md`. Project sudah menyertakan workflow `.github/workflows/android.yml` untuk membangun debug APK melalui GitHub Actions dan mengunggahnya sebagai Artifact.

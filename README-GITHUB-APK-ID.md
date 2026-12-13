# REAL LIFE ODYSSEY v0.3.1 — Build APK melalui GitHub Actions

Project Android ini membungkus game web offline yang ada di `app/src/main/assets/game/` menggunakan Android WebView. Tidak perlu membuat ulang project game.

## Upload ke GitHub

1. Buat repository baru di GitHub, misalnya `real-life-odyssey`.
2. Ekstrak ZIP project ini.
3. Upload seluruh isi folder `rlo_android` ke root repository (pastikan folder `.github/workflows/` ikut ter-upload).
4. Commit ke branch `main`.

## Menjalankan build otomatis

- Setiap push ke `main` yang mengubah folder `app/`, file Gradle, atau workflow akan memicu build.
- Untuk build manual: buka repository → tab **Actions** → **Build REAL LIFE ODYSSEY Android APK** → **Run workflow**.
- Tunggu sampai job berstatus hijau.
- Buka hasil run → bagian **Artifacts** → unduh `REAL-LIFE-ODYSSEY-v0.3.1-debug-apk`.
- Ekstrak file ZIP artifact; di dalamnya ada `app-debug.apk`. Kirim ke HP Android lalu instal.

## Catatan penting

- Workflow menghasilkan **debug APK** untuk pemakaian pribadi dan pengujian, bukan APK release bertanda tangan untuk distribusi publik.
- GitHub Actions perlu akses internet untuk mengunduh Gradle dan dependency Android pada build pertama.
- Data permainan disimpan lokal pada perangkat melalui WebView localStorage. Jangan hapus data aplikasi jika ingin mempertahankan save; gunakan fitur ekspor save di dalam game untuk backup.
- Ikon aplikasi diganti dengan identitas visual REAL LIFE ODYSSEY yang minimal, bukan logo teks generik.
- Jangan mengunggah keystore atau password signing ke repository publik.

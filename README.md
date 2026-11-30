# DompetKu — Project Android Siap Build ke `.apk`

Project ini adalah aplikasi Android native (Kotlin + Material 3 + WebView offline-first) yang sudah dilengkapi:
- **Seluruh fitur DompetKu** 100% offline di `app/src/main/assets/index.html` (5 grafik SVG native, input transaksi <= 3 tap, budget alert, utang/piutang, tagihan berulang, PIN lock, dark mode).
- **Android Native Bridge (`MainActivity.kt`)**:
  - Simpan langsung file Export Excel (`.xls`), CSV, dan Backup JSON ke folder `Download/DompetKu/` di HP.
  - Buka File Picker native Android untuk Import JSON/CSV.
  - Notifikasi native Android (`POST_NOTIFICATIONS`) & sinkronisasi warna Status Bar Dark/Light Mode.
  - Navigasi tombol Back Android yang mulus.
- **GitHub Actions Auto-Build** (`.github/workflows/build-apk.yml`) untuk meng-compile file `.apk` di cloud gratis tanpa perlu install Android Studio.

---

## Cara 1 (Paling Cepat — Tanpa Install Android Studio): Build via GitHub Actions (~2 Menit)
1. Ekstrak file `DompetKu-Android-Project.zip`.
2. Buat repository baru di GitHub (bisa Private atau Public).
3. Upload seluruh isi folder project (termasuk folder `.github`) ke repository tersebut.
4. Buka tab **Actions** di GitHub -> klik workflow **Build DompetKu APK** (jika belum otomatis jalan, klik **Run workflow**).
5. Tunggu sekitar 1–2 menit hingga status hijau (✓), lalu klik **DompetKu-APK** di bagian **Artifacts** untuk mengunduh `DompetKu-v1.0.0.apk`.
6. Pindahkan/unduh file `.apk` ke HP Android Anda, tap untuk install (aktifkan *Install from unknown sources* jika diminta), dan langsung buka.

## Cara 2: Build Lokal via Android Studio (Windows / Mac / Linux)
1. Buka **Android Studio** -> pilih **Open** -> arahkan ke folder hasil ekstrak.
2. Tunggu Gradle Sync selesai.
3. Klik menu **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
4. File `.apk` jadi di `app/build/outputs/apk/debug/app-debug.apk`.

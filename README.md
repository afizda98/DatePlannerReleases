# Date Planner Releases

Repository resmi untuk distribusi & pengecekan versi otomatis aplikasi **Date Planner** (`com.kitaplan.date_planner`).

## Cara Merilis Update Aplikasi Baru
1. Naikkan versi di `pubspec.yaml` pada repo source code (misal: `1.1.0+2`).
2. Bangun APK rilis:
   ```bash
   flutter build apk --release
   ```
3. Buat **GitHub Release** baru di repository ini (`afizda98/DatePlannerReleases`):
   - **Tag:** `v1.1.0`
   - **Description:** Tulis daftar perubahan memakai bullet (`- ...`) agar tampil rapi di menu **Tentang Aplikasi**.
   - **Assets:** Unggah file `build/app/outputs/flutter-apk/app-release.apk`.
4. Pengguna yang menekan **Cek Update** di dalam aplikasi akan otomatis melihat versi terbaru, changelog, ukuran APK, dan dapat mengunduh + memasangnya langsung.

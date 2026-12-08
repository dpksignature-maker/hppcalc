# HPPCalc untuk Android

Aplikasi WebView yang membungkus HPPCalc. Data tersimpan di HP (tidak ada sinkron akun).
Ekspor Excel/CSV/JSON tersimpan ke folder Download.

## Cara 1 — tanpa install apa pun (GitHub)
1. Buat repository baru di github.com (boleh private), lalu unggah SEMUA isi folder ini
   (pastikan folder `.github/workflows/build.yml` ikut terunggah).
2. Buka tab **Actions** > **Build APK** > **Run workflow**. Tunggu sekitar 3-5 menit.
3. Buka hasil run-nya, unduh artifact **HPPCalc-apk**, ekstrak, lalu pasang `app-debug.apk` di HP
   (izinkan "pasang dari sumber ini" bila diminta).

## Cara 2 — Android Studio
Buka folder ini di Android Studio, tunggu Gradle sync, lalu **Build > Build APK(s)**.

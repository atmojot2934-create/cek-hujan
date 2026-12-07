# Cek Hujan – Android

Aplikasi Android (WebView) yang membungkus CekHujan.html.
Lokasi (GPS) dan notifikasi hujan sudah dihubungkan ke fitur asli Android.

## Cara 1 – Android Studio (paling mudah)
1. Install Android Studio, lalu File > Open > pilih folder ini.
2. Tunggu Gradle sync selesai.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK ada di app/build/outputs/apk/debug/app-debug.apk. Kirim ke HP dan install.

## Cara 2 – Tanpa Android Studio (GitHub Actions)
1. Buat repo GitHub, upload seluruh isi folder ini.
2. Buka tab Actions > "Build APK" > tunggu hijau.
3. Unduh artifact "CekHujan-apk" (berisi app-debug.apk).

## Memperbarui tampilan/fitur
Edit app/src/main/assets/index.html, lalu build ulang.
(Skrip kecil di bagian atas <head> adalah jembatan notifikasi, jangan dihapus.)

# Auto App Switcher

Rotasi otomatis antar 1-10 aplikasi: Putaran 1 -> Putaran 2 -> Putaran 1 -> ... sampai STOP.

## Membangun APK
**Android Studio:** Open folder ini -> Build > Build APK(s). Hasil: app/build/outputs/apk/debug/app-debug.apk
**Terminal (JDK 17 + Android SDK):** ./gradlew assembleDebug
**Tanpa PC:** upload folder ini ke repo GitHub -> tab Actions -> "Build APK" -> unduh artifact "AutoAppSwitcher-APK".

## Penggunaan
1. Pasang APK, buka aplikasi, aktifkan Aksesibilitas "Auto App Switcher" (dan disarankan izin "Tampil di atas aplikasi lain").
2. Pilih aplikasi + urutan, isi durasi Putaran 1 dan 2 (detik), tekan START.
3. Disarankan: Setelan > Baterai > Auto App Switcher > Tanpa batasan.


# AI Saham Ajaib Android v7

Ini adalah **project Android**, bukan APK terkompilasi.

## Cara menghasilkan APK

Buka project ini dengan Android Studio versi terbaru yang mendukung Android Gradle Plugin 8.6.

1. Open project.
2. Tunggu Gradle sync.
3. Pilih `app`.
4. Build > Build APK(s).
5. APK debug akan berada di:
   `app/build/outputs/apk/debug/app-debug.apk`

## Kondisi versi v7

UI Android sudah dibuat, tetapi data saham yang ditampilkan masih DEMO.
Ini sengaja agar aplikasi tidak mengarang data pasar real-time.

Arsitektur produksi yang disarankan:

Android APK
   ↓ HTTPS
AI Backend
   ↓
Data pasar resmi/berlisensi
   ↓
Model AI
   ↓
TOP 5 + Entry + TP + SL
   ↓
Android notification

Jangan menyimpan password, PIN, atau OTP Ajaib di APK.
Untuk order otomatis, gunakan hanya API resmi yang terdokumentasi dan tersedia untuk akun pengguna.

# Cara membuat APK hanya dengan HP

Project ini sudah disiapkan untuk GitHub Actions.

## 1. Buat repository GitHub
Di browser HP buka GitHub dan buat repository baru, misalnya:
`ai-saham-ajaib-v7`

## 2. Upload isi ZIP
Upload seluruh isi project ini ke repository. Folder `.github/workflows/build-apk.yml` harus ikut ter-upload.

## 3. Jalankan build
Buka repository → tab **Actions** → workflow **Build Android APK** → **Run workflow**.

Tunggu sampai selesai.

## 4. Ambil APK
Buka hasil workflow yang sukses → bagian **Artifacts** → download:
`AI-Saham-Ajaib-v7`

Ekstrak ZIP artifact tersebut. Di dalamnya ada:
`AI_Saham_Ajaib_v7.apk`

## 5. Instal
Buka APK di HP. Android mungkin meminta izin memasang aplikasi dari sumber tersebut. Aktifkan izin hanya jika Anda memang yakin sumber APK-nya benar.

## Catatan
APK v7 saat ini berisi data DEMO. Jangan gunakan data demo untuk trading.
Versi produksi harus dihubungkan ke backend AI dan data pasar resmi/berlisensi.

# Apex AI (APK via GitHub Actions)

1. Buat repo GitHub **privat** (mis. `ApexApp`), upload semua isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions** -> workflow **Build APK** -> tunggu hijau (±5-8 menit).
3. Klik run tersebut -> **Artifacts** -> unduh `ApexAI-apk` -> ekstrak -> pasang `app-debug.apk`.

## Firebase (nanti)
- Di Firebase Console: Project settings -> Your apps -> tambah app Android dengan package `com.apexai.app` -> unduh `google-services.json`.
- Di GitHub: Settings -> Secrets and variables -> Actions -> New secret `GOOGLE_SERVICES_JSON`, isi dengan seluruh isi file itu.
- JANGAN upload file `*-firebase-adminsdk-*.json` ke repo atau ke dalam aplikasi: itu kunci rahasia server.

## Ganti isi aplikasi
Edit `www/index.html`, commit, APK baru dibuat otomatis.

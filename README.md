# ClankerChat iOS Demo (.ipa Builder)

Paket proyek iOS native (`WKWebView` Objective-C + UI offline) yang siap dikompilasi menjadi file `ClankerChat.ipa` secara otomatis lewat GitHub Actions.

## Cara Build `.ipa`
1. Ekstrak ZIP ini lalu unggah seluruh isinya (termasuk folder `.github/workflows/build-ipa.yml`) ke repositori GitHub baru.
2. Buka tab **Actions** → pilih workflow **Build ClankerChat IPA** → klik **Run workflow** (atau otomatis jalan saat push ke `main`).
3. Setelah selesai (~1 menit), unduh artifact **ClankerChat-IPA** untuk mendapatkan `ClankerChat.ipa` yang siap di-sign/sideload (TrollStore, ESign, Feather, atau sertifikat developer).

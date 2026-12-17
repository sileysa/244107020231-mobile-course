# Security Review: Aplikasi Notes (Clean Architecture) + AI Chat

Jobsheet 15, Secure Mobile Development
Tanggal: 17 Desember 2026
Metode: review statis kode dan konfigurasi, uji dinamis pada build rilis di perangkat fisik Android.

## 1. Cara review dilakukan

1. Inventaris aset dan endpoint (lihat `threat-model.md`).
2. Pencarian kata sensitif di kode: `findstr /S /I /N "api_key apikey secret password token" lib\*.dart`, serta pencarian `SharedPreferences`, `print(`, `debugPrint(`, `LogInterceptor`.
3. Pembacaan manual `AndroidManifest.xml`, `build.gradle.kts`, `auth_repository_impl.dart`, dan `ai_service.dart`.
4. Build rilis APK, verifikasi tanda tangan dengan `apksigner`, dan pemeriksaan flag paket dengan `adb shell dumpsys package`.
5. Perbaikan, build ulang, bukti sesudah, lalu `flutter analyze`, `flutter test`, dan uji manual di HP.

## 2. Kontrol yang sudah baik (bukan temuan)

- API key AI dibaca dan ditulis lewat `flutter_secure_storage` (`ai_service.dart`), tidak ditanam di kode.
- API key dikirim lewat header `x-goog-api-key`, bukan query string.
- Endpoint AI memakai HTTPS. Error AI hanya membawa status code.
- Tidak ada `SharedPreferences`, `print`, `debugPrint`, atau `LogInterceptor` di `lib/`.
- `.gitignore` sudah memuat `key.properties`, `*.jks`, dan `*.keystore`.

## 3. Ringkasan temuan

| ID | Temuan | OWASP | Severity | Status |
|----|--------|-------|----------|--------|
| SEC-001 | `allowBackup` aktif (default), cleartext tidak dideklarasikan eksplisit | M8 | Sedang | Diperbaiki |
| SEC-002 | Build rilis ditandatangani debug key | M7/M8 | Tinggi | Diperbaiki |
| SEC-003 | Build rilis tanpa obfuscation dan minify eksplisit | M7 | Sedang | Diperbaiki |
| SEC-004 | Login tiruan tanpa server | M3 | Tinggi (jika produksi) | Diterima (lihat risk register) |
| SEC-005 | Data SQLite tidak terenkripsi | M9 | Sedang | Dikurangi, sisanya diterima |
| SEC-006 | Pembatasan API key Firebase | M1/M8 | Rendah | [Sudah dibatasi] |
| SEC-007 | Pertanyaan chat dikirim ke pihak ketiga | M6 | Rendah | Diterima, didokumentasikan |
| SEC-008 | 25 paket punya versi lebih baru | M2 | Rendah | Ditinjau, dipertahankan |

## 4. Detail temuan

### SEC-001: `allowBackup` aktif dan cleartext tidak eksplisit

- **Bukti sebelum:** `adb shell dumpsys package edu.polinema.week7_clean_architecture` menampilkan `flags=[ HAS_CODE ALLOW_CLEAR_USER_DATA ALLOW_BACKUP ]`. `AndroidManifest.xml` tidak mengatur `allowBackup` maupun `usesCleartextTraffic`. (Screenshot: `screenshots/sec-001-sebelum.png`)
- **Dampak:** data aplikasi (termasuk database catatan) dapat ikut backup perangkat dan diekstrak.
- **Kemungkinan:** sedang. **Severity:** sedang.
- **Mitigasi:** tambahkan `android:allowBackup="false"` dan `android:usesCleartextTraffic="false"` pada tag `<application>`.
- **Bukti sesudah:** `flags=[ HAS_CODE ALLOW_CLEAR_USER_DATA ]`, tanpa `ALLOW_BACKUP`. (Screenshot: `screenshots/sec-001-sesudah.png`)
- **Catatan:** aplikasi dengan target SDK 28 ke atas sudah memblokir cleartext secara default, jadi `usesCleartextTraffic="false"` tidak mengubah perilaku. Deklarasi ditambahkan agar eksplisit.
- **Status:** diperbaiki.

### SEC-002: Build rilis ditandatangani debug key

- **Bukti sebelum:** `apksigner verify --print-certs` pada `app-release.apk` menampilkan `certificate DN: C=US, O=Android, CN=Android Debug`, SHA-1 `ae97cd5b...`. Pada `build.gradle.kts`: `signingConfig = signingConfigs.getByName("debug")`. (Screenshot: `screenshots/sec-002-sebelum.png`)
- **Dampak:** debug key dikenal luas dan tidak menjamin identitas penerbit, sehingga rilis dapat dipalsukan dan tidak layak untuk distribusi nyata.
- **Kemungkinan:** sedang. **Severity:** tinggi.
- **Mitigasi:** buat keystore sendiri (`keytool -genkey`), simpan kredensial di `android/key.properties` (tidak di-commit), dan konfigurasikan `signingConfigs.release`. Konfigurasi memakai fallback ke debug key bila `key.properties` tidak ada, sehingga CI dan kolaborator tanpa keystore tetap dapat build.
- **Bukti sesudah:** `certificate DN: CN=sileysa, ...`, SHA-1 `408d408c...`. (Screenshot: `screenshots/sec-002-sesudah.png`)
- **Status:** diperbaiki. Keystore dan password dicadangkan di luar repositori.

### SEC-003: Tanpa obfuscation dan minify eksplisit

- **Bukti sebelum:** build rilis tanpa `--obfuscate`; `build.gradle.kts` tidak mengatur `isMinifyEnabled` dan `isShrinkResources`.
- **Dampak:** nama simbol Dart dan struktur kode lebih mudah dibaca dan dimodifikasi.
- **Kemungkinan:** sedang. **Severity:** sedang.
- **Mitigasi:** `flutter build apk --release --obfuscate --split-debug-info=build/symbols`, ditambah `isMinifyEnabled = true` dan `isShrinkResources = true`.
- **Bukti sesudah:** `build\symbols` berisi `app.android-arm.symbols`, `app.android-arm64.symbols`, `app.android-x64.symbols`. Uji manual di HP (login, catatan, AI Chat) berjalan tanpa error. (Screenshot: `screenshots/sec-003-sesudah.png`)
- **Catatan:** obfuscation mempersulit pembacaan simbol, tetapi bukan enkripsi. Folder `build/symbols` disimpan untuk membaca stack trace rilis.
- **Status:** diperbaiki.

### SEC-004: Login tiruan tanpa server

- **Bukti:** `AuthRepositoryImpl.login` hanya menunggu 300 ms lalu mengembalikan `AuthSession(email: email)` untuk email apa pun. `Login` hanya memeriksa adanya `@` dan panjang password minimal 6.
- **Dampak:** tidak ada autentikasi nyata; siapa pun dapat "masuk". Jika dipakai produksi, ini menjadi kelemahan otorisasi (M3).
- **Kemungkinan:** tinggi bila dipakai produksi. **Severity:** tinggi.
- **Mitigasi yang direncanakan:** backend autentikasi dengan access token berumur pendek, refresh token di `flutter_secure_storage`, otorisasi di server.
- **Status:** diterima untuk konteks praktikum (lihat `risk-register.md`).

### SEC-005: SQLite tidak terenkripsi

- **Bukti:** catatan disimpan di database `sqflite` tanpa enkripsi.
- **Dampak:** isi catatan dapat dibaca pada perangkat root.
- **Mitigasi:** `allowBackup="false"` menutup jalur backup (SEC-001). Enkripsi database (misalnya SQLCipher) belum diterapkan.
- **Status:** dikurangi sebagian, risiko sisa diterima.

### SEC-006: Pembatasan API key Firebase

- **Bukti:** `lib/firebase_options.dart` memuat API key Firebase. Key ini bukan rahasia seperti password, tetapi perlu dibatasi pada paket dan sertifikat tertentu.
- **Mitigasi:** Google Cloud Console, APIs & Services, Credentials: batasi key ke aplikasi Android `edu.polinema.week7_clean_architecture` dengan SHA-1 keystore rilis dan SHA-1 debug.

### SEC-007: Pertanyaan chat dikirim ke pihak ketiga

- **Bukti:** `ai_service.dart` mengirim pertanyaan pengguna ke `generativelanguage.googleapis.com`.
- **Dampak:** isi pertanyaan diproses pihak ketiga; pengguna dapat tanpa sadar mengetik data pribadi.
- **Mitigasi:** system prompt melarang meminta data pribadi. Rencana: tampilkan pemberitahuan privasi pada layar chat.
- **Status:** diterima, didokumentasikan.

### SEC-008: Dependensi

- **Bukti:** `flutter pub get` melaporkan 25 paket punya versi lebih baru yang tidak kompatibel dengan constraint saat ini.
- **Keputusan:** dipertahankan untuk menghindari regresi menjelang akhir semester; ditinjau ulang secara berkala dan sebelum rilis berikutnya.
- **Status:** ditinjau, dipertahankan.

## 5. Verifikasi regresi

- `flutter analyze`: No issues found.
- `flutter test`: 73 test lulus.
- Uji manual build rilis di HP: login, tambah dan lihat catatan, AI Chat berjalan tanpa error.

## 6. Review dibantu AI

Review dilakukan dengan Claude (Anthropic) melalui chat pada 17 Desember 2026. Hanya berkas `ai_service.dart` yang dikirim sebagai bahan review; API key, token, dan data pribadi tidak ada di berkas itu dan tidak disertakan. Temuan AI diperlakukan sebagai hipotesis, lalu diverifikasi dengan membaca kembali kodenya.

Temuan AI dan hasil verifikasi manual:

| No | Temuan AI | OWASP | Hasil verifikasi pada kode | Keputusan |
| --- | --- | --- | --- | --- |
| AI-1 | Dugaan API key tertanam di kode (`_keyName = 'ai_api_key'`) | M1 | *False positive*: itu nama kunci penyimpanan, bukan nilai key. Key dibaca lewat `_storage.read(key: _keyName)` | Ditolak |
| AI-2 | API key dikirim lewat header `x-goog-api-key` ke endpoint HTTPS, bukan query string | M1 / M5 | Benar sesuai `_headers` dan `_baseUrl` (https). Ini kontrol yang baik, bukan temuan | Dikonfirmasi |
| AI-3 | Tidak ada cara menghapus API key: `AiService` hanya punya `saveApiKey` tanpa fungsi hapus | M1 / M9 | Benar: tidak ada metode hapus di berkas. Key tetap tersimpan sampai data aplikasi dihapus. Pemanggil di layar atau use case belum ditelusuri | Diterima sebagai SEC-009 |
| AI-4 | System prompt "Jangan meminta data pribadi" bukan kontrol privasi; tidak ada pemberitahuan atau pembatasan sebelum pertanyaan dikirim ke pihak ketiga | M6 | Benar; sejalan dengan SEC-007 | Diterima (SEC-007) |
| AI-5 | Tidak ada batas panjang `question` sebelum dikirim | M4 | Belum terverifikasi: berkas ini tidak memeriksa panjang input, validasi bisa saja ada di use case atau `chat_screen.dart` yang tidak ikut dikirim | Perlu dicek |
| AI-6 | Teks balasan model dikembalikan apa adanya; berisiko jika ditampilkan sebagai konten interaktif (HTML/markdown dengan tautan) | M4 | Belum terverifikasi: bergantung pada widget penampil di UI | Perlu dicek |
| AI-7 | Pasang *certificate pinning* ke `generativelanguage.googleapis.com` | M5 | Valid secara teknis, tetapi domain milik Google; rotasi sertifikatnya di luar kendali sehingga pinning berisiko memutus akses seluruh pengguna | Ditolak (R-03) |
| AI-8 | Gunakan backend perantara agar key tidak berada di perangkat | M1 | Valid untuk produksi, tetapi desain saat ini key milik pengguna sendiri yang dimasukkan manual dan belum ada backend | Ditunda |

*False negative* (hal yang tidak muncul di review AI): SEC-001 (`allowBackup`), SEC-002 (signing debug key), SEC-003 (tanpa obfuscation), dan SEC-004 (login tiruan). Keempatnya ada di manifest, Gradle, dan `auth_repository_impl.dart`, di luar berkas yang dikirim, jadi AI tidak dapat melihatnya. Review satu berkas tidak menggantikan review konfigurasi dan alur secara keseluruhan.

AI Verification Checklist:

| Pertanyaan | Hasil |
| --- | --- |
| Apakah temuan merujuk kode yang benar-benar ada pada versi saat ini? | AI-2, AI-3, AI-4, dan AI-7 merujuk kode nyata. AI-1 merujuk sesuatu yang tidak ada (key tertanam). AI-5 dan AI-6 bergantung pada berkas lain |
| Apakah ada *false positive* akibat konteks yang tidak lengkap? | Ya, AI-1 (nama kunci penyimpanan dikira nilai key) |
| Apakah ada *false negative* yang tidak disebutkan AI? | Ya, SEC-001 sampai SEC-004 karena berada di luar berkas yang dikirim |
| Apakah rekomendasi masih berlaku untuk versi paket yang digunakan? | Opsi Android pada `flutter_secure_storage` dapat berubah antarversi (sesuai catatan jobsheet), sehingga opsi tertentu tidak diadopsi sebelum dicocokkan dengan dokumentasi versi yang terpasang |
| Apakah perbaikan berpotensi menimbulkan risiko baru? | Menghapus key saat keluar membuat pengguna harus memasukkan key lagi; fungsi hapus harus hanya menghapus kunci `ai_api_key` dan tidak mengosongkan penyimpanan lain |
| Apakah tersedia test atau bukti reproduksi yang mendukung? | Bukti AI-3 saat ini adalah pembacaan kode (tidak ada metode hapus); test dengan penyimpanan tiruan akan ditambahkan bersama perbaikannya |

Temuan AI yang ditolak dan alasannya:

1. **AI-1** (key tertanam): ditolak karena hanya kecocokan kata `api_key` pada nama kunci; tidak ada nilai key di kode.
2. **AI-7** (certificate pinning ke domain Google): ditolak karena domain milik pihak ketiga dan rotasi sertifikatnya tidak dikendalikan, sehingga pinning dapat memutus akses; dicatat di risk register (R-03).

## 7. Lampiran bukti

Folder `screenshots/` (data sensitif sudah disamarkan):

- `sec-001-sebelum.png`, `sec-001-sesudah.png`
- `sec-002-sebelum.png`, `sec-002-sesudah.png`
- `sec-003-sesudah.png`
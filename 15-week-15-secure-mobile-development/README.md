# Laporan Praktikum 15 — Secure Mobile Development

| Keterangan | Data |
| --- | --- |
| Nama | Sileysa Faedatul Nuraini |
| NIM | 244107020231 |
| Mata Kuliah | Pemrograman Mobile |
| Pertemuan | Minggu 15 |

---

# Tujuan

Setelah menyelesaikan codelab ini, mahasiswa mampu:

1. Menjelaskan OWASP Mobile Top 10 (2024) dan memetakan risikonya pada aplikasi Flutter yang telah dibangun;
2. Menyimpan token dan data sensitif menggunakan *secure storage* yang disediakan sistem operasi;
3. Mengelola *secrets* dan konfigurasi tanpa menanamkannya di kode sumber atau riwayat Git;
4. Menerapkan keamanan komunikasi API, *certificate pinning*, dan *hardening* build release;
5. Melakukan *privacy review*, *data minimization*, dan menyusun *risk register*;
6. Menggunakan AI sebagai asisten review dengan verifikasi manual yang terdokumentasi.

Project yang diperiksa adalah salinan project Minggu 14 di folder `15-week-15-secure-mobile-development` pada branch `feature/week-15-security`, dengan fitur catatan offline (SQLite), posts (REST API), asisten AI Chat (Gemini lewat HTTPS), serta Firebase Crashlytics dan Analytics. Stack: Flutter, Dart 3.13.4, Riverpod 3, go\_router, sqflite, Dio. Application ID: `edu.polinema.week7_clean_architecture`. Seluruh pengujian dilakukan pada aplikasi dan perangkat milik sendiri, tanpa kredensial produksi dan tanpa data pribadi asli.

# Praktikum 1 — Threat Model dan Pemetaan OWASP

Aset, ancaman, dan kontrol yang sudah ada disusun pada `docs/threat-model.md`. Ringkasannya:

| Aset | Ancaman | Kontrol yang sudah ada | Risiko awal |
| --- | --- | --- | --- |
| API key layanan AI milik pengguna | Dibaca dari penyimpanan lokal, APK, atau log | `flutter_secure_storage`, dikirim lewat header, tanpa log | Sedang |
| Isi catatan (SQLite) | Dibaca pada perangkat root atau dari backup | Sandbox aplikasi Android | Sedang |
| Sesi login | Login dapat dipalsukan | Validasi di klien saja | Tinggi (jika produksi) |
| Pertanyaan chat ke pihak ketiga | Data pribadi ikut terkirim | System prompt, HTTPS | Rendah |
| Konfigurasi Firebase | Key disalahgunakan bila tidak dibatasi | Bukan rahasia server; dibatasi di Google Cloud | Rendah |
| Keystore penandatangan rilis | Hilang atau bocor | `.gitignore`, backup manual | Sedang |
| Integritas build rilis | Dibongkar atau dimodifikasi | Belum ada | Tinggi |

# Praktikum 2 — Review Awal (Inventaris)

Pencarian kata sensitif pada kode Dart (hasil perlu diverifikasi manual karena banyak *false positive*):

```
findstr /S /I /N "api_key apikey secret password token" lib\*.dart
findstr /S /I /N "SharedPreferences" lib\*.dart
findstr /S /I /N "print( debugPrint( LogInterceptor" lib\*.dart
```

| Pemeriksaan | Hasil | Penilaian |
| --- | --- | --- |
| Kata `api_key` / `token` / `password` | Muncul di `ai_service.dart` (key dibaca dari secure storage), `login.dart` dan repository auth (parameter password), serta `firebase_options.dart` | Tidak ada key AI yang ditanam di kode |
| `SharedPreferences` | Tidak ditemukan | Tidak ada penyimpanan biasa untuk data sensitif |
| `print` / `debugPrint` / `LogInterceptor` | Tidak ditemukan | Tidak ada kebocoran lewat log |

Pembacaan manual berkas konfigurasi:

| Berkas | Temuan |
| --- | --- |
| `AndroidManifest.xml` | Tidak ada `allowBackup` dan `usesCleartextTraffic` (default `allowBackup` aktif) |
| `android/app/build.gradle.kts` | `signingConfig = signingConfigs.getByName("debug")` pada build `release` |
| `auth_repository_impl.dart` | Login tiruan: menunggu 300 ms lalu mengembalikan `AuthSession` untuk email apa pun |
| `ai_service.dart` | API key dibaca/ditulis lewat `FlutterSecureStorage`, dikirim lewat header `x-goog-api-key` |

Kontrol yang sudah baik dan temuan lengkap (SEC-001 sampai SEC-008) ada di `docs/security-review.md`.

# Praktikum 3 — Bukti Kondisi Awal (Sebelum Perbaikan)

Build rilis awal diperiksa pada APK hasil `flutter build apk --release`.

### Tanda tangan APK

`keytool -printcert -jarfile` menghasilkan `Not a signed jar file`. Itu bukan masalah pada aplikasi: APK modern ditandatangani dengan skema v2, sedangkan `keytool` hanya membaca tanda tangan JAR (v1). Verifikasi dilakukan dengan `apksigner`:

```
java -jar "%LOCALAPPDATA%\Android\Sdk\build-tools\37.0.0\lib\apksigner.jar" verify --verbose --print-certs build\app\outputs\flutter-apk\app-release.apk
```

| Hasil | Nilai |
| --- | --- |
| Skema terverifikasi | v2: true |
| Certificate DN | `C=US, O=Android, CN=Android Debug` |
| SHA-1 sertifikat | `ae97cd5b...` |

### Flag paket di perangkat

```
adb install -r build\app\outputs\flutter-apk\app-release.apk
adb shell dumpsys package edu.polinema.week7_clean_architecture | findstr /I "flags="
```

Hasilnya `flags=[ HAS_CODE ALLOW_CLEAR_USER_DATA ALLOW_BACKUP ]`, sehingga `ALLOW_BACKUP` aktif. Flag `ALLOW_CLEARTEXT_TRAFFIC` tidak muncul karena aplikasi dengan target SDK 28 ke atas sudah memblokir cleartext secara default.

# Praktikum 4 — Hardening

Tiga perbaikan dikerjakan pada kode dan konfigurasi.

### Perbaikan 1 — Manifest (SEC-001)

Pada tag `<application>` di `android/app/src/main/AndroidManifest.xml` ditambahkan:

```xml
android:allowBackup="false"
android:usesCleartextTraffic="false"
```

`usesCleartextTraffic="false"` tidak mengubah perilaku (sudah diblokir default) dan ditambahkan agar eksplisit.

### Perbaikan 2 — Penandatanganan rilis dengan keystore sendiri (SEC-002)

Keystore dibuat dengan `keytool` (alias `upload`, RSA 2048, validitas 10000 hari) di `android/app/upload-keystore.jks`. Kredensialnya disimpan di `android/key.properties` (berisi `storePassword`, `keyPassword`, `keyAlias`, `storeFile`; nilai tidak dicantumkan di laporan). Keduanya tidak masuk repository karena sudah di-ignore (`android/.gitignore`). Pada `android/app/build.gradle.kts` ditambahkan pembacaan `key.properties`, `signingConfigs.release`, dan fallback ke debug key bila `key.properties` tidak ada, supaya CI dan kolaborator tanpa keystore tetap dapat build.

```kotlin
val keystoreProperties = Properties()
val keystorePropertiesFile = rootProject.file("key.properties")
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(FileInputStream(keystorePropertiesFile))
}

signingConfigs {
    create("release") {
        if (keystorePropertiesFile.exists()) {
            keyAlias = keystoreProperties["keyAlias"] as String
            keyPassword = keystoreProperties["keyPassword"] as String
            storeFile = file(keystoreProperties["storeFile"] as String)
            storePassword = keystoreProperties["storePassword"] as String
        }
    }
}
```

### Perbaikan 3 — Obfuscation dan minify (SEC-003)

Pada build `release` ditambahkan `isMinifyEnabled = true` dan `isShrinkResources = true`, lalu build memakai obfuscation:

```
flutter build apk --release --obfuscate --split-debug-info=build/symbols
```

# Praktikum 5 — Bukti Sesudah dan Regresi

```
adb uninstall edu.polinema.week7_clean_architecture
adb install build\app\outputs\flutter-apk\app-release.apk
adb shell dumpsys package edu.polinema.week7_clean_architecture | findstr /I "flags="
java -jar "%LOCALAPPDATA%\Android\Sdk\build-tools\37.0.0\lib\apksigner.jar" verify --verbose --print-certs build\app\outputs\flutter-apk\app-release.apk
dir build\symbols
```

Aplikasi lama dihapus lebih dulu karena tanda tangannya berubah.

| Temuan | Sebelum | Sesudah |
| --- | --- | --- |
| SEC-001 (`allowBackup`) | `flags=[ HAS_CODE ALLOW_CLEAR_USER_DATA ALLOW_BACKUP ]` | `flags=[ HAS_CODE ALLOW_CLEAR_USER_DATA ]` |
| SEC-002 (signing) | `CN=Android Debug`, SHA-1 `ae97cd5b...` | `CN=sileysa ...`, SHA-1 `408d408c...` |
| SEC-003 (obfuscation) | Tanpa obfuscation | `build\symbols` berisi `app.android-arm.symbols`, `app.android-arm64.symbols`, `app.android-x64.symbols` |

Regresi:

| Pemeriksaan | Hasil |
| --- | --- |
| `flutter analyze` | No issues found |
| `flutter test` | 73 test lulus |
| Uji manual build rilis di HP | Login, tambah dan lihat catatan, serta AI Chat berjalan tanpa error |

Pemeriksaan Git sebelum commit:

```
git check-ignore -v android\key.properties android\app\upload-keystore.jks
git add -n . | findstr /I "key.properties .jks google-services firebase_options"
```

`key.properties` dan `upload-keystore.jks` ter-ignore dan tidak ikut di-add. `google-services.json` dan `firebase_options.dart` ikut di-add; keduanya konfigurasi klien Firebase (bukan rahasia server) dan sudah terkirim dalam APK.

# Praktikum 6 — Review Dibantu AI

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

# Praktikum 7 — Kendala yang Ditemui

| Gejala | Penyebab | Perbaikan |
| --- | --- | --- |
| `mkdir docs` menampilkan "already exists" | Folder `docs` ikut tersalin dari project minggu 14 | Dibiarkan; empat berkas dokumentasi minggu 15 dibuat di dalamnya |
| `keytool -printcert -jarfile` menghasilkan `Not a signed jar file` | APK ditandatangani dengan skema v2, `keytool` hanya membaca tanda tangan JAR (v1) | Memakai `apksigner verify --print-certs` |
| `apksigner.bat` menolak jalan: `JAVA_HOME is set to an invalid directory` | `JAVA_HOME` menunjuk ke folder JDK sisa ekstensi VS Code yang sudah tidak ada | Menjalankan `java -jar ...\lib\apksigner.jar` langsung, tanpa mengubah pengaturan permanen |
| Perintah memakai `<VERSI>` gagal | Placeholder tidak diganti nama folder build-tools sebenarnya | Mengganti dengan `37.0.0` |
| `adb` tidak dikenali | Folder `platform-tools` belum ada di PATH | `set PATH=%PATH%;%LOCALAPPDATA%\Android\Sdk\platform-tools` (hanya untuk jendela CMD tersebut) |
| `adb devices` menampilkan `unauthorized` | HP belum menyetujui otorisasi USB debugging | Menyetujui dialog "Allow USB debugging" di layar HP |
| Perintah `apksigner` dan `dir` tidak berjalan | Dua perintah tertempel dalam satu blok bersama perintah `adb` | Menjalankan perintah satu per satu |
| `git ls-files` kosong dan `git status` menampilkan `./` sebagai untracked | Seluruh folder hasil salinan belum pernah di-add, sehingga `ls-files` tidak memberi informasi | Memakai `git check-ignore -v` dan simulasi `git add -n .` |
| Peringatan `JAVA_TOOL_OPTIONS`, `restricted method`, dan font `CupertinoIcons` saat build | Peringatan tooling Gradle/Java dan referensi ikon, bukan kesalahan aplikasi | Diabaikan |

# Hasil Pemeriksaan Akhir

Tangkapan layar (berkas disimpan di folder `screenshots/` di samping laporan ini):

| Bukti | Berkas |
| --- | --- |
| Analyze dan test lulus | ![analyze-test](screenshots/01-analyze-test.png) |
| SEC-001 sebelum | ![sec-001-sebelum](screenshots/sec-001-sebelum.png) |
| SEC-001 sesudah | ![sec-001-sesudah](screenshots/sec-001-sesudah.png) |
| SEC-002 sebelum | ![sec-002-sebelum](screenshots/sec-002-sebelum.png) |
| SEC-002 sesudah | ![sec-002-sesudah](screenshots/sec-002-sesudah.png) |
| SEC-003 sesudah (`build\symbols`) | ![sec-003-sesudah](screenshots/sec-003-sesudah.png) |

```
flutter analyze            -> No issues found!
flutter test               -> +73: All tests passed!
flutter build apk          -> app-release.apk (obfuscate + split-debug-info)
apksigner (sebelum)        -> CN=Android Debug
apksigner (sesudah)        -> CN=sileysa
dumpsys flags (sebelum)    -> ALLOW_BACKUP
dumpsys flags (sesudah)    -> tanpa ALLOW_BACKUP
build\symbols              -> 3 berkas .symbols
```

# Dokumentasi Tugas

Berkas yang dihasilkan pada folder `15-week-15-secure-mobile-development/`:

| Berkas | Isi |
| --- | --- |
| `README.md` | Tujuan, ruang lingkup, ringkasan hasil, cara verifikasi, refleksi |
| `docs/threat-model.md` | Aset, ancaman, kontrol, dan tingkat risiko awal |
| `docs/security-review.md` | Temuan SEC-001 sampai SEC-008 dengan bukti, dampak, mitigasi, status |
| `docs/risk-register.md` | Risiko sisa dan keputusan menerima risiko |
| `screenshots/` | Bukti sebelum/sesudah (data sensitif sudah disamarkan) |

### Ringkasan temuan

| ID | Temuan | Status |
| --- | --- | --- |
| SEC-001 | `allowBackup` aktif | Diperbaiki |
| SEC-002 | Rilis ditandatangani debug key | Diperbaiki |
| SEC-003 | Rilis tanpa obfuscation dan minify | Diperbaiki |
| SEC-004 | Login tiruan tanpa server | Diterima (risk register) |
| SEC-005 | SQLite tidak terenkripsi | Dikurangi, sisanya diterima |
| SEC-006 | Pertanyaan chat dikirim ke pihak ketiga | Diterima, didokumentasikan |
| SEC-007 | 25 dependensi punya versi lebih baru | Ditinjau, dipertahankan |
| SEC-008 | Tidak ada cara menghapus API key AI dari aplikasi (temuan review AI) | Terbuka, perbaikan direncanakan |

### Risiko yang masih perlu ditangani

| Risiko | Penanganan yang direncanakan |
| --- | --- |
| Login tiruan tanpa autentikasi server | Backend autentikasi, access token berumur pendek, refresh token di secure storage, otorisasi di server |
| Database SQLite tidak terenkripsi | Evaluasi enkripsi database bila catatan berisi data sensitif |
| Tanpa certificate pinning | Tidak dipasang karena domain milik pihak ketiga (Google); dipertimbangkan bila ada backend sendiri |
| Keystore rilis hilang atau bocor | Cadangkan keystore dan password di luar repository; jangan dibagikan |
| `google-services.json` dan `firebase_options.dart` ada di repository | Konfigurasi klien, bukan rahasia server; batasi API key pada paket dan SHA-1 di Google Cloud Console |
| Dependensi usang | Tinjau `flutter pub outdated` berkala dan sebelum rilis berikutnya |
| Minify dapat menimbulkan regresi pada jalur yang belum diuji | Uji manual dan 73 test lulus; bila ada crash, nonaktifkan `isMinifyEnabled` dan catat |
| API key AI tidak dapat dihapus dari aplikasi (SEC-009) | Tambah `clearApiKey()` pada `AiService` yang hanya menghapus kunci `ai_api_key`, sediakan tombol hapus key, dan uji dengan penyimpanan tiruan |

# Refleksi

### 1. Risiko keamanan apa yang paling berdampak pada aplikasi Anda dan mengapa?

Build rilis yang ditandatangani debug key dan login tiruan tanpa server. Debug key dikenal luas sehingga rilis dapat dipalsukan, sedangkan login tiruan berarti tidak ada autentikasi nyata sama sekali. Yang pertama dapat diperbaiki di sisi klien, yang kedua membutuhkan backend.

### 2. Kontrol mana yang gagal atau belum ada, dan bagaimana Anda memprioritaskan perbaikannya?

Kontrol yang belum ada adalah penandatanganan rilis yang benar, pembatasan backup, obfuscation, autentikasi server, dan enkripsi database. Prioritas ditentukan dari kombinasi kemungkinan dan dampak: tiga yang pertama diperbaiki sekarang karena murah dan berdampak tinggi, sedangkan autentikasi server dan enkripsi database dicatat di risk register karena membutuhkan perubahan arsitektur.

### 3. Bagian mana dari hasil AI yang Anda tolak setelah verifikasi, dan apa alasannya?

Saya menolak dua hal. Pertama, dugaan bahwa API key tertanam di kode: AI mencocokkan kata `api_key` pada `_keyName = 'ai_api_key'`, padahal itu hanya nama kunci penyimpanan dan nilai key dibaca dari secure storage. Kedua, saran *certificate pinning* ke domain Google: secara teknis valid, tetapi domain itu bukan milik saya dan rotasi sertifikatnya di luar kendali, sehingga pinning dapat memutus akses semua pengguna. Saran backend perantara tidak ditolak, tetapi ditunda karena desain saat ini key dimasukkan sendiri oleh pengguna dan belum ada backend. Dua temuan lain (batas panjang input dan cara menampilkan balasan) belum bisa saya putuskan karena bergantung pada berkas yang tidak ikut direview.

### 4. Risiko sisa apa yang Anda terima, dan dengan justifikasi apa?

Login tiruan, SQLite tanpa enkripsi, dan tidak adanya certificate pinning. Alasannya: aplikasi masih untuk keperluan praktikum, belum ada backend sendiri, tidak menyimpan data sensitif nyata, dan domain yang dipanggil milik pihak ketiga yang rotasi sertifikatnya tidak dikendalikan. Ketiganya ditinjau ulang sebelum rilis nyata.

---
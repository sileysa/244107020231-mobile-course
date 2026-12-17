# Threat Model: Aplikasi Notes (Clean Architecture) + AI Chat

Jobsheet 15, Secure Mobile Development
Aplikasi: `edu.polinema.week7_clean_architecture` (Flutter, Android)
Tanggal: 17 Desember 2026

## 1. Ruang lingkup

Aplikasi catatan dengan arsitektur bersih (Minggu 7) yang ditambah fitur AI Chat (Minggu 10, layanan Gemini lewat HTTPS) serta Firebase Crashlytics dan Analytics (Minggu 14). Data catatan disimpan lokal di SQLite (`sqflite`). API key layanan AI dimasukkan sendiri oleh pengguna dan disimpan di `flutter_secure_storage`. Login pada versi ini masih tiruan (tanpa server).

## 2. Asumsi ancaman

- Perangkat dapat hilang, di-root, atau dibackup tanpa perlindungan.
- Penyerang dapat membongkar APK untuk membaca kode dan konfigurasi.
- Jaringan publik dapat disadap.
- Klien tidak dipercaya: keputusan otorisasi seharusnya di server (belum ada server pada versi ini).

## 3. Aset, ancaman, dan kontrol

| No | Aset | Ancaman | Kontrol yang sudah ada | Risiko awal |
|----|------|---------|------------------------|-------------|
| A1 | API key layanan AI milik pengguna | Dibaca dari penyimpanan lokal, dari APK, atau dari log | Disimpan di `flutter_secure_storage` (`ai_service.dart`); dikirim lewat header `x-goog-api-key`, bukan URL; tidak ada `print`/`debugPrint`/`LogInterceptor` di `lib/` | Sedang |
| A2 | Isi catatan pengguna (SQLite) | Dibaca dari perangkat root atau dari backup perangkat | Sandbox aplikasi Android. Sebelum perbaikan: `allowBackup` aktif (default) | Sedang |
| A3 | Sesi login (`AuthSession`) | Login dapat dipalsukan karena tidak ada verifikasi server | Validasi format email dan panjang password di klien saja | Tinggi (jika dipakai produksi) |
| A4 | Pertanyaan chat yang dikirim ke layanan AI pihak ketiga | Data pribadi pengguna ikut terkirim ke pihak ketiga | System prompt melarang meminta data pribadi; komunikasi lewat HTTPS | Rendah |
| A5 | Konfigurasi Firebase (API key di `firebase_options.dart`) | Disalahgunakan jika key tidak dibatasi di Google Cloud | Key Firebase bukan rahasia seperti password; pembatasan di Google Cloud Console (lihat SEC-006) | Rendah |
| A6 | Keystore penandatangan rilis | Hilang atau bocor, sehingga rilis bisa dipalsukan atau tidak bisa diupdate | `*.jks` dan `android/key.properties` masuk `.gitignore`; backup manual | Sedang |
| A7 | Integritas build rilis | Dibongkar atau dimodifikasi | Sebelum perbaikan: ditandatangani debug key, tanpa obfuscation | Tinggi |

## 4. Jalur serangan yang dipertimbangkan

1. **Storage:** pembacaan SQLite dan secure storage pada perangkat root, atau lewat backup perangkat.
2. **Jaringan:** penyadapan lalu lintas ke API AI dan Firebase (dimitigasi HTTPS, cleartext diblokir).
3. **Build:** APK dibongkar, atau dibuat ulang dengan debug key yang dikenal luas.
4. **Log:** kebocoran token atau data pribadi lewat log (tidak ditemukan penggunaan log di `lib/`).
5. **Rantai pasok:** dependensi yang usang (25 paket punya versi lebih baru).

## 5. Prioritas

Prioritas penanganan berdasarkan kombinasi kemungkinan dan dampak:

1. **Tinggi:** A7 (signing debug dan tanpa obfuscation) dan A3 (login tiruan).
2. **Sedang:** A1, A2, A6.
3. **Rendah:** A4, A5.

A7 diperbaiki (SEC-002, SEC-003). A2 dikurangi (SEC-001). A3 tidak dapat diperbaiki tanpa backend, sehingga dicatat sebagai risiko yang diterima pada `risk-register.md`.
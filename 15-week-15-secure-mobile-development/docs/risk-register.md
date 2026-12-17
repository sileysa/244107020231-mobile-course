# Risk Register: Aplikasi Notes (Clean Architecture) + AI Chat

Jobsheet 15, Secure Mobile Development
Terakhir diperbarui: 17 Desember 2026

Skala: Kemungkinan dan Dampak = Rendah / Sedang / Tinggi.

## 1. Risiko sisa

| ID | Risiko | Terkait | Kemungkinan | Dampak | Level | Keputusan | Mitigasi / rencana | Peninjauan |
|----|--------|---------|-------------|--------|-------|-----------|--------------------|------------|
| R-01 | Login tiruan: siapa pun dapat masuk karena tidak ada autentikasi server | SEC-004 | Tinggi | Tinggi | Tinggi | **Diterima** (aplikasi praktikum, belum ada backend) | Backend autentikasi, access token berumur pendek, refresh token di secure storage, otorisasi di server sebelum rilis nyata | Sebelum rilis produksi |
| R-02 | Database catatan (SQLite) tidak terenkripsi; terbaca pada perangkat root | SEC-005 | Sedang | Sedang | Sedang | **Diterima sebagian** | Jalur backup sudah ditutup (`allowBackup=false`); evaluasi enkripsi database (SQLCipher) bila catatan berisi data sensitif | Saat fitur catatan diperluas |
| R-03 | Tanpa certificate pinning pada komunikasi ke API AI dan Firebase | M5 | Rendah | Sedang | Rendah | **Diterima** | HTTPS aktif, cleartext diblokir. Pinning sengaja tidak dipasang karena domain milik pihak ketiga (Google) yang tidak dikendalikan dan rotasi sertifikatnya di luar kendali tim | Bila ada backend milik sendiri |
| R-04 | Keystore rilis hilang atau bocor | A6 | Rendah | Tinggi | Sedang | **Dimitigasi** | Keystore dan password dicadangkan di luar repositori; file di-ignore Git; tidak dibagikan | Setiap rilis |
| R-05 | API key AI milik pengguna dapat dibaca pada perangkat yang sudah dikompromikan (secure storage melindungi saat tersimpan, bukan saat dipakai di memori) | SEC (A1) | Rendah | Sedang | Rendah | **Diterima** | Key dimasukkan pengguna sendiri, tidak tertanam di APK, tidak masuk log; anjurkan pembatasan kuota di sisi penyedia | Bila ada backend perantara |
| R-06 | Pertanyaan chat dapat memuat data pribadi yang diproses pihak ketiga | SEC-007 | Sedang | Rendah | Rendah | **Diterima** | System prompt melarang meminta data pribadi; rencana pemberitahuan privasi di layar chat | Rilis berikutnya |
| R-07 | Dependensi usang membawa kerentanan yang belum diketahui | SEC-008 | Rendah | Sedang | Rendah | **Diterima sementara** | Tinjau `flutter pub outdated` berkala; perbarui sebelum rilis berikutnya dengan menjalankan test | Bulanan / tiap rilis |
| R-08 | Minify/obfuscation menimbulkan regresi pada jalur yang belum diuji | SEC-003 | Rendah | Sedang | Rendah | **Dimitigasi** | Uji manual di HP (login, catatan, AI Chat) lulus; 73 test lulus; bila ada crash, nonaktifkan `isMinifyEnabled` dan catat | Tiap rilis |

## 2. Risiko yang sudah ditutup

| ID | Risiko | Penutupan |
|----|--------|-----------|
| SEC-001 | `allowBackup` aktif | `allowBackup="false"` dan `usesCleartextTraffic="false"` |
| SEC-002 | Rilis ditandatangani debug key | Keystore sendiri dan `signingConfigs.release` |
| SEC-003 | Rilis tanpa obfuscation | `--obfuscate --split-debug-info` dan minify |

## 3. Catatan

- Risiko yang diterima bersifat sadar dan terdokumentasi, dengan alasan: aplikasi masih untuk keperluan praktikum, belum ada backend, dan tidak menyimpan data sensitif nyata.
- Risk register ditinjau ulang setiap rilis atau saat ada perubahan fitur yang menyentuh data pengguna.
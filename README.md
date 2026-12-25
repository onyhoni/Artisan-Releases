# Artisan Desktop

[Unduh versi terbaru](https://github.com/onyhoni/Artisan-Releases/releases/latest) · [Semua versi](https://github.com/onyhoni/Artisan-Releases/releases)

Pilih file di bagian **Assets** sesuai sistem operasi.

| Sistem | Paket | Cara memasang |
| --- | --- | --- |
| Windows x64 | `Artisan-…-Windows-x64-setup.exe` | Jalankan installer lalu buka Artisan dari menu Start. Memerlukan WebView2. |
| Windows portabel | `Artisan-…-Windows-x64.zip` | Ekstrak seluruh ZIP lalu jalankan `Artisan.exe`. Paket juga berisi CLI. |
| macOS Apple Silicon dan Intel | `Artisan-…-macOS-Universal.dmg` | Buka DMG dan seret Artisan ke Applications. |

File `.sha256` berisi checksum untuk memeriksa unduhan. Arsip “Source code” otomatis dari GitHub hanya berisi dokumentasi dan konfigurasi distribusi.

## Pembaruan dari aplikasi

Pengguna v0.2.0 perlu memasang versi baru sekali secara manual. Mulai v0.2.1, Artisan memeriksa versi saat dibuka dan setiap enam jam. Klik **Cek pembaruan** di bagian bawah lalu **Unduh dan pasang**. Simpan perubahan dan tunggu proses PRO selesai. Artisan memeriksa tanda tangan paket sebelum pemasangan. File `latest.json` dan `.app.tar.gz` digunakan oleh updater.

Di Windows, pembaruan dari versi portabel memasang aplikasi ke menu Start. Salinan ZIP dan CLI tidak berubah. Buka Artisan dari Start dan simpan ulang jadwal agar menggunakan lokasi baru. Untuk tetap portabel, unduh dan ekstrak ZIP baru secara manual.

Windows belum memakai sertifikat Authenticode. Paket macOS memakai tanda tangan ad hoc dan belum dinotarisasi Apple. Sistem operasi dapat memblokir aplikasi. Jadwal otomatis tersedia di Windows. Di macOS, gunakan ChromeDriver yang sesuai dan login manual untuk APEX.

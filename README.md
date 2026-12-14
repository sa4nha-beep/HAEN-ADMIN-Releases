# HAEN ADMIN (aplikasi desktop)

Aplikasi desktop HAEN ADMIN untuk Windows: jendela yang membuka agen admin profesional HAEN GROUP di `admin.haen.co.id`. Akses tetap lewat login Cloudflare Access milik HAEN GROUP; aplikasi ini tidak menyimpan data bisnis di PC.

Repo ini hanya berisi installer rilis. Kodenya ada di repo privat.

## Unduh
Ambil `HAEN-ADMIN_<versi>_x64-setup.exe` dari [rilis terbaru](../../releases/latest) lalu jalankan.

Windows SmartScreen mungkin memberi peringatan karena aplikasi belum bertanda tangan penerbit. Pilih **Info selengkapnya → Tetap jalankan**.

## Cek keaslian (opsional)
```powershell
Get-FileHash .\HAEN-ADMIN_<versi>_x64-setup.exe -Algorithm SHA256
```
Bandingkan dengan `SHA256SUMS.txt` di rilis yang sama.

## Pembaruan
Aplikasi memeriksa versi baru otomatis dan hanya bertanya; pembaruan dipasang bila Anda setuju. Bisa juga lewat ikon baki → **Periksa pembaruan**.

## Privasi
Aplikasi hanya membuka `admin.haen.co.id` dan memeriksa pembaruan di GitHub. Tidak ada telemetri.

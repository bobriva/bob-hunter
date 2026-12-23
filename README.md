# bobhunter

Recon subdomain dan scan Nuclei otomatis untuk bug bounty, dalam satu perintah.

```
assetfinder + subfinder + chaos + crt.sh  →  httpx  →  nuclei  →  CSV + Telegram
```

## Pasang

Butuh Linux atau macOS dengan Python 3.8+ dan git. Sisanya dipasang otomatis.

```bash
git clone https://github.com/bobriva/tools-umkm.git bobhunter && ./bobhunter/bobhunter
```

Cukup sekali. Setelah itu panggil dari folder mana pun:

```bash
bobhunter
```

Saat pertama dijalankan, bobhunter akan:

1. mendaftarkan perintah `bobhunter` (di `~/.local/bin` atau `/usr/local/bin`);
2. meminta token dan API key, lalu memeriksanya;
3. memasang tools yang belum ada, termasuk Go bila perlu, tanpa sudo;
4. meminta domain target dan mulai scan.

Berikutnya langkah yang sudah beres dilewati. Pemasangan pertama memakan beberapa menit dan
butuh sekitar 5 GB ruang kosong sementara. Jangan hapus folder hasil clone, karena perintah
`bobhunter` menunjuk ke sana.

## Panduan pakai

Lihat semua perintah kapan saja:

```bash
bobhunter -h
```

```text
usage: bobhunter [opsi]

Recon subdomain + scan Nuclei otomatis untuk bug bounty.

opsi:
  -h, --help                   tampilkan bantuan ini
  -d, --domain DOMAIN          domain target, pisahkan dengan koma (kosong =
                               ditanya)
  -rl, --rate-limit, --rate N  request Nuclei per detik (default 10)
  -c, --concurrency N          template Nuclei bersamaan (default 5)
  -o, --output DIR             folder hasil (default ./bobhunter-results)
  --no-cloud                   jangan unggah temuan ke dashboard
                               ProjectDiscovery
  --setup                      isi ulang token & API key
  --version                    tampilkan versi

contoh:
  bobhunter                               mulai, domain akan ditanya
  bobhunter -d contoh.com                 scan satu domain
  bobhunter -d contoh.com,contoh.id       scan beberapa domain
  bobhunter -d contoh.com --rate-limit=20 ubah rate limit Nuclei
  bobhunter --setup                       ganti token & API key

Scan hanya target yang masuk scope program atau yang Anda punya izinnya.
```

Bentuk `--rate limit=20` juga diterima.

`Ctrl+C` saat Nuclei berjalan menghentikan scan, dan temuan yang sudah ada tetap disimpan.

## Token dan API key

Semuanya **opsional**. Ditanyakan sekali saat pertama dijalankan; tekan Enter untuk melewati.
Yang dilewati tidak ditanyakan lagi dan bisa diisi kapan saja dengan `bobhunter --setup`.

| | Dengan API key ProjectDiscovery | Tanpa API key |
|---|---|---|
| Scan Nuclei | Jalan penuh | Jalan penuh |
| Hasil di komputer (`nuclei.csv`) | Ya | Ya |
| Unggah ke dashboard | Ya, tautannya muncul di ringkasan | Tidak |
| Sumber subdomain chaos | Dipakai | Dilewati |

### API key ProjectDiscovery

Dipakai untuk mengunggah temuan Nuclei ke dashboard dan untuk sumber subdomain chaos.

1. Daftar atau login di <https://cloud.projectdiscovery.io/>.
2. Klik foto profil Anda, lalu buka menu **API Key**.
3. Salin API key.
4. Jalankan `bobhunter` dan tempel saat diminta. Untuk menggantinya, pakai `bobhunter --setup`.

Setelah scan selesai, tautan dashboard muncul di ringkasan dan di pesan Telegram. Kalau tidak
ada temuan, tidak ada yang diunggah. Pakai `--no-cloud` untuk scan yang tidak ingin diunggah.

### Telegram

1. Chat **@BotFather**, kirim `/newbot`, ikuti langkahnya, lalu salin token.
2. Buka bot baru Anda dan kirim `/start`.
3. Chat **@userinfobot** untuk melihat chat ID Anda.

### Penyimpanan

| Nama | Untuk | Didapat dari |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Kirim hasil ke Telegram | @BotFather |
| `TELEGRAM_CHAT_ID` | Tujuan pesan | @userinfobot |
| `PDCP_API_KEY` | Unggah ke dashboard dan chaos | cloud.projectdiscovery.io |

Disimpan di `~/.config/bobhunter/config.json` yang hanya bisa dibaca akun Anda, di luar repo.
Environment variable dengan nama yang sama lebih diutamakan.

## Hasil

Setiap scan punya folder sendiri, `bobhunter-results/<waktu>_<domain>/`:

| File | Isi |
|---|---|
| `<domain>.txt` | Subdomain per domain |
| `all_domains.txt` | Gabungan semua subdomain |
| `httpx.txt` | URL yang hidup |
| `nuclei.csv` | Temuan critical, high, dan medium |
| `nuclei.log` | Log Nuclei |

## Perbarui dan masalah umum

Perbarui bobhunter dari folder hasil clone:

```bash
git pull
```

| Masalah | Solusi |
|---|---|
| `bobhunter: command not found` | Buka terminal baru, atau jalankan lagi `./bobhunter/bobhunter` |
| Token salah atau ingin diganti | `bobhunter --setup` |
| Pemasangan tools gagal | Cek internet dan ruang disk, lalu jalankan ulang; yang sudah terpasang dilewati |
| Nuclei error | Lihat `nuclei.log` di folder hasil |
| Ingin memasang ulang semua tools | Hapus `~/.local/share/bobhunter`, lalu jalankan `bobhunter` |

## Peringatan

Scan hanya target yang masuk scope program atau yang Anda punya izin tertulisnya. Sesuaikan
`--rate-limit` dengan aturan program. Batas ini hanya berlaku untuk Nuclei, bukan httpx.

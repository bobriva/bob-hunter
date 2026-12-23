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

## Pakai

```bash
bobhunter -d contoh.com,contoh.id --rate-limit=20
```

| Opsi | Fungsi | Default |
|---|---|---|
| `-d`, `--domain` | Domain target, pisahkan dengan koma | ditanya |
| `-rl`, `--rate-limit` | Request Nuclei per detik (`--rate limit=20` juga bisa) | 10 |
| `-c`, `--concurrency` | Template Nuclei yang jalan bersamaan | 5 |
| `-o`, `--output` | Folder hasil | `./bobhunter-results` |
| `--no-cloud` | Jangan unggah temuan ke dashboard ProjectDiscovery | mengunggah jika ada API key |
| `--setup` | Isi ulang token dan API key | |

`Ctrl+C` saat Nuclei berjalan menghentikan scan, dan temuan yang sudah ada tetap disimpan.

## Token dan API key

Semuanya opsional, tekan Enter untuk melewati.

| Nama | Untuk | Didapat dari |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Kirim hasil ke Telegram | @BotFather |
| `TELEGRAM_CHAT_ID` | Tujuan pesan | @userinfobot |
| `PDCP_API_KEY` | chaos dan dashboard Nuclei | cloud.projectdiscovery.io |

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

## Peringatan

Scan hanya target yang masuk scope program atau yang Anda punya izin tertulisnya. Sesuaikan
`--rate-limit` dengan aturan program. Batas ini hanya berlaku untuk Nuclei, bukan httpx.

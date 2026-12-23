# bob-hunter

Recon subdomain dan scan Nuclei otomatis untuk bug bounty, dalam satu perintah.

![Layar awal bob-hunter](docs/tampilan-awal.webp)

```
assetfinder + subfinder + chaos + crt.sh  →  httpx  →  nuclei  →  laporan + Telegram + dashboard
```

## Pasang

Butuh Linux atau macOS dengan Python 3.8+ dan git. Sisanya dipasang otomatis.

```bash
git clone https://github.com/bobriva/bob-hunter.git && ./bob-hunter/bob-hunter
```

Cukup sekali. Setelah itu panggil dari folder mana pun:

```bash
bob-hunter
```

Saat pertama dijalankan, bob-hunter akan:

1. mendaftarkan perintah `bob-hunter` (di `~/.local/bin` atau `/usr/local/bin`);
2. meminta token dan API key, lalu memeriksanya;
3. memeriksa Go: versi yang ada tetap dipakai selama masih layak (1.21 ke atas), kalau tidak ada
   atau terlalu lama dipasang sendiri, tanpa sudo dan tanpa mengubah Go milik sistem;
4. memeriksa tiap tools benar-benar bisa dijalankan, lalu memasang yang belum ada atau tidak cocok;
5. meminta domain target dan mulai scan.

Berikutnya langkah yang sudah beres dilewati. Pemasangan pertama memakan beberapa menit dan
butuh sekitar 5 GB ruang kosong sementara. Jangan hapus folder hasil clone, karena perintah
`bob-hunter` menunjuk ke sana.

## Panduan pakai

Lihat semua perintah kapan saja:

```bash
bob-hunter -h
```

```text
usage: bob-hunter [opsi]

Recon subdomain + scan Nuclei otomatis untuk bug bounty.

opsi:
  -h, --help                   tampilkan bantuan ini
  -d, --domain DOMAIN          domain target, pisahkan dengan koma (kosong =
                               ditanya)
  -rl, --rate-limit, --rate N  request per detik untuk httpx dan Nuclei
                               (sekarang 10)
  -e, --exclude HOST           host di luar scope beserta subdomainnya,
                               pisahkan dengan koma
  -c, --concurrency N          template Nuclei bersamaan (sekarang 5)
  -o, --output DIR             tempat folder hasil dibuat (default folder saat
                               ini)
  -v, --verbose                tampilan lengkap: lokasi tools, hasil per
                               sumber, pengaturan
  --nuclei                     atur kecepatan scan Nuclei lewat menu,
                               tersimpan untuk seterusnya
  --history                    riwayat scan: lihat temuan atau lanjutkan yang
                               terhenti
  --resume                     lanjutkan scan terakhir yang belum selesai
  --no-cloud                   jangan unggah temuan ke dashboard
                               ProjectDiscovery
  --tools                      cek semua tools sudah siap atau belum, dan cara
                               manualnya
  --update                     perbarui bob-hunter ke versi terbaru
  --setup                      isi ulang token & API key
  --uninstall                  hapus semua tools, konfigurasi, dan token yang
                               dibuat bob-hunter
  --version                    tampilkan versi

contoh:
  bob-hunter                                mulai, domain akan ditanya
  bob-hunter -d contoh.com                  scan satu domain
  bob-hunter -d contoh.com,contoh.id        scan beberapa domain
  bob-hunter -d contoh.com --rate-limit=20  ubah rate limit sekali ini
  bob-hunter --history                      riwayat scan, lihat atau lanjutkan
  bob-hunter --resume                       lanjutkan scan yang terhenti
  bob-hunter --nuclei                       menu pengaturan Nuclei
  bob-hunter -d contoh.com --exclude 'admin.contoh.com,*.dev.contoh.com'
  bob-hunter -v                             tampilkan rincian prosesnya
  bob-hunter --tools                        cek tools dan cara pasang manual
  bob-hunter --update                       perbarui ke versi terbaru
  bob-hunter --setup                        ganti token & API key
  bob-hunter --uninstall                    hapus bersih dari komputer ini

Scan hanya target yang masuk scope program atau yang Anda punya izinnya.
```

Bentuk `--rate limit=20` juga diterima. Tampilan bawaannya ringkas; pakai `-v` untuk melihat
lokasi tools, jumlah subdomain per sumber, dan pengaturan Nuclei.

### Atur kecepatan Nuclei

```bash
bob-hunter --nuclei
```

Pilih dengan panah atas/bawah, tekan Enter, lalu ketik angkanya. Langsung tersimpan dan dipakai
di scan berikutnya. `--rate-limit` dan `-c` tetap bisa dipakai untuk mengubah satu scan saja.

| Pengaturan | Bawaan bob-hunter | Bawaan Nuclei | Saran aman | Arti |
|---|---|---|---|---|
| Rate limit | 10 | 150 | 1 - 30 | Request per detik, juga untuk httpx |
| Concurrency | 5 | 25 | 1 - 10 | Template yang jalan bersamaan |
| Bulk size | 25 | 25 | 1 - 25 | Host yang diperiksa bersamaan per template |
| Timeout | 10 | 10 | 5 - 30 | Detik menunggu jawaban |
| Retries | 1 | 1 | 0 - 2 | Berapa kali request gagal diulang |

Saran aman hanya patokan umum. Kalau program menetapkan batas sendiri, ikuti batas program itu.

### Host di luar scope

```bash
bob-hunter -d contoh.com --exclude 'admin.contoh.com,*.dev.contoh.com'
```

| Tulis | Yang tidak dipindai |
|---|---|
| `admin.contoh.com` | Host itu dan semua subdomain di bawahnya |
| `*.dev.contoh.com` | Hanya subdomain di bawahnya |
| `contoh.com` (domain target) | Hanya `contoh.com`, subdomainnya tetap dipindai |

Host yang dikecualikan tidak dikirim ke httpx maupun Nuclei, dan dicatat di laporan `.txt`.
Kalau ejaannya tidak cocok dengan host mana pun, bob-hunter memberi peringatan.

### Hentikan dan lanjutkan scan

Tekan `Ctrl+C` kapan saja. Lanjutkan scan terakhir yang belum selesai:

```bash
bob-hunter --resume
```

Lihat semua scan, buka temuannya, atau pilih yang mau dilanjutkan:

```bash
bob-hunter --history
```

Terminal tertutup atau komputer mati juga bisa dilanjutkan. Kemajuan dicatat per kelompok
template, jadi beberapa menit terakhir diulang supaya tidak ada pemeriksaan yang terlewat; temuan
tidak akan dobel. Jangan pindahkan folder `hasil-*` kalau scan-nya masih mau dilanjutkan.

## Token dan API key

Semuanya **opsional**. Ditanyakan sekali saat pertama dijalankan; tekan Enter untuk melewati.
Yang dilewati tidak ditanyakan lagi dan bisa diisi kapan saja dengan `bob-hunter --setup`.

| | Dengan API key ProjectDiscovery | Tanpa API key |
|---|---|---|
| Scan Nuclei | Jalan penuh | Jalan penuh |
| Hasil di komputer (`laporan-<domain>.csv`) | Ya | Ya |
| Unggah ke dashboard | Ya, tautannya muncul di ringkasan | Tidak |
| Sumber subdomain chaos | Dipakai | Dilewati |

### API key ProjectDiscovery

Dipakai untuk mengunggah temuan Nuclei ke dashboard dan untuk sumber subdomain chaos.

1. Daftar atau login di <https://cloud.projectdiscovery.io/>.
2. Klik foto profil Anda, lalu buka menu **API Key**.
3. Salin API key.
4. Jalankan `bob-hunter` dan tempel saat diminta. Untuk menggantinya, pakai `bob-hunter --setup`.

Temuan diunggah setelah scan selesai atau dihentikan, lalu tautan dashboard muncul di ringkasan
dan di pesan Telegram. Kalau tidak ada temuan, tidak ada yang diunggah. Pakai `--no-cloud` untuk
scan yang tidak ingin diunggah.

### Telegram

1. Chat **@BotFather**, kirim `/newbot`, ikuti langkahnya, lalu salin token.
2. Buka bot baru Anda dan kirim `/start`.
3. Chat **@userinfobot** untuk melihat chat ID Anda.

Token dan API key terlihat saat ditempel, lalu disamarkan setelah Enter. Jangan bagikan ke siapa
pun: pemegang bot token bisa mengirim pesan sebagai bot Anda dan meneruskan laporan yang pernah
dikirimnya. Kalau bocor, ganti lewat `/revoke` di @BotFather.

### Penyimpanan

| Nama | Untuk | Didapat dari |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Kirim hasil ke Telegram | @BotFather |
| `TELEGRAM_CHAT_ID` | Tujuan pesan | @userinfobot |
| `PDCP_API_KEY` | Unggah ke dashboard dan chaos | cloud.projectdiscovery.io |

Disimpan di `~/.config/bob-hunter/config.json` yang hanya bisa dibaca akun Anda, di luar repo.
Environment variable dengan nama yang sama lebih diutamakan.

## Hasil

Hasil disimpan di folder tempat Anda menjalankan perintah, dengan nama domain pertama. Misalnya
target `test.com,contoh.id` menjadi `hasil-test/`. Scan ulang masuk ke `hasil-test-2/`
dengan nama file `laporan-test-2`, jadi hasil lama tidak tertimpa.

| Isi | Keterangan |
|---|---|
| `laporan-test.txt` | Laporan lengkap: ringkasan, rincian temuan, URL hidup, subdomain |
| `laporan-test.csv` | Daftar temuan critical, high, medium, dan low |
| `detail/` | Subdomain per domain, URL hidup, dan log Nuclei |

Kalau Telegram diatur, kedua laporan dikirim ke sana. Kalau tidak ada temuan, hanya file `.txt`.

![Hasil scan bob-hunter](docs/hasil-scan.webp)

Gambar di atas memakai data contoh, bukan hasil scan sungguhan.

## Perbarui dan masalah umum

```bash
bob-hunter --update
```

Kalau ada versi baru, layar awal memberi tahu. Bisa dijalankan dari folder mana pun. Token, tools, dan hasil scan tidak berubah. Kalau ada file
bob-hunter yang Anda ubah sendiri, pembaruan dibatalkan supaya perubahan Anda tidak hilang.

Kalau versi Anda belum mengenal `--update`, jalankan ini sekali dari folder hasil clone:

```bash
git fetch origin && git reset --hard origin/main
```

| Masalah | Solusi |
|---|---|
| `bob-hunter: command not found` | Buka terminal baru, atau jalankan lagi `./bob-hunter/bob-hunter` |
| Token salah atau ingin diganti | `bob-hunter --setup` |
| Tools bertanda silang merah | `bob-hunter --tools` untuk melihat yang kurang dan cara manualnya |
| Pemasangan belum selesai | Jalankan `bob-hunter` lagi; yang sudah terpasang dilewati. Penyebabnya tertulis di samping tanda silang merah |
| Masih gagal juga | `bob-hunter --tools` menampilkan perintah pasang manual yang siap disalin |
| crt.sh error atau kosong | Server crt.sh sering gangguan. Bob-hunter mencoba lagi, lalu otomatis memakai CertSpotter |
| Nuclei error | Lihat `detail/nuclei.log` di folder hasil |
| Ingin memasang ulang semua tools | Hapus `~/.local/share/bob-hunter`, lalu jalankan `bob-hunter` |

Kalau sebelumnya memakai nama `bobhunter`, jalankan `./bob-hunter` sekali dari folder clone
setelah diperbarui. Token dan tools lama dipindahkan otomatis.

## Hapus bersih

```bash
bob-hunter --uninstall
```

Daftar yang akan dihapus ditampilkan dulu, lalu Anda diminta mengetik `hapus`. Yang dihapus:

- tools dan Go yang dipasang bob-hunter;
- token, API key, dan konfigurasi;
- perintah `bob-hunter` dan baris PATH yang ditambahkannya;
- template, cache, dan konfigurasi Nuclei dan tools lain, hanya jika belum ada sebelum bob-hunter dipasang.

Go dan tools yang sudah ada sebelumnya tidak disentuh. Hasil scan dan folder hasil clone juga
tidak dihapus, jadi hapus sendiri kalau sudah tidak dibutuhkan.

## Peringatan

Scan hanya target yang masuk scope program atau yang Anda punya izin tertulisnya. Sesuaikan
`--rate-limit` dengan aturan program. Batas ini berlaku untuk httpx dan Nuclei, dan `--exclude`
menjaga host di luar scope tidak ikut dipindai.

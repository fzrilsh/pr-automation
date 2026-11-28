# pr-automation

Bot automasi follow/like/unfollow Instagram via **pr.social** dengan dashboard web modern, setup Wizard 4 langkah (Web-First), konfigurasi berbasis JSON (`data/settings.json` + `data/session.json`), dukungan multi-akun (`single` / `fallback` / `inone`), log real-time via SSE, dan auto-resume cooldown.

Distribusi resmi hanya berupa **container image** di GitHub Container Registry (`ghcr.io/fzrilsh/pr-automation:latest`) dan panduan lengkap pada buku manual PDF.

## Buku Manual (Wajib Dibaca)

📘 **Panduan lengkap pasang & jalankan dari nol hingga berjalan 24 jam:**
[`docs/User_Manual_PR_Automation.pdf`](./docs/User_Manual_PR_Automation.pdf)

Daftar isi panduan:
1. **Yang harus disiapkan** - akun PR.social wajib melalui referral `https://pr.social/?ref=d8b72f84`, API Key Kernel.sh, syarat akun Instagram, **Crypto Wallet untuk withdraw**, dan cara kerja penyimpanan JSON.
2. **Daftar Kernel.sh, pr.social & syarat Instagram** - cukup ambil API Key saja (profil browser dibuat otomatis dari web).
3. **Setup awal di web** - buat password di `/login`, lalu selesaikan Wizard 4 langkah di `/onboarding` (Kernel.sh, pr.social referral gate, bio-verify Instagram, dan Live View login + matikan browser).
4. **Pasang di Render** - gratis tanpa kartu kredit + Upstash Redis & UptimeRobot agar tetap aktif 24 jam.
5. **Pasang di Laptop / PC** - jalankan lewat Docker Desktop (Windows, Mac, Linux) tanpa clone repo.
6. **Pasang di HP Android (Termux + `udocker`)** - syarat wajib HP 64-bit, pemahaman IP/port, solusi PRoot, dan agar tidak mati di background.
7. **Pasang di VPS** - tarik image GHCR & mount `/app/data` dan `/app/logs`.
8. **Tanya Jawab & Solusi Masalah** - solusi kendala onboarding, bio-verify, JSON, kredit Kernel, HP 32-bit, dan PRoot.
9. **Menu Pengaturan di Web** - penjelasan lengkap tiap setelan dan mode lokal vs hosted.
10. **Update image ke `latest`** - tarik image baru tanpa setup ulang.

## Syarat Wajib Sebelum Mulai

- **Akun Kernel.sh:** Cukup buat API Key saja (profil browser dibuat otomatis lewat web wizard).
- **Akun pr.social:** Wajib mendaftar melalui link referral `https://pr.social/?ref=d8b72f84`.
- **Akun Instagram:** Publik (tidak dikunci), memiliki foto profil, minimal 5 postingan, dan username tidak mengandung 5 angka berurutan.
- **Crypto Wallet (Wajib untuk Withdraw):** Penarikan saldo/hasil di pr.social harus menggunakan **Crypto Wallet** (dompet kripto seperti Trust Wallet, MetaMask, atau dompet aplikasi exchange crypto). Siapkan wallet Anda sebelum mulai.
- **Perangkat / Hosting:** Render.com (gratis), VPS, Laptop/PC (Docker), atau HP Android 64-bit (Termux F-Droid + `udocker`).

## Quick Start (Docker)

```bash
docker pull ghcr.io/fzrilsh/pr-automation:latest

mkdir -p data logs
docker run -d \
  --name prbot \
  --restart unless-stopped \
  -p 8080:8080 \
  -v "$PWD/data:/app/data" \
  -v "$PWD/logs:/app/logs" \
  ghcr.io/fzrilsh/pr-automation:latest
```

Setelah container menyala, buka **`http://localhost:8080/login`** di browser Anda untuk membuat password dashboard dan menyelesaikan Setup Wizard 4 langkah.

> [!IMPORTANT]
> Gunakan mount **folder** ke `/app/data` dan `/app/logs` (bukan mount file `settings.json` tunggal) agar penyimpanan konfigurasi JSON berjalan lancar tanpa error `EBUSY`.

## Healthcheck & Port

- Default port: `8080` (dapat diatur lewat environment variable `PORT` atau `WEB_PORT`).
- Endpoint healthcheck: `GET /healthz`.

## Minta Bantuan AI untuk Setup (ChatGPT / Gemini / Claude)

Kalau Anda masih bingung dengan istilah teknis atau baru pertama kali setup, Anda bisa minta bantuan AI untuk memandu langkah demi langkah.

**Cara paling efektif agar jawaban AI akurat (tidak mengarang perintah):**
1. **Unduh dulu buku manual:** [`docs/User_Manual_PR_Automation.pdf`](./docs/User_Manual_PR_Automation.pdf).
2. **Upload / lampirkan file PDF tersebut ke chat AI** (ChatGPT, Gemini, Claude, dll.), lalu salin salah satu contoh prompt di bawah sesuai tempat Anda ingin memasang bot.
3. **Jangan bagikan data rahasia** (password, API Key Kernel.sh, atau token Upstash asli) ke dalam chat AI. Isi bagian tersebut langsung oleh Anda sendiri.

### 1. Contoh Prompt: Pasang Gratis di Render.com (24 Jam)

```text
Tolong pandu saya pasang project pr-automation ini di Render.com (gratis) sampai bot jalan 24 jam, berdasarkan file User_Manual_PR_Automation.pdf yang saya lampirkan.
Saya awam IT, jadi jelaskan langkah demi langkah dengan bahasa sederhana:
1. Cara bikin akun & API Key Kernel.sh dan daftar pr.social lewat link referral di manual.
2. Cara buat database Upstash Redis gratis dan ambil REST URL + Token-nya.
3. Cara deploy image ghcr.io/fzrilsh/pr-automation:latest di Render.com dan isi 5 Environment Variables Upstash.
4. Cara setup UptimeRobot supaya Render tidak tidur.
5. Cara menyelesaikan Setup Wizard 4 langkah di web (/login dan /onboarding).
Tunggu konfirmasi saya di setiap langkah sebelum lanjut ke langkah berikutnya.
```

### 2. Contoh Prompt: Pasang di VPS Pribadi (Ubuntu / Debian)

```text
Tolong pandu saya pasang dan jalankan pr-automation di VPS Ubuntu/Debian pribadi saya berdasarkan User_Manual_PR_Automation.pdf yang saya lampirkan.
Jelaskan satu per satu dengan perintah yang siap saya copy-paste ke terminal SSH:
1. Cara cek/install Docker di VPS dan buat folder /opt/prbot/data serta /opt/prbot/logs.
2. Cara pull dan jalankan container ghcr.io/fzrilsh/pr-automation:latest dengan volume folder yang benar (bukan mount file tunggal).
3. Cara buka dashboard dari browser (termasuk jika port 8080 diblokir firewall VPS/UFW).
4. Panduan menyelesaikan Wizard 4 langkah di web sampai bot jalan.
```

### 3. Contoh Prompt: Pasang di Komputer / Laptop Lokal (Windows / Mac / Linux)

```text
Tolong pandu saya jalankan pr-automation di komputer lokal saya (sebutkan OS Anda: Windows 11 / macOS / Linux) sesuai file User_Manual_PR_Automation.pdf yang saya lampirkan.
Saya pemula, tolong arahkan bertahap:
1. Cara install dan menyalakan Docker Desktop (atau Docker di Linux).
2. Perintah lengkap membuat folder data & logs lalu menjalankan container ghcr.io/fzrilsh/pr-automation:latest sesuai OS saya.
3. Cara buka http://localhost:8080/login dan menyelesaikan Wizard 4 langkah sampai selesai.
4. Cara mengatasi jika port 8080 bentrok dengan aplikasi lain.
```

### 4. Contoh Prompt: Pasang di HP Android Lokal (Termux + udocker)

```text
Tolong pandu saya jalankan pr-automation di HP Android saya (sebutkan merk/tipe HP dan versi Android Anda) memakai Termux + udocker sesuai User_Manual_PR_Automation.pdf yang saya lampirkan.
Tolong pandu satu langkah demi satu langkah:
1. Cara memastikan saya memakai Termux dari F-Droid dan mengecek apakah HP saya 64-bit (uname -m). Jika ternyata 32-bit, arahkan saya ke opsi Render.com.
2. Perintah pasang udocker, pull image ghcr.io/fzrilsh/pr-automation:latest, buat container, dan jalankan.
3. Cara membuka web dashboard di browser HP (kenapa pakai 127.0.0.1:8080 bukan 0.0.0.0, dan cara ganti port jika bentrok).
4. Solusi jika muncul error PRoot/udocker (ganti --execmode=P2 atau F3) dan cara menjaga Termux tidak mati di background (wake-lock, battery optimization, dan Phantom Process Killer Android 12+).
```

> [!TIP]
> Jika di tengah jalan muncul error, cukup **screenshot atau salin teks error-nya**, lalu kirim ke chat AI yang sama (yang sudah dilampiri PDF manual book) dan ketik: *"Muncul error ini saat langkah ke-X, apa penyebabnya dan perintah apa yang harus saya jalankan?"*

## Privasi & Keamanan Data

Aplikasi ini berjalan secara **self-hosted** di perangkat, VPS, atau layanan hosting milik Anda sendiri.

- **Penyimpanan Data Mandiri:** Pengaturan, status setup, dan catatan aktivitas disimpan langsung di folder volume Anda (`/app/data` dan `/app/logs`, termasuk `data/settings.json`, `data/session.json`, dan `logs/processed.json`). Jika Anda memakai mode cloud (seperti Render) dan mengisi kredensial **Upstash Redis**, data tersebut disimpan di akun Upstash milik Anda sendiri.
- **Perlindungan Akses & Rahasia:** Akses dashboard dikunci dengan password yang Anda buat sendiri di `/login`. Cookie sesi `pr.social` mode single disimpan terpisah di `data/session.json`, dan seluruh field rahasia di menu Settings web disamarkan secara default.
- **Data yang Dikirim ke Luar:** Aplikasi **tidak** mengumpulkan atau mengirimkan password dashboard, password `pr.social`, password Instagram, maupun API Key Kernel.sh Anda ke server pengembang. Koneksi keluar hanya dilakukan ke:
  - **`pr.social`**: untuk login, verifikasi akun sosial, serta mengambil dan menyelesaikan tugas.
  - **`Kernel.sh` (`api.onkernel.com`)**: untuk menjalankan sesi browser cloud (termasuk saat Anda login Instagram langsung melalui Live View pada profil Kernel milik Anda sendiri).
  - **`pr-validation.fazrilsh.com`**: khusus untuk memverifikasi status referral akun `pr.social` menggunakan cookie sesi (`kd` dan `token`); tidak ada password maupun kredensial Instagram yang dikirim ke server validasi ini.
  - **Upstash Redis** *(opsional)*: hanya aktif jika Anda mengonfigurasi `UPSTASH_REDIS_REST_URL` dan `UPSTASH_REDIS_REST_TOKEN`.
- **Kendali Penuh Pengguna:** Anda dapat menghapus seluruh data aplikasi kapan saja dengan menghapus folder `data` dan `logs` di host (serta menghapus data di Upstash dan profil di dashboard Kernel.sh jika digunakan), lalu menghentikan container.

## Syarat & Ketentuan

Penggunaan aplikasi ini sepenuhnya atas keputusan dan tanggung jawab Anda sendiri. Dengan mengunduh, memasang, menjalankan, atau menggunakan aplikasi ini, Anda dianggap telah membaca, memahami, dan menyetujui ketentuan berikut:

- **Risiko Akun Ditanggung Sendiri:** Segala risiko yang mungkin timbul akibat penggunaan automasi, termasuk pembatasan aktivitas (action block), pembatasan fitur sementara atau permanen, hingga penangguhan atau pemblokiran akun media sosial (Instagram maupun pr.social), sepenuhnya menjadi tanggung jawab pengguna.
- **Tanpa Jaminan:** Aplikasi disediakan sebagaimana adanya tanpa jaminan bebas dari gangguan atau pembatasan dari pihak ketiga (Instagram, pr.social, maupun layanan browser cloud).
- **Pembebasan Tanggung Jawab:** Pengembang tidak bertanggung jawab atas kerugian materiil maupun non-materiil, kehilangan akses akun, atau dampak lain yang timbul dari penggunaan aplikasi ini.
- **Persetujuan Otomatis:** Menggunakan aplikasi ini berarti Anda memahami dan menyetujui seluruh syarat, ketentuan, serta risiko yang kemungkinan akan didapat.

## Lisensi

[MIT](./LICENSE) · Author: Fazril

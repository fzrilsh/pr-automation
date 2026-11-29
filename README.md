# pr-automation

Bot automasi **follow**, **like**, dan **unfollow** Instagram melalui **pr.social** dengan dashboard web modern, Setup Wizard 4 langkah (*Web-First*), konfigurasi berbasis JSON (`data/settings.json` dan `data/session.json`), dukungan multi-akun (`single` / `fallback` / `inone`), log *real-time* via Server-Sent Events (SSE), serta *auto-resume cooldown*.

> **Distribusi Resmi:** Aplikasi ini hanya didistribusikan secara resmi dalam bentuk **container image** melalui GitHub Container Registry (`ghcr.io/fzrilsh/pr-automation:latest`) beserta buku manual PDF resmi pada repositori ini.

---

## Daftar Isi

- [Ringkasan Fitur](#ringkasan-fitur)
- [Buku Manual](#buku-manual)
- [Persyaratan Awal](#persyaratan-awal)
- [Mulai Cepat dengan Docker](#mulai-cepat-dengan-docker)
- [Konfigurasi Port dan Healthcheck](#konfigurasi-port-dan-healthcheck)
- [Panduan Setup dengan Bantuan AI](#panduan-setup-dengan-bantuan-ai)
  - [1. Pasang Gratis di Render.com](#1-pasang-gratis-di-rendercom)
  - [2. Pasang di VPS Pribadi](#2-pasang-di-vps-pribadi)
  - [3. Pasang di Komputer atau Laptop Lokal](#3-pasang-di-komputer-atau-laptop-lokal)
  - [4. Pasang di HP Android Lokal](#4-pasang-di-hp-android-lokal)
- [Privasi dan Keamanan Data](#privasi-dan-keamanan-data)
- [Syarat dan Ketentuan](#syarat-dan-ketentuan)
- [Lisensi](#lisensi)

---

## Ringkasan Fitur

- **Dashboard Web Modern & Setup Wizard 4 Langkah:** Seluruh konfigurasi awal dilakukan langsung dari antarmuka web (`/login` dan `/onboarding`) tanpa perlu mengedit file konfigurasi secara manual.
- **Dukungan Multi-Akun:** Mendukung mode `single`, `fallback`, dan `inone` untuk fleksibilitas pengelolaan akun.
- **Konfigurasi Portabel Berbasis JSON:** Seluruh pengaturan dan sesi tersimpan rapi di `data/settings.json` dan `data/session.json` (serta opsional **Upstash Redis** untuk deployment cloud).
- **Pemantauan Real-Time & Auto-Resume:** Pantau log aktivitas secara langsung melalui SSE dan lanjutkan eksekusi otomatis setelah masa *cooldown* berakhir.

---

## Buku Manual

Panduan lengkap instalasi dan konfigurasi dari nol hingga berjalan 24 jam tersedia pada dokumen berikut:

- **Unduh Buku Manual:** [`docs/User_Manual_PR_Automation.pdf`](./docs/User_Manual_PR_Automation.pdf)

| Bab | Topik | Ringkasan Isi |
| :---: | :--- | :--- |
| **1** | **Yang Harus Disiapkan** | Akun `pr.social` via referral `https://pr.social/?ref=d8b72f84`, API Key Kernel.sh, syarat akun Instagram, **Crypto Wallet** untuk withdraw, dan cara kerja penyimpanan JSON. |
| **2** | **Daftar Kernel.sh, pr.social & Syarat Instagram** | Cukup siapkan API Key Kernel.sh saja (profil browser dibuat otomatis dari web). |
| **3** | **Setup Awal di Web** | Membuat password di `/login`, lalu menyelesaikan Wizard 4 langkah di `/onboarding` (Kernel.sh, pr.social referral gate, bio-verify Instagram, dan Live View login + matikan browser). |
| **4** | **Pasang di Render** | Deployment gratis tanpa kartu kredit + Upstash Redis & UptimeRobot agar aktif 24 jam. |
| **5** | **Pasang di Laptop / PC** | Menjalankan bot lewat Docker Desktop (Windows, macOS, Linux) tanpa clone repositori. |
| **6** | **Pasang di HP Android** | Instalasi menggunakan Termux + `udocker`, syarat wajib HP 64-bit, pemahaman IP/port, solusi PRoot, dan tips agar tidak mati di background. |
| **7** | **Pasang di VPS** | Menarik image GHCR serta melakukan mount volume `/app/data` dan `/app/logs`. |
| **8** | **Tanya Jawab & Solusi Masalah** | Penanganan kendala onboarding, bio-verify, JSON, kredit Kernel, HP 32-bit, dan PRoot. |
| **9** | **Menu Pengaturan di Web** | Penjelasan lengkap setiap opsi pengaturan serta perbedaan mode lokal dan *hosted*. |
| **10** | **Update Image ke `latest`** | Cara memperbarui container image ke versi terbaru tanpa perlu setup ulang. |

---

## Persyaratan Awal

Pastikan seluruh kebutuhan berikut telah siap sebelum memulai proses instalasi:

| Komponen | Keterangan |
| :--- | :--- |
| **Akun Kernel.sh** | Cukup buat **API Key** saja. Profil browser akan dibuat otomatis melalui web wizard. |
| **Akun pr.social** | Wajib mendaftar melalui tautan referral resmi: [`https://pr.social/?ref=d8b72f84`](https://pr.social/?ref=d8b72f84). |
| **Akun Instagram** | Bersifat publik (tidak dikunci), memiliki foto profil, minimal 5 postingan, dan username tidak mengandung 5 angka berurutan. |
| **Crypto Wallet** | **Wajib untuk withdraw.** Penarikan saldo di `pr.social` memerlukan dompet kripto (misalnya Trust Wallet, MetaMask, atau dompet aplikasi exchange kripto). |
| **Perangkat / Hosting** | Dapat dijalankan di Render.com (gratis), VPS, Laptop/PC (Docker), atau HP Android 64-bit (Termux F-Droid + `udocker`). |

---

## Mulai Cepat dengan Docker

Jalankan perintah berikut untuk menarik *image* resmi dan menyalakan container:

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

Setelah container aktif, buka **`http://localhost:8080/login`** melalui browser untuk membuat password dashboard dan menyelesaikan **Setup Wizard 4 langkah**.

> [!IMPORTANT]
> Gunakan mount **folder** ke `/app/data` dan `/app/logs` (bukan mount file `settings.json` tunggal) agar proses penulisan konfigurasi JSON berjalan normal tanpa error `EBUSY`.

---

## Konfigurasi Port dan Healthcheck

| Parameter | Nilai / Keterangan |
| :--- | :--- |
| **Default Port** | `8080` (dapat diubah melalui environment variable `PORT` atau `WEB_PORT`) |
| **Endpoint Healthcheck** | `GET /healthz` |

---

## Panduan Setup dengan Bantuan AI

Jika Anda baru pertama kali melakukan setup atau kurang familiar dengan istilah teknis, Anda dapat memanfaatkan asisten AI (ChatGPT, Gemini, Claude, dan sejenisnya) untuk memandu langkah demi langkah secara akurat:

1. **Unduh buku manual:** [`docs/User_Manual_PR_Automation.pdf`](./docs/User_Manual_PR_Automation.pdf).
2. **Lampirkan file PDF tersebut** ke percakapan AI pilihan Anda, lalu salin salah satu template prompt di bawah sesuai lingkungan deployment Anda.
3. **Jaga kerahasiaan kredensial:** Jangan pernah menuliskan password, API Key Kernel.sh, atau token Upstash asli ke dalam chat AI. Isi data sensitif tersebut secara mandiri.

### 1. Pasang Gratis di Render.com

<details>
<summary>Lihat template prompt Render.com (24 Jam)</summary>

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

</details>

### 2. Pasang di VPS Pribadi

<details>
<summary>Lihat template prompt VPS (Ubuntu / Debian)</summary>

```text
Tolong pandu saya pasang dan jalankan pr-automation di VPS Ubuntu/Debian pribadi saya berdasarkan User_Manual_PR_Automation.pdf yang saya lampirkan.
Jelaskan satu per satu dengan perintah yang siap saya copy-paste ke terminal SSH:
1. Cara cek/install Docker di VPS dan buat folder /opt/prbot/data serta /opt/prbot/logs.
2. Cara pull dan jalankan container ghcr.io/fzrilsh/pr-automation:latest dengan volume folder yang benar (bukan mount file tunggal).
3. Cara buka dashboard dari browser (termasuk jika port 8080 diblokir firewall VPS/UFW).
4. Panduan menyelesaikan Wizard 4 langkah di web sampai bot jalan.
```

</details>

### 3. Pasang di Komputer atau Laptop Lokal

<details>
<summary>Lihat template prompt Laptop / PC (Windows / macOS / Linux)</summary>

```text
Tolong pandu saya jalankan pr-automation di komputer lokal saya (sebutkan OS Anda: Windows 11 / macOS / Linux) sesuai file User_Manual_PR_Automation.pdf yang saya lampirkan.
Saya pemula, tolong arahkan bertahap:
1. Cara install dan menyalakan Docker Desktop (atau Docker di Linux).
2. Perintah lengkap membuat folder data & logs lalu menjalankan container ghcr.io/fzrilsh/pr-automation:latest sesuai OS saya.
3. Cara buka http://localhost:8080/login dan menyelesaikan Wizard 4 langkah sampai selesai.
4. Cara mengatasi jika port 8080 bentrok dengan aplikasi lain.
```

</details>

### 4. Pasang di HP Android Lokal

<details>
<summary>Lihat template prompt HP Android (Termux + udocker)</summary>

```text
Tolong pandu saya jalankan pr-automation di HP Android saya (sebutkan merk/tipe HP dan versi Android Anda) memakai Termux + udocker sesuai User_Manual_PR_Automation.pdf yang saya lampirkan.
Tolong pandu satu langkah demi satu langkah:
1. Cara memastikan saya memakai Termux dari F-Droid dan mengecek apakah HP saya 64-bit (uname -m). Jika ternyata 32-bit, arahkan saya ke opsi Render.com.
2. Perintah pasang udocker, pull image ghcr.io/fzrilsh/pr-automation:latest, buat container, dan jalankan.
3. Cara membuka web dashboard di browser HP (kenapa pakai 127.0.0.1:8080 bukan 0.0.0.0, dan cara ganti port jika bentrok).
4. Solusi jika muncul error PRoot/udocker (ganti --execmode=P2 atau F3) dan cara menjaga Termux tidak mati di background (wake-lock, battery optimization, dan Phantom Process Killer Android 12+).
```

</details>

> [!TIP]
> Jika muncul kendala saat mengikuti panduan, cukup **screenshot atau salin teks error-nya**, lalu kirim ke percakapan AI yang sama (yang sudah dilampiri PDF manual book) dengan pesan: *"Muncul error ini saat langkah ke-X, apa penyebabnya dan perintah apa yang harus saya jalankan?"*

---

## Privasi dan Keamanan Data

Aplikasi ini dirancang secara **self-hosted** dan berjalan sepenuhnya di perangkat, VPS, atau layanan hosting milik Anda sendiri.

- **Penyimpanan Data Mandiri:** Pengaturan, status setup, dan catatan aktivitas disimpan langsung pada volume lokal Anda (`/app/data` dan `/app/logs`, mencakup `data/settings.json`, `data/session.json`, dan `logs/processed.json`). Pada deployment cloud (seperti Render) yang mengaktifkan **Upstash Redis**, data tersebut tersimpan di akun Upstash milik Anda sendiri.
- **Perlindungan Akses & Rahasia:** Akses dashboard dilindungi oleh password yang Anda tentukan sendiri di `/login`. Cookie sesi `pr.social` pada mode `single` disimpan terpisah di `data/session.json`, dan seluruh field sensitif pada halaman *Settings* disamarkan secara default.
- **Koneksi Jaringan Keluar:** Aplikasi **tidak** mengumpulkan atau mengirimkan password dashboard, password `pr.social`, password Instagram, maupun API Key Kernel.sh ke server pengembang. Koneksi keluar hanya ditujukan ke layanan berikut:

| Layanan Tujuan | Kegunaan |
| :--- | :--- |
| **`pr.social`** | Login, verifikasi akun sosial, serta mengambil dan menyelesaikan tugas. |
| **`Kernel.sh` (`api.onkernel.com`)** | Menjalankan sesi browser cloud (termasuk saat Anda login Instagram langsung melalui Live View pada profil Kernel milik Anda sendiri). |
| **`pr-validation.fazrilsh.com`** | Memverifikasi status referral akun `pr.social` menggunakan cookie sesi (`kd` dan `token`). Tidak ada password maupun kredensial Instagram yang dikirim ke server validasi ini. |
| **Upstash Redis** *(opsional)* | Hanya aktif apabila Anda mengonfigurasi `UPSTASH_REDIS_REST_URL` dan `UPSTASH_REDIS_REST_TOKEN`. |

- **Kendali Penuh Pengguna:** Anda dapat menghapus seluruh data aplikasi kapan saja dengan menghentikan container serta menghapus folder `data` dan `logs` di host (beserta data pada Upstash dan profil pada dashboard Kernel.sh apabila digunakan).

---

## Syarat dan Ketentuan

Penggunaan aplikasi ini sepenuhnya atas keputusan dan tanggung jawab Anda sendiri. Dengan mengunduh, memasang, menjalankan, atau menggunakan aplikasi ini, Anda dianggap telah membaca, memahami, dan menyetujui ketentuan berikut:

- **Risiko Akun Ditanggung Sendiri:** Segala risiko yang mungkin timbul akibat penggunaan automasi, termasuk pembatasan aktivitas (*action block*), pembatasan fitur sementara maupun permanen, hingga penangguhan atau pemblokiran akun media sosial (Instagram maupun `pr.social`), sepenuhnya menjadi tanggung jawab pengguna.
- **Tanpa Jaminan:** Aplikasi disediakan sebagaimana adanya (*as is*) tanpa jaminan bebas dari gangguan atau pembatasan dari pihak ketiga (Instagram, `pr.social`, maupun layanan browser cloud).
- **Pembebasan Tanggung Jawab:** Pengembang tidak bertanggung jawab atas kerugian materiil maupun non-materiil, kehilangan akses akun, atau dampak lain yang timbul dari penggunaan aplikasi ini.
- **Persetujuan Otomatis:** Menggunakan aplikasi ini berarti Anda memahami dan menyetujui seluruh syarat, ketentuan, serta risiko yang mungkin timbul.

---

## Lisensi

Dirilis di bawah lisensi [MIT](./LICENSE) · Author: **Fazril**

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
- **Browser Lokal Terintegrasi + Live View di Web:** Jalankan browser langsung dari dalam satu container (gratis tanpa kuota cloud) dan login Instagram langsung di halaman web tanpa alat tambahan — atau tetap pilih **Browser Online (Kernel.sh)** untuk hosting ringan.
- **Dukungan Multi-Akun:** Mendukung mode `single`, `fallback`, dan `inone` untuk fleksibilitas pengelolaan akun (setiap akun memiliki profil browser, status, dan catatan terpisah).
- **Konfigurasi Portabel Berbasis JSON:** Seluruh pengaturan dan sesi tersimpan rapi di `data/settings.json`, `data/session.json`, dan folder `profiles` (serta opsional **Upstash Redis** untuk deployment cloud).
- **Pemantauan Real-Time & Auto-Resume:** Pantau log aktivitas secara langsung melalui SSE dan lanjutkan eksekusi otomatis setelah masa *cooldown* berakhir.

---

## Buku Manual

Panduan lengkap instalasi dan konfigurasi dari nol hingga berjalan 24 jam tersedia pada dokumen berikut:

- **Unduh Buku Manual:** [`docs/User_Manual_PR_Automation.pdf`](./docs/User_Manual_PR_Automation.pdf)

| Bab | Topik | Ringkasan Isi |
| :---: | :--- | :--- |
| **1** | **Yang Harus Disiapkan** | Akun `pr.social`, pilihan **Browser Lokal** (gratis di container) atau **Kernel.sh**, syarat akun Instagram, **Crypto Wallet** untuk withdraw, dan cara penyimpanan data. |
| **2** | **Persiapan Akun & Browser** | Daftar `pr.social` (semua akun bebas pakai), opsional API Key Kernel.sh, dan 4 syarat akun Instagram. |
| **3** | **Setup Awal di Web** | Membuat password di `/login`, lalu menyelesaikan Wizard 4 langkah (`/onboarding`: pilih Browser Lokal/Kernel.sh, masuk `pr.social`, bio-verify IG, dan login IG langsung di web). |
| **4** | **Pasang di Render** | Deployment gratis tanpa kartu kredit + Upstash Redis & UptimeRobot agar aktif 24 jam (disarankan mode Kernel.sh). |
| **5** | **Pasang di Laptop / PC** | Menjalankan bot lewat Docker Desktop (Windows, macOS, Linux) termasuk Browser Lokal langsung di container. |
| **6** | **Pasang di HP Android** | Instalasi menggunakan Termux + `udocker`, syarat wajib HP 64-bit, pemahaman IP/port, solusi PRoot, dan rekomendasi mode Kernel.sh agar ringan. |
| **7** | **Pasang di VPS** | Menarik image GHCR serta melakukan mount volume `/app/data`, `/app/logs`, dan `/app/profiles`. |
| **8** | **Tanya Jawab & Solusi Masalah** | Penanganan kendala onboarding, bio-verify, JSON, sesi Instagram/Live View, HP 32-bit, dan PRoot. |
| **9** | **Menu Pengaturan di Web** | Penjelasan lengkap setiap opsi pengaturan serta perbedaan Browser Lokal dan Kernel.sh. |
| **10** | **Update Image ke `latest`** | Cara memperbarui container image ke versi terbaru tanpa perlu setup ulang. |

---

## Persyaratan Awal

Pastikan seluruh kebutuhan berikut telah siap sebelum memulai proses instalasi:

| Komponen | Keterangan |
| :--- | :--- |
| **Akun pr.social** | Daftar gratis langsung di [`https://pr.social`](https://pr.social). Semua akun `pr.social` bebas digunakan. |
| **Pilihan Browser** | Pilih salah satu: **Browser Lokal** (sudah tersedia langsung di container, gratis — cocok untuk Laptop/PC & VPS), atau **Browser Online (`Kernel.sh`)** dengan membuat **API Key** gratis (cocok untuk Render Free & HP Termux agar ringan RAM). |
| **Akun Instagram** | Bersifat publik (tidak dikunci), memiliki foto profil, minimal 5 postingan, dan username tidak mengandung 5 angka berurutan. |
| **Crypto Wallet** | **Wajib untuk withdraw.** Penarikan saldo di `pr.social` memerlukan dompet kripto (misalnya Trust Wallet, MetaMask, atau dompet aplikasi exchange kripto). |
| **Perangkat / Hosting** | Dapat dijalankan di Render.com (gratis), VPS, Laptop/PC (Docker), atau HP Android 64-bit (Termux F-Droid + `udocker`). |

---

## Mulai Cepat dengan Docker

Jalankan perintah berikut untuk menarik *image* resmi dan menyalakan container:

```bash
docker pull ghcr.io/fzrilsh/pr-automation:latest

mkdir -p data logs profiles
docker run -d \
  --name prbot \
  --restart unless-stopped \
  --shm-size=512m \
  -p 8080:8080 \
  -v "$PWD/data:/app/data" \
  -v "$PWD/logs:/app/logs" \
  -v "$PWD/profiles:/app/profiles" \
  ghcr.io/fzrilsh/pr-automation:latest
```

Setelah container aktif, buka **`http://localhost:8080/login`** melalui browser untuk membuat password dashboard dan menyelesaikan **Setup Wizard 4 langkah**.

> [!IMPORTANT]
> - Gunakan mount **folder** ke `/app/data`, `/app/logs`, dan `/app/profiles` (bukan mount file `settings.json` tunggal) agar penulisan konfigurasi berjalan tanpa error `EBUSY` dan sesi login Instagram (saat memakai Browser Lokal) tetap awet ketika container diperbarui.
> - Flag `--shm-size=512m` sangat disarankan jika Anda memakai **Browser Lokal** agar browser di dalam container tetap stabil.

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
1. Cara daftar akun pr.social (dan API Key Kernel.sh karena di Render Free disarankan memakai Browser Online agar ringan).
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
1. Cara cek/install Docker di VPS dan buat folder `/opt/prbot/data`, `/opt/prbot/logs`, serta `/opt/prbot/profiles`.
2. Cara pull dan jalankan container `ghcr.io/fzrilsh/pr-automation:latest` dengan `--shm-size=512m` dan volume folder yang benar (bukan mount file tunggal).
3. Cara buka dashboard dari browser (termasuk jika port 8080 diblokir firewall VPS/UFW).
4. Panduan menyelesaikan Wizard 4 langkah di web (memilih Browser Lokal langsung di web atau Kernel.sh) sampai bot jalan.
```

</details>

### 3. Pasang di Komputer atau Laptop Lokal

<details>
<summary>Lihat template prompt Laptop / PC (Windows / macOS / Linux)</summary>

```text
Tolong pandu saya jalankan pr-automation di komputer lokal saya (sebutkan OS Anda: Windows 11 / macOS / Linux) sesuai file User_Manual_PR_Automation.pdf yang saya lampirkan.
Saya pemula, tolong arahkan bertahap:
1. Cara install dan menyalakan Docker Desktop (atau Docker di Linux).
2. Perintah lengkap membuat folder data, logs, & profiles lalu menjalankan container `ghcr.io/fzrilsh/pr-automation:latest` (dengan `--shm-size=512m`) sesuai OS saya.
3. Cara buka http://localhost:8080/login dan menyelesaikan Wizard 4 langkah (memilih Browser Lokal gratis di halaman web atau Kernel.sh) sampai selesai.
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

- **Penyimpanan Data Mandiri:** Pengaturan, status setup, catatan aktivitas, dan profil browser lokal disimpan langsung pada volume lokal Anda (`/app/data`, `/app/logs`, dan `/app/profiles`, mencakup `data/settings.json`, `data/session.json`, dan `logs/processed.json`). Pada deployment cloud (seperti Render) yang mengaktifkan **Upstash Redis**, pengaturan dan riwayat tersimpan di akun Upstash milik Anda sendiri.
- **Perlindungan Akses & Rahasia:** Akses dashboard dilindungi oleh password yang Anda tentukan sendiri di `/login`. Cookie sesi `pr.social` pada mode `single` disimpan terpisah di `data/session.json`, dan seluruh field sensitif pada halaman *Settings* disamarkan secara default.
- **Koneksi Jaringan Keluar:** Aplikasi **tidak** mengumpulkan atau mengirimkan password dashboard, password `pr.social`, password Instagram, maupun API Key Kernel.sh ke server pengembang. Koneksi keluar hanya ditujukan ke layanan berikut:

| Layanan Tujuan | Kegunaan |
| :--- | :--- |
| **`pr.social`** | Login, verifikasi akun sosial, serta mengambil dan menyelesaikan tugas. |
| **`Kernel.sh` (`api.onkernel.com`)** *(opsional)* | Hanya digunakan apabila Anda memilih mode **Browser Online (Kernel.sh)** untuk menjalankan sesi browser cloud milik Anda sendiri. |
| **Upstash Redis** *(opsional)* | Hanya aktif apabila Anda mengonfigurasi `UPSTASH_REDIS_REST_URL` dan `UPSTASH_REDIS_REST_TOKEN`. |

- **Kendali Penuh Pengguna:** Anda dapat menghapus seluruh data aplikasi kapan saja dengan menghentikan container serta menghapus folder `data`, `logs`, dan `profiles` di host (beserta data pada Upstash dan profil pada dashboard Kernel.sh apabila digunakan).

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

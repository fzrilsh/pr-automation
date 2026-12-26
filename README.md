# pr-automation

Bot automasi **follow** dan **like** Instagram melalui **PR.SOCIAL Official Worker API v1** dengan dashboard web modern, Setup Wizard 4 langkah, database **SQLite lokal (WAL mode)** atau opsi **Upstash Redis**, manajemen multi-akun IG hingga 500 akun per API key, **Auto-Rotate API Key**, **Tambah/Ubah Alamat Dompet**, **Proxy Pool**, **Jadwal Tidur Harian Acak (4-6 jam)**, dan **Backup Database SQLite**.

> **Distribusi Resmi:** Aplikasi ini hanya didistribusikan secara resmi dalam bentuk **container image** melalui GitHub Container Registry (`ghcr.io/fzrilsh/pr-automation:latest`) beserta buku manual PDF resmi pada repositori ini.

---

## Daftar Isi

- [Ringkasan Arsitektur v2](#ringkasan-arsitektur-v2)
- [Buku Manual](#buku-manual)
- [Persyaratan Awal](#persyaratan-awal)
- [Quickstart dengan Docker](#quickstart-dengan-docker)
- [Konfigurasi Port, RAM, dan Healthcheck](#konfigurasi-port-ram-dan-healthcheck)
- [Backup dan Migrasi SQLite](#backup-dan-migrasi-sqlite)
- [Integrasi Monitoring Eksternal](#integrasi-monitoring-eksternal)
- [Panduan Setup dengan Bantuan AI](#panduan-setup-dengan-bantuan-ai)
- [Privasi dan Keamanan Data](#privasi-dan-keamanan-data)
- [Syarat dan Ketentuan](#syarat-dan-ketentuan)
- [Lisensi](#lisensi)

---

## Ringkasan Arsitektur v2

- **Official Worker API v1 (`https://api.pr.social/api/v1`):** mendukung hingga 500 akun Instagram di bawah 1 API key (`prsa_...`) untuk sinkronisasi akun, konfirmasi akun, pengecekan limit live, serta eksekusi tugas Follow dan Like.
- **1 Akun Induk PR.SOCIAL (Cookie-First & Opt-In Auto-Login):** digunakan secara global untuk Dashboard saldo, Dompet, Surfing 24 jam, dan Create/Rotate API key. Default memakai kebijakan **Cookie-First** (`PR_MASTER_AUTO_LOGIN="0"`). Auto-login email dan password hanya berjalan bila diaktifkan eksplisit. Guard JWT memeriksa `PR_MASTER_USER_ID` dan menampilkan peringatan bila cookie `kd` berisi lebih dari 1 ID.
- **Mode API Key Saja (`api_only`):** Anda tetap bisa menjalankan bot hanya dengan token `prsa_...` tanpa menempelkan cookie Akun Induk (saldo ditampilkan sebagai estimasi lokal).
- **Auto-Rotate API Key & Penanganan `key_exists`:** rotasi otomatis terjadwal (default 3 hari, rentang 1-30 hari) dan hot-swap langsung ke seluruh worker aktif. Jika API key sudah pernah dibuat (`key_exists`), Anda dapat memilih **Rotate & Ambil Key Baru** atau **Tempel Key Manual**.
- **Tambah/Ubah Alamat Dompet:** kelola alamat penarikan PR.SOCIAL langsung dari halaman `/wallet` (`POST /api/wallet/addresses`), lengkap dengan informasi status `SOFTWARE_HOLD` dan `SOFTWARE_RETURN_NEEDED`.
- **Dual-Backend Penyimpanan:** SQLite lokal pure Go (`data/pr-automation.db`, WAL mode, `0600`) sebagai default, atau Upstash Redis (`MGET` batching + cache 15 detik) untuk hosting cloud. Migrasi non-destruktif `legacy_import_v1` mempertahankan file JSON lama sebagai backup.
- **Browser Pool & Fleet Worker:** `FleetRunner` in-process goroutine pool, Local Chromium Pool (`LOCAL_MAX_CONCURRENT`, Burst Turn Batching `3 task / 90s`), shared `KERNEL_API_KEY` dan opsi External CDP, Sticky Deterministic Profile, Proxy Pool sticky least-loaded, pure Live View untuk login IG, Heavy Media Blocking khusus mode headless, Auto-Prune cache profil saat stop, Staggered Start (`2-5s`), Global API Rate-Limiter, dan Jadwal Tidur Harian Acak (`4-6` jam).
- **Auto-Unfollow Dihapus:** fitur Auto-Unfollow dihapus penuh demi keamanan API key dan saldo beku (`frozen`).

---

## Buku Manual

Panduan lengkap instalasi dan konfigurasi tersedia pada:

- **Unduh Buku Manual:** [`docs/User_Manual_PR_Automation.pdf`](./docs/User_Manual_PR_Automation.pdf)

| Bab | Topik | Ringkasan Isi |
| :---: | :--- | :--- |
| **1** | **Yang Harus Disiapkan** | Akun `pr.social`, pilihan **Browser Lokal** atau **Kernel.sh**, syarat akun Instagram, **Crypto Wallet**, dan penyimpanan SQLite / Upstash. |
| **2** | **Persiapan Akun & Browser** | Daftar `pr.social`, opsional API Key Kernel.sh, dan 4 syarat akun Instagram. |
| **3** | **Setup Awal di Web** | Membuat password di `/login` lalu menyelesaikan Wizard 4 langkah (`/onboarding`). |
| **4** | **Pasang di Hosting Cloud Gratis** | Deployment gratis + Upstash Redis & layanan uptime eksternal agar aktif 24 jam. |
| **5** | **Pasang di Laptop / PC** | Menjalankan bot lewat Docker Desktop dengan volume persisten `data/`, `logs/`, dan `profiles/`. |
| **6** | **Pasang di HP Android** | Instalasi menggunakan Termux + `udocker` pada HP 64-bit (rekomendasi mode Kernel.sh). |
| **7** | **Pasang di VPS** | Menarik image GHCR serta mount volume `/app/data`, `/app/logs`, dan `/app/profiles`. |
| **8** | **Tanya Jawab & Solusi Masalah** | Penanganan kendala onboarding, sesi Instagram/Live View, SQLite, HP 32-bit, dan PRoot. |
| **9** | **Menu Pengaturan di Web** | Penjelasan opsi Pengaturan v2, API Key, Browser Pool, Jadwal Tidur Acak, dan Monitoring. |
| **10** | **Update Image ke `latest`** | Cara memperbarui container image tanpa kehilangan data. |

---

## Persyaratan Awal

| Komponen | Keterangan |
| :--- | :--- |
| **Akun pr.social** | Daftar gratis di [`https://pr.social`](https://pr.social). Siapkan cookie Akun Induk (atau API key `prsa_...` untuk mode `api_only`). |
| **Pilihan Browser** | **Browser Lokal** (terintegrasi di container, sekitar 350 MB RAM per slot Chromium), **Kernel.sh** (1 shared API key opsional), atau **External CDP**. |
| **Akun Instagram** | Publik (tidak dikunci), memiliki foto profil, minimal 5 postingan, dan username tanpa 5 angka berurutan. |
| **Crypto Wallet** | Wajib untuk withdraw saldo dari `pr.social`. |
| **Perangkat / Hosting** | Hosting cloud, VPS, Laptop/PC (Docker), atau HP Android 64-bit (Termux F-Droid + `udocker`). |

---

## Quickstart dengan Docker

```bash
docker pull ghcr.io/fzrilsh/pr-automation:latest

mkdir -p data logs profiles
docker run -d \
  --name prbot \
  --restart unless-stopped \
  --shm-size=1g \
  -p 8080:8080 \
  -e LOCAL_MAX_CONCURRENT=2 \
  -v "$PWD/data:/app/data" \
  -v "$PWD/logs:/app/logs" \
  -v "$PWD/profiles:/app/profiles" \
  ghcr.io/fzrilsh/pr-automation:latest
```

Setelah container aktif, buka **`http://localhost:8080/login`** untuk membuat password dashboard dan menyelesaikan **Setup Wizard 4 langkah** (`/onboarding`).

> [!IMPORTANT]
> - Selalu mount **folder** `/app/data`, `/app/logs`, dan `/app/profiles` (jangan mount file tunggal) agar database SQLite WAL (`data/pr-automation.db`), log (`data/logs.jsonl`), dan profil browser tetap aman saat update image.
> - Siapkan `--shm-size=1g` (atau minimal `512m`) saat memakai Browser Lokal. Perkirakan kebutuhan sekitar **350 MB RAM per slot** `LOCAL_MAX_CONCURRENT`.

---

## Konfigurasi Port, RAM, dan Healthcheck

| Parameter | Nilai / Keterangan |
| :--- | :--- |
| **Default Port** | `8080` (ubah lewat `PORT` atau `WEB_PORT`) |
| **Endpoint Healthcheck** | `GET /healthz` |
| **Estimasi RAM Browser Lokal** | ~350 MB per slot Chromium (`LOCAL_MAX_CONCURRENT`, default `2`, rentang `1-10`) |

---

## Backup dan Migrasi SQLite

Anda dapat mengunduh snapshot database SQLite yang konsisten kapan saja (termasuk saat bot aktif) melalui endpoint:

```bash
curl -fsS -H "Cookie: prbot_sid=<SESSION_COOKIE>" \
  -o pr-automation-backup.db \
  http://localhost:8080/api/backup/db
```

Untuk pindah VPS, cukup hentikan container lama, salin folder `data/` dan `profiles/` ke VPS baru, lalu jalankan container dengan mount volume yang sama.

---

## Integrasi Monitoring Eksternal

Tersedia endpoint read-only **`GET /api/monitoring/summary`** yang dapat diakses memakai cookie `prbot_sid` atau token khusus `MONITOR_API_TOKEN` (diatur pada halaman Pengaturan) lewat header `X-Monitor-Token: <MONITOR_API_TOKEN>` atau `Authorization: Bearer <MONITOR_API_TOKEN>`.

```bash
curl -fsS -H "X-Monitor-Token: <MONITOR_API_TOKEN>" \
  http://localhost:8080/api/monitoring/summary
```

Kode alert yang dilaporkan di array `alerts[]`:
- `master_cookie_expired` (warning)
- `master_kd_multi_account` (warning)
- `key_rotate_failed` (warning)
- `software_return_needed` (warning)
- `ig_logged_out` (critical)
- `ig_challenge` (critical)
- `ig_check_failed` (warning)
- `proxy_unhealthy` (warning)
- `bot_stopped_unexpectedly` (warning; tidak dipicu saat `fleet.status = "sleeping"`)

Endpoint kompatibel v1 tetap aktif: `POST /api/login`, `GET /api/status`, `GET /api/insights`, `GET /api/version`, `GET /api/logs`, `POST /api/bot/{start|stop|restart}`, dan `POST /api/surf/{start|stop|restart}`.

---

## Panduan Setup dengan Bantuan AI

1. **Unduh buku manual:** [`docs/User_Manual_PR_Automation.pdf`](./docs/User_Manual_PR_Automation.pdf).
2. **Lampirkan file PDF tersebut** ke asisten AI pilihan Anda lalu salin template prompt sesuai perangkat.
3. **Jaga kerahasiaan kredensial:** jangan pernah menuliskan password, cookie, API key `prsa_...`, API key Kernel.sh, atau token Upstash asli ke dalam chat AI.

### 1. Pasang di Hosting Cloud Gratis

<details>
<summary>Lihat template prompt Hosting Cloud (24 Jam)</summary>

```text
Tolong pandu saya pasang project pr-automation v2 ini di hosting cloud gratis sampai bot jalan 24 jam, berdasarkan file User_Manual_PR_Automation.pdf yang saya lampirkan.
1. Cara siapkan akun pr.social (dan shared API Key Kernel.sh jika hosting terbatas RAM).
2. Cara buat database Upstash Redis gratis dan ambil REST URL + Token-nya.
3. Cara deploy image ghcr.io/fzrilsh/pr-automation:latest dan isi Environment Variables Upstash (STORAGE_BACKEND=upstash).
4. Cara pasang layanan ping/uptime eksternal ke /healthz agar container tidak tertidur.
5. Cara menyelesaikan Setup Wizard 4 langkah di /login dan /onboarding (Cookie-First Akun Induk atau mode API Key Saja).
Tunggu konfirmasi saya di setiap langkah.
```

</details>

### 2. Pasang di VPS Pribadi

<details>
<summary>Lihat template prompt VPS (Ubuntu / Debian)</summary>

```text
Tolong pandu saya pasang dan jalankan pr-automation v2 di VPS Ubuntu/Debian berdasarkan User_Manual_PR_Automation.pdf yang saya lampirkan.
1. Cara install Docker dan buat folder /opt/prbot/data, /opt/prbot/logs, dan /opt/prbot/profiles.
2. Cara pull dan jalankan ghcr.io/fzrilsh/pr-automation:latest dengan --shm-size=1g dan volume folder yang benar.
3. Cara buka dashboard dari browser (termasuk jika port 8080 diblokir firewall).
4. Panduan menyelesaikan Wizard 4 langkah dan mengatur LOCAL_MAX_CONCURRENT sesuai RAM VPS.
```

</details>

### 3. Pasang di Komputer atau Laptop Lokal

<details>
<summary>Lihat template prompt Laptop / PC (Windows / macOS / Linux)</summary>

```text
Tolong pandu saya jalankan pr-automation v2 di komputer lokal saya (sebutkan OS Anda) sesuai User_Manual_PR_Automation.pdf yang saya lampirkan.
1. Cara install dan menyalakan Docker Desktop.
2. Perintah membuat folder data, logs, dan profiles lalu menjalankan ghcr.io/fzrilsh/pr-automation:latest dengan --shm-size=1g.
3. Cara membuka http://localhost:8080/login dan menyelesaikan Wizard 4 langkah.
4. Cara mengatasi port 8080 yang bentrok.
```

</details>

### 4. Pasang di HP Android Lokal

<details>
<summary>Lihat template prompt HP Android (Termux + udocker)</summary>

```text
Tolong pandu saya jalankan pr-automation v2 di HP Android saya (sebutkan tipe HP dan versi Android) memakai Termux + udocker sesuai User_Manual_PR_Automation.pdf yang saya lampirkan.
1. Pastikan Termux dari F-Droid dan cek apakah HP 64-bit (uname -m).
2. Perintah pasang udocker, pull ghcr.io/fzrilsh/pr-automation:latest, buat container, dan jalankan.
3. Cara membuka http://127.0.0.1:8080/login dan ganti port jika bentrok.
4. Solusi error PRoot (--execmode=P2 atau F3) dan pengaturan baterai agar Termux tidak berhenti.
```

</details>

---

## Privasi dan Keamanan Data

- **Self-Hosted:** database SQLite (`data/pr-automation.db`, permission `0600`), stream log (`data/logs.jsonl`), dan profil browser (`profiles/`) disimpan sepenuhnya di host Anda (atau di Upstash milik Anda bila diaktifkan).
- **Kunci Ketat Akun Induk:** default **Cookie-First** (`PR_MASTER_AUTO_LOGIN="0"`) tanpa login email+password otomatis dari server, dan seluruh nilai sensitif disamarkan di halaman Pengaturan.
- **Koneksi Keluar Terbatas:** aplikasi tidak mengirim password, cookie, atau API key ke server pengembang. Koneksi keluar hanya menuju `pr.social`, `api.pr.social`, serta opsional `api.onkernel.com` (Kernel.sh) dan Upstash Redis bila Anda mengaktifkannya.

---

## Syarat dan Ketentuan

Penggunaan aplikasi ini sepenuhnya atas keputusan dan tanggung jawab Anda sendiri.

- **Risiko Akun Ditanggung Sendiri:** segala risiko pembatasan aktivitas (*action block*), pembatasan fitur, atau penangguhan akun Instagram maupun `pr.social` sepenuhnya menjadi tanggung jawab pengguna.
- **Tanpa Jaminan:** aplikasi disediakan sebagaimana adanya (*as is*) tanpa jaminan bebas gangguan dari pihak ketiga.
- **Pembebasan Tanggung Jawab:** pengembang tidak bertanggung jawab atas kerugian materiil maupun non-materiil yang timbul dari penggunaan aplikasi ini.

---

## Lisensi

Dirilis di bawah lisensi [MIT](./LICENSE) · Author: **Fazril**

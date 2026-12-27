<div align="center">

<h1>PR AUTOMATION</h1>

<p>
  <strong>Instagram Fleet Automation Engine berbasis PR.SOCIAL Official Worker API v1</strong><br />
  Dilengkapi dashboard web modern, Setup Wizard 4 langkah, SQLite WAL / Upstash Redis,<br />
  Auto-Rotate API Key, Proxy Pool, dan built-in Chromium Live View.
</p>

<p>
  <a href="./version.json"><img src="https://img.shields.io/badge/version-v2.0.0-FF6B3D?style=flat-square&labelColor=15161B" alt="Version v2.0.0" /></a>
  <a href="https://github.com/fzrilsh/pr-automation/pkgs/container/pr-automation"><img src="https://img.shields.io/badge/ghcr.io-amd64%20%7C%20arm64-4F6BF6?style=flat-square&labelColor=15161B" alt="GHCR Multi-Arch linux/amd64 and linux/arm64" /></a>
  <a href="#ringkasan-arsitektur-v2"><img src="https://img.shields.io/badge/worker%20api-PR.SOCIAL%20v1-FF6B3D?style=flat-square&labelColor=15161B" alt="PR.SOCIAL Worker API v1" /></a>
  <a href="#backup-dan-migrasi-sqlite"><img src="https://img.shields.io/badge/storage-SQLite%20WAL%20%7C%20Upstash-22C55E?style=flat-square&labelColor=15161B" alt="Storage SQLite WAL or Upstash Redis" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-4F6BF6?style=flat-square&labelColor=15161B" alt="MIT License" /></a>
</p>

<p>
  <a href="#quickstart-dengan-docker">Quickstart</a>
  &nbsp;&middot;&nbsp;
  <a href="./docs/User_Manual_PR_Automation.pdf">Buku Manual PDF</a>
  &nbsp;&middot;&nbsp;
  <a href="#ringkasan-arsitektur-v2">Arsitektur v2</a>
  &nbsp;&middot;&nbsp;
  <a href="#integrasi-monitoring-eksternal">Monitoring API</a>
  &nbsp;&middot;&nbsp;
  <a href="#panduan-setup-dengan-bantuan-ai">Setup via AI</a>
</p>

<br />

<img src="./docs/thumbnail.webp" alt="PR Automation v2 Dashboard & Mobile Fleet Showcase" width="100%" />

</div>

<br />

> [!NOTE]
> **Distribusi Resmi:** Aplikasi ini hanya didistribusikan secara resmi dalam bentuk **container image** melalui GitHub Container Registry (`ghcr.io/fzrilsh/pr-automation:latest` dan `:v2.0.0`) beserta buku manual PDF resmi pada repositori ini.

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

| Pilar | Kemampuan Utama |
| :--- | :--- |
| **Official Worker API v1** | Terhubung ke `https://api.pr.social/api/v1` dan mendukung hingga **500 akun Instagram** di bawah 1 API key (`prsa_...`) untuk sinkronisasi akun, konfirmasi akun, limit live, serta tugas Follow dan Like. |
| **1 Akun Induk (Cookie-First)** | Digunakan secara global untuk Dashboard saldo, Dompet, Surfing 24 jam, dan Create/Rotate API key. Default memakai kebijakan **Cookie-First** (`PR_MASTER_AUTO_LOGIN="0"`). Auto-login email dan password hanya aktif bila diizinkan eksplisit. Guard JWT mengunci `PR_MASTER_USER_ID` dan memberi peringatan jika cookie `kd` memuat lebih dari 1 ID (tersedia tombol override yang reset otomatis bila ID baru muncul). |
| **Mode API Key Saja (`api_only`)** | Bot tetap bisa berjalan penuh hanya dengan token `prsa_...` tanpa menempelkan cookie Akun Induk. Saldo ditampilkan sebagai estimasi lokal dari riwayat tugas. |
| **Auto-Rotate API Key** | Rotasi terjadwal otomatis (default 3 hari, rentang 1-30 hari) dengan hot-swap langsung ke seluruh worker aktif. Saat API key sudah ada (`key_exists`), tersedia pilihan **Rotate & Ambil Key Baru** atau **Tempel Key Manual**. |
| **Kelola Alamat Dompet** | Tambah dan perbarui alamat penarikan PR.SOCIAL langsung dari halaman `/wallet` (`POST /api/wallet/addresses`), lengkap dengan status `SOFTWARE_HOLD` dan `SOFTWARE_RETURN_NEEDED`. |
| **Dual-Backend Penyimpanan** | **SQLite lokal** pure Go (`data/pr-automation.db`, WAL mode, permission `0600`) sebagai default, atau **Upstash Redis** (`MGET` batching + cache 15 detik) untuk cloud. Migrasi non-destruktif `legacy_import_v1` menjaga file JSON lama tetap aman sebagai cadangan. |
| **Browser Pool & Fleet Worker** | `FleetRunner` in-process goroutine pool, Local Chromium Pool (`LOCAL_MAX_CONCURRENT`, Burst Turn Batching `3 task / 90s`), shared `KERNEL_API_KEY` dan opsi External CDP, Sticky Deterministic Profile (dengan User-Agent native browser host agar login IG tetap stabil), **Shared Dead-Target Cache** lintas akun untuk melewati target tidak tersedia tanpa membuka ulang browser, Proxy Pool sticky least-loaded, Live View untuk login IG, Heavy Media Blocking khusus headless, Auto-Prune cache profil, Staggered Start (`2-5s`), Global API Rate-Limiter, dan Jadwal Tidur Harian Acak (`4-6` jam). |
| **Keamanan Akun** | Fitur **Auto-Unfollow dihapus penuh** demi keamanan API key dan mencegah saldo beku (`frozen`). |

---

## Buku Manual

Panduan instalasi dan konfigurasi lengkap tersedia pada file PDF resmi:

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
> - Siapkan `--shm-size=1g` (atau minimal `512m`) saat memakai Browser Lokal. Perkirakan kebutuhan sekitar **350 MB RAM per slot** `LOCAL_MAX_CONCURRENT`. Untuk VPS dengan RAM terbatas (1-2 GB), gunakan `LOCAL_MAX_CONCURRENT=1`.

---

## Konfigurasi Port, RAM, dan Healthcheck

| Parameter | Nilai / Keterangan |
| :--- | :--- |
| **Default Port** | `8080` (ubah lewat `PORT` atau `WEB_PORT`) |
| **Endpoint Healthcheck** | `GET /healthz` |
| **Estimasi RAM Browser Lokal** | ~350 MB per slot Chromium (`LOCAL_MAX_CONCURRENT`, default `2`, rentang `1-10`) |
| **Tag Image Resmi** | `ghcr.io/fzrilsh/pr-automation:latest` dan `ghcr.io/fzrilsh/pr-automation:v2.0.0` |

---

## Backup dan Migrasi SQLite

Anda dapat mengunduh snapshot database SQLite yang konsisten kapan saja (termasuk saat bot aktif) melalui endpoint backup:

```bash
curl -fsS -H "Cookie: prbot_sid=<SESSION_COOKIE>" \
  -o pr-automation-backup.db \
  http://localhost:8080/api/backup/db
```

Untuk pindah VPS (atau migrasi dari setup lokal macOS ke server Linux Docker), salin file `pr-automation.db` hasil backup ke folder `data/` di server tujuan (`chmod 600`). Folder `profiles/` hanya portabel antar host dengan OS yang sama (Linux Docker ke Linux Docker); untuk migrasi lintas OS, login ulang akun IG melalui Live View di server tujuan.

---

## Integrasi Monitoring Eksternal

Tersedia endpoint read-only **`GET /api/monitoring/summary`** yang dapat diakses memakai cookie `prbot_sid` atau token khusus `MONITOR_API_TOKEN` (buat, tampilkan, salin, atau rotasi langsung dari kartu **API Monitoring & Backup Database** di halaman Pengaturan) lewat header `X-Monitor-Token: <MONITOR_API_TOKEN>` atau `Authorization: Bearer <MONITOR_API_TOKEN>`.

```bash
curl -fsS -H "X-Monitor-Token: <MONITOR_API_TOKEN>" \
  http://localhost:8080/api/monitoring/summary
```

Kode alert yang dilaporkan di array `alerts[]`:

| Kode Alert | Level | Keterangan |
| :--- | :---: | :--- |
| `master_cookie_expired` | warning | Cookie Akun Induk kedaluwarsa atau belum valid. |
| `master_kd_multi_account` | warning | Cookie `kd` memuat lebih dari 1 ID akun PR.SOCIAL (dapat di-override sementara hingga daftar ID berubah). |
| `key_rotate_failed` | warning | Rotasi otomatis API key terakhir gagal. |
| `software_return_needed` | warning | Terdapat penahanan/pengembalian saldo pada dompet PR.SOCIAL. |
| `ig_logged_out` | critical | Salah satu akun Instagram keluar dari sesi browser. |
| `ig_challenge` | critical | Salah satu akun Instagram terkena checkpoint/challenge. |
| `ig_check_failed` | warning | Pemeriksaan status akun Instagram gagal. |
| `proxy_unhealthy` | warning | Salah satu proxy dalam Proxy Pool tidak sehat. |
| `bot_stopped_unexpectedly` | warning | Fleet berhenti di luar jadwal tidur (tidak dipicu saat `fleet.status = "sleeping"`). |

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

<div align="center">

Dirilis di bawah lisensi [MIT](./LICENSE) &middot; Author: **Fazril**

</div>

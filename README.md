# pr-automation

Bot automasi follow/like/unfollow Instagram via **pr.social** dengan dashboard web modern, setup Wizard 4 langkah (Web-First), konfigurasi berbasis JSON (`data/settings.json` + `data/session.json`), dukungan multi-akun (`single` / `fallback` / `inone`), log real-time via SSE, dan auto-resume cooldown.

Distribusi resmi hanya berupa **container image** di GitHub Container Registry (`ghcr.io/fzrilsh/pr-automation:latest`) dan panduan lengkap pada buku manual PDF.

## Buku Manual (Wajib Dibaca)

📘 **Panduan lengkap pasang & jalankan dari nol hingga berjalan 24 jam:**
[`docs/User_Manual_PR_Automation.pdf`](./docs/User_Manual_PR_Automation.pdf)

Daftar isi panduan:
1. **Yang harus disiapkan** - akun PR.social wajib melalui referral `https://pr.social/?ref=d8b72f84`, API Key Kernel.sh, syarat akun Instagram, dan arsitektur JSON.
2. **Kernel.sh & syarat Instagram** - cukup ambil API Key saja (profil browser dibuat otomatis dari web).
3. **Setup awal di web** - buat password di `/login`, lalu selesaikan Wizard 4 langkah di `/onboarding` (Kernel.sh, pr.social referral gate, bio-verify Instagram, dan Live View login + matikan browser).
4. **Pasang di Render** - gratis tanpa kartu kredit + Upstash Redis & UptimeRobot agar tetap aktif 24 jam.
5. **Pasang di VPS** - tarik image GHCR & mount `/app/data` dan `/app/logs`.
6. **Laptop / PC & HP Android** - jalankan lewat Docker Desktop atau Termux + `udocker` tanpa root dan tanpa clone repo.
7. **Troubleshooting** - solusi kendala onboarding, bio-verify, JSON, dan kredit Kernel.
8. **Menu Settings di Web** - penjelasan lengkap seluruh field konfigurasi.
9. **Update image ke `latest`** - tarik image baru tanpa setup ulang.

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

## Lisensi

[MIT](./LICENSE) · Author: Fazril

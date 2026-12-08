# Panduan Deploy Bento-do Backend ke AWS EC2 (Docker Compose + PostgreSQL + HTTPS)

Stack container yang dijalankan oleh [docker-compose.yml](./docker-compose.yml):
- **`db`**: PostgreSQL 16 Alpine (inisialisasi otomatis dari [db.sql](./db.sql) pada boot pertama, data tersimpan di volume `pgdata`)
- **`api`**: Express.js (Node 22 Alpine, port internal `5000`, hanya di-bind ke `127.0.0.1:5000`)
- **`caddy`**: Reverse proxy Caddy (port `80` & `443`, otomatis mengurus sertifikat SSL Let's Encrypt jika `API_DOMAIN` diisi domain)

---

## 1. Persiapan AWS EC2

- **OS:** Ubuntu 24.04 LTS / 22.04 LTS
- **Estimasi ukuran instance (bukan dari dokumentasi asli repo):**
  - `t3.small` (2 vCPU, 2 GB RAM) nyaman untuk Node + PostgreSQL + Caddy + 1 proyek tambahan di instance yang sama.
  - Jika memakai `t3.micro` (1 GB RAM), aktifkan **swap 1–2 GB** agar proses `docker compose build` tidak kehabisan memori.
- **Security Group (Inbound Rules):**
  - `22/TCP` (SSH) — batasi ke IP Anda
  - `80/TCP` (HTTP) — `0.0.0.0/0` (diperlukan Caddy untuk redirect & verifikasi SSL)
  - `443/TCP` (HTTPS) — `0.0.0.0/0`
  - Port `5000` dan `5432` **jangan dibuka** ke publik.

---

## 2. Install Docker & Docker Compose di EC2 (Ubuntu)

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker
docker compose version
```

*(Opsional jika RAM EC2 1 GB — buat swap 2 GB terlebih dahulu:)*
```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

---

## 3. Clone Fork & Siapkan `.env`

```bash
git clone https://github.com/grantsam/bentodo-be.git
cd bentodo-be
cp .env.production.example .env
```

Generate secret acak untuk `JWT_SECRET` dan `POSTGRES_PASSWORD`:
```bash
openssl rand -hex 32   # pakai untuk JWT_SECRET
openssl rand -hex 16   # pakai untuk POSTGRES_PASSWORD
```

Edit `.env` (`nano .env`):
- `API_DOMAIN`:
  - Jika **belum** punya domain (uji coba IP EC2 dulu): biarkan `:80`.
  - Jika **sudah** punya domain (mis. `api.domainkamu.com` dengan DNS A-record mengarah ke IP publik EC2): isi `API_DOMAIN=api.domainkamu.com` agar Caddy otomatis aktifkan HTTPS.
- `POSTGRES_PASSWORD`: isi password kuat hasil `openssl`.
- `JWT_SECRET`: isi secret hasil `openssl`.
- `CLIENT_ORIGINS`: daftar origin FE yang diizinkan (mis. `https://bentodo-fe.vercel.app`, pisahkan koma jika lebih dari satu).
- `FRONTEND_URL` & `PASSWORD_RESET_URL`: sesuaikan dengan URL FE aktif.
- `EMAIL_NOTIFICATIONS_ENABLED=false`: biarkan `false` selama SMTP di-skip.

> Catatan: Jangan ubah `DB_SSL=false` selama memakai container PostgreSQL lokal dari Docker Compose ini.

---

## 4. Jalankan Stack & Verifikasi

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f api
```

Pada startup pertama:
1. Container `db` mengeksekusi [db.sql](./db.sql) lalu menjadi `healthy`.
2. Container `api` terhubung ke PostgreSQL, menjalankan `ensureOperationalTables()` (seeding 4 official templates), dan mencetak:
   - `Database connected successfully!`
   - `Bento-do API running on port 5000`
   - `Notification email dispatcher disabled.`

Cek endpoint health check dari EC2:
```bash
curl -i http://127.0.0.1:5000/
# atau lewat Caddy:
curl -i http://localhost/
```
Respons yang diharapkan: HTTP `200` dengan `"success": true`.

---

## 5. Buat / Promosikan Akun Admin (`makarayakanlah@gmail.com`)

Script `make-admin` meng-update user yang sudah terdaftar di tabel `users`:

1. Register akun `makarayakanlah@gmail.com` terlebih dahulu (lewat FE atau `curl`):
   ```bash
   curl -X POST http://127.0.0.1:5000/api/v1/auth/register \
     -H "Content-Type: application/json" \
     -d '{"email":"makarayakanlah@gmail.com","password":"GANTI_PASSWORD_KUAT","display_name":"Admin Bento-do"}'
   ```
2. Promosikan menjadi `admin`:
   ```bash
   docker compose exec api npm run make-admin -- makarayakanlah@gmail.com
   ```

---

## 6. Menjalankan Proyek Kedua di EC2 yang Sama

- **Opsi A — Memakai Caddy dari compose ini:**
  Jalankan proyek kedua di port host (mis. `127.0.0.1:3000`), buka komentar blok proyek kedua di [Caddyfile](./Caddyfile), lalu restart Caddy:
  ```bash
  docker compose restart caddy
  ```
- **Opsi B — Jika EC2 sudah memakai Nginx/Caddy di host:**
  Hapus/comment service `caddy` di [docker-compose.yml](./docker-compose.yml), lalu arahkan `proxy_pass` Nginx/Caddy host ke `http://127.0.0.1:5000`.

---

## 7. Operasional Harian (Update & Backup DB)

- **Update kode dari fork:**
  ```bash
  git pull origin main
  docker compose up -d --build api
  ```
- **Backup PostgreSQL:**
  ```bash
  docker compose exec -T db pg_dump -U bentodo bentodo > backup_$(date +%F).sql
  ```

---

## 8. Info Delegasi ke Tim Frontend (`bentodo-fe`)

Setelah `API_DOMAIN` aktif dengan **HTTPS**, teruskan ke tim FE:
1. Set environment variable build-time di Vercel:
   `NEXT_PUBLIC_API_BASE_URL=https://<API_DOMAIN>/api/v1`
   lalu lakukan **redeploy** agar masuk ke build Next.js static export (`output: 'export'`).
2. Pastikan URL/origin FE final (termasuk custom domain jika ada) sudah diinfokan agar terdaftar di `CLIENT_ORIGINS`.
3. Fitur email (`forgot-password` & deadline reminder email) sementara nonaktif karena SMTP di-skip; in-app notification tetap berjalan normal.

# Panduan Migrasi Infrastructure, CI/CD Pipeline, & Restore Database

Dokumen ini berisi langkah-langkah lengkap (end-to-end) migrasi infrastruktur Laravel/FrankenPHP dari server lama ke Tencent Cloud Lighthouse, pembuatan pipeline CI/CD via GitHub Actions, serta proses restore database MariaDB.

---

## 1. Setup SSH Key & Autentikasi Server

### Generate SSH Key Pair di Mesin Lokal
Buat key pair ED25519 baru di mesin lokal tanpa menyertakan informasi identitas spesifik:
```bash
ssh-keygen -t ed25519 -C "deploy-server-key" -f ~/.ssh/id_ed25519_server
chmod 600 ~/.ssh/id_ed25519_server
```

### Setup Public Key di Server Target (`43.153.222.111`)
Daftarkan isi `id_ed25519_server.pub` ke file `authorized_keys` milik user `ubuntu`:
```bash
mkdir -p /home/ubuntu/.ssh && chmod 700 /home/ubuntu/.ssh
echo "<ISI_PUBLIC_KEY>" >> /home/ubuntu/.ssh/authorized_keys
chmod 600 /home/ubuntu/.ssh/authorized_keys
```

### Konfigurasi GitHub Repository Secrets
Tambahkan variabel berikut pada repository GitHub (**Settings -> Secrets and variables -> Actions**):
* `SSH_PRIVATE_KEY`: Isi dari file private key `~/.ssh/id_ed25519_server`
* `SSH_HOST`: `43.153.222.111`
* `SSH_USER`: `ubuntu`

---

## 2. Autentikasi & Setup GitHub Container Registry (GHCR)

### Generate Personal Access Token (PAT)
1. Buka **GitHub Settings -> Developer Settings -> Personal Access Tokens -> Tokens (classic)**.
2. Generate token baru dengan scope:
   * `write:packages`
   * `read:packages`
   * `delete:packages`

### Simpan Kredensial ke GitHub Secrets
Tambahkan secret baru:
* `GHCR_TOKEN`: Token PAT yang telah dibuat.
* `GHCR_USERNAME`: Username GitHub pembuat/pemilik repository.

---

## 3. Setup Server Tencent Cloud Lighthouse (`43.153.222.111`)

### Konfigurasi Firewall Console
Tambahkan aturan **Allow** pada Firewall Tencent Cloud Lighthouse untuk port berikut:
* `Port 22` (TCP) - Akses SSH
* `Port 80` (TCP) - HTTP & ACME HTTP-01 Challenge
* `Port 443` (TCP) - HTTPS Engine (FrankenPHP/Caddy)

### Install Docker Engine & Docker Compose Plugin
Jalankan perintah berikut di server Ubuntu:
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker ubuntu
```

### Setup Direktori Proyek & Environment
Buat folder kerja serta file konfigurasi runtime:
```bash
sudo mkdir -p /var/www/uang-gue
sudo chown -R ubuntu:ubuntu /var/www/uang-gue
cd /var/www/uang-gue
```
Siapkan file `.env` dan `compose.prod.yml` pada direktori tersebut.

---

## 4. Konfigurasi CI/CD Pipeline (`.github/workflows/deploy.yml`)

### Process & Workflow Iteration
1. **Iterasi & Testing di Branch `development`:**
   * Awalnya trigger workflow diatur untuk mendengarkan push pada branch `development` (`branches: [ main, development ]`).
   * Seluruh pengujian pipeline (`deploy.yml`), konfigurasi build image, dan perintah SSH deployment disempurnakan melalui proses *trial and error* langsung di branch `development`.

2. **Kunci Trigger ke Branch `main`:**
   * Setelah alur deployment dikonfirmasi stabil, trigger diubah agar hanya berjalan pada branch `main`:
     ```yaml
     on:
       push:
         branches: [ main ]
     ```
   * Perubahan workflow di-merge dari branch `development` ke `main` via Pull Request (PR).

3. **Build, Push ke GHCR, & Deploy via SSH:**
   * Workflow melakukan autentikasi ke `ghcr.io`.
   * Melakukan build dan push image Docker: `ghcr.io/<GHCR_USERNAME>/uang-gue-api:latest`.
   * Melakukan koneksi SSH ke server Tencent menggunakan `SSH_PRIVATE_KEY`.
   * Membuka folder `/var/www/uang-gue` lalu mengeksekusi `docker compose -f compose.prod.yml pull` dan `docker compose -f compose.prod.yml up -d --remove-orphans`.

---

## 5. DNS Pointing, SSL/TLS, & Shutdown Server Lama

### Pointing DNS & Sertifikat SSL/TLS
1. Pastikan A Record domain `api.uanggue.my.id` sudah mengarah ke IP `43.153.222.111`.
2. Restrukturasi/restart container `app` di server Tencent untuk memicu penerbitan sertifikat Let's Encrypt oleh FrankenPHP:
   ```bash
   cd /var/www/uang-gue
   docker compose -f compose.prod.yml restart app
   ```
3. Cek log container untuk memastikan status penerbitan TLS:
   ```bash
   docker compose -f compose.prod.yml logs app --tail=30
   ```
   *Status: `certificate obtained successfully`.*

### Penghentian Server Lama (DigitalOcean `146.190.99.119`)
Matikan seluruh layanan container pada instance lama:
```bash
cd /root/uang-gue
docker compose -f compose.prod.yml down
```

---

## 6. Transfer File Dump & Restore Database

### Transfer File SQL via SCP
Kirim file dump database dari mesin lokal ke direktori home user `ubuntu` di server:
```bash
scp -i ~/.ssh/id_ed25519_server ~/uanggue-api/uang-gue.sql ubuntu@43.153.222.111:/home/ubuntu/uang-gue.sql
```

### Import Data ke Container MariaDB
Pindahkan file dump ke folder proyek dan jalankan import ke container MariaDB (`uang-gue-mysql-1`):
```bash
sudo mv /home/ubuntu/uang-gue.sql /var/www/uang-gue/uang-gue.sql
cd /var/www/uang-gue

# Ambil kredensial DB dari file .env
grep -E '^(DB_DATABASE|DB_USERNAME|DB_PASSWORD)=' .env

# Eksekusi Restore
docker exec -i uang-gue-mysql-1 mariadb -u"<DB_USERNAME>" -p"<DB_PASSWORD>" "<DB_DATABASE>" < /var/www/uang-gue/uang-gue.sql
```

### Verifikasi Akhir & Cleanup
1. Verifikasi tabel dan data telah berhasil di-import:
   ```bash
   docker exec -i uang-gue-mysql-1 mariadb -u"<DB_USERNAME>" -p"<DB_PASSWORD>" -e "USE <DB_DATABASE>; SHOW TABLES;"
   ```
2. Hapus file `.sql` sementara di server:
   ```bash
   rm /var/www/uang-gue/uang-gue.sql
   ```
3. Pengujian akhir via API client (Postman) mengonfirmasi endpoint server berjalan normal 100%.
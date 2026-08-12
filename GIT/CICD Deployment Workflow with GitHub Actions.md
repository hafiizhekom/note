# CI/CD Deployment Workflow with GitHub Actions

Dokumen ini berisi penjelasan alur otomatisasi rilis (CI/CD) menggunakan GitHub Actions, hubungannya dengan alur Git Branching yang telah disepakati sebelumnya, serta panduan konfigurasi **Secrets** pada GitHub.

---

## 1. Hubungan dengan [[Git BranchiIng Strategi & Deployment Workflow]]

Sesuai dengan dokumen Git Branching Strategy:
- Workflow ini ter-trigger secara otomatis ketika ada **Push atau PR yang di-merge ke branch `main` / `prod`**.
- Merupakan bagian dari **Langkah 6 (Release ke Production)** di mana setelah PR dari `dev` atau `staging` disetujui dan di-merge ke `main`, seluruh proses pengujian, pembentukan *container image*, pengunggahan ke *registry*, hingga *deployment* ke server Production dilakukan secara otomatis oleh Runner.

---

## 2. Penjelasan Alur Workflow CI/CD Step-by-Step

Workflow `.github/workflows/deploy.yml` melakukan tugas-tugas berikut secara berurutan:

```
[ Push to main ] ➔ [ Build & Test Image ] ➔ [ Push to DO Registry ] ➔ [ Copy Compose Config ] ➔ [ SSH Deploy to Server ]
```

### Rincian Step:
1. **Trigger (`on: push: branches: [ main ]`)**
   - Pipeline aktif otomatis saat ada *commit* baru atau *merge* yang masuk ke branch `main`.
2. **Checkout Code (`actions/checkout@v4`)**
   - Mengambil seluruh *source code* dari repositori ke dalam runner GitHub Actions.
3. **Set up Docker Buildx (`docker/setup-buildx-action@v3`)**
   - Menyiapkan *builder* Docker tingkat lanjut untuk proses pemuatan (*build*) image.
4. **Build & Test Image**
   - Membangun Docker Image lokal `uanggue-prod:latest`.
   - Menjalankan pengujian singkat (`php artisan --version`) di dalam container untuk memastikan image tidak *corrupt* atau merusak dependency PHP/Laravel.
5. **Login DigitalOcean Registry**
   - Melakukan autentikasi ke DigitalOcean Container Registry menggunakan token yang disimpan di `secrets.DIGITALOCEAN_TOKEN`.
6. **Push Image to Registry**
   - Memberi *tag* resmi `registry.digitalocean.com/uang-gue-registry/api:latest` pada image.
   - Mengunggah (*push*) image ke DigitalOcean Container Registry.
7. **Copy `compose.prod.yml` to Server (`appleboy/scp-action@v0.1.7`)**
   - Mengirimkan file konfigurasi `compose.prod.yml` terbaru dari repositori ke server Production via SCP pada direktori `/root/uang-gue/`.
8. **Deploy via SSH (`appleboy/ssh-action@v1.0.3`)**
   - Terhubung langsung ke server via SSH lalu mengeksekusi perintah berikut:
     - Login ke DigitalOcean Registry di sisi server.
     - Melakukan `docker compose pull` untuk mengunduh image aplikasi versi paling baru.
     - Menjalankan `docker compose up -d --force-recreate` agar container lama diganti secara mulus dengan image baru.
     - Menjalankan migrasi database otomatis: `php artisan migrate --force`.
     - Melakukan pembersihan image lama (`docker image prune -f`) agar penyimpanan server/droplet tidak penuh.

---

## 3. Konfigurasi GitHub Secrets

Untuk menjalankan workflow ini tanpa mengekspos kredensial sensitif di dalam kode, buat nilai-nilai berikut di GitHub Repository.

### Cara Memasang Secrets di GitHub:
1. Buka Repositori GitHub Anda.
2. Pilih menu **Settings** > **Secrets and variables** > **Actions**.
3. Klik tombol **New repository secret**.
4. Masukkan **Name** dan **Secret** sesuai daftar di bawah ini.

### Daftar Secrets yang Dibutuhkan:

| Secret Name | Deskripsi & Contoh Nilai |
| :--- | :--- |
| `DIGITALOCEAN_TOKEN` | Personal Access Token dari DigitalOcean yang memiliki akses *Read/Write* ke Container Registry (`dop_v1_...`). |
| `SERVER_IP` | Alamat IP publik dari server/droplet Production Anda (misal: `103.170.xx.xx`). |
| `SSH_PRIVATE_KEY` | *Private Key* SSH dari komputer lokal atau CI/CD yang public key-nya sudah didaftarkan pada `/root/.ssh/authorized_keys` di server. |

---

## 4. Kode Contoh Pipeline (`.github/workflows/deploy.yml`)

```yaml
name: Build and Push to Registry

on:
  push:
    branches: [ main ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build and Test Image
        run: |
          docker build -t uanggue-prod:latest .
          # Test apakah PHP jalan di dalam image
          docker run --rm uanggue-prod:latest php artisan --version

      - name: Log in to DigitalOcean Container Registry
        uses: digitalocean/action-doctl@v2
        with:
          token: ${{ secrets.DIGITALOCEAN_TOKEN }}

      - name: Docker Login to DigitalOcean Registry
        run: echo ${{ secrets.DIGITALOCEAN_TOKEN }} | docker login registry.digitalocean.com -u ${{ secrets.DIGITALOCEAN_TOKEN }} --password-stdin

      - name: Push image to DigitalOcean Container Registry
        run: |
          docker tag uanggue-prod:latest registry.digitalocean.com/uang-gue-registry/api:latest
          docker push registry.digitalocean.com/uang-gue-registry/api:latest

      - name: Copy compose.prod.yml to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SERVER_IP }}
          username: root
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "compose.prod.yml"
          target: "/root/uang-gue/"

      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SERVER_IP }}
          username: root
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            set -e
            cd /root/uang-gue

            # Definisiin nama image buat Docker Compose
            export DOCKER_IMAGE_NAME=registry.digitalocean.com/uang-gue-registry/api

            # Login registry di server agar bisa tarik image terbaru
            echo ${{ secrets.DIGITALOCEAN_TOKEN }} | docker login registry.digitalocean.com -u ${{ secrets.DIGITALOCEAN_TOKEN }} --password-stdin
            
            # Tarik "kaleng" aplikasi terbaru
            docker compose -f compose.prod.yml pull
            
            # Jalankan aplikasi. --force-recreate memastikan container lama diganti yang baru.
            docker compose -f compose.prod.yml up -d --force-recreate

            # Jalankan migrate setelah container up
            docker compose -f compose.prod.yml exec -T app php artisan migrate --force
            
            # Cleanup image lama biar storage droplet gak penuh
            docker image prune -f
```
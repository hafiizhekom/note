# Panduan Setup Graphify (Docker) Secara Global untuk OpenCode V2 & 9Router

> **Acuan Cepat:**
> - **Read Graphify:** **Otomatis** via aturan di `AGENTS.md` (+ Graphify MCP).
> - **Write Graphify:** **Otomatis (konfirmasi dulu)** via aturan di `AGENTS.md` setelah perubahan struktur besar, **& manual** pakai command `/graphify-update` (`code` / `full`).

Panduan ini merangkum langkah-langkah setup **Graphify** menggunakan **Docker** (tanpa perlu instalasi Python di sistem lokal/WSL) agar langsung terintegrasi secara global dengan **OpenCode V2** dan **9Router** di semua proyek.

> **Prasyarat:**
>
> * OpenCode **V2** sudah terpasang dan dikonfigurasi dengan provider `9router` di `~/.config/opencode/opencode.json`.
>
> * 9Router sudah aktif berjalan secara lokal (contoh port default: `<port>` / `20128`).
>
> * Docker daemon aktif di WSL/Linux.

## 1. Buat `Dockerfile` dan Build Image Graphify

Buat folder khusus untuk menyimpan `Dockerfile` (misalnya di `~/docker-tools/graphify`), lalu sertakan extra `mcp`, `openai`, dan `sql` agar mendukung MCP server, backend OpenAI-compatible (9Router), serta parsing file `.sql`.

```bash
mkdir -p ~/docker-tools/graphify
cd ~/docker-tools/graphify

cat << 'EOF' > Dockerfile
FROM python:3.11-slim

WORKDIR /workspace

RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir "graphifyy[mcp,openai,sql]"

ENTRYPOINT ["graphify"]
EOF

docker build -t graphify-local:latest .
```

**Verifikasi:**

```bash
docker run --rm graphify-local:latest --help
```

Pastikan terminal menampilkan menu bantuan Graphify tanpa error.

## 2. Buat Wrapper Global di `/usr/local/bin/`

Wrapper script membuat perintah `graphify` dan `graphify-mcp` bisa dipanggil dari direktori proyek mana pun dan otomatis me-mount folder saat ini (`$(pwd)`) ke `/workspace` di dalam container.

Kita menggunakan `--network=host` agar container selalu bisa menjangkau 9Router di `http://localhost:<port>/v1`.

### A. Wrapper CLI (`graphify`)

```bash
cat << 'EOF' > /usr/local/bin/graphify
#!/usr/bin/env bash
exec docker run --rm \
  --network=host \
  -e GRAPHIFY_BACKEND="${GRAPHIFY_BACKEND:-none}" \
  -e OPENAI_BASE_URL="${OPENAI_BASE_URL:-http://localhost:20128/v1}" \
  -e OPENAI_API_KEY="${OPENAI_API_KEY:-YOUR_9ROUTER_API_KEY}" \
  -e OPENAI_MODEL="${OPENAI_MODEL:-YOUR_FAST_MODEL_OR_COMBO}" \
  -v "$(pwd):/workspace" \
  graphify-local:latest "$@"
EOF
chmod +x /usr/local/bin/graphify
```

*(Sesuaikan `YOUR_9ROUTER_API_KEY`, `YOUR_FAST_MODEL_OR_COMBO`, dan port `20128` dengan konfigurasi 9Router Anda).*

### B. Wrapper MCP Server (`graphify-mcp`)

Gunakan flag `-i` (tanpa `-t`) agar protokol JSON-RPC `stdin/stdout` antara OpenCode dan container tidak rusak.

```bash
cat << 'EOF' > /usr/local/bin/graphify-mcp
#!/usr/bin/env bash
exec docker run --rm -i \
  --network=host \
  -e OPENAI_BASE_URL="${OPENAI_BASE_URL:-http://localhost:20128/v1}" \
  -e OPENAI_API_KEY="${OPENAI_API_KEY:-YOUR_9ROUTER_API_KEY}" \
  -v "$(pwd):/workspace" \
  --entrypoint graphify-mcp \
  graphify-local:latest "$@"
EOF
chmod +x /usr/local/bin/graphify-mcp
```

**Verifikasi:**

```bash
ls -la /usr/local/bin/graphify*
graphify --help
```

## 3. Daftarkan MCP Server ke Konfigurasi Global OpenCode V2

Backup terlebih dahulu konfigurasi yang sudah ada, lalu tambahkan blok `mcp.servers.graphify` ke dalam `~/.config/opencode/opencode.json` (format native OpenCode V2) tanpa menimpa konfigurasi `provider` 9Router maupun `plugins`.

```bash
cp ~/.config/opencode/opencode.json ~/.config/opencode/opencode.json.bak
```

Contoh isi `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "9router": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "9Router",
      "options": {
        "baseURL": "http://localhost:20128/v1",
        "apiKey": "YOUR_9ROUTER_API_KEY"
      },
      "models": {
        "my-combo": {
          "name": "My Combo (9Router)"
        },
        "fast-combo": {
          "name": "Fast Combo (9Router)"
        }
      }
    }
  },
  "model": "9router/my-combo",
  "plugins": ["superpowers@git+https://github.com/obra/superpowers.git"],
  "mcp": {
    "servers": {
      "graphify": {
        "type": "local",
        "command": ["/usr/local/bin/graphify-mcp"],
        "environment": {
          "OPENAI_BASE_URL": "http://localhost:20128/v1",
          "OPENAI_API_KEY": "YOUR_9ROUTER_API_KEY"
        }
      }
    }
  }
}
```

**Verifikasi:**

```bash
opencode mcp list
```

Output yang diharapkan:

```text
✓ graphify  connected
```

*(Catatan: Pada OpenCode V2, terkadang panggilan `opencode mcp list` pertama setelah perubahan config menampilkan `No MCP servers configured` karena cold-start. Tunggu beberapa detik lalu jalankan ulang perintahnya).*

## 4. Konfigurasi `AGENTS.md` (Wajib agar Hemat Konteks)

OpenCode tidak otomatis memprioritaskan `graphify-out/` meskipun MCP `graphify` berstatus `connected`. Tanpa instruksi eksplisit, agen tetap akan menggunakan `grep`/`glob` dan membaca banyak file kode sekaligus.

Tambahkan aturan berikut ke **`~/.config/opencode/AGENTS.md`** (berlaku global di semua proyek):

```bash
cat << 'EOF' >> ~/.config/opencode/AGENTS.md

## Graphify
- If `graphify-out/` exists in the current project, use Graphify MCP tools (`query_graph`, `get_neighbors`, `affected`, `shortest_path`) or inspect `graphify-out/GRAPH_REPORT.md` first before running broad file searches or reading many raw source files.
- Open only the specific source files identified by Graphify as relevant to the task.
- **Update rule:** Always default to `graphify <path> --code-only` (AST only, zero LLM cost) diikuti `graphify cluster-only <path>` untuk menghasilkan `GRAPH_REPORT.md` (default `<path>` = `.` jika tidak ditentukan). Never run full/semantic extraction (without `--code-only`) unless explicitly requested. After major structural changes (adding/deleting/renaming files or large refactors), ask briefly before running an update: *"Perubahan strukturnya cukup besar — mau update `graphify-out/` sekarang (`--code-only`)?"*
EOF
```

*(Anda juga bisa menyalin blok `## Graphify` yang sama ke `AGENTS.md` di root proyek tertentu jika ingin aturan khusus di repo tersebut).*

## 5. Custom Command `/graphify-update` (Opsional)

Karena Graphify hanya menjalankan perintah CLI (tanpa template penulisan catatan), Anda **tidak memerlukan `SKILL.md`** khusus. Namun, jika ingin shortcut praktis untuk memicu rebuild dari dalam OpenCode, buat custom command di **`~/.config/opencode/commands/graphify-update.md`**:

```bash
mkdir -p ~/.config/opencode/commands

cat << 'EOF' > ~/.config/opencode/commands/graphify-update.md
---
description: Rebuild/update graphify-out/ untuk project aktif (default --code-only)
---
Jalankan update Graphify di root project aktif.

- **Target path:** ambil path dari argumen jika diberikan; jika tidak diberikan, gunakan `.` (root project aktif).
- **Mode:** gunakan `$ARGUMENTS` jika diberikan:
  - kosong atau `code`: jalankan `graphify <target> --code-only` (default, AST only, 0 token LLM), lalu lanjutkan dengan `graphify cluster-only <target>` untuk menghasilkan `GRAPH_REPORT.md`.
  - `full`: jalankan `GRAPHIFY_BACKEND=openai graphify <target>` (tanpa `--code-only`, termasuk dokumen non-kode/semantik via LLM) hanya jika memang diminta.
- Jika `<target>/graphify-out/` belum ada, beri tahu bahwa ini build awal.
- Setelah selesai, laporkan secara singkat jumlah file/node atau status keberhasilan update.
EOF
```

**Contoh Pemakaian:**

* `/graphify-update` atau `/graphify-update code` → menjalankan mode **`--code-only`** (cepat, lokal AST, tanpa kuota AI).

* `/graphify-update full` → menjalankan mode **penuh** (kode + dokumen non-kode/semantik menggunakan LLM).

## 6. Cara Penggunaan Sehari-hari

### A. Bangun *Knowledge Graph* Pertama Kali

Masuk ke root direktori proyek Anda, lalu jalankan perintah sesuai fase/kebutuhan:

* **Mode Kode Saja (Default harian — cepat, lokal AST, tanpa kuota AI):**

  ```bash
  cd <project-path>
  graphify . --code-only
  ```

* **Mode Hybrid (Kode via AST + banyak dokumen `.md`/`PLANS.md`/`SPEC.md`/PDF via 9Router):**

  ```bash
  cd <project-path>
  GRAPHIFY_BACKEND=openai graphify .
  ```

Setelah selesai, folder `graphify-out/` akan terbentuk di dalam proyek (berisi `graph.json`, `GRAPH_REPORT.md`, dll.). Tidak perlu Docker named volume khusus karena data tersimpan langsung di masing-masing folder proyek via bind mount.

### B. Cara Menjaga `graphify-out/` Tetap Update

Server MCP `graphify` hanya bersifat **baca/query**, tidak otomatis memantau perubahan file. Pilih salah satu metode berikut:

1. **Manual di terminal (paling terkontrol):** Jalankan `graphify . --code-only` atau `graphify update .` setelah menyelesaikan fitur atau perubahan struktur besar.

2. **Git Hook otomatis:** Jalankan `graphify hook install` di dalam repo agar graph ter-update saat `post-commit` / `post-checkout`.

3. **Lewat OpenCode:** Berkat aturan di `AGENTS.md`, agen akan meminta konfirmasi singkat setelah refactor besar, atau Anda bisa langsung memanggil `/graphify-update` (default `--code-only`) atau `/graphify-update full`.

### C. Membuka dan Memakai di OpenCode

1. Jalankan `opencode` dari root proyek yang sudah memiliki `graphify-out/`. Container `graphify-mcp` akan otomatis menyala (*ephemeral* via `docker run --rm -i`) dan otomatis dihapus saat sesi OpenCode ditutup.

2. Karena aturan `AGENTS.md` sudah terpasang, Anda bisa langsung memberi prompt seperti biasa. Untuk tugas lintas-modul yang kompleks, Anda tetap bisa menekankan di prompt:

   * *"Cek relasi dan dampaknya via Graphify dulu sebelum mengubah kode..."*

   * *"Implementasikan fitur X sesuai `SPEC.md`, cari file terkait lewat Graphify dulu."*

## 7. Catatan `.gitignore`

* **Solo developer:** Tambahkan `graphify-out/` ke `.gitignore`.

* **Kolaborasi tim:** Anda bisa mem-push hasil utama (`graph.json`, `graph.html`, `GRAPH_REPORT.md`), namun tetap abaikan file lokal berikut:

  ```text
  graphify-out/manifest.json
  graphify-out/cost.json
  ```
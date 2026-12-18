# Panduan Setup Obsidian Memory Vault untuk OpenCode (Universal Guide)

> **Acuan Cepat:**
>
> * **Deteksi Vault Path:**
>   `AGENTS.md` otomatis mengecek `<vault-root>/<project-name>/index.md` atau path di `AGENTS.md` lokal saat buka proyek dan bertanya sekali jika belum ada.
> * **Init** *(buat vault & `index.md` jika belum ada)*:
>   * **Otomatis setelah user menjawab prompt awal:** `AGENTS.md` memanggil `SKILL.md` untuk membuat struktur folder dan `index.md`.
>   * **Manual:** Dijalankan lewat Command `/obsidian-init` dan memakai format dari `SKILL.md`.
> * **Read:**
>   `AGENTS.md` otomatis mengikuti urutan baca dari Graphify, lalu Obsidian (`index.md` beserta `[[wikilinks]]` yang relevan), baru ke source code.
> * **Update/Write Decision (ADR):**
>   * **Proaktif:** `AGENTS.md` meminta konfirmasi setelah ada keputusan besar dan menulis ADR memakai template di `SKILL.md`.
>   * **Manual:** Dipicu lewat Command `/obsidian-decision` dan memakai template di `SKILL.md`.
> * **Update/Write Log:**
>   * **Manual (command):** Dipicu lewat Command `/obsidian-log` dan memakai template di `SKILL.md`.
>   * **Manual (chat):** Diminta langsung di chat saat ingin menutup sesi/fitur dan memakai template di `SKILL.md` *(auto-log dilarang di `AGENTS.md`)*.

> **Disclaimer:**
>
> Panduan ini dirancang untuk **dipakai berbarengan dengan Graphify (`--code-only`)**, bukan sebagai pengganti Graphify.
>
> Aturan di `AGENTS.md` menerapkan *tiered reading order*: **1) Graphify** untuk struktur/dampak kode, **2) Obsidian** untuk memori keputusan & konteks sesi, dan **3) Source code** untuk file yang benar-benar relevan. Jika Anda belum menggunakan Graphify, cukup sesuaikan atau hapus poin 1 pada blok `Context & Memory Order`.

Panduan ini menjelaskan cara menyiapkan **Obsidian** sebagai *declarative & episodic memory* (memori keputusan arsitektur dan log sesi) yang terintegrasi langsung dengan **OpenCode** tanpa memerlukan plugin tambahan, database, atau MCP server.

Vault disimpan **di luar folder proyek** (terpusat di satu direktori) agar tidak mengotori repo Git, aman dari hapus/reclone repo, dan bisa dibuka langsung lewat aplikasi Obsidian Desktop maupun diakses oleh agen CLI (OpenCode, Claude Code, dll.).

* **Contoh Lokasi Proyek (Repo):** `<repo-path>` (mis. `/path/to/projects/<project-name>`)

* **Contoh Lokasi Vault Root:** `<vault-root>` (mis. `/path/to/obsidian/dev-brain`)

  * Folder proyek di dalam vault: `<vault-root>/<project-name>`

## 1. Buat Folder Vault di Luar Folder Proyek

Buat struktur folder vault terpusat (jika memakai WSL + Windows, taruh di drive Windows seperti `/mnt/d/obsidian/dev-brain` agar bisa dibuka langsung dari aplikasi Obsidian Desktop di Windows):

```bash
mkdir -p <vault-root>/<project-name>/{decisions,logs}
```

### Membuka di Obsidian Desktop

1. Buka aplikasi **Obsidian**.
2. Pilih **Open folder as vault**.
3. Arahkan ke `<vault-root>` (mis. `D:\obsidian\dev-brain` atau `~/obsidian/dev-brain`) sehingga semua proyek berada dalam satu vault yang sama.

## 2. Struktur Folder Vault (Konvensi MOC, ADR & Session Log)

Dengan struktur ini, setiap proyek memiliki foldernya sendiri di dalam `<vault-root>/`:

```text
<vault-root>/
└── <project-name>/
    ├── index.md              # MOC (Map of Content) pintu masuk proyek
    ├── decisions/            # ADR (Architecture Decision Record)
    │   └── decision-example-slug.md
    └── logs/                 # Session / work log bertanggal
        └── YYYY-MM-DD-example-topic.md
```

### Aturan Penulisan `[[wikilinks]]`

* **1 topik = 1 file** agar agen hanya membaca catatan yang relevan (*on-demand*).
* Gunakan nama file **`kebab-case`** yang spesifik (mis. `decision-auth-strategy.md`, bukan `auth.md`).
* Gunakan **alias (`|`)** agar kalimat tetap enak dibaca: `[[decision-auth-strategy|Auth Strategy]]`.
* Gunakan **anchor `#Heading`** bila hanya merujuk satu bagian spesifik: `[[<project-name>/index#API Contract]]`.
* Hindari me-link kata terlalu umum seperti `[[API]]` atau `[[bug]]`.

## 3. Konfigurasi Global `AGENTS.md` (Ramping & Hemat Token)

Agar tidak membebani *context window* di setiap turn, `AGENTS.md` hanya menyimpan aturan pemicu ringkas (urutan baca 3 lapis, cek vault pertama kali, dan konfirmasi sebelum menulis ADR). Semua detail format dan template dipindahkan ke skill `obsidian-vault` yang dimuat *on-demand*.

Tambahkan blok berikut ke **`~/.config/opencode/AGENTS.md`** *(ganti `<vault-root>` dengan path vault Anda)*:

```bash
cat << 'EOF' >> ~/.config/opencode/AGENTS.md

## Context & Memory Order
1. **Code structure & impact:** Check `graphify-out/` via Graphify MCP (`query_graph`, `get_neighbors`, `affected`, `shortest_path`) or `GRAPH_REPORT.md` first before broad searches. Do not wait for Graphify to index `docs/superpowers/` or `SPEC.md`/`PLANS.md`; read those markdown files directly when relevant.
2. **Project decisions & context:** Check `<vault-root>/<project-name>/index.md` and follow only relevant `[[wikilinks]]`.
3. **Source code:** Open only the specific files identified by steps 1–2.

## Obsidian Vault Rules
Default vault root: `<vault-root>`

- **First-time check:** When starting in a new project folder, check if `<vault-root>/<project-name>/index.md` exists (or a vault path is defined in local `AGENTS.md`). If neither exists, ask once: *"Apakah project ini punya Obsidian vault? Jika ya, di path mana?"* Do not re-ask if declined.
- **ADR confirmation:** When a major architectural decision is finalized (stack, schema, API contract, trade-off), ask briefly before writing: *"Mau keputusan ini dicatat ke `decisions/` Obsidian dan di-link ke `index.md`?"*
- **On-demand formatting:** Whenever creating or updating `index.md`, `decisions/`, or `logs/`, load and follow the `obsidian-vault` skill.
- **No auto-log:** Only write session logs when the user runs `/obsidian-log` or explicitly asks.
EOF
```

## 4. Buat Skill `obsidian-vault` (`SKILL.md`)

Seluruh bagian `Folder Structure`, `Conventions`, `Templates`, dan `Guardrails` berada **di dalam file `SKILL.md`**. OpenCode hanya memuatnya ketika diperlukan (saat inisialisasi vault, mencatat ADR, atau membuat session log).

````bash
mkdir -p ~/.config/opencode/skills/obsidian-vault

cat << 'EOF' > ~/.config/opencode/skills/obsidian-vault/SKILL.md
---
name: obsidian-vault
description: Manage an external Obsidian dev-brain vault (MOC index.md, ADR decisions/, and session logs/) using YAML frontmatter and wikilinks. Use when initializing a project vault, recording architectural decisions, or writing session logs.
---

# Obsidian Vault Management

Default vault root: `<vault-root>/<project-name>/`  
(Always use the project's configured vault path if specified in local `AGENTS.md` or `$ARGUMENTS`.)

## Folder Structure
```text
<vault>/
├── index.md      # Map of Content (MOC) — entry point
├── decisions/    # ADR files (kebab-case.md)
└── logs/         # Session logs (YYYY-MM-DD-topic.md)
```

## Conventions
- Filenames: strictly `kebab-case.md`.
- Always use `[[wikilinks]]` for internal links (use aliases like `[[decisions/auth-strategy|Auth Strategy]]` when helpful).
- Keep notes concise and factual. **Never** paste long code diffs or full terminal output.
- Whenever a new note is created in `decisions/` or `logs/`, add its `[[wikilink]]` to `index.md`.

## Templates

### 1. `index.md` (MOC)
```markdown
---
type: moc
tags: [project, <project-name>, moc]
updated: YYYY-MM-DD
---
# <Project Name>

Repo: `<repo-path>`  
Ringkasan singkat proyek.

## Arsitektur & Keputusan
- [[decisions/<slug>|<Judul Singkat>]]

## Session Logs
- [[logs/YYYY-MM-DD-<topic>]]
```

### 2. `decisions/<slug>.md` (ADR)
```markdown
---
type: decision
tags: [decision, <project-name>]
status: accepted
date: YYYY-MM-DD
---
# Keputusan: <Judul Keputusan>

Terkait: [[index]]

## Context
Masalah atau kebutuhan yang memicu keputusan ini.

## Decision
Pilihan teknis yang diambil.

## Consequences
Dampak positif dan trade-off utama.
```

### 3. `logs/YYYY-MM-DD-<topic>.md` (Session Log)
```markdown
---
type: log
tags: [log, <project-name>]
project: <project-name>
date: YYYY-MM-DD
---
# <Judul Sesi>

Terkait: [[index]]

## Ringkasan
1–2 kalimat progres utama sesi ini.

## Yang Diubah
- Daftar file/komponen penting yang diubah.

## Keputusan / Temuan
- Poin penting atau referensi ke `decisions/` jika ada.

## Next / Belum Selesai
- [ ] Tindak lanjut berikutnya.
```

## Guardrails
- Do not store session logs or decisions inside `graphify-out/`.
- Always ask confirmation before creating a new ADR unless the user explicitly requested it.
EOF
````

## 5. Buat 3 Custom Command Tipis (Shortcut ke Skill)

Karena LLM tidak bisa mengetahui kapan Anda akan menutup terminal, jangan mengandalkan *session-end hook* otomatis. Sebagai gantinya, buat tiga custom command tipis di `~/.config/opencode/commands/` yang langsung memanggil skill `obsidian-vault`.

```bash
mkdir -p ~/.config/opencode/commands
```

### A. Command `/obsidian-init` (Inisialisasi Vault & `index.md`)

```bash
cat << 'EOF' > ~/.config/opencode/commands/obsidian-init.md
---
description: Inisialisasi struktur Obsidian vault (index.md, decisions/, logs/) untuk project aktif
---
Gunakan skill `obsidian-vault` untuk menginisialisasi vault proyek aktif.

- Target path: gunakan `$ARGUMENTS` jika diberikan; jika kosong gunakan `<vault-root>/<project-name>`.
- Buat folder `decisions/` dan `logs/` jika belum ada.
- Buat `index.md` menggunakan template MOC (ambil deskripsi singkat dari `README.md` atau `graphify-out/GRAPH_REPORT.md` jika tersedia).
- Tampilkan ringkasan path file yang berhasil dibuat.
EOF
```

### B. Command `/obsidian-decision` (Catat ADR & Update `index.md`)

```bash
cat << 'EOF' > ~/.config/opencode/commands/obsidian-decision.md
---
description: Catat keputusan arsitektur (ADR) ke decisions/ Obsidian dan tautkan ke index.md
---
Gunakan skill `obsidian-vault` untuk mencatat keputusan arsitektur (ADR) di vault proyek aktif (`<vault-root>/<project-name>`).

- Judul/slug: gunakan `$ARGUMENTS` jika diberikan; jika kosong, ambil ringkasan singkat keputusan utama dari konteks sesi ini dan ubah ke `kebab-case`.
- Jika `index.md` atau folder `decisions/` belum ada di vault proyek aktif, buatkan dulu mengikuti template di skill `obsidian-vault`.
- Tulis file baru di `decisions/<slug>.md` sesuai template ADR (`type: decision`, `tags`, `status: accepted`, `date`, serta bagian `Context`, `Decision`, dan `Consequences`).
- Tambahkan tautan `[[decisions/<slug>|<Judul Singkat>]]` di bagian `## Arsitektur & Keputusan` pada `index.md`.
- Tampilkan path file ADR yang baru dibuat.
EOF
```

### C. Command `/obsidian-log` (Tulis Session Log & Update `index.md`)

```bash
cat << 'EOF' > ~/.config/opencode/commands/obsidian-log.md
---
description: Catat ringkasan sesi ke logs/ Obsidian dan tautkan ke index.md
---
Gunakan skill `obsidian-vault` untuk mencatat session log dari sesi ini.

- Topik/slug: gunakan `$ARGUMENTS` jika diberikan; jika kosong buat slug `kebab-case` singkat berdasarkan pekerjaan utama di sesi ini.
- Jika `index.md` belum ada di vault proyek aktif, buatkan dulu dengan template MOC.
- Tulis file baru di `logs/YYYY-MM-DD-<topic>.md` sesuai template Session Log (tanpa diff kode panjang).
- Tambahkan `[[logs/YYYY-MM-DD-<topic>]]` di bagian paling atas `## Session Logs` pada `index.md`.
- Tampilkan link/path catatan yang baru dibuat.
EOF
```

## 6. Alur Penggunaan Sehari-hari

1. **Saat membuka proyek baru (belum ada vault):**

   Agen akan bertanya sekali apakah proyek ini memakai Obsidian vault, atau Anda bisa langsung menjalankan:

   ```text
   /obsidian-init
   ```

2. **Saat mulai sesi di proyek yang sudah punya vault:**

   Jalankan `opencode` dari root folder proyek. Agen otomatis memeriksa `graphify-out/` untuk peta kode dan `<vault-root>/<project-name>/index.md` untuk konteks keputusan serta sisa checklist (`- [ ]`) dari log terakhir.

3. **Saat ada keputusan arsitektur penting:**

   Agen akan meminta konfirmasi singkat sebelum memuat skill `obsidian-vault` untuk menulis ADR ke `decisions/` dan menambahkan tautannya ke `index.md`. Anda juga bisa memicunya secara manual kapan saja dengan:

   ```text
   /obsidian-decision <decision-slug>
   ```

   *(atau `/obsidian-decision` saja agar agen mengambil keputusan terakhir di sesi aktif).*

4. **Saat hendak menutup sesi:**

   Cukup jalankan perintah berikut selagi konteks chat masih aktif:

   ```text
   /obsidian-log <topic-slug>
   ```

   *(atau `/obsidian-log` saja tanpa argumen agar agen membuatkan slug topik otomatis).*

5. **Meninjau secara visual (opsional):**

   Buka aplikasi Obsidian Desktop (`<vault-root>`) sesekali untuk melihat *Graph View*, mencari keputusan lama, atau merapikan catatan yang sudah usang (`status: superseded`).

6. **Menjaga pemisahan peran:**

   Jangan simpan catatan sesi atau keputusan di dalam folder `graphify-out/` karena folder tersebut adalah *generated artifact* yang bisa dibuat ulang kapan saja oleh `graphify . --code-only`.
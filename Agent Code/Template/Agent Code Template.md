# agent-code

[Agent Code Repo](https://github.com/hafiizhekom/agent-code)

Kumpulan konfigurasi agent coding (instruksi, skills, workflow/command, dan aturan) yang bisa disalin ke project sendiri. Konfigurasi di-maintain di `main` dengan pemisahan folder per tool (`opencode/`, `antigravity/`, dll.) agar tidak bentrok saat digabung.

Isinya dibuat agar mudah dipahami orang lain: contoh generik, penjelasan singkat, dan sumber yang bisa dicek.

```bash
git clone https://github.com/hafiizhekom/agent-code.git
cd agent-code
```

## Struktur repository

Perubahan struktur dari pola lama (satu branch per tool) ke layout folder di `main`:

| Path | Peran | Catatan |
| --- | --- | --- |
| `opencode/` | Template & konfigurasi OpenCode | Hasil refactor dari branch `opencode` |
| `antigravity/` | Template & konfigurasi Antigravity | Hasil refactor dari branch `antigravity` |
| `README.md` | Ringkasan repo & cara pakai | — |

## Cara pakai

1. Clone repository ke lokal.
2. Salin isi folder tool yang dibutuhkan (misalnya `opencode/` atau `antigravity/`) ke direktori target project, lalu sesuaikan path relatif jika sebelumnya mengarah ke root.
3. Cek `README.md` di dalam subfolder masing-masing untuk detail aturan, skills, dan command/workflow.

> Catatan migrasi: branch `opencode` dan `antigravity` pada riwayat sebelumnya di-merge ke `main`. Jika masih ada branch lama di remote, pastikan statusnya sebelum menghapus agar tidak ada commit yang terlewat.

## Claude Code sebagai acuan

Claude Code dipakai sebagai patokan perbandingan. Dokumentasi tiap tool (selain `claudecode`) sebaiknya memuat bagian perbandingan terhadap Claude Code: fitur yang sepadan, fitur yang ada di Claude Code tetapi belum ditemukan di tool tersebut, dan perbedaan pendekatannya.

Tabel perbandingan detail diletakkan di dokumentasi masing-masing tool agar tidak ada dua versi yang saling bertentangan.

## Isi standar tiap template

| Isi | Fungsi |
| --- | --- |
| `README.md` | Penjelasan tool, cara pakai, dan perbandingan dengan Claude Code |
| File instruksi (`AGENTS.md`, `GEMINI.md`, atau `CLAUDE.md`) | Template aturan project untuk agent |
| Folder skills | Instruksi yang dimuat agent sesuai kebutuhan |
| Folder command / workflow | Prompt atau alur tersimpan untuk tugas berulang |

## Menambah template tool baru

1. Tambahkan folder baru dengan nama tool (huruf kecil, tanpa spasi), misalnya di branch fitur lalu merge ke `main`.
2. Sesuaikan lokasi file instruksi, skills, dan command/workflow dengan konvensi resmi tool tersebut.
3. Isi dengan contoh generik yang mudah dipahami.
4. Tulis `README.md` di folder tool tersebut termasuk perbandingan dengan Claude Code (misalnya format ✅/⚠️).
5. Tambahkan baris tool baru pada tabel struktur repository di atas.

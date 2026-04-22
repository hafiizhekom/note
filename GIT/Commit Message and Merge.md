#  Commit Message and Merge
## Commit Merge Guide
| Tahapan | Lokasi Branch | Jenis Merge | Pesan Commit (Contoh) | Catatan |
| :--- | :--- | :--- | :--- | :--- |
| **Development** | `<type>/feature-name` | `git commit` | `fix: resolve dashboard button crash` | Bebas commit kecil/atomic selama pengerjaan. |
| **Integrasi (Opsi A)** | `dev` | **Squash Merge** | `fix: <rangkuman dari beberapa commit> (#15)` | **Rekomendasi.** Menyederhanakan history branch `dev`. |
| **Integrasi (Opsi B)** | `dev` | **Standard Merge** | `fix: resolve dashboard button crash` | Pilih ini jika ingin simpan tiap detail commit kecil. |
| **Testing Prod** | `main` | **Standard Merge** | `fix: resolve dashboard button crash (#15)` | Fase trial & error di server prod sebelum stabil. |
| **Final Release** | `main` | **Standard Merge** | `chore: release v0.1.1` | Penanda aplikasi sudah stabil & rilis resmi. |

## Type Commit Message
| Type | Nama | Keterangan | Contoh Penggunaan |
| :--- | :--- | :--- | :--- |
| **feat** | Feature | Menambahkan fungsionalitas atau fitur baru ke sistem. | `feat: implement oauth2 login` |
| **fix** | Bug Fix | Memperbaiki bug atau error di dalam kode. | `fix: handle null pointer on transaction` |
| **ci** | CI/CD | Perubahan pada pipeline, deployment, atau tool automation. | `ci: setup docker-compose for production` |
| **chore** | Maintenance | Pekerjaan rutin (config, build tools, update library). | `chore: upgrade laravel framework v11` |
| **docs** | Documentation | Hanya mengubah dokumentasi (README, Wiki, komentar API). | `docs: add api documentation for uploader` |
| **refactor** | Refactoring | Mengubah struktur kode tanpa mengubah fungsi aplikasi. | `refactor: simplify database query logic` |
| **test** | Testing | Menambah atau memperbaiki unit/integration test. | `test: add test case for balance withdrawal` |
| **perf** | Performance | Perubahan kode untuk meningkatkan performa aplikasi. | `perf: add index to transactions table` |
| **style** | Styling | Perubahan format (white-space, formatting, linter) tanpa ubah logika. | `style: fix indentation using psr-12` |
| **build** | Build System | Perubahan pada sistem build atau dependensi (npm, composer). | `build: update php-extension requirements` |
| **revert** | Revert | Mengembalikan (undo) commit sebelumnya. | `revert: feat: logic flow was incorrect` |
# Git Branching Strategy & Deployment Workflow

Dokumen ini berisi panduan standar untuk manajemen branch Git serta alur deployment dari tahap pengembangan (*development*) hingga rilis ke *production*, termasuk penanganan perbaikan mendadak (*hotfix*) dan aturan perlindungan branch.

---

## 1. Branch Utama (*Long-lived Branches*)

Setiap repositori proyek memiliki 2 atau 3 branch utama yang bersifat permanen:

*   `prod` / `main`  
    Branch utama yang mencerminkan kode yang berjalan di lingkungan Production (Live).
*   `staging` / `prodlike` *(Opsional)*  
    Branch pertengahan yang konfigurasinya menyerupai Production. Digunakan untuk pengujian akhir.
*   `dev`  
    Branch integrasi harian untuk seluruh hasil pengembangan fitur sebelum dirilis.

---

## 2. Fitur & Bug Fixing Branch (*Short-lived Branches*)

Setiap pembuatan fitur baru atau perbaikan bug wajib membuat branch baru dari branch `dev` (atau dari `prod/main` khusus untuk *hotfix*).

### Konvensi Penamaan Branch:
*   Fitur baru: `feat/<nama-fitur>` atau `feat/ID-TICKET-<nama-fitur>`  
    *Contoh:* `feat/init-project`, `feat/ID-101-master-data`, `feat/transaksi`, `feat/report`
*   Perbaikan bug regular: `fix/<deskripsi-bug>` atau `fix/ID-TICKET-<deskripsi-bug>`  
    *Contoh:* `fix/bug-fixing-login`
*   Perbaikan mendadak di Production: `hotfix/<deskripsi-fix>`  
    *Contoh:* `hotfix/fix-payment-gateway-timeout`

---

## 3. Workflow Pengembangan & Penanganan Conflict

Selama proses pengerjaan di branch fitur/fix:

1.  Lakukan `commit` pada perubahan lokal secara berkala dengan pesan commit yang jelas.
2.  Lakukan `git pull origin dev` ke branch fitur secara berkala/rutin agar kode selalu sinkron.
3.  Jika terjadi **conflict**, selesaikan conflict langsung di branch fitur tersebut di lokal.
4.  Setelah bersih dari conflict dan lolos tes lokal, lakukan `push` ke remote repository.

---

## 4. Pull Request (PR) ke Development

1.  Buat **Pull Request (PR)** dari branch fitur (`feat/*` atau `fix/*`) ke branch `dev`.
2.  Lakukan *Code Review* (minimal 1 reviewer jika bekerja dalam tim).
3.  Setelah PR di-approve dan di-merge ke `dev`, aplikasi di lingkungan Development akan di-deploy untuk pengecekan awal.

---

## 5. QA / Testing di Staging (Prodlike)

1.  Tim QA melakukan pengujian awal di lingkungan **Development**.
2.  Jika sudah stabil, buat PR dari `dev` ke branch `staging` / `prodlike`.
3.  Di lingkungan **Staging**, dapat dilakukan pengujian yang lebih komprehensif, seperti:
    *   *Smoke Testing*
    *   *Penetration Testing (Pen Test)*
    *   *User Acceptance Testing (UAT)*
4.  *Catatan:* Jika proyek skala kecil/menengah dan tidak memerlukan Staging, langkah ini bisa dilewati dan langsung menuju langkah 6.

---

## 6. Release ke Production

1.  Buat PR ke branch `prod` / `main`:
    *   Dari branch `staging` / `prodlike` (jika melewati langkah 5), **atau**
    *   Langsung dari branch `dev` (jika tanpa staging).
2.  Setelah PR di-approve dan di-merge, proses deployment ke lingkungan **Production** dijalankan.

---

## 7. Alur Khusus: Hotfix Production (Emergency)

Jika terjadi bug kritis di lingkungan Production yang memerlukan penanganan secepatnya saat branch `dev` sudah berisi fitur-fitur baru yang belum siap dirilis:

1.  Buat branch baru dari `prod` / `main` dengan format `hotfix/<deskripsi-fix>`.
2.  Perbaiki bug di branch hotfix tersebut dan tes secara ketat.
3.  Buat PR dari branch `hotfix/*` langsung ke `prod` / `main` untuk rilis darurat.
4.  **Wajib (Back-port):** Setelah di-merge ke `prod`, lakukan PR/Merge dari branch `hotfix/*` atau `prod` balik ke `dev` agar perbaikan tersebut tidak tertimpa/hilang saat rilis berikutnya.

---

## 8. Branch Protection & Aturan Keamanan Repositori

Untuk menjaga integritas dan stabilitas basis kode:

*   Dilarang melakukan `git push --force` atau direct push langsung ke branch `prod/main`, `staging`, dan `dev`.
*   Seluruh perubahan ke branch utama wajib melalui **Pull Request / Merge Request**.
*   Atur *Branch Protection Rules* pada repositori platform (GitHub / GitLab / Bitbucket).

## Note:
Deployment with Github Actions: [[CICD Deployment Workflow with GitHub Actions]]
Commit Message and Merge: [[Commit Message and Merge]]
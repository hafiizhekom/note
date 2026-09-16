# Perintah Artisan Laravel (Cheat Sheet)

Dokumen ini berisi daftar perintah CLI (`php artisan`) yang sering digunakan dalam pengembangan aplikasi berbasis framework Laravel, mulai dari manajemen database, generator komponen, routing, pengujian, hingga pemeliharaan aplikasi.

---

## 1. Database & Migrations

Perintah untuk mengelola struktur tabel database dan data awal (*seeding*).

### Migration
*   **Membuat migration baru:**
    ```bash
    php artisan make:migration create_products_table
    ```
*   **Menjalankan semua migration yang belum dieksekusi:**
    ```bash
    php artisan migrate
    ```
*   **Menjalankan migration di Production (memaksa tanpa konfirmasi):**
    ```bash
    php artisan migrate --force
    ```
*   **Membatalkan (*rollback*) batch migration terakhir:**
    ```bash
    php artisan migrate:rollback
    ```
*   **Membatalkan migration dengan jumlah langkah tertentu:**
    ```bash
    php artisan migrate:rollback --step=2
    ```
*   **Mereset dan menjalankan ulang seluruh migration dari awal:**
    ```bash
    php artisan migrate:fresh
    ```
*   **Mereset migration sekaligus menjalankan seeder:**
    ```bash
    php artisan migrate:fresh --seed
    ```
*   **Melihat status seluruh file migration:**
    ```bash
    php artisan migrate:status
    ```

### Seeding & Factory
*   **Membuat file Seeder baru:**
    ```bash
    php artisan make:seeder UserSeeder
    ```
*   **Membuat file Factory baru (untuk dummy data):**
    ```bash
    php artisan make:factory ProductFactory
    ```
*   **Menjalankan `DatabaseSeeder` utama:**
    ```bash
    php artisan db:seed
    ```
*   **Menjalankan Seeder spesifik:**
    ```bash
    php artisan db:seed --class=UserSeeder
    ```

---

## 2. Generator Komponen (Make Commands)

Perintah untuk membuat kelas/komponen aplikasi secara otomatis.

### Model & Controller
*   **Membuat Model:**
    ```bash
    php artisan make:model Product
    ```
*   **Membuat Model lengkap dengan Migration, Controller, dan Factory sekaligus:**
    ```bash
    php artisan make:model Product -mfc
    ```
*   **Membuat Controller biasa:**
    ```bash
    php artisan make:controller ProductController
    ```
*   **Membuat Resource Controller (CRUD lengkap):**
    ```bash
    php artisan make:controller ProductController --resource
    ```
*   **Membuat API Controller (Resource tanpa method edit/create UI):**
    ```bash
    php artisan make:controller Api/ProductController --api
    ```

### Request, Resource, & Middleware
*   **Membuat Form Request Validation:**
    ```bash
    php artisan make:request StoreProductRequest
    ```
*   **Membuat API Resource (Transformer JSON):**
    ```bash
    php artisan make:resource ProductResource
    ```
*   **Membuat Middleware:**
    ```bash
    php artisan make:middleware CheckAdminRole
    ```

### Advanced Components
*   **Membuat Custom Artisan Command:**
    ```bash
    php artisan make:command SendMonthlyReport
    ```
*   **Membuat Job (Queue):**
    ```bash
    php artisan make:job ProcessTransaction
    ```
*   **Membuat Mailable (Email):**
    ```bash
    php artisan make:mail InvoiceMail
    ```
*   **Membuat Notification:**
    ```bash
    php artisan make:notification PaymentReceived
    ```
*   **Membuat Event & Listener:**
    ```bash
    php artisan make:event OrderPlaced
    php artisan make:listener SendOrderNotification --event=OrderPlaced
    ```

---

## 3. Routing & Caching

Perintah untuk memeriksa dan mengoptimalkan performa route serta konfigurasi.

### Route Management
*   **Melihat daftar seluruh route yang terdaftar:**
    ```bash
    php artisan route:list
    ```
*   **Melihat daftar route dengan filter kata kunci:**
    ```bash
    php artisan route:list --path=api
    ```
*   **Melakukan cache pada route (untuk Production):**
    ```bash
    php artisan route:cache
    ```
*   **Menghapus cache route:**
    ```bash
    php artisan route:clear
    ```

### Optimization & Caching
*   **Membersihkan seluruh cache (Config, Route, View, Cache):**
    ```bash
    php artisan optimize:clear
    ```
*   **Membuat cache untuk Config & Route sekaligus (untuk Production):**
    ```bash
    php artisan optimize
    ```
*   **Membersihkan cache aplikasi/data saja:**
    ```bash
    php artisan cache:clear
    ```
*   **Membersihkan cache kompilasi tampilan (Blade view):**
    ```bash
    php artisan view:clear
    ```

---

## 4. Environment & Development Tools

Perintah pembantu saat proses pembuatan dan pengujian aplikasi.

*   **Jalankan lokal development server:**
    ```bash
    php artisan serve
    ```
*   **Jalankan server di port khusus:**
    ```bash
    php artisan serve --port=8080
    ```
*   **Masuk ke REPL Interactive Shell (Tinker):**
    ```bash
    php artisan tinker
    ```
*   **Membuat Symlink dari `storage/app/public` ke `public/storage`:**
    ```bash
    php artisan storage:link
    ```
*   **Membuat/Mengubah Encryption Key aplikasi (`.env`):**
    ```bash
    php artisan key:generate
    ```
*   **Mengaktifkan Mode Maintenance (Situs tidak dapat diakses):**
    ```bash
    php artisan down
    ```
*   **Mengaktifkan Mode Maintenance dengan Secret Bypass Key:**
    ```bash
    php artisan down --secret="my-secret-token"
    ```
*   **Mematikan Mode Maintenance (Situs kembali online):**
    ```bash
    php artisan up
    ```

---

## 5. Queue, Work, & Scheduler

Perintah untuk menangani proses *background job* dan penjadwalan tugas harian.

*   **Menjalankan worker untuk memproses antrean job:**
    ```bash
    php artisan queue:work
    ```
*   **Menjalankan worker dengan batas memory dan timeout:**
    ```bash
    php artisan queue:work --tries=3 --timeout=90
    ```
*   **Mereset/merekonstruksi worker queue setelah update kode:**
    ```bash
    php artisan queue:restart
    ```
*   **Melihat daftar job yang gagal dieksekusi:**
    ```bash
    php artisan queue:failed
    ```
*   **Menjalankan ulang seluruh job yang gagal:**
    ```bash
    php artisan queue:retry all
    ```
*   **Menjalankan Scheduler secara manual (Task Scheduling):**
    ```bash
    php artisan schedule:run
    ```
*   **Menjalankan Scheduler daemon (Local Development):**
    ```bash
    php artisan schedule:work
    ```

---

## 6. Testing & Quality Assurance

*   **Menjalankan seluruh pengujian (Pest / PHPUnit):**
    ```bash
    php artisan test
    ```
*   **Menjalankan pengujian khusus pada file tertentu:**
    ```bash
    php artisan test --filter=UserTest
    ```
*   **Membuat file Test baru:**
    ```bash
    php artisan make:test UserTest
    ```
*   **Membuat Unit Test baru:**
    ```bash
    php artisan make:test UserTest --unit
    ```
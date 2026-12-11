# Moodle Recovery Guide: Plugin Deprecated & Missing (Audit, Sync Versi, Upgrade, Purge Cache)

Panduan untuk Moodle yang pluginnya sudah banyak yang deprecated atau hilang dari disk: audit versi plugin, penyamaan `version.php` ke versi di DB, upgrade CLI, penanganan error lock dan stuck di Server checks, pembersihan cache (`muc`, `cache`, `localcache`), dan verifikasi cron.

Penyamaan `version.php` ke DB (Langkah 3) adalah workaround: kode plugin dianggap sudah sesuai dengan DB, tanpa menjalankan skrip upgrade plugin. Gunakan hanya pada instance yang memang bermasalah dan perubahan skema plugin memang tidak diperlukan.

## Alur Ringkas

1. Coba upgrade dari CLI (Langkah 1).
2. Biasanya gagal dengan error version downgrade pada plugin.
3. Audit versi plugin lalu samakan `version.php` ke versi di DB (Langkah 2 dan 3).
4. Jalankan upgrade CLI lagi. Plugin yang missing from disk diabaikan (Langkah 4).
5. Biasanya upgrade berhasil di CLI, tetapi UI Moodle error atau stuck di Server checks (Langkah 5).
6. Jika error lock: tambahkan config `preventfilelocking` dan `lock_factory` di `config.php`, lalu periksa permission folder. Jika stuck: lanjut ke nomor 7 (Langkah 6).
7. Bersihkan `muc`, `cache`, `localcache`, lalu purge cache lewat CLI (Langkah 7).
8. Buka lagi UI Moodle. Jika masih stuck di Server checks, ulangi nomor 7 (Langkah 8).
9. Setelah Moodle normal, verifikasi cron (Langkah 9).

## Target Environment (Placeholder)

Sesuaikan dengan konfigurasi server Anda sebelum menjalankan perintah:

* **Moodle Root (`$MOODLE_ROOT`):** `/var/www/html/moodle`
* **Moodledata / Dataroot (`$MOODLEDATA`):** `/var/moodledata`
* **Web / Service User:** `www-data`
* **PHP CLI Binary (dengan `mysqli`):** `/usr/bin/php8.1`

## Catatan Penting Sebelum Mulai

1. **Backup database dan `moodledata` diasumsikan sudah dilakukan** sebelum menjalankan panduan ini. Backup file lainnya dibuat di folder yang sama dengan file aslinya, dengan tambahan `.<timestamp>.bak`: `config.php` di Langkah 0 dan Langkah 6, `version.php` di Langkah 3, dan cron di Langkah 9.

2. **Maintenance mode (opsional, tidak wajib di environment dev):**
   Untuk production, aktifkan sebelum Langkah 1 dan nonaktifkan setelah Moodle normal (setelah Langkah 8).

   ```bash
   cd "$MOODLE_ROOT" && sudo -u www-data /usr/bin/php8.1 admin/cli/maintenance.php --enable
   cd "$MOODLE_ROOT" && sudo -u www-data /usr/bin/php8.1 admin/cli/maintenance.php --disable
   ```

3. **Gunakan Binary PHP yang Memuat Ekstensi `mysqli`:**
   Pastikan CLI dan cron memakai binary PHP yang punya `mysqli` (misalnya `/usr/bin/php8.1`), bukan `/usr/bin/php` bawaan jika mengarah ke versi lain yang belum memuat `mysqli`.

   ```bash
   /usr/bin/php8.1 -v
   /usr/bin/php8.1 -m | grep -i mysqli
   ```

4. **Perubahan pada `/tmp` (Boleh, Tapi Harus Yakin):**
   Fokuskan pembersihan pada `muc`, `cache`, dan `localcache` di dalam `$MOODLEDATA`. Mengubah permission atau menghapus isi `/tmp` boleh dilakukan jika memang diperlukan (misalnya untuk memperbaiki isu permission direktori sementara), tetapi pastikan dulu targetnya benar dan aman, karena `/tmp` dipakai juga oleh proses lain di server.

5. **Eksekusi Selalu Sebagai `www-data`:**
   Jalankan semua skrip CLI Moodle (`upgrade.php`, `purge_caches.php`, `cron.php`) sebagai `www-data` agar ownership file cache selaras dengan web server.

## Langkah 0: Backup `config.php`

Backup disimpan di folder yang sama dengan file aslinya.

```bash
export MOODLE_ROOT="/var/www/html/moodle"

cp -p "$MOODLE_ROOT/config.php" "$MOODLE_ROOT/config.php.$(date +%Y%m%d_%H%M%S).bak"

ls -l "$MOODLE_ROOT"/config.php*
```

*Verifikasi:* File `config.php.<timestamp>.bak` terbentuk di `$MOODLE_ROOT`.

## Langkah 1: Coba Upgrade dari CLI

Jalankan upgrade terlebih dahulu untuk melihat responsnya.

```bash
export MOODLE_ROOT="/var/www/html/moodle"

cd "$MOODLE_ROOT" && sudo -u www-data /usr/bin/php8.1 -d error_reporting='E_ALL & ~E_DEPRECATED' admin/cli/upgrade.php
```

*Hasil yang biasanya muncul:* error version downgrade pada plugin (upgrade ditolak). Lanjut ke Langkah 2.
Jika upgrade langsung berhasil tanpa error, lompat ke Langkah 5.

## Langkah 2: Audit Versi Plugin (DB vs Disk)

Skrip read-only untuk membandingkan versi di tabel `{config_plugins}` dengan `version.php` di disk. Hasilnya dipisah menjadi tiga kelompok:

* **MISSING FROM DISK:** plugin ada di DB tapi kodenya tidak ada di disk.
* **PENDING UPGRADE:** versi disk lebih baru dari DB.
* **DOWNGRADE:** versi disk lebih lama dari DB (upgrade akan ditolak Moodle).

```bash
export MOODLE_ROOT="/var/www/html/moodle"

cd "$MOODLE_ROOT" && sudo -u www-data /usr/bin/php8.1 -d error_reporting='E_ALL & ~E_DEPRECATED' -r '
define("CLI_SCRIPT", true);
require("config.php");

$dbversions = $DB->get_records_sql_menu("
    SELECT plugin, value
    FROM {config_plugins}
    WHERE name = ?
    ORDER BY plugin ASC
", ["version"]);

$missing = [];
$pending = [];
$downgrade = [];

foreach ($dbversions as $component => $dbver) {
    $dir = core_component::get_component_directory($component);
    if (!$dir || !is_dir($dir)) {
        $missing[] = [$component, $dbver, "(directory not found)"];
        continue;
    }
    $vfile = $dir . "/version.php";
    if (!file_exists($vfile)) {
        $missing[] = [$component, $dbver, "(version.php missing)"];
        continue;
    }
    $plugin = new stdClass();
    $module = new stdClass();
    include($vfile);
    $diskver = $plugin->version ?? ($module->version ?? null);
    if ($diskver === null) {
        $missing[] = [$component, $dbver, "(version not defined)"];
        continue;
    }
    if ((float)$diskver > (float)$dbver) {
        $pending[] = [$component, $dbver, $diskver];
    } else if ((float)$diskver < (float)$dbver) {
        $downgrade[] = [$component, $dbver, $diskver];
    }
}

echo "Checked: " . count($dbversions) . " | Missing: " . count($missing) . " | Pending upgrade: " . count($pending) . " | Downgrade: " . count($downgrade) . "\n";

$sections = [
    "MISSING FROM DISK" => $missing,
    "PENDING UPGRADE (DISK > DB)" => $pending,
    "DOWNGRADE (DISK < DB)" => $downgrade,
];

foreach ($sections as $title => $rows) {
    echo "\n=== " . $title . " ===\n";
    if (empty($rows)) {
        echo "(none)\n";
        continue;
    }
    foreach ($rows as $r) {
        echo sprintf("%-35s DB=%-15s DISK=%s\n", $r[0], $r[1], $r[2]);
    }
}
'
```

*Verifikasi:* Catat hasilnya. Plugin di `PENDING UPGRADE` dan `DOWNGRADE` akan disamakan ke versi DB pada Langkah 3. Plugin di `MISSING FROM DISK` tidak ikut disamakan karena kodenya memang tidak ada, dan diabaikan saja.

## Langkah 3: Backup & Samakan `version.php` ke Versi di DB

Untuk setiap plugin yang versinya berbeda, skrip ini menyalin dulu `version.php` menjadi `version.php.<timestamp>.bak` di folder yang sama, lalu menulis ulang baris `$plugin->version` / `$module->version` agar sama dengan nilai di `{config_plugins}`. Dengan begitu Moodle tidak mendeteksi upgrade maupun downgrade pada plugin tersebut. Plugin yang tidak ada di disk dilewati, dan versi DB yang tidak numerik juga dilewati.

```bash
export MOODLE_ROOT="/var/www/html/moodle"

cd "$MOODLE_ROOT" && sudo -u www-data /usr/bin/php8.1 -d error_reporting='E_ALL & ~E_DEPRECATED' -r '
define("CLI_SCRIPT", true);
require("config.php");

$rows = $DB->get_records_sql("
    SELECT plugin, value
    FROM {config_plugins}
    WHERE name = ?
    ORDER BY plugin ASC
", ["version"]);

$ts = date("Ymd_His");
$updated = 0;
$skipped = 0;

foreach ($rows as $r) {
    if (!preg_match("/^[0-9]+(\.[0-9]+)?$/", (string)$r->value)) {
        echo "Skip non-numeric DB version for {$r->plugin}: {$r->value}\n";
        $skipped++;
        continue;
    }
    $dir = core_component::get_component_directory($r->plugin);
    $vfile = $dir ? $dir . "/version.php" : null;
    if (!$vfile || !file_exists($vfile)) {
        continue;
    }
    if (!is_writable($vfile)) {
        echo "Not writable: {$vfile}\n";
        $skipped++;
        continue;
    }
    $content = file_get_contents($vfile);
    $new = preg_replace(
        "/(\\\$(?:plugin|module)->version\s*=\s*)([0-9]+(?:\.[0-9]+)?)\s*;/",
        "\${1}" . $r->value . ";",
        $content,
        1,
        $count
    );
    if ($count > 0 && $new !== $content) {
        $bak = $vfile . "." . $ts . ".bak";
        if (!copy($vfile, $bak)) {
            echo "Backup failed, skipped: {$vfile}\n";
            $skipped++;
            continue;
        }
        file_put_contents($vfile, $new);
        echo "Updated file {$vfile} -> {$r->value} (backup: {$bak})\n";
        $updated++;
    }
}

echo "\nUpdated: {$updated} | Skipped: {$skipped} | Backup suffix: .{$ts}.bak\n";
'
```

*Verifikasi:*
* Jika ada baris `Not writable` atau `Backup failed`, perbaiki ownership/permission file atau folder plugin tersebut lalu jalankan ulang skrip ini.
* Jalankan ulang skrip Langkah 2: `PENDING UPGRADE` dan `DOWNGRADE` harus kosong.

*Rollback:* isi `TS` dengan timestamp dari baris `Backup suffix` di output skrip, lalu kembalikan semua `version.php` dari backup-nya.

```bash
export MOODLE_ROOT="/var/www/html/moodle"
export TS="20261211_200300"

find "$MOODLE_ROOT" -name "version.php.${TS}.bak" | while read -r f; do cp -p "$f" "${f%.${TS}.bak}"; done
```

## Langkah 4: Jalankan Upgrade CLI Lagi

Karena versi plugin sudah disamakan, upgrade hanya memproses perubahan lain (misalnya versi core Moodle). Plugin yang missing from disk diabaikan saja: pada pengalaman sebelumnya, pengecekan itu bisa dilewati (skip/pass) dan upgrade tetap berjalan. Jika muncul prompt konfirmasi, lanjutkan.

```bash
export MOODLE_ROOT="/var/www/html/moodle"

cd "$MOODLE_ROOT" && sudo -u www-data /usr/bin/php8.1 -d error_reporting='E_ALL & ~E_DEPRECATED' admin/cli/upgrade.php
```

*Verifikasi:* Selesai tanpa error fatal dan exit status `0`. Biasanya upgrade berhasil dari CLI, tetapi UI Moodle masih bermasalah. Lanjut ke Langkah 5.

## Langkah 5: Cek Respons di UI Moodle

Buka situs Moodle di browser, lalu lihat yang muncul:

1. **Error `"Unable to find a default lock instance"`:** lanjut ke Langkah 6.
2. **Stuck di halaman Server checks** (atau tombol **Continue** tidak berlanjut): lanjut ke Langkah 7.
3. **Normal** (dashboard terbuka dan tidak ada halaman pengecekan): lanjut ke Langkah 9.

## Langkah 6: Error Lock: Tambah Config & Periksa Permission

Lakukan langkah ini **hanya jika** error `"Unable to find a default lock instance"` muncul. Dengan `db_record_lock_factory`, lock disimpan di tabel `mdl_lock_db`, bukan di file.

1. Tambahkan konfigurasi dengan skrip di bawah, tinggal copy-paste. Skrip ini:
   * membuat backup `config.php.<timestamp>.bak` di folder yang sama,
   * melewati penambahan jika `lock_factory` atau `preventfilelocking` sudah ada di `config.php` (tidak duplikat),
   * menyisipkan dua baris config **sebelum** baris `require_once(... lib/setup.php ...)`, karena setelah baris itu Moodle tidak lagi membaca config.

   Skrip ini hanya mengedit file `config.php` (tidak memuat Moodle), jadi dijalankan dengan `sudo`. Kepemilikan file `config.php` tidak berubah. Sesuaikan path jika `$MOODLE_ROOT` Anda berbeda.

   ```bash
   sudo /usr/bin/php8.1 <<'EOF'
   <?php
   $file = "/var/www/html/moodle/config.php";
   $content = file_get_contents($file);

   if (strpos($content, "lock_factory") !== false || strpos($content, "preventfilelocking") !== false) {
       echo "Konfigurasi lock sudah ada di config.php, tidak diubah.\n";
       exit(0);
   }

   if (!preg_match("/^[ \t]*require_once\(.*lib\/setup\.php.*\);/m", $content, $m, PREG_OFFSET_CAPTURE)) {
       echo "Baris require_once setup.php tidak ditemukan, tambahkan manual.\n";
       exit(1);
   }

   $lines = "\$CFG->preventfilelocking = true;\n"
       . "\$CFG->lock_factory = '\\core\\lock\\db_record_lock_factory';\n\n";

   $bak = $file . "." . date("Ymd_His") . ".bak";
   if (!copy($file, $bak)) {
       echo "Backup gagal, config.php tidak diubah.\n";
       exit(1);
   }

   $pos = $m[0][1];
   file_put_contents($file, substr($content, 0, $pos) . $lines . substr($content, $pos));
   echo "Konfigurasi lock ditambahkan. Backup: {$bak}\n";
   EOF
   ```

   Baris yang ditambahkan:

   ```php
   $CFG->preventfilelocking = true;
   $CFG->lock_factory = '\core\lock\db_record_lock_factory';
   ```

2. Periksa permission folder `moodledata` dan folder di dalamnya (`lock`, `cache`, `muc`, `localcache`). Semuanya harus dimiliki `www-data:www-data` dan writable. Jika ada yang masih milik `root`, perbaiki:

   ```bash
   export MOODLEDATA="/var/moodledata"

   ls -ld "${MOODLEDATA:?}" "${MOODLEDATA:?}/lock" "${MOODLEDATA:?}/cache" "${MOODLEDATA:?}/muc" "${MOODLEDATA:?}/localcache"

   chown -R www-data:www-data "${MOODLEDATA:?}"
   chmod -R u+rwX "${MOODLEDATA:?}"
   ```

3. Refresh UI Moodle. Jika error lock hilang tetapi masih stuck di Server checks, lanjut ke Langkah 7.

*Verifikasi:* Error `"Unable to find a default lock instance"` tidak muncul lagi.

## Langkah 7: Bersihkan Cache (`muc`, `cache`, `localcache`) & Purge Caches

Kosongkan isi folder (tanpa menghapus foldernya), pastikan ownership `www-data:www-data`, lalu jalankan `purge_caches.php`. Penulisan `${VAR:?}` membuat perintah berhenti jika variabel kosong, sehingga `rm -rf` tidak menyasar path yang salah.

```bash
export MOODLE_ROOT="/var/www/html/moodle"
export MOODLEDATA="/var/moodledata"

rm -rf \
  "${MOODLEDATA:?}/muc"/* \
  "${MOODLEDATA:?}/cache"/* \
  "${MOODLEDATA:?}/localcache"/*

chown -R www-data:www-data \
  "${MOODLEDATA:?}/muc" \
  "${MOODLEDATA:?}/cache" \
  "${MOODLEDATA:?}/localcache"

cd "$MOODLE_ROOT" && sudo -u www-data /usr/bin/php8.1 -d error_reporting='E_ALL & ~E_DEPRECATED' admin/cli/purge_caches.php
```

*Verifikasi:* Ketiga folder masih ada dengan ownership `www-data:www-data`, dan `purge_caches.php` selesai tanpa error.

## Langkah 8: Buka Lagi UI Moodle

1. Refresh situs Moodle di browser.
2. Jika muncul halaman Server checks atau langkah lanjutan pasca-purge, klik **Continue** sampai kembali ke beranda/dashboard normal.
3. **Jika masih stuck di Server checks:** kembali ke Langkah 7, lalu buka lagi UI-nya.
4. **Jika error `"Unable to find a default lock instance"` muncul lagi:** kembali ke Langkah 6.

*Verifikasi:* Web dapat diakses normal dan tidak lagi tertahan di layar pengecekan.

## Langkah 9: Verifikasi Eksekusi Cron

**Lakukan langkah ini hanya setelah Moodle benar-benar normal:** upgrade CLI (Langkah 4) selesai lancar tanpa error, Server checks di UI sudah selesai, dan situs/dashboard dapat diakses normal.

Backup dulu konfigurasi cron yang ada. File cron di `/etc/cron.d` dibackup di folder yang sama, sedangkan crontab user `www-data` (tidak berupa file) disimpan ke `/var/backups`. Di Debian/Ubuntu, file ber-titik di `/etc/cron.d` diabaikan oleh cron, jadi file `.bak` tidak ikut berjalan.

```bash
[ -f /etc/cron.d/moodle-cron ] && cp -p /etc/cron.d/moodle-cron /etc/cron.d/moodle-cron.$(date +%Y%m%d_%H%M%S).bak
sudo -u www-data crontab -l > /var/backups/crontab_www-data.$(date +%Y%m%d_%H%M%S).bak 2>/dev/null || true
```

Pastikan cron memakai binary PHP dengan `mysqli` dan berjalan sebagai `www-data`.

```cron
* * * * * www-data /usr/bin/php8.1 -d error_reporting='E_ALL & ~E_DEPRECATED' /var/www/html/moodle/admin/cli/cron.php 2>&1 | /usr/bin/logger -p local2.notice -t moodle
```

Cek eksekusi cron terakhir:

```bash
export MOODLE_ROOT="/var/www/html/moodle"

cd "$MOODLE_ROOT" && sudo -u www-data /usr/bin/php8.1 -d error_reporting='E_ALL & ~E_DEPRECATED' -r '
define("CLI_SCRIPT", true);
require("config.php");
$lastcron = get_config("core", "lastcron");
echo "lastcron: " . ($lastcron ? date("Y-m-d H:i:s T", $lastcron) . " (" . (time() - $lastcron) . "s ago)" : "(never/not set)") . "\n";
'
```

*Verifikasi:* `lastcron` terbarui berkala (idealnya selisih `<= 60` detik; jika satu run cron lama, selisih bisa lebih besar sesaat).
# Setup Bot Telegram untuk Notifikasi Absen

Panduan membuat bot Telegram dan menghubungkannya ke `attendance.sh` di VPS.

## 1. Buat bot lewat BotFather

1. Buka Telegram, cari `@BotFather`. Pastikan akunnya punya centang biru.
2. Kirim `/newbot`.
3. BotFather minta nama bot. Ini nama tampilan, bebas, misalnya `Bot Absen`.
4. BotFather minta username. Harus unik dan diakhiri `bot`, misalnya `contoh_absen_bot`.
5. Kalau berhasil, BotFather membalas dengan token, bentuknya:

   ```
   123456789:AAH-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```

6. Salin token itu. Siapa pun yang memegang token bisa mengendalikan bot, jadi jangan dibagikan, jangan ditempel di chat, dan jangan di-commit ke repo.

## 2. Mulai chat dengan bot

1. Klik link `t.me/username_bot_lu` dari pesan BotFather, atau cari username bot-nya.
2. Tekan **Start**, lalu kirim satu pesan apa saja, misalnya `halo`.
3. Langkah ini wajib. Bot tidak bisa mengirim pesan ke kamu sebelum kamu yang menghubunginya lebih dulu.

## 3. Ambil chat ID

1. Buka URL ini di browser, atau jalankan lewat terminal. Ganti `TOKEN` dengan token bot. Awalan `bot` sebelum token tetap ditulis, dan tanda `<>` tidak dipakai:

   ```
   https://api.telegram.org/botTOKEN/getUpdates
   ```

   Lewat terminal:

   ```
   curl -s "https://api.telegram.org/botTOKEN/getUpdates" | jq
   ```

2. Cari bagian `"chat"` di hasilnya:

   ```
   "chat": { "id": 987654321, "first_name": "Nama", "type": "private" }
   ```

3. Angka `id` di dalam `"chat"` adalah chat ID. Untuk chat pribadi, angka `id` di `"from"` sama dengan ini.
4. Kalau hasilnya `"result": []`, berarti belum ada pesan masuk. Kirim pesan lagi ke bot, lalu refresh.

## 4. Isi ke `.env`

1. Buka file:

   ```
   nano ~/attendance/.env
   ```

2. Isi dua baris ini dengan kutip tunggal:

   ```
   TELEGRAM_BOT_TOKEN='123456789:AAH-xxxxxxxx'
   TELEGRAM_CHAT_ID='987654321'
   ```

3. Simpan di nano: `Ctrl+O`, `Enter`, lalu `Ctrl+X`.
4. Kunci permission file:

   ```
   chmod 600 ~/attendance/.env
   ```

## 5. Tes kirim pesan

Jalankan curl berikut langsung di terminal, tanpa perlu memuat `.env`. Ganti token dan chat ID dengan milik kamu:

```
curl -s "https://api.telegram.org/bot123456789:AAH-xxxxxxxx/sendMessage" \
  --data-urlencode "chat_id=987654321" \
  --data-urlencode "text=Tes notifikasi absen ✅"
```

Kalau berhasil, pesan masuk ke Telegram dan responsnya berisi `"ok":true`.

Catatan: perintah ini ikut tersimpan di history terminal. Setelah tes, hapus dengan `history -c` atau edit `~/.bash_history`. Script `attendance.sh` sendiri selalu membaca `.env` terbaru setiap kali jalan, jadi tidak ada cache yang perlu di-refresh.

## 6. Troubleshooting

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `401 Unauthorized` | Token salah | Cek salah ketik, spasi, dan awalan `bot` di URL |
| `400 chat not found` | Chat ID salah atau belum menekan Start | Ulangi langkah 2 dan 3 |
| `403 bot was blocked by the user` | Bot pernah di-block | Unblock bot di Telegram |
| `"result": []` di langkah 3 | Belum ada pesan masuk ke bot | Kirim pesan baru ke bot, lalu refresh |

## 7. Kalau token bocor

1. Kirim `/revoke` ke `@BotFather`.
2. Pilih bot yang bersangkutan.
3. BotFather memberi token baru, token lama langsung mati.
4. Update `TELEGRAM_BOT_TOKEN` di `.env`. Chat ID tidak berubah.

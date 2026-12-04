# Panduan Implementasi Background Task & Self-Cron di Nuxt (Nitro)

Dokumentasi ini menjelaskan konsep mekanisme *background task* berbasis *request* (serupa WP-Cron di WordPress) serta cara mengimplementasikannya pada aplikasi internal berbasis **Nuxt** menggunakan **Nitro Tasks** tanpa memerlukan layanan cron pihak ketiga (*3rd-party*).

---

## 1. Latar Belakang & Konsep Dasar

Secara tradisional, penjadwalan tugas latar belakang (*background task*) membutuhkan *system cron* di level OS atau layanan eksternal (seperti EasyCron atau cron-job.org). Namun, pola **Self-Cron** memungkinkan aplikasi menjalankan tugas terjadwal secara mandiri dengan mengandalkan dua komponen utama:

1. **Database sebagai Penyimpan Jadwal & Lock:** Menyimpan waktu eksekusi berikutnya (*next run*) dan status penguncian (*lock*) agar tugas tidak berjalan ganda.
2. **HTTP Request sebagai Pelatuk (*Trigger*):** Setiap interaksi/kunjungan pengguna ke aplikasi berfungsi mengecek jadwal yang jatuh tempo (*due*) dan memicu eksekusi di latar belakang.

> **Kesesuaian untuk Aplikasi Internal:** Pola *self-cron* sangat efektif pada aplikasi internal yang aktif digunakan setiap hari, karena arus *traffic* pengguna sudah cukup untuk menjaga jadwal tetap berjalan tanpa ketergantungan pada layanan eksternal.

---

## 2. Mengapa Menggunakan Nitro Tasks di Nuxt?

Nuxt menggunakan **Nitro** sebagai *server engine* yang menyediakan fitur bawaan **Nitro Tasks**. Dibandingkan membuat mekanisme *self-invoke* HTTP secara manual dari nol, Nitro Tasks menawarkan beberapa keunggulan:

* **Deduplication Otomatis:** Nitro menjamin hanya ada satu instans per nama *task* yang berjalan pada satu waktu di setiap *server instance*. Pemanggilan bersamaan (*concurrent*) akan digabungkan ke proses yang sedang berjalan.
* **Fleksibilitas Pemicu:** Mendukung penjadwalan otomatis berbasis waktu (`scheduledTasks`) maupun eksekusi terprogram (`runTask`) dari dalam *server middleware* atau API route.
* **Graceful Shutdown:** Pada lingkungan Node.js/Bun, Nitro otomatis menghentikan jadwal baru dan menunggu *task* yang sedang aktif selesai sebelum mematikan server saat proses *deploy*.

---

## 3. Opsi Arsitektur Implementasi

Pilih pendekatan yang paling sesuai dengan infrastruktur *deployment* aplikasi:

| Pendekatan | Target Deployment | Cara Kerja |
| :--- | :--- | :--- |
| **Opsi A: Nitro `scheduledTasks` (Direkomendasikan)** | VPS, Docker, Node.js Server, Vercel, Cloudflare | Nitro menjalankan *task* otomatis berdasarkan *cron expression* menggunakan *engine* `croner` atau cron bawaan platform, tanpa bergantung pada *request* pengguna. |
| **Opsi B: Pola Self-Cron (`runTask` + Middleware)** | Lingkungan terbatas atau jadwal dinamis berbasis database | *Server middleware* mengecek database saat ada *request* pengguna masuk, lalu memanggil `runTask()` secara non-blocking di latar belakang. |

---

## 4. Langkah Implementasi

### Langkah 1: Aktifkan Fitur Nitro Tasks di `nuxt.config.ts`

Tambahkan konfigurasi `experimental.tasks` pada properti `nitro` di dalam `nuxt.config.ts`:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  nitro: {
    experimental: {
      tasks: true,
    },
    // Gunakan bagian ini jika memilih Opsi A (Penjadwalan Otomatis)
    scheduledTasks: {
      '*/15 * * * *': ['app:sync-data'], // Berjalan setiap 15 menit
      '0 0 * * *': 'db:cleanup',        // Berjalan setiap tengah malam
    },
  },
})
```

### Langkah 2: Buat File Task di `server/tasks/`

Buat file definisi tugas di dalam direktori `server/tasks/`. Nama folder dan file akan dipetakan dengan tanda titik dua (`:`):
* `server/tasks/db/cleanup.ts` $\rightarrow$ nama task: `db:cleanup`
* `server/tasks/app/sync-data.ts` $\rightarrow$ nama task: `app:sync-data`

```ts
// server/tasks/db/cleanup.ts
export default defineTask({
  meta: {
    name: 'db:cleanup',
    description: 'Membersihkan log lama dan data sementara',
  },
  async run({ payload, context }) {
    console.log('[Task] Memulai pembersihan database...', payload)
    
    // Logika pembersihan database di sini
    
    return { result: 'Success' }
  },
})
```

### Langkah 3: Pemicu Berbasis Request (Khusus Opsi B: Pola Self-Cron)

Jika jadwal dikelola secara dinamis di database dan ingin dipicu oleh aktivitas pengguna (meniru WP-Cron), gunakan *server middleware*:

```ts
// server/middleware/self-cron.ts
export default defineEventHandler(async (event) => {
  // 1. Abaikan request asset statis atau internal Nitro
  if (event.path.startsWith('/_nuxt') || event.path.startsWith('/_nitro')) {
    return
  }

  // 2. Cek di database apakah ada jadwal yang sudah jatuh tempo (due)
  const isTaskDue = await checkDueScheduleFromDB()

  if (isTaskDue) {
    // 3. Jalankan task tanpa menahan response pengguna (non-blocking)
    const taskPromise = runTask('app:sync-data', {
      payload: { triggeredBy: 'user-request' },
    })

    // Gunakan waitUntil jika runtime mendukung (misal Cloudflare/Vercel)
    event.waitUntil?.(taskPromise)
  }
})
```

---

## 5. Catatan Penting & Best Practices

1. **Skala Multi-Instance / Multi-Container:**
   Fitur *deduplication* bawaan Nitro bekerja per *server instance*. Jika aplikasi dijalankan di lebih dari satu *container* atau *worker* secara paralel, tetap gunakan mekanisme **Database Lock** atau **Redis Lock** sebelum mengeksekusi logika utama di dalam `run()`.
2. **Keamanan Endpoint Development:**
   Pada mode *development*, Nitro mengekspos endpoint `/_nitro/tasks` dan `/_nitro/tasks/:name`. Jika membuat API route manual untuk memanggil `runTask()`, pastikan endpoint tersebut dilindungi autentikasi atau *secret header*.
3. **Beban Eksekusi pada Jam Kerja:**
   Jika menggunakan pola *self-cron* berbasis *request*, pastikan tugas latar belakang dipecah menjadi *batch* kecil agar tidak membebani CPU/memori server saat jam operasional sedang sibuk.

---

## Referensi
* [Dokumentasi Resmi Nitro Tasks](https://nitro.build)

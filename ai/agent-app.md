
## Terminologi
- copas = Copy + Paste
- SSoT = Single Source of Truth
- PoC = Proof of Concept
- selalu menggunakan penulisan penamaan as-is (explicit), hindari konversi terjemahan atau penulisan penamaan (mapping).

## Metodologi
- maksimalkan SSoT jika memungkinkan tapi jangan dipaksakan.
- terapkan polymorphic anti-pattern untuk everything.
- terapkan high coupling dengan facade pattern, sehingga bisa menjadi Hybrid loose coupling.
- terapkan metode sebelum implementasi source code: Observe (Amati), Imitate (Tiru), Modify (Modifikasi).

## Local Server
- jangan menjalankan local server secara manual, karena sudah disediakan. untuk mengetahuinya URL nya, cek `DEBUG_URL` di `.env`.
- jika lokal server belum tersedia, kamu harus minta aku untuk menjalankannya, jangan menjalankannya sendiri.
- untuk kredensial login, cek `DEBUG_*` di `.env`.

## Database & Storage
- for latest complete database schema see `./api/skema.sql`.
- folder upload berada di `./static/uploads`, harus auto create jika belum ada.
- folder backup berada di `./static/backups`, harus auto create jika belum ada.

## Environment & CLI
- untuk `APP_ENV` valuenya adalah: dev,test,prod.

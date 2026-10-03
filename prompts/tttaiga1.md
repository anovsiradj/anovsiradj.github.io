━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
20260617 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

saat ini form hanya masing2 modul hanya menyediakan dalam bentuk bulk.

aku ingin kamu melakukan rombak:
- tambah form untuk create/update single data di semua modul.
- tambah e2e testing semua modul
- gabung implementasi single create/update form jadi SATU file/implementasi/kode di masing2 modul.
- gabung implementasi multiple create/update form jadi SATU file/implementasi/kode di masing2 modul.

ketika bulk create epik, seharusnya dropdown proyek otomatis terisi dari shared filter.
cek juga di semua modul pada form bulk create, cek juga form bulk update.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
perlu aku perjelas hal yg harus kamu ketahui untuk app ini:
- wajib pakai `anovsiradj/php-skit` (local)
- wajib pakai `anovsiradj/web-skit` (local)
- proyek ini masih fase development, rombak besar tidak masalah.
- bootstrap v5 wajib
- jquery wajib

php-skit dan web-skit adalah lib yg sedang aku develop,
aku gunakan di app ini sebagai PoC supaya bisa dipakai di proyek lain,
jadi aku ingin kamu juga untuk bantu develop lib itu.

adjust 001b-rombak.md berdasarkan penjelasanku, lalu kita diskusikan lagi, jangan eksekusi dulu.

jangan lupa baca AGENTS.md dan adjust brains.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
bantu cek dan fix kenapa:
- aksi "Select All" toggle checkbox items tidak berfungsi
- aksi "Bulk Update" masih disabled padahal items sudah dipilih

apakah mungkin karena regresi?
untuk pembuktiannya bisa langsung lewat browser di `http://localhost:8400/anoop/tttaiga/tasks.php?project=107&epic=354&order_by=subject&page=1`.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
bantu adjust item card pada list page:
- task perlu ada nama usor
- usor perlu ada nama epik

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
oke deh, karena dari API usor gak bawa epik, mau bagaimana lagi.

sekarang bantu adjust item card lagi:
- semua card, untuk `Assigned` harusnya menampilkan nama orang nya bukan id.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
bantu adjust item card pada list page:
- semua card, perlu ada info status, jika ada.
- semua card, harusnya id yang ditampilin adalah ref supaya sama dengan web taiga.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
kenapa ketika submit pada form bulk update, kok malah ke logout?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```
Auth has two competing paths. index.php reads localStorage('taiga_token') but api.php authenticates via $_SESSION. That dual model is an XSS risk (token in localStorage) and breaks the "session PHP untuk otentikasi" rule in AGENTS.md.
Own rules are violated. AGENTS.md says don't write HTML in JS / use <template> or wiet, yet index.php and usors.php build large HTML via jQuery template literals. If this is the pilot for wiet/web-skit, the inline-JS pages send the wrong signal.
Half-built structure: app/routes.php, app/pages.php, app/pages/, app/views/ are all empty stubs while real pages live as top-level *.php. Pick one layout and delete the dead scaffolding.
Manual JWT parsing in api.php:132-151 works but is fragile — worth consolidating into the proxy helper.

````
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

bantu adjust:
- setiap card di list page, kasih link untuk bisa langsung ke taiga
- untuk deskripsi dan komentar, isinya itu bisa html atau markdown, jadi perlu pakai innerHTML bukan innerText.
- untuk filter user, kalo belum pilih project, munculkan semua user yang ada.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
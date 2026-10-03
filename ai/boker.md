bikin chrome/web extension untuk blokir domain.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

to make thing easy in the future, create these agent skills:
- chrome-ext-opfs: skill for use OPFS and managing the files in chrome extension
- chrome-ext-sqlite: skill for use sqlite-wasm and do CRUD in chrome extension
- chrome-ext-npm: skill for use npm packages and using it on every ways (worker,background,foreground,etc) in chrome extension
- chrome-ext-esm: skill for use ES modules on every ways (worker,background,foreground,etc) in chrome extension

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

https://github.com/clmnin/sqlite-opfs-mv3

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

kita sudah berputar2 memperbaiki hal yang sama berkali2, tapi masih belum terselesaiakan.

masalah:
- popup selalu timeout seakan2, belum pernah fix
- database belum pernah berhasil terhubung
- kemungkinan agent skills juga salah

karena sudah ada seseorang yang sudah membuktikan implementasi sqlite+opfs+offscreen:
https://github.com/clmnin/sqlite-opfs-mv3

rombak saja dengan approach yang sama https://github.com/clmnin/sqlite-opfs-mv3

rombak tahap1:
- samakan approach sqlite+opfs+offscreen dengan https://github.com/clmnin/sqlite-opfs-mv3
- jadikan popup page sebagai option page juga supaya bisa standalone full page
- hapus unused,redundant code
- gunakan sqlite-wasm dari node_modules hapus sqlite-wasm di dir ./lib

jika sudah selesai, aku akan melakukan e2e testing dan debugging secara manual.
jika sudah lolos, lanjut rombak tahap2.

rombak tahap2
- perbaiki agent skills

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

update these agent skills based on current project implementation:
- chrome-ext-opfs
- chrome-ext-sqlite
- chrome-ext-npm
- chrome-ext-esm

remove unused,redundant code.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

bantu fix bug.

ketika submit URL, kenapa kok URL masih bisa diakses.
tapi kejadiannya tidak konsisten kadang langsung berefek, kadang delay, kadang tidak ngefek.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

aku ingin kamu pelajari ini `https://developer.chrome.com/docs/extensions/how-to/test/end-to-end-testing`
lalu bikin agent skill dengan nama `chrome-ext-testing` dalam proyek.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

bantu audit dengan validasi dan evaluasi mekanisme how URL is blocked.
catat & simpan hasil analisa mu ke `C:\projects\anoop\anovsiradj.github.io\.agents\works\001.md`.

jadi masalah utama yg masih ku alami dan belum tau solusinya adalah:
setelah URL didaftarkan, laman masih bisa diakses,
seakan2 fungsi intercept terhadap request tidak berfungsi.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

pindah file
dari `C:\projects\anoop\anovsiradj.github.io\.agents\works\001.md`
ke `C:\projects\anoop\boker\.agents\works\001.md`.

lalu jadikan `001.md` sebagai planning untuk implementasi perbaikan/penyesuaian,
tambahkan juga todolist/checklist disitu.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

sudah aku cek di chrome, URL is blocked, bagus.

aku ingin kamu bikin agent skill dengan nama `chrome-ext-api`,
berdasarkan `https://developer.chrome.com/docs/extensions/reference/api`,
berdasarkan API yang digunakan di proyek ini.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
